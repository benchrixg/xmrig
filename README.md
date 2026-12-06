# XMRig — High-Performance Open-Source RandomX, KawPow & GhostRider CPU/GPU Miner



**XMRig** is a high-performance, open-source, cross-platform **RandomX, KawPow, CryptoNight, and GhostRider unified CPU/GPU miner** and benchmark utility. Engineered in C++ with low-level assembly optimizations (`AVX2`, `AVX-512`, `VAES`, `NEON`), hardware `MSR` register tuning, and `1GB / 2MB Huge Pages` memory allocation, it delivers maximum compute efficiency with built-in **Stratum TLS** encryption, **Tor/SOCKS5** proxy routing, and a local **REST HTTP API** for fleet monitoring.

[Architecture](#compute--stratum-architecture) • [Quick Start & CLI](#command-line-quick-start) • [JSON Configuration](#production-configjson-template) • [Hashrate Tuning](#cpu-hashrate-optimization-huge-pages--msr) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Compute & Stratum Architecture

XMRig bypasses OS virtual memory TLB bottlenecks using locked Huge Pages and direct CPU hardware prefetcher tuning (`MSR`), streaming jobs asynchronously over encrypted Stratum connections:

```text
[ XMRig Compute Engine (xmrig.exe) ]                 [ Mining Pool / XMRig-Proxy ]
  C++17 / Assembly (AVX2 / AVX-512 / CUDA / OpenCL)    Stratum+SSL / TLS (TCP 443 / 3333)
       │                                                         │
       ├── 1. Allocates 2MB / 1GB Huge Pages (2080 MB Dataset) ──┤ Zero TLB Cache Misses
       ├── 2. Applies Hardware MSR Prefetcher Tweaks (Ryzen/Xeon)┤ +10–15% RandomX Boost
       ├── 3. Connects via Stratum TLS / NiceHash / SOCKS5 ─────►│ Encrypted Job Dispatch
       ├── 4. Executes Multi-Threaded JIT VM Hashing ───────────►│ Share Verification & Submit
       └── 5. Exposes Local HTTP Telemetry API (127.0.0.1:8080) ─►│ Real-Time Hashrate & Temps
```

---

### Command-Line Quick Start

Run `xmrig.exe` with explicit pool, wallet, and algorithm flags—or use `--bench` to test raw CPU/GPU stability without a pool connection:

```cmd
:: 1. Standard RandomX CPU mining over encrypted TLS Stratum
xmrig.exe -o https://supportxmr.com -u YOUR_WALLET_ADDRESS -p worker-01 -a rx/0 --tls

:: 2. Run built-in RandomX benchmark (1M / 10M hashes) to verify CPU hashrate & stability
xmrig.exe --bench=1M --threads=8

:: 3. Launch with a structured JSON configuration file and HTTP monitoring API enabled
xmrig.exe -c config.json --http-host=127.0.0.1 --http-port=8080

:: 4. Route Stratum traffic through a local Tor / SOCKS5 proxy
xmrig.exe -o pool.example.onion:3333 -u YOUR_WALLET_ADDRESS -x 127.0.0.1:9050
```

---

### Production `config.json` Template

```json
{
    "autosave": true,
    "donate-level": 1,
    "cpu": {
        "enabled": true,
        "huge-pages": true,
        "huge-pages-jit": false,
        "hw-aes": null,
        "priority": 2,
        "memory-pool": false,
        "yield": true,
        "asm": true
    },
    "opencl": {
        "enabled": false
    },
    "cuda": {
        "enabled": false
    },
    "pools": [
        {
            "algo": "rx/0",
            "url": "https://supportxmr.com",
            "user": "YOUR_WALLET_ADDRESS",
            "pass": "worker-01",
            "rig-id": "rig-01",
            "tls": true,
            "keepalive": true
        }
    ],
    "http": {
        "enabled": true,
        "host": "127.0.0.1",
        "port": 8080,
        "access-token": "CHANGE_ME_SECRET_TOKEN",
        "restricted": true
    }
}
```

---

### CPU Hashrate Optimization (`Huge Pages` & `MSR`)

| Optimization | Impact | How to Enable on Windows 10 / 11 |
| :--- | :--- | :--- |
| **Huge Pages (`2MB`)** | **+15% to +30% hashrate** | Run `xmrig.exe` once as **Administrator** (`SeLockMemoryPrivilege`), then reboot Windows. |
| **MSR Mod (`WinRing0`)** | **+10% to +15% hashrate** | Run `xmrig.exe` as **Administrator** to automatically apply Ryzen/Intel prefetcher MSR registers. |
| **NUMA Node Binding** | **+5% to +12% on Dual-Socket** | Keep `"numa": true` in `config.json` on multi-CPU EPYC/Xeon servers so each node allocates local RAM. |
| **L3 Cache Thread Sizing** | **Prevents cache thrashing** | RandomX requires **2 MB of L3 cache per thread** (e.g., 32 MB L3 cache = 16 optimal mining threads). |

---

### Troubleshooting & FAQ

**Why does XMRig display `FAILED TO APPLY MSR MOD, HASHRATE WILL BE LOW` or `huge pages 0%` on Windows?**
1. Right-click `xmrig.exe` and select **Run as Administrator** so XMRig can acquire `SeLockMemoryPrivilege` and load the kernel MSR driver.
2. If **Windows Virtualization-Based Security (VBS) / Memory Integrity (Core Isolation)** is enabled in Windows 11, Windows blocks raw MSR register writes. Disable **Memory Integrity** under *Windows Security -> Device Security -> Core Isolation* and reboot if maximum bare-metal MSR tuning is required.

**How do I limit CPU usage so my workstation remains responsive during background work?**
Pass `--cpu-max-threads-hint=50` (uses 50% of logical threads) or set `"yield": true` and `"priority": 1` in `config.json`.

**How do I query real-time hashrate, accepted shares, and hardware stats programmatically?**
Enable the HTTP API (`--http-port=8080`) and query the JSON telemetry endpoint:
```bash
curl -H "Authorization: Bearer CHANGE_ME_SECRET_TOKEN" http://127.0.0
```

---

> **Search Keywords & Related Topics:** `XMRig` • `XMRig Miner` • `RandomX CPU Miner` • `XMRig Huge Pages Windows 11` • `XMRig MSR Mod Fix` • `GhostRider Miner` • `KawPow GPU Miner` • `XMRig config.json Generator` • `Stratum TLS Miner` • `CPU Benchmark RandomX` • `Open Source C++ Miner`


