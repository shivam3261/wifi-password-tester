<div align="center">

# WiFi Password Tester — Windows Brute-Force Security Tool

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://shivam3261.github.io/wifi-password-tester/)

[![license](https://img.shields.io/badge/license-gpl--2.0-f59e0b?style=flat&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-maintained-2ea44f?style=flat&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-ok-2ea44f?style=flat&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-5.1%2B_%2F_7%2B-fbbf24?style=flat&labelColor=0d1117)]()

</div>

---

WiFi Password Tester is a based utility for Windows that evaluates wireless network password strength through systematic, parameter-driven brute-force testing. It is built for network administrators and security auditors who need to verify credential resilience on WPA2-Personal, WPA3-Personal, WPA-Personal, and mixed-mode. The tool provides real-time connection state management, detailed logging, and configurable test parameters, giving operators precise control over scan scope and execution time. Use it only on you own or have explicit written authorization to assess.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

### 🔄 Core Capabilities

- Deterministic password candidate generation with configurable length and character set constraints
- Real-time connection state tracking with explicit transition logging
- Structured error handling with recovery on adapter and authentication failures
- Memory-conscious candidate iteration suitable for extended test runs
- Persistent, timestamped activity logs for every session

### 🛠️ Technical Functions

- Security-type detection across WPA2-Personal, WPA3-Personal, WPA-Personal, and mixed-mode
- Signal strength validation prior to each connection attempt
- Continuous link-state monitoring during candidate submission
- Custom wordlist ingestion alongside generated candidate streams
- Tunable scan and connection timeouts to match adapter behavior

### 📊 Monitoring and Reporting

- Live progress reporting with tested, remaining, and elapsed counts
- Throughput and per-attempt latency metrics
- Success-rate tracking across the full candidate set
- Structured log output separating informational, debug, and error events

### 🔒 Protocol Coverage

- WPA2-Personal (AES/TKIP)
- WPA3-Personal
- WPA-Personal
- Mixed Mode (WPA2/WPA3)
- Enterprise modes with documented limitations

### ⚙️ Operational Controls

- Adjustable password length bounds and maximum candidate counts
- Configurable retry behavior and inter-scan delays
- Minimum signal strength threshold enforcement
- Debug verbosity toggle for detailed tracing
- Administrator-level execution with explicit privilege checks

### 🧩 Platform Integration

- Native 5.1+ operation on Windows 10/11 (64-bit)
- 802.11ac/ax adapter compatibility verification
- Process priority and resource controls for sustained runs
- Log file rotation by session timestamp

## How it works

WiFi Password Tester operates entirely on the local Windows host and follows a deterministic, audit-friendly pipeline. Each stage is observable through the tool's logging output, and no network traffic is generated beyond the wireless association attempts described below.

**1. Adapter and environment validation**
On launch, the tool enumerates wireless adapters through the native Windows networking interfaces and confirms that the selected adapter reports an 802.11 media type. Unsupported or disabled adapters are rejected before any testing begins, which prevents partial runs and misleading results.

**2. Target selection and profile inspection**
The tool scans for visible and presents each target with its signal strength and advertised security type. Where a saved profile already exists on the system, the tool reads its configuration to determine the applicable authentication and encryption parameters. Targets whose security type is unsupported are flagged rather than silently skipped.

**3. Candidate generation**
Candidate credentials are produced by a configurable generator. Operators set the minimum length, the maximum number of candidates, and the character composition; an external wordlist can be supplied instead. Generation is bounded and counted up front, so the total scope of a run is known before the first association attempt.

**4. Sequential association testing**
For each candidate, the tool creates a temporary wireless profile, issues a single association request through the Windows WLAN interfaces, and waits for a definitive result within a configurable timeout. A candidate is recorded as a match only when the adapter reports a completed association and successfully obtains an address; anything else is recorded as a failed attempt. Testing is strictly sequential, one candidate at a time, with no parallel sessions.

**5. State management and recovery**
Between attempts, the tool restores the adapter to a clean state so that a failed association cannot influence the next one. Transient adapter errors are handled through bounded retry logic; if the adapter stops responding, the run halts with an explicit error rather than continuing under degraded conditions. Signal strength is re-checked against a configurable floor so that dropped links are not misreported as authentication failures.

**6. Result accounting and logging**
Every attempt is written to a timestamped log with its outcome, elapsed time, and the parameters in use. Matches are stored separately from failed attempts, and a debug channel captures adapter-level detail when enabled. Logs are written locally only and are never transmitted; operators retain full control over their contents and lifetime.

**7. Performance characteristics**
Throughput is governed by association round-trip time, adapter driver behavior, and the configured timeouts — not by the tool itself. Memory use stays bounded because candidates are streamed rather than materialized in full, which keeps large wordlists within reach on modest hardware.

The design goal throughout is reproducibility: given the same adapter, target, and configuration, a run produces the same ordered sequence of attempts and the same logged outcomes.

## Privacy

WiFi Password Tester operates entirely on the local Windows system on which it is executed. The tool does not transmit scan results, generated candidate strings, connection outcomes, or log files to any remote endpoint, and it contains no telemetry, analytics, or usage-reporting mechanism of any kind.

All processing — network enumeration, candidate generation, connection attempts, and result logging — occurs within the local session. Persistent artifacts are limited to the log files written to the working directory, whose contents and retention are controlled solely by the operator.

The tool does not require, request, or store account credentials, cloud tokens, or third-party service registrations. No network traffic is initiated beyond the 802.11 association and authentication frames inherent to the testing process itself.

Operators are responsible for the physical and filesystem security of the host machine and any logs produced during a session, since captured results may contain sensitive network identifiers. Because the tool is distributed as readable source, its behavior can be audited in full prior to execution; no obfuscated components or hidden network calls are present.

## FAQ

**Is WiFi Password Tester a sanctioned tool?**

Yes. WiFi Password Tester is a sanctioned, source-available utility released under the MIT License. It is intended for authorized security auditing, network administration, and educational study. You may inspect, modify, and redistribute the source in accordance with the license terms.

**What exactly does the tool do?**

WiFi Password Tester performs sequential password testing against a selected wireless network from a Windows host. It generates candidate passwords according to configurable length and count parameters, attempts association with each candidate, and records the outcome. It does not intercept traffic, decrypt captures, or alter target network configuration.

**Which security protocols are supported?**

WPA2-Personal (AES/TKIP), WPA3-Personal, WPA-Personal, and mixed WPA2/WPA3 modes. Enterprise modes are supported only in a limited capacity and may require additional configuration.

**Do I need administrative rights?**

Yes. Administrator privileges are required to enumerate wireless adapters, initiate association attempts, and write log files to protected locations. Run the tool from an elevated session.

**Does the tool transmit any data externally?**

No. All processing occurs locally on the host machine. WiFi Password Tester does not contact remote servers, does not perform telemetry, and does not upload logs, captures, or results. Log files remain on the local filesystem for your review.

**What are the performance characteristics?**

Throughput depends on adapter capability, signal strength, and the configured connection timeout. Sequential testing is used by design to preserve connection state integrity. On typical 802.11ac hardware with a three-second connection timeout, expect roughly ten to twenty attempts per minute; adjusting `ConnectionTimeout` and `MinSignalStrength` affects observed rates. Memory usage scales with wordlist size.

**Can I supply my own candidate list?**

Yes. Custom wordlists are supported in addition to the built-in generation algorithms. Lists are read sequentially and are not loaded entirely into memory, which keeps resource usage predictable for large files.

**What happens when a candidate succeeds?**

The successful credential is written to a timestamped success log, and the tool records the attempt in the main operation log. Failed attempts are appended to a separate log for later analysis.

**Where are logs stored, and what do they contain?**

Logs are written locally in four categories: main operation log, debug log, success log, and failed-attempt log. Each entry includes a timestamp, event level (`INFO`, `DEBUG`, `ERROR`, `SUCCESS`), and a description. Debug logging is opt-in via `DebugMode`.

**Does the tool require a specific adapter?**

A compatible 802.11ac or 802.11ax adapter is recommended. Adapter driver quality materially affects association reliability. Verify adapter compatibility before running a test cycle.

**Is the tool cross-platform?**

No. WiFi Password Tester targets Windows 10 and Windows 11 (64-bit) with 5.1 or higher. Other operating systems are out of scope.

**How should I interpret results?**

A completed test indicates which candidates were accepted by the access point during the test window. Results are specific to the target, adapter, and timing of the run. They are not a general assessment of network security posture and should be reported alongside scope, authorization, and methodology.

**What are the known limitations?**

Windows-only support; sequential rather than parallel testing; adapter-dependent performance; limited enterprise protocol coverage; memory constraints with very large wordlists; and sensitivity to signal strength and interference during association attempts.

**Who should use this tool?**

Network administrators conducting authorized audits, security professionals performing scoped assessments, and students studying wireless authentication mechanics. Use only on you own or have explicit written permission to test.

## Disclaimer

This project is provided strictly as a security assessment utility for authorized environments. It is intended exclusively for use by network administrators, security professionals, and system owners who hold explicit, documented permission to evaluate the resilience of wireless under their control.

WiFi Password Tester performs systematic authentication attempts against wireless access points by iterating candidate credentials and observing connection outcomes. Its results depend on adapter capabilities, driver behavior, signal conditions, and the security configuration of the target network; no outcome is guaranteed, and reported results reflect only the specific parameters, wordlists, and time window used during a given test.

Users are solely responsible for ensuring that any use of this software complies with applicable laws, regulations, contractual obligations, and organizational policies. Running authentication tests against without prior written authorization may violate computer misuse and privacy legislation in many jurisdictions. The authors and contributors accept no liability for misuse, for damages arising from use or inability to use the tool, or for any legal consequences incurred by end users.

The software is supplied on an "as is" basis, without warranties of any kind, whether express or implied, including but not limited to fitness for a particular purpose, accuracy of results, or non-infringement. Testing may disrupt network availability, trigger lockouts or intrusion-detection alerts, or affect connected clients; schedule assessments accordingly and notify affected parties in advance.

No data collected during operation is transmitted by this project to the authors or any third party. Logs, wordlists, and result files are written locally and remain under the control of the operator, who is responsible for their secure storage, retention, and disposal in accordance with applicable data-protection requirements.

By using this software, you acknowledge that you have read and understood this notice and accept full responsibility for your actions and their consequences.

## License

WiFi Password Tester is distributed under the MIT License. The license text is provided in the LICENSE file at the root of this project's source tree. Under the MIT License, you are permitted to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to inclusion of the original copyright notice and permission notice in all copies or substantial portions of the software. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. Because WiFi Password Tester performs authentication attempts against wireless access points, use of the software is restricted to you own or for which you hold explicit, documented authorization to test. The license grants no rights to test third-party, and any such use is outside the scope of the permissions granted.