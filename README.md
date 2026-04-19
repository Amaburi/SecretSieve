# 🛡️ SecretSieve: The Network Privacy Guard

**SecretSieve** is a high-performance, real-time log sanitization tool built in Rust. It acts as a guardian for your terminal and logs, ensuring that sensitive data (API keys, passwords, and tokens) never leak into your persistent storage or onto public screens.

---

## 🔥 Features

- **Dual-Mode Architecture**:
  - **Run Mode (Zero-Setup)**: Wrap any command to instantly filter its output.
  - **Server Mode (Daemon)**: A persistent background server that centralizes security for multiple applications.
- **Three Guard Levels**:
  - **`SHADOW`**: Observe and warn about potential leaks without altering the data.
  - **`SHIELD`**: Automatically redact dangerous patterns with `[REDACTED]`.
  - **`SENTINEL`**: The nuclear option—automatically terminates the process if a high-risk leak is detected.
- **Ultra-Fast Sifting**: Powered by Rust's optimized regex engine, capable of processing thousands of log lines per second with sub-millisecond latency.
- **No-Root Required**: Operates entirely in user space.

---

## 🚀 Installation

Ensure you have the `secretsieve` binary in your project folder or system path.

### Configuration
Create a `.env` file in your project root:
```env
SIEVE_PORT=9999
SIEVE_MODE=SHIELD
SIEVE_PROTOCOL=tcp
```

---

## 🛠️ Usage

### 1. Instant Protection (Run Mode)
Perfect for local development. Intercepts `stdout` and `stderr` automatically.
```bash
./secretsieve run --cmd "go run main.go"
```

### 2. Centralized Security (Server Mode)
Run SecretSieve as a service that multiple apps can talk to.

**Start the Server:**
```bash
./secretsieve server
```

**Connect your App:**
You can redirect your app's logs to the SecretSieve port using a standard TCP pipe or by configuring your app's logger.
```bash
# Using a simple pipe
go run main.go | nc localhost 9999
```

---

### 🛑 Security Guard Levels

| Mode | Action | Best For |
| :--- | :--- | :--- |
| **SHADOW** | Log Warnings | Debugging & Initial Audits |
| **SHIELD** | Auto-Redaction | Daily Development & Staging |
| **SENTINEL** | Kill Process | High-Security / Financial Projects |

---

## 📦 Single Binary Distribution
Since SecretSieve is built with Rust, it is distributed as a **single standalone binary**. No runtimes, no dependencies, no installation scripts—just copy and run.

---
