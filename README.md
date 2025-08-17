# 🚀 Run Cysic Verifier Node

👨‍💻 *Made by **Satyam Jha***

Easily set up and run your **Cysic Verifier Node** in just **3 simple steps**.

![Cysic Banner](https://app.cysic.xyz/assets/zk_cysic_layer-C9WqEMJA.png) <!-- replace with actual banner if available -->

---

## 📋 Prerequisites

* 🐧 Linux system (Ubuntu/Debian recommended)
* 🛠️ Basic terminal knowledge
* 💳 Your **reward address** (Ethereum-compatible wallet address, starting with `0x...`)

---

## ⚡ Quick Start (Linux)

### **Step 1 — Setup**

Download and run the setup script. Replace `0x-Fill-in-your-reward-address-here` with your **reward address**:

```bash
curl -L https://github.com/cysic-labs/cysic-phase3/releases/download/v1.0.0/setup_linux.sh > ~/setup_linux.sh && \
bash ~/setup_linux.sh 0x-Fill-in-your-reward-address-here
```

---

### **Step 2 — Start the Verifier Program**

Navigate into the verifier directory and start the program:

```bash
cd ~/cysic-verifier/ && bash start.sh
```

✅ Once connected, you’ll see a message like:
`start sync data from server` — meaning your verifier is running successfully.

---

### **Step 3 — Success! 🎉**

* If you ever need to **reconnect**, just repeat **Step 2**.
* The verifier will automatically generate **mnemonic files** for you.
* Your mnemonic file is stored at:

```
~/.cysic/keys/
```

⚠️ **Important:** Keep this file safe — without it, you cannot run the verifier program again.

---

## 🛠 Troubleshooting

* If you see: `err: rpc error` → wait a few minutes, the verifier is syncing.
* If you need to reset, just re-run the setup script with your reward address.

---

## 📌 Notes

* Currently supported on: **Linux** (support for Windows, MacOS, and Android coming soon).
* Each verifier is tied to **your reward address**.
* Running a node contributes to the **Cysic decentralized ecosystem**.

---

## 🌐 Useful Links

* 🔗 [Cysic Website](https://cysic.com)
* 📖 [Cysic Documentation](https://docs.cysic.com)
* 💬 [Join the Community](https://discord.gg/cysic)

