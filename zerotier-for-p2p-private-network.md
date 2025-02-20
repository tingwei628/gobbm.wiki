(by chatgpt)
## **🚀 使用 Go、libp2p 和 Zerotier 架設分散式 P2P 遊戲**
本指南將介紹如何使用 **libp2p、Zerotier 和 Ebitengine** 來開發一款 **完全分散式的多人 P2P 遊戲**，包括：
1. **如何選舉 Leader（Bully Algorithm）**
2. **Leader 如何同步遊戲狀態**
3. **Client 如何訂閱狀態更新**
4. **如何在 Ebitengine 內更新畫面**

---

## **📌 1️⃣ 建立 Zerotier 網路**
Zerotier 提供虛擬的局域網（LAN），讓所有 Client 之間能夠彼此通訊。

### **🔧 設定 Zerotier**
1. **安裝 Zerotier**  
   - [[下載 Zerotier](https://www.zerotier.com/download/)](https://www.zerotier.com/download/) 並安裝。
   - 使用 `zerotier-cli` 加入虛擬網路：
     ```sh
     sudo zerotier-cli join <network_id>
     ```

2. **取得 Zerotier IP**  
   - 進入 [[Zerotier 控制台](https://my.zerotier.com/)](https://my.zerotier.com) 查看你的 **內網 IP**。

3. **使用 Zerotier IP 連線**
   - 這些 **內網 IP** 會在 libp2p 內用來建立 P2P 連線。

---

## **📌 2️⃣ 使用 Bully Algorithm 選舉 Leader**
在全 P2P 架構下，沒有 Server，所以我們需要一個 **Leader** 來負責遊戲狀態的管理。

### **🎲 Bully Algorithm 機制**
- **節點 ID 最大者當選 Leader**（ID 可用 `libp2p.PeerID`）
- **所有 Client 互相競選**，若發現 ID 較大的節點，則讓對方當選 Leader
- **Leader 崩潰後，重新競選**

---

### **📜 Go 實作 Bully Algorithm**
#### **(1) 初始化 P2P 節點**
```go
import (
	"context"
	"fmt"
	"log"
	"time"

	libp2p "github.com/libp2p/go-libp2p"
	"github.com/libp2p/go-libp2p/core/peer"
)

var (
	host    libp2p.Host
	isLeader bool
)

// 建立 P2P 節點
func createHost(ctx context.Context) {
	var err error
	host, err = libp2p.New()
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("🛜 本機節點 ID:", host.ID())
}
```

#### **(2) 發起 Leader 選舉**
```go
func startElection() {
	fmt.Println("🔍 發起 Leader 選舉")

	// 尋找 Peer ID 最大的節點
	bestCandidate := host.ID()
	for _, peerID := range host.Peerstore().Peers() {
		if peerID > bestCandidate {
			bestCandidate = peerID
		}
	}

	if bestCandidate == host.ID() {
		fmt.Println("🏆 我當選 Leader")
		isLeader = true
	} else {
		fmt.Println("😔 我不是 Leader，Leader 是:", bestCandidate)
		isLeader = false
	}
}
```

---

## **📌 3️⃣ Leader 廣播遊戲狀態**
當 Leader 被選出後，它需要負責計算並定期同步遊戲狀態。

### **🔧 建立 Pub/Sub**
```go
import (
	pubsub "github.com/libp2p/go-libp2p-pubsub"
)

var (
	topic       *pubsub.Topic
	subscription *pubsub.Subscription
)

// 初始化 Pub/Sub
func setupPubSub(ctx context.Context, host libp2p.Host) {
	ps, err := pubsub.NewGossipSub(ctx, host)
	if err != nil {
		log.Fatal(err)
	}

	topic, err = ps.Join("game-state")
	if err != nil {
		log.Fatal(err)
	}

	subscription, err = topic.Subscribe()
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println("✅ 加入 Pub/Sub 頻道：game-state")
}
```

---

### **📜 Leader 廣播遊戲狀態**
Leader 會每 **100ms** 廣播一次遊戲狀態：
```go
func broadcastGameState() {
	for {
		if isLeader {
			state := `{"player1":{"x":100,"y":200},"player2":{"x":300,"y":400}}`
			err := topic.Publish(context.Background(), []byte(state))
			if err != nil {
				fmt.Println("❌ 廣播失敗:", err)
			} else {
				fmt.Println("📢 廣播遊戲狀態:", state)
			}
		}
		time.Sleep(100 * time.Millisecond)
	}
}
```

---

## **📌 4️⃣ Client 訂閱遊戲狀態**
當 Client **訂閱了 `game-state` 頻道**，它會自動收到 Leader 傳來的狀態更新。

```go
func listenForGameState() {
	for {
		msg, err := subscription.Next(context.Background())
		if err != nil {
			fmt.Println("❌ 接收遊戲狀態失敗:", err)
			continue
		}

		gameState := string(msg.Data)
		fmt.Println("🔹 收到遊戲狀態更新:", gameState)

		// 更新遊戲畫面
		updateGame(gameState)
	}
}
```

---

## **📌 5️⃣ 使用 Ebitengine 更新畫面**
收到遊戲狀態後，我們需要解析 JSON 並更新遊戲畫面。

```go
import (
	"encoding/json"

	"github.com/hajimehoshi/ebiten/v2"
)

type Player struct {
	X int `json:"x"`
	Y int `json:"y"`
}

type GameState struct {
	Player1 Player `json:"player1"`
	Player2 Player `json:"player2"`
}

var player1, player2 Player

func updateGame(jsonData string) {
	var state GameState
	err := json.Unmarshal([]byte(jsonData), &state)
	if err != nil {
		fmt.Println("❌ 解析 JSON 失敗:", err)
		return
	}

	player1 = state.Player1
	player2 = state.Player2
}
```

---

## **📌 6️⃣ Ebitengine 繪製遊戲畫面**
```go
type Game struct{}

func (g *Game) Update() error {
	return nil
}

func (g *Game) Draw(screen *ebiten.Image) {
	// 繪製玩家 1
	ebitenutil.DrawRect(screen, float64(player1.X), float64(player1.Y), 10, 10, color.White)
	// 繪製玩家 2
	ebitenutil.DrawRect(screen, float64(player2.X), float64(player2.Y), 10, 10, color.Red)
}

func (g *Game) Layout(outsideWidth, outsideHeight int) (int, int) {
	return 640, 480
}

func main() {
	ebiten.SetWindowSize(640, 480)
	ebiten.SetWindowTitle("P2P Game")

	game := &Game{}
	if err := ebiten.RunGame(game); err != nil {
		log.Fatal(err)
	}
}
```

---

## **🚀 總結**
✅ **建立 Zerotier 網路**  
✅ **使用 Bully Algorithm 選舉 Leader**  
✅ **Leader 廣播遊戲狀態（libp2p-pubsub）**  
✅ **Client 訂閱狀態並更新畫面**  
✅ **Ebitengine 繪製遊戲角色**

這樣我們就完成了一個完整的 **P2P 遊戲同步機制**！ 🎮🔥