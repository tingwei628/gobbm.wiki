(by chatgpt)
# **🚀 Building a Fully Distributed P2P Game with Go, libp2p, and Zerotier**  
This guide will walk you through how to use **libp2p, Zerotier, and Ebitengine** to develop a **fully distributed multiplayer P2P game**, including:  
1. **How to elect a Leader (Bully Algorithm)**  
2. **How the Leader synchronizes the game state**  
3. **How Clients subscribe to state updates**  
4. **How to update the game screen in Ebitengine**  

---

## **📌 1️⃣ Setting Up a Zerotier Network**  
Zerotier provides a virtual LAN, allowing all Clients to communicate with each other.

### **🔧 Setting Up Zerotier**  
1. **Install Zerotier**  
   - [[Download Zerotier](https://www.zerotier.com/download/)](https://www.zerotier.com/download/) and install it.  
   - Use `zerotier-cli` to join a virtual network:  
     ```sh
     sudo zerotier-cli join <network_id>
     ```
2. **Get the Zerotier IP**  
   - Go to [[Zerotier Control Panel](https://my.zerotier.com/)](https://my.zerotier.com) and check your **internal IP**.  
3. **Connect Using Zerotier IP**  
   - These **internal IPs** will be used in libp2p to establish P2P connections.

---

## **📌 2️⃣ Using the Bully Algorithm for Leader Election**  
Since there is no centralized server, we need a **Leader** to manage the game state.

### **🎲 How the Bully Algorithm Works**  
- **The node with the highest ID becomes the Leader** (IDs can be assigned using `libp2p.PeerID`).  
- **All Clients compete**; if a node finds another with a higher ID, it defers leadership.  
- **If the Leader crashes, a new election is triggered.**

---

### **📜 Go Implementation of the Bully Algorithm**  

#### **(1) Initialize the P2P Node**  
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

// Create a P2P Node
func createHost(ctx context.Context) {
	var err error
	host, err = libp2p.New()
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("🛜 Local Node ID:", host.ID())
}
```

#### **(2) Start the Leader Election**  
```go
func startElection() {
	fmt.Println("🔍 Initiating Leader Election")

	// Find the peer with the highest ID
	bestCandidate := host.ID()
	for _, peerID := range host.Peerstore().Peers() {
		if peerID > bestCandidate {
			bestCandidate = peerID
		}
	}

	if bestCandidate == host.ID() {
		fmt.Println("🏆 I am the Leader")
		isLeader = true
	} else {
		fmt.Println("😔 I am not the Leader, Leader is:", bestCandidate)
		isLeader = false
	}
}
```

---

## **📌 3️⃣ Leader Broadcasting Game State**  
Once a Leader is elected, it is responsible for computing and periodically synchronizing the game state.

### **🔧 Setting Up Pub/Sub**  
```go
import (
	pubsub "github.com/libp2p/go-libp2p-pubsub"
)

var (
	topic       *pubsub.Topic
	subscription *pubsub.Subscription
)

// Initialize Pub/Sub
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

	fmt.Println("✅ Joined Pub/Sub channel: game-state")
}
```

---

### **📜 Leader Broadcasting Game State**  
The Leader broadcasts the game state **every 100ms**:  
```go
func broadcastGameState() {
	for {
		if isLeader {
			state := `{"player1":{"x":100,"y":200},"player2":{"x":300,"y":400}}`
			err := topic.Publish(context.Background(), []byte(state))
			if err != nil {
				fmt.Println("❌ Broadcast failed:", err)
			} else {
				fmt.Println("📢 Broadcasted game state:", state)
			}
		}
		time.Sleep(100 * time.Millisecond)
	}
}
```

---

## **📌 4️⃣ Clients Subscribing to Game State**  
When a Client **subscribes to the `game-state` channel**, it automatically receives updates from the Leader.

```go
func listenForGameState() {
	for {
		msg, err := subscription.Next(context.Background())
		if err != nil {
			fmt.Println("❌ Failed to receive game state:", err)
			continue
		}

		gameState := string(msg.Data)
		fmt.Println("🔹 Received game state update:", gameState)

		// Update the game screen
		updateGame(gameState)
	}
}
```

---

## **📌 5️⃣ Updating the Game Screen in Ebitengine**  
Once the game state is received, we need to parse the JSON and update the game screen.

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
		fmt.Println("❌ Failed to parse JSON:", err)
		return
	}

	player1 = state.Player1
	player2 = state.Player2
}
```

---

## **📌 6️⃣ Rendering the Game Screen with Ebitengine**  
```go
type Game struct{}

func (g *Game) Update() error {
	return nil
}

func (g *Game) Draw(screen *ebiten.Image) {
	// Draw Player 1
	ebitenutil.DrawRect(screen, float64(player1.X), float64(player1.Y), 10, 10, color.White)
	// Draw Player 2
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

## **🚀 Summary**  
✅ **Set up the Zerotier network**  
✅ **Use the Bully Algorithm to elect a Leader**  
✅ **Leader broadcasts game state (libp2p-pubsub)**  
✅ **Clients subscribe to updates and sync game state**  
✅ **Ebitengine renders the game**

With this, we now have a **fully functional P2P game synchronization mechanism**! 🎮🔥