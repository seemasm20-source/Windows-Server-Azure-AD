
# 🖥️ Windows Troubleshooting - Diagnosing a Slow PC

[ Back to Overview] → [README.md](./README.md)

---

> **Lab Note:** This is a troubleshooting method written as a reference for a 1st level support technician. It describes the standard approach and does not record a real ticket. Add screenshots of your own results if you run the steps.

## 📋 Summary

A slow computer is one of the most common tickets a help desk receives. Before you restart the PC, close applications or run repair commands, find the **cause**. This file follows a fixed order, from the simplest check to the repair tools, and ends with verification and documentation.

---

## 💡 Why "Slow" Needs a Method

"Slow" is a symptom, and several different causes can produce it. A restart often hides the symptom for a while, and the evidence is lost with it.

| Possible cause | What it looks like |
|----------------|--------------------|
| **High resource use** | One program uses most of the CPU, memory or disk |
| **Too many startup apps** | The PC is slow right after it starts |
| **Windows Update activity** | Slowness while updates download or install, or after a failed update |
| **Low disk space** | A nearly full system drive, and slow saving and opening of files |
| **Damaged system files** | Errors, freezes or crashes with no single program to blame |
| **Malware** | Unknown processes, pop-ups, or high use with no visible cause |
| **Hardware limits** | An old hard disk (HDD), too little RAM, or an overheating device |

> **First step:** ask the user what is slow (the whole PC, one program, or only the internet), and since when. This tells you where to look first.

| Setting | Value |
|---------|-------|
| **Tools** | Task Manager, Windows Settings, Windows Security, Command Prompt |
| **Level** | 1st level support |
| **Operating system** | Windows 11 (Windows 10 has the same tools with slightly different menu names) |

---

## 🔧 Steps

### Step 1 - Identify Resource Usage (Task Manager)

1. Press **Ctrl + Shift + Esc** to open Task Manager.
2. On the **Processes** tab, check the **CPU**, **Memory**, **Disk** and **Network** columns.
3. Click a column heading to sort the processes by use.
4. Find the programs that use an unusually high amount, and find out what they are before you take any action.
5. For more detail, open the **Performance** tab and select **Open Resource Monitor**.

> Do not end a process you don't recognise. Some belong to Windows, and ending them can make the problem worse.

### Step 2 - Review Startup Apps

1. In Task Manager, open **Startup apps** (called **Startup** in Windows 10).
2. Read the **Status** and **Startup impact** columns.
3. Find apps that start automatically but are not needed.
4. Disable only the **non-essential** apps, after you have checked what each one does.

> Never disable security software, drivers or company-managed tools. On a managed computer, follow your organisation's policy.

### Step 3 - Check Windows Updates

1. Open **Settings → Windows Update → Update history**.
2. Look for failed installations, error codes and a pending restart.
3. Check whether a recent update matches the time the slowness began.

> Updates can use a lot of CPU and disk while they install. A PC that is slow for an hour after an update may only need time and a restart.

### Step 4 - Check Disk Storage

1. Open **Settings → System → Storage**.
2. Check the free space on the system drive (C:).
3. Find unnecessary temporary files and large applications.
4. Clean up with the Windows Storage settings (**Temporary files**), which is the safe way.

> Do not delete system files or folders by hand. If the drive is almost full, ask the user before you remove their files.

### Step 5 - Check the Health of Windows System Files

Use this step only when damaged system files are suspected, for example after errors, freezes or crashes. Open **Command Prompt as administrator** and run the commands in this order:

```text
C:\> DISM /Online /Cleanup-Image /RestoreHealth
C:\> sfc /scannow
```

| Command | What it does |
|---------|--------------|
| `DISM /Online /Cleanup-Image /RestoreHealth` | Checks the Windows component store and repairs it |
| `sfc /scannow` | Scans the protected Windows system files and tries to repair them |

> Both commands can take a while, and DISM needs a working internet connection or a repair source. Run DISM first, then SFC. On a managed computer, check whether your organisation allows these tools at 1st level.

### Step 6 - Run a Security Check

1. Open **Windows Security → Virus & threat protection**.
2. Select **Quick scan**.
3. If threats are found, follow your organisation's security procedure.

> Suspected malware is a security matter. Do not continue troubleshooting alone. Report it to the security team, as in [Ticket Category List](./ticket-category-list.md).

### Step 7 - Verify and Document

1. Restart the computer, if it is needed.
2. Check the CPU, memory and disk use in Task Manager again.
3. Test the program that was reported as slow.
4. Confirm with the user that it is better.
5. Write down every step and the result in the ticket.

---

## 🛠️ Common Problems

| Symptom | Likely cause | What to check |
|---------|--------------|---------------|
| **Slow right after start-up** | Too many startup apps | Task Manager → Startup apps |
| **100% disk use** | A busy process, an update, a search index or an old HDD | Task Manager → Processes, then the drive type |
| **High CPU with nothing open** | A background process, an update or malware | Sort by CPU, then run a security scan |
| **Memory almost full** | Too many programs or browser tabs, or too little RAM | Task Manager → Memory, close what is not needed |
| **Only the browser is slow** | An extension, many tabs, or the network | Test another browser, then the connection (see [Intermittent Connectivity](./connectivity-4.md)) |
| **Slow after an update** | The update is still working, or failed | Update history, and a restart |
| **Freezes or crashes** | Damaged files, a driver, or hardware | Event Viewer, then DISM and SFC |
| **The PC is hot and noisy** | Overheating, a blocked fan | Check the vents. Escalate if it continues |

---

## ⬆️ When to Escalate

Pass the ticket to 2nd level with your notes when:

- The cause is not found after the steps above
- The problem comes back after you fixed it
- A hardware fault is suspected (disk errors, overheating, memory)
- Malware is suspected
- The PC needs a reinstall or a repair that policy does not allow at 1st level

---

## ✅ Verification

| Check | How | Expected Result |
|-------|-----|-----------------|
| Resource use is normal | Task Manager → Processes and Performance | CPU, memory and disk are at normal levels when idle ✅ |
| Startup is faster | Restart the PC | The PC is usable soon after start-up ✅ |
| Disk has free space | Settings → System → Storage | The system drive has free space ✅ |
| Problem program works | Open the program that was slow | It responds normally ✅ |
| User confirms | Ask the user | The user says the PC is working better ✅ |
| Documented | The ticket | Every step and the result are recorded ✅ |

---

## 📋 Issue Summary

| | Detail |
|---|---|
| **Issue** | The PC is slow |
| **Cause** | Found by checking resource use, startup apps, updates, disk space, system files and security, in that order |
| **Symptom** | Slow start-up, slow programs, freezing, or high resource use |
| **Diagnose** | Task Manager, Startup apps, Update history, Storage, DISM and SFC if needed, and a security scan |
| **Fix** | The corrective action for the cause found, such as disabling an unneeded startup app or freeing disk space |
| **Verified** | Resource use is normal, the program works, and the user confirmed |

---

## 🔑 Key Learning

A slow PC does not always mean too little RAM or a hardware fault. The cause can be heavy resource use, too many startup apps, too little disk space, Windows Update activity, or a software problem. The goal of a technician is not to close a process or restart the PC. It is to **find the cause, apply the right fix, verify the result and document it.**

---

## 💡 Next Step

→ [Event Viewer Overview](./event-viewer-overview.md)
