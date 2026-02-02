# Cross-Platform Client-Side Anti-Tamper / Anti-Cheat

This document compares what can be implemented on **Linux** and **Windows** for client-side anti-cheat/tamper prevention.

---

## 1. Sandbox / MAC-like Restrictions

| Feature | Linux | Windows | Notes |
|---------|-------|---------|-------|
| MAC sandbox | SELinux / AppArmor | Windows Integrity Levels, AppContainer | Both can isolate the game process and restrict access to files, processes, IPC. AppContainer is more restrictive but harder to configure. |
| Running inside secure domain | ✅ via SELinux domain / AppArmor profile | ✅ via Low/Medium/High integrity, AppContainer | OS-enforced; cannot be fully controlled by the app itself. |
| File system restrictions | ✅ via SELinux / AppArmor labels | ✅ via ACLs + integrity level | Protects critical anti-cheat files. |

> **Principle:** The client runs inside a kernel-enforced restricted context.

---

## 2. File & Memory Integrity Checks

| Feature | Linux | Windows | Notes |
|---------|-------|---------|-------|
| File hash verification | ✅ | ✅ | Compare checksum/signature at launch or runtime. |
| Memory checks / signature scans | ✅ | ✅ | Detect injected DLLs, modified code, or cheats in memory. |
| Process / module monitoring | ✅ via `/proc` or ptrace detection | ✅ via `EnumProcessModules`, `NtQuerySystemInformation` | Detect injected modules or foreign processes. |

> **Principle:** The game can self-validate its files and memory, independent of OS enforcement.

---

## 3. Anti-Debugging / Anti-Injection

| Feature | Linux | Windows | Notes |
|---------|-------|---------|-------|
| Debugger detection | ✅ ptrace checks, `/proc/<pid>/status` | ✅ `IsDebuggerPresent()`, `NtQueryInformationProcess` | Detect external debuggers or cheat tools. |
| DLL / library injection detection | ✅ check `/proc/<pid>/maps`, library load events | ✅ `CreateRemoteThread` hooks, module scans | Detect cheats trying to hook game code. |
| Anti-ptrace / anti-attach | ✅ using kernel ptrace restrictions | ⚠️ Mostly kernel driver or signed code | Prevent advanced debugging / injection. |

> **Principle:** Detect external manipulation attempts.

---

## 4. Process / Anti-Cheat Watchdog

| Feature | Linux | Windows | Notes |
|---------|-------|---------|-------|
| Watcher process | ✅ monitor main game process, anti-cheat | ✅ same | Restart anti-cheat if killed. |
| Monitor file / MAC policy changes | ✅ via audit logs | ⚠️ Windows Event Logs, registry, or integrity checks | Detect attempts to tamper anti-cheat or sandbox. |

> **Principle:** Always have a persistent process to monitor and report tampering.

---

## 5. Obfuscation / Encryption

| Feature | Linux | Windows | Notes |
|---------|-------|---------|-------|
| Executable obfuscation | ✅ | ✅ | Protect anti-cheat code from reverse-engineering. |
| Runtime memory encryption | ✅ | ✅ | Encrypt sensitive in-memory data. |
| Anti-disassembly / anti-hook tricks | ✅ | ✅ | Make reverse engineering harder. |

> **Principle:** Protect code and data from static and dynamic analysis.

---

## 6. Limitations & OS Differences

| Aspect | Linux | Windows | Notes |
|--------|-------|---------|-------|
| Root/Admin bypass | ✅ possible | ✅ possible | If attacker owns root/admin, MAC/integrity checks can be bypassed. |
| Kernel-level hooks | ✅ via signed modules or ptrace restrictions | ✅ via signed drivers | Needed for strong tamper prevention. |
| Default MAC enforcement | SELinux/AppArmor often off | Windows Integrity Levels enforced for system areas | System must support/enforce sandboxing. |

---

## ✅ Summary: Cross-Platform Client-Side Protection

**Works on both Linux and Windows:**
- File & memory integrity checks  
- Anti-debugging / anti-injection  
- Watcher processes / anti-tamper monitoring  
- Obfuscation & encryption  
- Sandbox or restricted execution (OS support required)  

**OS-specific / harder cross-platform:**
- Linux: SELinux / AppArmor flexibility, but not always active  
- Windows: AppContainer / Integrity Levels require proper config  
- Kernel-level hooks: signed drivers (Windows), root privileges (Linux)  
- MAC enforcement: OS-specific APIs  

> **Key Principle:** Anything that monitors or protects files/memory/processes can be implemented on both Linux and Windows. Anything that depends on OS-enforced MAC rules requires OS support.

