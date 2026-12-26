# NetworkWatch

**Know your connection.**

NetworkWatch is a free, lightweight Windows utility that quietly monitors your internet connection in the background and keeps a local history of network performance. It's designed to help you understand connection instability without keeping a dashboard open or relying on a cloud account.

## Features

- **Ethernet and Wi-Fi monitoring:** Independently monitors active network interfaces.
- **Connection diagnostics:** Compares your local gateway with public internet endpoints to help distinguish local-network and upstream connectivity problems.
- **Latency and reachability history:** Records response times, missed probes, packet discard counters, adapter errors and link statistics.
- **Local SQLite database:** Saves connection history on your device, in a folder of your choice.
- **Optional notifications:** Receive alerts for repeated connection issues, or keep monitoring completely silent.
- **Automatic startup:** Choose to start NetworkWatch whenever you sign in to Windows.
- **Simple installation:** A standalone native Windows executable with a setup wizard. No Python, API key, account, or administrator privileges required.

## Installation

1. Download `Network Watch.exe` from this repository or its Releases section.
2. Run the executable to open the setup wizard.
3. Choose a location for your connection history.
4. Select your notification and startup preferences.
5. Click **Install**.

Once installed, NetworkWatch runs in the background. You can start or stop it, change settings, or open the database folder using the NetworkWatch Start menu shortcuts or the system-tray icon.

## Accessing your connection history

By default, the database is saved to:

```text
%LOCALAPPDATA%\NetworkWatch\Data\networkwatch.sqlite3
```

Open it in any SQLite database viewer. It contains three main tables:

| Table | Contents |
| --- | --- |
| `samples` | Timestamped interface, latency and network adapter measurements |
| `cycles` | Overall connection state at each monitoring interval |
| `incidents` | Recorded connection problems |

NetworkWatch typically samples approximately every 10 seconds, plus probe duration. Connection data remains on your device. It sends standard ICMP reachability probes to your gateway and two public endpoints (`1.1.1.1` and `8.8.8.8`); it does not upload your logs or capture the contents of your network traffic.

## System requirements

- Windows 10 or Windows 11 (64-bit)
- An active IPv4 Ethernet or Wi-Fi connection
- A writable local folder for the history database

## Notes

ICMP probe results help identify possible network issues but do not directly measure packet loss inside a specific application or game. NetworkWatch monitors your connection; it does not change network settings or perform automatic repairs.

The current installer is unsigned. Verify you downloaded the intended executable before running it.

**SHA-256** for `Network Watch.exe`:

```text
121a43fdfb88abaa288efd8033867244b105e2014b3e3bf01b93734122599437
```

## Feedback

If you encounter a bug or have an idea for improving NetworkWatch, open an issue in this repository. Include your Windows version, a description of the problem, and relevant diagnostic details. Avoid sharing sensitive network information or private logs publicly.

