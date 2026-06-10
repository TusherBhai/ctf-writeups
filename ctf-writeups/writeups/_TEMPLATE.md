# Room Name — [e.g. Blue / Mr Robot / Investigating Windows]

**Platform:** TryHackMe
**Difficulty:** Easy / Medium / Hard
**Category:** SOC / Pentest / Web
**Date Completed:** YYYY-MM-DD

---

## 🎯 Objective

Brief description of what the room asks you to accomplish.

---

## 🔍 Reconnaissance

### Port Scan
```bash
nmap -sC -sV -oN scan.txt <TARGET_IP>
```

**Findings:**
| Port | Service | Version |
|------|---------|---------|
| 22   | SSH     | OpenSSH 7.x |
| 80   | HTTP    | Apache 2.x |

---

## 🧪 Methodology

### Step 1 — Enumeration
Explain what you enumerated and why.

```bash
# commands used
```

### Step 2 — Exploitation / Analysis
Describe the approach.

### Step 3 — Escalation / Investigation
Describe how you escalated or what you found.

---

## 🛠️ Tools Used

- Nmap — port scanning
- [Tool] — [purpose]

---

## 🚩 Findings

- **Flag 1:** `[redacted]`
- **Key takeaway:** What vulnerability or misconfiguration enabled this.

---

## 💡 Lessons Learned

- Real-world relevance of this technique
- How a defender would detect/prevent it

---

## 🛡️ Defensive Notes (Blue Team Perspective)

How would a SOC analyst detect this activity in logs/SIEM?

- Indicators of Compromise (IoCs):
- Detection rule idea:
