
---
# SnitchDB
A lightning-fast, in-memory key-value store. Catches your data before you can blink

> "I open at the close."

**snitchDB** is a lightweight, high-performance in-memory key-value store. Inspired by the speed and agility of the Golden Snitch, it is designed for ultra-low latency data retrieval.

It functions similarly to Redis but focuses on simplicity and "magical" speed.

## 🏆 Features

* **Seeker Speed:** Optimized for  read/write operations.
* **Volatile Storage:** Purely in-memory architecture (data vanishes like magic on restart).
* **Thematic API:** Supports standard commands and "Spell" aliases.
* **Lightweight:** Minimal dependencies, no Dark Arts required.

## 🚀 Installation

Clone the repository and build the Seeker engine:

```bash
git clone https://github.com/yourusername/snitchDB.git
cd snitchDB
make build

```

## 🧹 Usage

### Starting the Server

Start the server on the default port **9340** (referencing Platform 9 ¾):

```bash
./snitch-server --port 9340

```

### Using the CLI

Connect using the built-in client:

```bash
./snitch-cli

```

## 📜 Command Reference (Spells)

You can use standard keywords or their magical equivalents.

| Action | Standard Command | Magical Alias | Description |
| --- | --- | --- | --- |
| **Write** | `SET key value` | `GEMINIO key value` | Duplicates data into the store. |
| **Read** | `GET key` | `ACCIO key` | Summons the value for a key. |
| **Delete** | `DEL key` | `EVANESCO key` | Vanishes the key and value. |
| **Exists** | `EXISTS key` | `REVELIO key` | Reveals if a key exists. |
| **Flush** | `FLUSHALL` | `OBLIVIATE` | Erases all memories (data) from the DB. |

### Example Session

```bash
127.0.0.1:9340> GEMINIO potter "The Boy Who Lived"
OK
127.0.0.1:9340> ACCIO potter
"The Boy Who Lived"
127.0.0.1:9340> EVANESCO potter
(integer) 1

```

## 🗺️ Roadmap (The Quidditch World Cup)

* [ ] **Persistence:** Adding Aof (Archive of Fiction) logging.
* [ ] **Clustering:** Tri-Wizard Tournament mode (Distributed nodes).
* [ ] **TTL:** Time-turner logic for key expiration.

## 🤝 Contributing

Wizards and Witches are welcome to contribute! Please check the `CONTRIBUTING.md` (Department of International Magical Cooperation guidelines) before submitting a PR.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

---

**Mischief Managed.**

---

### Would you like me to write the code for the `ACCIO` (GET) or `GEMINIO` (SET) functions in a specific language like Python, Go, or C++?
