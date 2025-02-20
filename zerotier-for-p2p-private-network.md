(by chatgpt)
## **如何在 Go 中使用 libp2p 與 ZeroTier 建立 P2P 網路**

### **概述**
本教程將指導你如何在 **ZeroTier 虛擬網路** 上運行 **libp2p** 節點，使其能夠在 ZeroTier 提供的 **私有 IP 網路** 中進行 P2P 通訊。這樣，你可以實現一個**不依賴公網**的**點對點網路**，適合用於私有內網中的 P2P 應用。

---

## **1. 安裝與設定 ZeroTier**
ZeroTier 是一種 **虛擬網路技術**，可讓分散式設備透過**內網 IP** 進行通訊。你需要在所有想要加入 P2P 網路的機器上安裝並配置 ZeroTier。

### **步驟 1：安裝 ZeroTier**
根據你的作業系統，執行以下指令：

#### **Linux**
```sh
curl -s https://install.zerotier.com | sudo bash
```
然後啟動 ZeroTier：
```sh
sudo systemctl start zerotier-one
```

#### **Mac**
```sh
brew install zerotier-one
```
啟動 ZeroTier：
```sh
zerotier-one
```

#### **Windows**
從 [[ZeroTier 官方下載頁面](https://www.zerotier.com/download/)](https://www.zerotier.com/download/) 下載並安裝，然後從 **ZeroTier 控制台** 啟動。

---

### **步驟 2：加入 ZeroTier 網路**
1. **註冊 ZeroTier 帳號**：
   - 前往 [[ZeroTier Central](https://my.zerotier.com/)](https://my.zerotier.com/) 並登錄。
   - 創建一個新的網路（Network），會獲得一個 **Network ID**（類似 `8056c2e21c000001`）。

2. **在你的設備上加入該網路**：
   ```sh
   sudo zerotier-cli join <你的 Network ID>
   ```
   例如：
   ```sh
   sudo zerotier-cli join 8056c2e21c000001
   ```

3. **確認是否成功連線**
   檢查 **ZeroTier 分配的 IP 地址**：
   ```sh
   ip a | grep zt
   ```
   你應該能看到類似 `192.168.195.100` 這樣的 IP 地址，這就是你的 **ZeroTier 內網 IP**。

---

## **2. 安裝 libp2p**
**libp2p** 是一個模組化的 P2P 網路庫，我們將使用它來建立 **基於 ZeroTier 的 P2P 通訊**。

### **步驟 1：安裝 Go libp2p**
確保你的系統已安裝 **Go（建議 1.18+）**，然後安裝 **libp2p** 所需的套件：
```sh
go get github.com/libp2p/go-libp2p
go get github.com/libp2p/go-tcp-transport
go get github.com/multiformats/go-multiaddr
```

---

## **3. 編寫 libp2p 節點程式**
我們將寫一個 **P2P 節點**，讓它**監聽 ZeroTier IP**，並可以讓其他節點透過 **ZeroTier** 進行點對點通訊。

### **程式碼**
```go
package main

import (
	"bufio"
	"context"
	"fmt"
	"log"
	"net"
	"os"

	"github.com/libp2p/go-libp2p"
	"github.com/libp2p/go-libp2p/core/host"
	"github.com/libp2p/go-libp2p/core/network"
	"github.com/libp2p/go-tcp-transport"
	"github.com/multiformats/go-multiaddr"
)

func main() {
	ctx := context.Background()

	// **取得 ZeroTier 指定的 IP**
	zeroTierIP := getZeroTierIP()
	if zeroTierIP == "" {
		log.Fatal("沒有找到 ZeroTier IP，請確認是否成功連接 ZeroTier 網路。")
	}

	// **創建 libp2p 監聽地址**
	addrStr := fmt.Sprintf("/ip4/%s/tcp/4001", zeroTierIP)
	listenAddr, err := multiaddr.NewMultiaddr(addrStr)
	if err != nil {
		log.Fatalf("無法創建 multiaddr: %v", err)
	}

	// **建立 libp2p Host**
	h, err := libp2p.New(
		libp2p.ListenAddrs(listenAddr),
		libp2p.Transport(tcp.NewTCPTransport),
	)
	if err != nil {
		log.Fatalf("創建 libp2p 節點失敗: %v", err)
	}

	log.Printf("節點啟動成功! 監聽地址: %s", addrStr)
	log.Printf("Peer ID: %s", h.ID())

	// **監聽並接收 P2P 訊息**
	h.SetStreamHandler("/chat/1.0.0", func(s network.Stream) {
		log.Println("收到新的 P2P 連線，等待訊息...")
		reader := bufio.NewReader(s)
		for {
			msg, err := reader.ReadString('\n')
			if err != nil {
				log.Println("連線關閉:", err)
				return
			}
			fmt.Println("收到訊息:", msg)
		}
	})

	// **手動輸入目標 Peer 地址**
	fmt.Print("輸入目標 Peer 地址 (例如 /ip4/192.168.195.101/tcp/4001/p2p/Qm...): ")
	scanner := bufio.NewScanner(os.Stdin)
	if scanner.Scan() {
		peerAddr, err := multiaddr.NewMultiaddr(scanner.Text())
		if err != nil {
			log.Fatalf("地址格式錯誤: %v", err)
		}

		peerInfo, _ := h.Peerstore().PeerInfo(peerAddr)
		if err := h.Connect(ctx, peerInfo); err != nil {
			log.Fatalf("連線失敗: %v", err)
		}

		// **開啟流並傳送訊息**
		stream, err := h.NewStream(ctx, peerInfo.ID, "/chat/1.0.0")
		if err != nil {
			log.Fatalf("無法創建流: %v", err)
		}

		writer := bufio.NewWriter(stream)
		for {
			fmt.Print("輸入訊息: ")
			if scanner.Scan() {
				msg := scanner.Text() + "\n"
				writer.WriteString(msg)
				writer.Flush()
			}
		}
	}

	select {} // 保持運行
}

// **取得 ZeroTier IP**
func getZeroTierIP() string {
	ifaces, err := net.Interfaces()
	if err != nil {
		log.Fatal(err)
	}

	for _, iface := range ifaces {
		if iface.Name == "zt0" { // ZeroTier 網路接口名稱
			addrs, _ := iface.Addrs()
			for _, addr := range addrs {
				if ip, _, err := net.ParseCIDR(addr.String()); err == nil {
					return ip.String()
				}
			}
		}
	}
	return ""
}
```

---

## **4. 運行與測試**
### **步驟 1：啟動第一個節點**
在 **第一台機器** 上執行：
```sh
go run main.go
```
**記下顯示的 Peer ID 和 ZeroTier IP**。

### **步驟 2：在第二台機器上連接**
在 **第二台機器** 上運行：
```sh
go run main.go
```
然後輸入：
```
/ip4/192.168.195.101/tcp/4001/p2p/Qm...
```
這樣兩個節點就可以透過 ZeroTier 進行 **P2P 通訊** 了！

---

## **總結**
1. **使用 ZeroTier 建立內網 P2P 網路**
2. **libp2p 監聽 ZeroTier IP**
3. **手動連接 Peer 並發送訊息**

這樣，你就可以在 **防火牆後面** 透過 **ZeroTier** 讓 **libp2p** 無障礙通訊了 🚀