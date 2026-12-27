# Engineering Identity: Active Directory Homelab

**Building a miniature enterprise inside my homelab.**

**9/9** expected access outcomes · **3/3** own-share file checks · **2/2** backup archives passed integrity checks

![Engineering Identity — Active Directory lab editorial cover](assets/engineering-identity.png)

Three departments. Different employees. Different access permissions. One centralized identity system.

I wanted to go beyond installing Windows Server and calling it a lab. What would it take to build a small company's IT environment where a new employee could sign in, access the resources their department needs, and be denied access to resources outside their role?

I built that environment on Proxmox using Active Directory, a domain-joined Windows 11 workstation and role-based file access. Then I tested it from the employee's perspective—not just from the administrator's console.

**V1 outcome:** Core identity, departmental access and backup archive integrity validated. This is a documentation-only case study of a fictional company, not a live service or a production deployment.

[Architecture](#architecture) · [Access validation](#testing-the-rules-from-the-other-side) · [Evidence](evidence/README.md) · [Scope and limitations](#what-is-and-isnt-in-v1)

## What I built

- A Windows Server 2025 evaluation domain controller providing Active Directory Domain Services (AD DS) and DNS.
- A Windows 11 Enterprise evaluation workstation joined to the lab domain.
- A fictional company with six employee identities, departmental organizational units, global security groups and domain-local resource groups.
- Three departmental SMB shares with group-based access controls.
- An isolated virtual network, separate from normal homelab traffic.
- VM backups on existing separate backup storage, checked for archive integrity.

## Architecture

![Sanitized architecture: Proxmox hosts DC01 and CLIENT01 on an isolated lab network; host-level backup traffic goes to separate storage](assets/architecture.svg)

| Component | Purpose | Configuration |
|---|---|---|
| Proxmox | Virtualization and host-managed backups | Isolated lab bridge |
| DC01 | AD DS, DNS and lab-only SMB file services | Windows Server 2025 Standard Evaluation; 2 vCPU, 4 GiB RAM, 64 GiB disk |
| CLIENT01 | Domain-joined employee workstation | Windows 11 Enterprise Evaluation; 2 vCPU, 6 GiB RAM, 64 GiB disk |
| Separate storage | Recovery archives | Raspberry Pi-backed NFS destination; host-level backup path |

The guest network is isolated. The backup path belongs to the hypervisor, not to the Windows guests. The domain controller also hosted file shares for this small lab; in a larger environment, I would separate those roles.

## Not everyone gets the keys

The access model uses group membership rather than individually assigning permissions to each employee. I used the **AGDLP** pattern: accounts → global departmental groups → domain-local resource groups → permissions.

| Department | Security group chain | SMB share |
|---|---|---|
| HR | `GG_HR` → `DL_HR_RW` | `\\DC01\HR` |
| Finance | `GG_Finance` → `DL_Finance_RW` | `\\DC01\Finance` |
| IT | `GG_IT` → `DL_IT_RW` | `\\DC01\IT` |

The company OU contains departmental OUs and a resource-group OU. The resource groups connect departmental membership to share/file permissions. Ordinary users are not granted administrative access simply because they work in IT.

## Testing the rules from the other side

![Access matrix showing HR, Finance, and IT each allowed their own share and denied the two others](assets/access-matrix.svg)

Three representative domain users—one per department—were used for the accepted tests.

| Signed in as | HR share | Finance share | IT share |
|---|---|---|---|
| HR representative | Allowed; R/W verified | Denied | Denied |
| Finance representative | Denied | Allowed; R/W verified | Denied |
| IT representative | Denied | Denied | Allowed; R/W verified |

All three permitted paths were tested with temporary files: write, read back, and remove only the file created by the test. All six cross-department access attempts were denied. These denials were expected successes, not bugs. [See the sanitized test excerpts.](evidence/README.md)

A separate least-privilege check confirmed that the HR representative was not a local administrator and an administrative operation was denied. This is one representative's check, not a claim that every account was individually audited.

## When Windows disagreed

The client domain join was the most instructive part of the build. Earlier attempts reached the domain controller but were rejected during authentication. Rather than continually resetting passwords or relaxing the network boundary, I preserved the existing credentials and kept the troubleshooting scoped.

The successful join was recorded with status `0x0` in Windows' domain-join log. After restart, `Test-ComputerSecureChannel` returned `True`. The exact reason for earlier credential rejections was not established.

That distinction matters: a desktop welcome message is useful, but persistence and secure-channel verification are stronger evidence that the join survived a restart.

## Recovery is part of the build

I created sequential snapshot-mode backups of DC01 and CLIENT01 using existing host-managed backup storage. Both archives passed a Zstandard integrity test and a VMA archive verification.

| Archive | Compressed size (approx.) | Zstandard | VMA |
|---|---:|---|---|
| DC01 | 7.56 GiB | Passed | Passed |
| CLIENT01 | 19.88 GiB | Passed | Passed |

These are **verified backup archives**, not proof of a successful restore or application-consistent Active Directory recovery. An isolated test restore was not performed. [Review the archive checks and limitations.](docs/recovery-and-limitations.md)

## What is (and isn't) in V1

| Status | Scope |
|---|---|
| Complete | Domain controller, DNS, client domain join and secure channel |
| Complete | Departmental groups, representative user access and read/write validation |
| Complete | Selected least-privilege verification and both backup archive checks |
| Deferred | Automatic departmental drive mapping via Group Policy Preferences |
| Not performed | Restore testing; full per-account audit; production deployment |

The drive-mapping GPO was configured and reached the HR representative, but expected automatic mappings were not observed. Direct SMB access was verified independently. I deliberately closed V1 without claiming that drive mapping works or changing validated permissions to make it work.

## What this project taught me

- Identity and authorization are different: signing in does not grant access to everything.
- Group-based access is easier to administer and review than per-user permissions.
- A denied request can be the exact result you want.
- Check actual outcomes from the user's session, not just configuration screens.
- Backups and recoverability are different milestones; verify what you can and state what's still untested.
- Finish a useful, tested scope instead of letting an optional convenience feature hold the entire project hostage.

This is the kind of practical identity and access troubleshooting I want to bring to help desk, systems support and infrastructure work.

## Case study and evidence

- [Validation results and test coverage](docs/validation-results.md)
- [Troubleshooting and lessons learned](docs/lessons-learned.md)
- [Recovery and scope limitations](docs/recovery-and-limitations.md)
- [Sanitized evidence and interpretation](evidence/README.md)

Credentials, real network addresses, unrelated home infrastructure details and unredacted screenshots are excluded from this case study. The cover is editorial artwork; the diagrams summarize the actual accepted lab design and test results.
