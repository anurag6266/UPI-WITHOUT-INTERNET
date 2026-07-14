# UPI Offline Mesh — Demo

A Spring Boot backend that demonstrates **offline UPI payments carried across a Bluetooth-style mesh network**. Picture this: you're in a basement with zero signal, and you need to send a friend ₹500. Your phone encrypts the payment and broadcasts it to nearby phones. That encrypted packet then hops from device to device — like gossip spreading through a crowd — until one of those phones eventually walks outside, picks up a 4G signal, and quietly uploads it to this backend. The backend decrypts it, makes sure it hasn't already been processed, and settles the payment.

This repo is the **server side** of that system. It also ships with a software simulator that stands in for the Bluetooth mesh, so you can watch the entire flow play out on a single laptop — no real phones or Bluetooth hardware required.

---

## Table of Contents

1. [What this demo proves](#what-this-demo-proves)
2. [How to run it](#how-to-run-it)
3. [The demo flow (step by step)](#the-demo-flow-step-by-step)
4. [Architecture](#architecture)
5. [The three hard problems and how they're solved](#the-three-hard-problems-and-how-theyre-solved)
6. [File-by-file walkthrough](#file-by-file-walkthrough)
7. [API reference](#api-reference)
8. [Tests](#tests)
9. [What's NOT real (and what would change for production)](#whats-not-real-and-what-would-change-for-production)
10. [Honest limitations of the concept](#honest-limitations-of-the-concept)

---

## What this demo proves

Three things need to hold true for this whole idea to work, and the demo lets you watch each one happen live:

1. **A payment can pass through strangers' phones on its way to the backend without any of those strangers being able to read it or tamper with it.** This is handled by hybrid RSA + AES-GCM encryption — the same family of techniques TLS uses to secure your web traffic.
2. **Even if the exact same payment arrives at the backend more than once — say, three different phones all uploaded it — it only ever settles once.** This is handled by an atomic compare-and-set check on a hash of the encrypted packet.
3. **A packet that's been tampered with, or replayed from an earlier session, gets rejected before it ever touches the ledger.**

The dashboard walks you through all three, step by step.

---

## How to run it

### Prerequisites

- **JDK 17 or newer**, installed and available on your PATH (or with `JAVA_HOME` pointing to it). Confirm with `java -version`.
- That's genuinely all you need — no database to install, no Redis, no Maven. The included Maven wrapper takes care of the build tooling for you.

### Run on Windows

Open a terminal in the project folder and run:

```cmd
mvnw.cmd spring-boot:run
```

The very first run will download Maven itself (~10 MB) plus all the project's dependencies (~80 MB), so give it a couple of minutes. Every run after that starts up in just a few seconds.

### Run on Mac/Linux

```bash
./mvnw spring-boot:run
```

### Open the dashboard

Once the console shows `Started UpiMeshApplication in X.XXX seconds`, head to:

**http://localhost:8080**

That loads a dark-themed dashboard with everything you need to drive the demo yourself.

### Stop the server

Press `Ctrl+C` in the terminal.

### Run the tests

```cmd
mvnw.cmd test
```

The one worth paying attention to is `IdempotencyConcurrencyTest` — it fires three threads at the backend with the exact same packet at the same time, then checks that only one of them actually settles.

---

## The demo flow (step by step)

The dashboard gives you four buttons that walk through the pipeline from end to end. Here's the intended order to click them in:

### Step 1 — Compose a payment

Pick a sender, a receiver, an amount, and a PIN. Click **"📤 Inject into Mesh"**.

**What actually happens behind the scenes:**
- The server stands in for the sender's phone (since we're simulating, not using a real device).
- It assembles a `PaymentInstruction` containing a unique nonce and the current timestamp.
- It encrypts that instruction using the server's RSA public key (via the hybrid encryption scheme described below).
- The ciphertext gets wrapped in a `MeshPacket` with a time-to-live (TTL) of 5 hops.
- That packet is handed to `phone-alice`, one of the simulator's offline virtual devices.

You'll now see `phone-alice` holding 1 packet in the dashboard.

### Step 2 — Run gossip rounds

Click **"🔄 Run Gossip Round"**, then click it a second time.

On each round, every device currently holding a packet broadcasts it to every other device within "Bluetooth range" — which, in this simulator, simply means all of them. Each hop decrements the packet's TTL by one.

After round 1, every device holds a copy of the packet. After round 2, that's still true — the only thing that's changed is the TTL is now lower.

In a real deployment, this spreading would happen naturally as people carrying their phones walk past one another in the basement.

### Step 3 — A bridge node walks outside

Click **"📡 Bridges Upload to Backend"**.

Among the simulated devices, `phone-bridge` is the only one with `hasInternet=true`. This click simulates that phone stepping outside and picking up a 4G signal — it then POSTs every packet it's holding to `/api/bridge/ingest`.

From there, the backend runs the packet through its pipeline:
1. Hash the ciphertext (`SHA-256`).
2. Attempt to claim that hash in the idempotency cache.
3. If the claim succeeds, decrypt the packet using the server's RSA private key.
4. Check that the payment is fresh (signed within the last 24 hours).
5. Run the debit and credit as a single database transaction.

Watch the **Account Balances** table — you'll see the money move. Watch the **Transaction Ledger** — a new entry will appear.

### Step 4 — Demonstrate idempotency (the killer feature)

Reset the mesh, inject a single packet, and run gossip twice. At this point all 5 devices are holding a copy of the same packet — though truly seeing several *bridges* deliver the same packet requires a slightly more elaborate setup.

To watch idempotency kick in with the default configuration:

1. Click "Inject" once.
2. Click "Gossip" twice.
3. Click "Flush Bridges" — since only `phone-bridge` is configured as a bridge by default, this triggers just a single upload.

If you'd rather seed multiple bridge devices and see several simultaneous uploads collide, tweak `MeshSimulatorService.java` accordingly. Or, more simply, just run the dedicated test:

```cmd
mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

This test builds a single packet, fires three threads at `BridgeIngestionService.ingest()` at the same moment, and confirms that exactly one settles, two get dropped as duplicates, and the sender's account is debited exactly once — not three times.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SENDER PHONE (offline)                          │
│  PaymentInstruction { sender, receiver, amount, pinHash, nonce, time }  │
│              │                                                          │
│              ▼ encrypt with server's RSA public key                     │
│   MeshPacket { packetId, ttl, createdAt, ciphertext }                   │
└──────────────────────────────────────┬──────────────────────────────────┘
                                       │ Bluetooth gossip
                                       ▼
        ┌─────────┐  hop   ┌─────────┐  hop   ┌─────────┐
        │stranger1│ ─────▶ │stranger2│ ─────▶ │ bridge  │ ◀── walks outside
        └─────────┘        └─────────┘        └────┬────┘     gets 4G
                                                   │
                                                   ▼ HTTPS POST
┌─────────────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT BACKEND (this project)                  │
│                                                                         │
│  /api/bridge/ingest                                                     │
│       │                                                                 │
│       ▼                                                                 │
│  [1] hash ciphertext (SHA-256)                                          │
│       │                                                                 │
│       ▼                                                                 │
│  [2] IdempotencyService.claim(hash)  ◀── atomic putIfAbsent (≈ Redis    │
│       │                                  SETNX). Duplicates rejected    │
│       │                                  here, before any work.         │
│       ▼                                                                 │
│  [3] HybridCryptoService.decrypt(ciphertext)                            │
│       │       (RSA-OAEP unwraps AES key, AES-GCM decrypts payload       │
│       │        AND verifies the auth tag — tampering = exception)       │
│       ▼                                                                 │
│  [4] Freshness check: signedAt within last 24h                          │
│       │                                                                 │
│       ▼                                                                 │
│  [5] SettlementService.settle()                                         │
│       @Transactional: debit sender, credit receiver, write ledger       │
│       @Version on Account = optimistic locking (defense in depth)       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## The three hard problems and how they're solved

### Problem 1: Untrusted intermediates

A total stranger's phone is temporarily carrying your transaction. How do you stop them from reading the amount, or worse, changing it?

**Solution: Hybrid encryption (RSA-OAEP + AES-GCM).**

The sender encrypts the payload using the server's public key. Since only the server holds the matching private key, every intermediate phone in the mesh only ever sees opaque, unreadable ciphertext.

There's a wrinkle, though: RSA can only encrypt small amounts of data (roughly 245 bytes for a 2048-bit key), and our payload is JSON that could easily be larger. So we reach for the standard hybrid pattern used everywhere from TLS to PGP:

1. Generate a fresh AES-256 key, unique to this one packet.
2. Encrypt the JSON payload with **AES-256-GCM** — fast, and it comes with built-in authentication.
3. Encrypt just that AES key (small enough to fit) with **RSA-OAEP**.
4. Concatenate the pieces: `[256 bytes RSA-encrypted AES key][12 bytes IV][AES ciphertext + 16-byte GCM tag]`.

**Why GCM specifically?** Because it's *authenticated* encryption — it doesn't just hide the data, it proves the data hasn't been altered. If any intermediate phone flips even a single bit anywhere in the ciphertext, decryption throws an exception because the GCM tag fails to verify. There's no way to trick the server into processing data that's been tampered with in transit.

This is the same core scheme TLS relies on. See `HybridCryptoService.java` for the implementation.

### Problem 2: The duplicate-storm

Imagine three bridge nodes are all carrying the same packet, and all three happen to walk outside and get signal at nearly the same moment. Each one independently POSTs to `/api/bridge/ingest` within milliseconds of the others. If the server naively processed all three, the sender would end up debited ₹1500 for a ₹500 payment.

**Solution: Atomic compare-and-set on the ciphertext hash.**

The very first thing the server does with an incoming packet — before any decryption, before touching the database — is compute `SHA-256(ciphertext)` and attempt to "claim" that hash:

```java
// IdempotencyService.java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null;  // true = first claimer, false = duplicate
```

`ConcurrentHashMap.putIfAbsent` is atomic by design. Even if 100 threads hammer it at the exact same nanosecond, exactly one of them gets back `null` — meaning it was first — and every other thread gets back the entry that was already there, meaning it lost the race. Only the winning thread goes on to decrypt and settle the payment; everyone else is short-circuited with a `DUPLICATE_DROPPED` outcome.

**Why hash the ciphertext, rather than the packetId or the decrypted contents?**
- The `packetId` could be rewritten by a malicious intermediate along the way, meaning two copies of the same real payment could end up with different IDs. Not a safe key to dedupe on.
- Deduping on the decrypted contents would mean decrypting first — wasted CPU spent on RSA operations before we even know if the packet is worth processing.
- The ciphertext, by contrast, is protected by the GCM authentication tag, so any tampering shows up at decrypt time regardless. And two genuine deliveries of the same payment will have byte-identical ciphertext, since AES is deterministic given the same key, IV, and plaintext — meaning the same original packet always hashes the same way.

In a production deployment, this `ConcurrentHashMap` would become Redis, using `SET key NX EX 86400` — same atomic "first writer wins" semantics, just distributed across replicas instead of confined to one JVM.

There's also a defense-in-depth backstop: `transactions.packet_hash` has a unique index in the database. So even if the in-memory cache layer somehow failed and let two settlement attempts through, the database itself would reject the second write.

### Problem 3: Replay attacks

Suppose an attacker captured a legitimate ciphertext weeks ago. Nothing stops them from replaying it later, whenever it's convenient for them — unless the system defends against it.

**Solution: Two layers of protection.**

1. **A `signedAt` timestamp inside the encrypted payload.** The server rejects anything older than 24 hours. Crucially, an attacker can't quietly bump this timestamp forward without breaking the GCM authentication tag — any edit to the ciphertext is detectable.
2. **A random nonce (UUID) inside the encrypted payload.** This distinguishes legitimate repeat payments from replays. If Alice genuinely sends Bob ₹100 twice, each instruction gets its own nonce, so the ciphertexts differ, the hashes differ, and both settle correctly. But if someone replays one specific, previously-signed packet, it's byte-for-byte identical to the original — and the idempotency cache catches that immediately.

See `BridgeIngestionService.java` for where the freshness check happens.

---

## File-by-file walkthrough

```
upi-offline-mesh/
├── pom.xml                                  Maven build, Spring Boot 3.3, Java 17
├── mvnw, mvnw.cmd                           Maven wrapper (no install needed)
├── README.md                                this file
└── src/main/
    ├── resources/
    │   ├── application.properties           H2 in-memory DB, port 8080, TTLs
    │   └── templates/dashboard.html         The interactive demo UI
    └── java/com/demo/upimesh/
        ├── UpiMeshApplication.java          Spring Boot main class
        │
        ├── model/                           ── Domain layer
        │   ├── Account.java                 JPA entity. @Version = optimistic lock
        │   ├── AccountRepository.java       Spring Data JPA
        │   ├── Transaction.java             Settled-tx ledger. unique idx on packetHash
        │   ├── TransactionRepository.java   Spring Data JPA
        │   ├── MeshPacket.java              Wire format. Outer fields readable, ciphertext opaque
        │   └── PaymentInstruction.java      Decrypted payload (sender/receiver/amount/nonce/time)
        │
        ├── crypto/                          ── Cryptography layer
        │   ├── ServerKeyHolder.java         Generates RSA-2048 keypair on startup
        │   └── HybridCryptoService.java     RSA-OAEP + AES-256-GCM encrypt/decrypt + ciphertext hash
        │
        ├── service/                         ── Business logic
        │   ├── DemoService.java             Seeds accounts, simulates a sender phone
        │   ├── VirtualDevice.java           One simulated phone in the mesh
        │   ├── MeshSimulatorService.java    Gossip protocol across virtual devices
        │   ├── IdempotencyService.java      ConcurrentHashMap = JVM-local Redis SETNX
        │   ├── SettlementService.java       @Transactional debit + credit + ledger insert
        │   └── BridgeIngestionService.java  THE pipeline: hash → claim → decrypt → freshness → settle
        │
        ├── controller/                      ── HTTP layer
        │   ├── ApiController.java           All REST endpoints
        │   └── DashboardController.java     Serves the dashboard HTML at /
        │
        └── config/
            └── AppConfig.java               @EnableScheduling for cache eviction

src/test/java/com/demo/upimesh/
└── IdempotencyConcurrencyTest.java          The 3-bridges-at-once test + tamper test
```

---

## API reference

| Method | Path | What it does |
|---|---|---|
| GET | `/` | Dashboard HTML |
| GET | `/api/server-key` | Server's RSA public key (base64) |
| GET | `/api/accounts` | All accounts and balances |
| GET | `/api/transactions` | Last 20 transactions |
| GET | `/api/mesh/state` | Current state of every virtual device |
| POST | `/api/demo/send` | Simulate sender phone — encrypt + inject packet |
| POST | `/api/mesh/gossip` | Run one round of gossip across the mesh |
| POST | `/api/mesh/flush` | Bridges with internet upload to backend (parallel) |
| POST | `/api/mesh/reset` | Clear mesh + idempotency cache |
| POST | `/api/bridge/ingest` | **The production endpoint.** Real bridges POST here |
| GET | `/h2-console` | Browse the in-memory database |

H2 console login: JDBC URL `jdbc:h2:mem:upimesh`, username `sa`, no password.

### Request format for `/api/bridge/ingest`

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-RSA-and-AES-blob"
}
```

Response:
```json
{
  "outcome": "SETTLED",                     // or "DUPLICATE_DROPPED" or "INVALID"
  "packetHash": "a3f8c9...",
  "reason": null,                            // populated on INVALID
  "transactionId": 42                        // populated on SETTLED
}
```

---

## Tests

Run all tests with:
```
mvnw.cmd test
```

The suite includes three tests worth knowing about:

- **`encryptDecryptRoundTrip`** — a basic sanity check confirming that hybrid encryption is symmetric: what goes in comes back out unchanged.
- **`tamperedCiphertextIsRejected`** — deliberately flips a byte in the ciphertext and confirms `BridgeIngestionService` responds with `INVALID` rather than crashing or, worse, silently settling a corrupted payment.
- **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`** — the headline test. Three threads, one packet, delivered simultaneously. It asserts that exactly one attempt is `SETTLED`, the other two come back `DUPLICATE_DROPPED`, and the sender's balance changes by exactly the payment amount — once, not three times.

---

## What's NOT real (and what would change for production)

This is a teaching demo, built to make the core ideas easy to see and reason about — not a production system. Here's what you'd swap out to get there:

| What's in the demo | What it would be in production |
|---|---|
| H2 in-memory DB | PostgreSQL / MySQL with replicas |
| `ConcurrentHashMap` for idempotency | Redis with `SET NX EX` |
| RSA keypair regenerated on every startup | Private key in HSM (AWS KMS, HashiCorp Vault). Public key cached on devices. |
| Server-side `DemoService.createPacket()` | Same code running on Android, in a Kotlin port |
| Software-simulated mesh (`MeshSimulatorService`) | Real BLE GATT or Wi-Fi Direct between phones |
| One settlement service that owns the ledger | Integration with NPCI / a real bank core |
| No auth on `/api/bridge/ingest` | Mutual TLS or signed bridge-node certificates |
| In-memory accounts seeded on startup | Real KYC'd users, real VPAs, real PIN verification against the bank |
| H2 console exposed | Disabled |
| No rate limiting | Per-bridge-node rate limit, per-sender velocity check |
| Logs to console | Structured logs to a SIEM, alerts on `INVALID` spikes |

Worth noting: the cryptography and idempotency logic in this demo are essentially production-shaped already. It's the surrounding infrastructure that would need to change.

---

## Honest limitations of the concept

It's worth being upfront about what this design **doesn't** solve, especially if someone's reviewing the project. These aren't bugs in the implementation — they're limitations baked into the very idea of "no internet, anywhere along the chain":

1. **The receiver has no way to confirm the sender actually has the funds.** When the sender's phone shows "₹500 sent," that's really just an IOU, not a settled payment. If it turns out the sender's account is empty by the time the packet finally reaches the backend, the settlement gets `REJECTED` — and the receiver is left ₹500 short with no real recourse. *This is precisely why real-world offline UPI (UPI Lite) relies on a pre-funded, hardware-backed wallet* — it can cryptographically prove funds are available even while fully offline.
2. **A malicious sender could double-spend while offline.** With ₹500 in their account, nothing stops them from sending a packet to Bob in one basement, then walking to a different basement and sending another ₹500 to Carol. Whichever packet reaches the backend first wins; the other one gets `REJECTED`. Same underlying cause as limitation #1.
3. **Bluetooth is genuinely hard to rely on in the real world.** Background BLE on Android has been heavily throttled since Android 8, and iOS locks down peripheral mode significantly. Getting two strangers' phones to reliably form a GATT connection while neither app is actively open in the foreground is a real engineering challenge, and it's not cheap on battery either. This demo sidesteps the problem entirely by simulating the mesh in software.
4. **Privacy and liability considerations.** A stranger's phone ends up carrying your encrypted transaction, even though they can't read its contents. That said, the mere existence of the packet on their device is metadata. Any real deployment would need to think carefully about regulatory disclosure requirements and what happens if a device carrying that data is ever seized.

---

## Troubleshooting

**`java: command not found`** — Install JDK 17 or newer. On Windows, `winget install EclipseAdoptium.Temurin.17.JDK` works well, or grab an installer directly from adoptium.net.

**Port 8080 already in use** — Change the `server.port` value in `application.properties`.

**First `mvnw.cmd` run hangs for a while** — It's downloading Maven itself (~10 MB) followed by all the dependencies (~80 MB). On a normal connection, expect 2–3 minutes. Every run after that takes about 5 seconds.

**`mvnw.cmd : The term 'mvnw.cmd' is not recognized`** — On PowerShell, you need to prefix it with `.\`: run `.\mvnw.cmd spring-boot:run` instead.

**Tests fail intermittently** — The concurrency test is inherently timing-sensitive. If it flakes occasionally, try running it 2–3 times. If it fails consistently on your hardware, please share the actual failure output so it can be investigated.

---

## License

Demo code, no license. Use it however you'd like for learning.
