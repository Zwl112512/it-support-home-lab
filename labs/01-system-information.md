# Lab 01 - System Information Gathering

## 1. Objective

Collect and interpret basic system information using macOS command-line tools to support initial IT troubleshooting.

## 2. Lab Environment

- Operating System: macOS 26.7.3
- Build Version: 25G342
- CPU Architecture: ARM64
- Physical Memory: 16 GiB

## 3. Commands and Results

| Command | Purpose | Result |
|---|---|---|
| `sw_vers` | Check OS version | macOS 26.7.3 |
| `uname -m` | Identify CPU architecture | arm64 |
| `sysctl -n hw.memsize` | Check physical memory | 16 GiB |
| `df -h /` | Check disk space | 356 GiB available |
| `uptime` | Check system uptime | 28 days, 21 hours, 38 minutes |

## 4. Findings

- The system uses the ARM64 architecture.
- The device has 16 GiB of physical memory.
- The root filesystem reports 356 GiB of available disk space.
- The system had been running for over 28 days.

## 5. IT Support Applications

- Verify operating system compatibility.
- Identify suitable software versions.
- Check hardware resource availability.
- Investigate potential storage-related issues.
- Collect information for performance troubleshooting.

## 6. Skills Demonstrated

- Command-line operations
- System information collection
- Basic diagnostic data interpretation
- Technical documentation

## 7. Conclusion

Successfully collected and interpreted basic macOS system information using five command-line tools. The collected information provides a starting point for further troubleshooting.

## 8. Lab Status

Completed.
