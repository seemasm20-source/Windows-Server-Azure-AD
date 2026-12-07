
# 🖥️ Windows Troubleshooting - Diagnosing a Slow PC

[ Back to Overview] → [README.md](./README.md)

---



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









<img width="1920" height="1080" alt="Screenshot (726)" src="https://github.com/user-attachments/assets/57d7c32f-8f37-45c0-80c0-a5227c801b41" />








### Step 2 - Review Startup Apps

1. In Task Manager, open **Startup apps** (called **Startup** in Windows 10).
2. Read the **Status** and **Startup impact** columns.
3. Find apps that start automatically but are not needed.
4. Disable only the **non-essential** apps, after you have checked what each one does.

> Never disable security software, drivers or company-managed tools. On a managed computer, follow your organisation's policy.






<img width="1920" height="1080" alt="Screenshot (728)" src="https://github.com/user-attachments/assets/f908f7d4-8db5-4a65-bbb2-11d7078b58ac" />












### Step 3 - Check Windows Updates

1. Open **Settings → Windows Update → Update history**.
2. Look for failed installations, error codes and a pending restart.
3. Check whether a recent update matches the time the slowness began.

> Updates can use a lot of CPU and disk while they install. A PC that is slow for an hour after an update may only need time and a restart.











<img width="1920" height="1080" alt="Screenshot (729)" src="https://github.com/user-attachments/assets/a66c22f8-3552-4c66-b624-c59f7d263d36" />















### Step 4 - Check Disk Storage

1. Open **Settings → System → Storage**.
2. Check the free space on the system drive (C:).
3. Find unnecessary temporary files and large applications.
4. Clean up with the Windows Storage settings (**Temporary files**), which is the safe way.

> Do not delete system files or folders by hand. If the drive is almost full, ask the user before you remove their files.






<img width="1920" height="1080" alt="Screenshot (723)" src="https://github.com/user-attachments/assets/b29ff4ca-fcb8-4589-8a3f-ca8e08835b79" />














<img width="1920" height="1080" alt="Screenshot (724)" src="https://github.com/user-attachments/assets/84332bcd-f9f4-4bb5-8b56-e2c14ccc5a5a" />






### Step 5 - Check the Health of Windows System Files

Use this step only when damaged system files are suspected, for example after errors, freezes or crashes. Open **Command Prompt as administrator** and run the commands in this order:

```text
C:\> DISM /Online /Cleanup-Image /RestoreHealth
C:\> sfc /scannow
```






<img width="1920" height="1080" alt="Screenshot (731)" src="https://github.com/user-attachments/assets/ddce0988-6dd7-4e36-8d71-031643313340" />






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






<img width="1920" height="1080" alt="Screenshot (730)" src="https://github.com/user-attachments/assets/9237a27d-bbc6-4568-9824-fbc23de94659" />







### Step 7 - Verify and Document

1. Restart the computer, if it is needed.
2. Check the CPU, memory and disk use in Task Manager again.
3. Test the program that was reported as slow.
4. Confirm with the user that it is better.
5. Write down every step and the result in the ticket.

---


## ⬆️ When to Escalate

Pass the ticket to 2nd level with your notes when:rvfvgsx77777777yd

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

## 📋 Conclusion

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
