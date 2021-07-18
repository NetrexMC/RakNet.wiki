The RakNetServer struct is defined as follows:

```rust
pub struct RakNetServer {
     pub address: String,
     pub version: RakNetVersion,
     pub connections: Arc<Mutex<HashMap<String, Connection>>>,
     pub start_time: SystemTime
}
```

## RakNetServer Methods

### static new(address: String) -> RakNetServer

| **Parameter** | **Type** | **Description**                                              |
| ------------- | -------- | ------------------------------------------------------------ |
| address       | `String` | A string containing a valid origin address. EG: `192.168.0.1:19132` |

Creates a instance which can later be started.

**Example:**

```rust
let mut server = RakNetServer::new(String::from("0.0.0.0:19132"));
```

---

### start() -> ([`JoinHandle<()>`](https://doc.rust-lang.org/std/thread/struct.JoinHandle.html), [`JoinHandle<()>`](https://doc.rust-lang.org/std/thread/struct.JoinHandle.html))

| Return Type                                                  | Description                              |
| ------------------------------------------------------------ | ---------------------------------------- |
| `Tuple<`[`JoinHandle`](https://doc.rust-lang.org/std/thread/struct.JoinHandle.html)`,`[`JoinHandle`](https://doc.rust-lang.org/std/thread/struct.JoinHandle.html)`>` | A tuple of the Threads started by RakNet |

Starts the two `Client` and `Server` threads for accepting connections with RakNet.

**Example:**

```rust
let (send, recv) = server.start();
send.join().unwrap();
recv.join().unwrap();
```

**:warning: Note:**

These handles are returned to allow ease when making RakNet concurrently.