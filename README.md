*This project has been created as part of the 42 curriculum by nmontard.*

## Description

Born2beRoot is a system administration project that introduces the fundamentals of virtualization and server configuration. The goal is to create and configure a virtual machine following strict security guidelines, implementing strong password policies, firewall rules, and user management practices.

This project provides hands-on experience with:
- Virtual machine setup and management
- Linux system administration
- Security hardening (AppArmor/SELinux)
- User and group management
- SSH configuration
- Firewall configuration (UFW/firewalld)
- Bash scripting for system monitoring
- LVM (Logical Volume Manager) with encrypted partitions

## Resources

### Documentation
Documentation was not recorded because the requirement to make a readme was added after most of the project was done, making me unable to find which documentation I used.

### AI Usage
AI was only used to help make the readme file.

## Project Description

### Operating System Choice: Debian vs Rocky Linux

**Choice: Debian** (recommended for beginners)

**Pros of Debian:**
- Extremely stable and well-documented
- Large community and extensive package repository
- Easier learning curve for system administration
- Better suited for beginners
- AppArmor is simpler to configure than SELinux

**Cons of Debian:**
- Packages may be older due to stability focus
- Less commonly used in enterprise environments compared to Rocky

**Pros of Rocky Linux:**
- More adapted for enterprise use 
- Updated more often

**Cons of Rocky Linux:**
- More complex setup and configuration
- SELinux configuration is challenging for beginners
- Smaller community compared to Debian

### Design Choices

#### Partitioning Strategy
- **Encrypted LVM setup** for enhanced security
- Separate partitions for `/`, `/home` to:
  - Isolate system files from user data

#### Security Policies
- **Password expiration**: 30 days (balance between security and usability)
- **Minimum password age**: 2 days (prevents rapid password cycling)
- **Password complexity**: 10+ characters with mixed case, numbers, and limited repeats
- **Sudo authentication attempts**: Limited to 3 to prevent brute force
- **Sudo logging**: All commands logged to `/var/log/sudo/` for audit trails
- **Root SSH disabled**: Prevents direct root access, enforcing sudo usage

#### Services Installed
- **SSH**: Remote administration capability
- **UFW**: Firewall for network security
- **AppArmor**: Mandatory access control
- **Cron**: Scheduled task execution for monitoring

### Technical Comparisons

#### Debian vs Rocky Linux
| Feature | Debian | Rocky Linux |
|---------|--------|-------------|
| Base | Independent | RHEL clone |
| Package Manager | APT (apt, apt-get) | DNF (dnf, yum) |
| Release Cycle | ~2 years (stable) | Follows RHEL |
| Target Audience | General purpose | Enterprise |
| Default Security | AppArmor | SELinux |
| Difficulty | Beginner-friendly | Intermediate |

#### AppArmor vs SELinux
| Feature | AppArmor | SELinux |
|---------|----------|---------|
| Approach | Path-based | Label-based |
| Complexity | Simpler to configure | More complex |
| Granularity | Process-level | System-wide, fine-grained |
| Learning Curve | Gentle | Steep |
| Default on | Debian, Ubuntu | RHEL, Rocky, Fedora |
| Policy Language | Human-readable profiles | Complex policy language |

#### UFW vs firewalld
| Feature | UFW | firewalld |
|---------|-----|-----------|
| Interface | Simple CLI | More complex CLI |
| Backend | iptables | iptables/nftables |
| Ease of Use | Very user-friendly | Moderate |
| Zone Support | No | Yes |
| Default on | Debian, Ubuntu | RHEL, Rocky, Fedora |
| Best For | Simple setups | Complex network configs |

#### VirtualBox vs UTM
| Feature | VirtualBox | UTM |
|---------|------------|-----|
| Platform | x86/x64 systems | Apple Silicon (ARM) |
| Performance | Native on Intel/AMD | Optimized for macOS |
| Compatibility | Wide OS support | macOS focused |
| Ease of Use | Mature, well-documented | Simpler interface |