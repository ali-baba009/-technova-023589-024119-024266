# Module 1: Hardware and Operating System Planning

## 1. Actual Computer Hardware Inspection

The following specifications were collected from the laboratory computer using Ubuntu terminal commands.

| Component | Specification |
|---|---|
| Processor | Intel Core i7-1065G7 @ 1.30 GHz |
| CPU Architecture | x86_64 (64-bit) |
| Physical Cores | 4 |
| Logical Threads | 8 |
| RAM | 10 GiB |
| Storage | Samsung NVMe SSD |
| Storage Model | SAMSUNG MZVLB256HAHQ-000L7 |
| Storage Capacity | 238.5 GB |
| Motherboard Manufacturer | Lenovo |
| Motherboard Model | LNVNB161216 |
| BIOS Version | DPCN53WW |

## 2. Memory and Storage Usage

| Resource | Total | Used | Available |
|---|---:|---:|---:|
| RAM | 10 GiB | 5.1 GiB | 5.8 GiB |
| Disk | 233 GB | 82 GB | 140 GB |

## 3. Operating System Information

| Attribute | Details |
|---|---|
| Operating System | Ubuntu |
| Version | 26.04.1 LTS |
| Release | 26.04 |
| Codename | Resolute |

## 4. Inspection Commands

The following Linux commands were used:

- `lscpu` — CPU information.
- `free -h` — RAM and swap information.
- `lsblk -o NAME,SIZE,TYPE,MODEL` — storage devices.
- `df -h /` — disk usage.
- `sudo dmidecode -t 2` — motherboard information.
- `lsb_release -a` — operating system information.

## 5. Initial Assessment

The inspected computer is suitable for programming, web development, general multitasking, and beginner-level AI development. Larger machine-learning workloads may require additional RAM and more powerful hardware.

## 6. Staff Workstation Configuration

**Budget: PKR 120,000**

The proposed workstation is designed for TechNova office employees who perform document processing, web browsing, email communication, video conferencing and routine business operations.

| Component | Selected Hardware | Estimated Price (PKR) | Reason |
|---|---|---:|---|
| CPU | Intel Core i3-12100 | 22,999 | Suitable for office applications and multitasking |
| Motherboard | H610 DDR4 | 18,000 | Compatible with the selected processor |
| RAM | 16GB DDR4 | 22,499 | Supports multiple applications |
| Storage | 512GB NVMe SSD | 18,499 | Fast boot and application loading |
| PSU | Ease EB500W | 6,950 | Provides adequate power capacity |
| Case | GFury Fire GF-120 | 6,200 | Houses and protects components |
| CPU Cooler | Thunder Piren TCC-117 | 1,500 | Provides additional CPU cooling |

**Estimated Total: PKR 96,647**

**Remaining Budget: PKR 23,353**

The remaining budget can be allocated to a monitor, keyboard, mouse and other accessories.

### Conclusion

The proposed workstation provides a cost-effective solution for office employees. It offers sufficient processing power, memory and storage for everyday business activities while remaining within the allocated budget.

## 7. Server Hardware Configuration

**Budget: PKR 300,000**

The proposed server is designed for TechNova Secure Solutions. It will support centralized file storage, website hosting, network services, log collection and multiple users.

| Component | Selected Hardware | Estimated Price (PKR) | Reason |
|---|---|---:|---|
| CPU | AMD Ryzen 7 7700 | 62,500 | Eight cores and sixteen threads for multitasking |
| Motherboard | MSI PRO B650M-B | 32,500 | Supports the selected processor and DDR5 |
| RAM | 64GB DDR5 (2 × 32GB) | 50,000 | Supports multiple services and virtual machines |
| Storage | Lexar NQ780 1TB NVMe SSD | 36,500 | Fast storage and data access |
| PSU | Super Flower Zillion 750W Bronze | 16,500 | Provides sufficient power capacity |
| Case | ID-Cooling Ware 310 | 12,500 | Provides component protection and airflow |
| CPU Cooler | Compatible tower air cooler | 5,000 | Helps maintain safe CPU temperatures |

**Estimated Total: PKR 215,500**

**Remaining Budget: PKR 84,500**

The remaining budget can be allocated to a UPS, backup storage, network equipment and future upgrades.

### Server Operating Requirements

The server should use a stable Linux Server operating system, such as Ubuntu Server LTS.

Recommended services include:
- Nginx for website hosting.
- Docker for application containers.
- User and group management for access control.
- Centralized log storage and analysis.
- Regular backups and security updates.

### Reliability and Security Considerations

This configuration is an entry-level server/workstation design rather than an enterprise-grade server. It does not include validated ECC memory or redundant power supplies.

A UPS should be installed to protect against sudden power failures. Important company data should be backed up regularly to a separate storage device.

### Conclusion

The proposed server provides suitable processing power, memory and storage for TechNova's initial IT infrastructure. It remains within the PKR 300,000 budget and leaves room for backup equipment and future expansion.

## 8. Developer Operating System Selection

### Recommended Operating System: Ubuntu Linux LTS

Ubuntu Linux LTS is recommended for TechNova's 25 developers because it is free, open-source, stable and suitable for software development.

### Reasons for Selection

1. Supports Python, C++, Java and other programming languages.
2. Provides excellent development tools and terminal commands.
3. Supports Docker and virtualization.
4. Offers strong security and permission management.
5. Integrates well with cloud computing and AI development environments.

### Operating System Comparison

| Operating System | Advantages | Disadvantages |
|---|---|---|
| Ubuntu Linux | Free, secure and developer-friendly | Some commercial applications may be unavailable |
| Windows 11 | Broad software compatibility | Requires licensing and can consume more resources |
| macOS | Strong development environment | Apple hardware is relatively expensive |

### Risk Analysis

| Risk | Possible Impact | Mitigation |
|---|---|---|
| Malware and security threats | System compromise | Regular security updates and security tools |
| Data loss | Loss of company files | Automated backups |
| Unauthorized access | Exposure of sensitive information | Strong passwords and access control |
| Software incompatibility | Development delays | Compatible alternatives or virtual machines |
| Network attacks | Unauthorized network access | Firewall and network monitoring |

### Conclusion

Ubuntu Linux LTS provides a cost-effective and powerful development environment for TechNova. Its programming tools, security features and container support make it suitable for modern software development teams.

