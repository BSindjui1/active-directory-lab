# Recovery and scope limitations

[Back to case study](../README.md)

## Recovery checkpoint

Two separate snapshot-mode VM backups were created sequentially, with capacity checks and archive integrity verification. Existing infrastructure and backups were preserved.

| VM | Exact compressed bytes | Approx. GiB | Compression test | VMA verifier |
|---|---:|---:|---|---|
| DC01 | 8,119,393,711 | 7.56 | Exit 0 | Pipeline exits 0 / 0 |
| CLIENT01 | 21,349,356,723 | 19.88 | Exit 0 | Pipeline exits 0 / 0 |

The verification used Zstandard test mode and streaming decompression into the VMA verifier. These checks support archive readability and structural integrity. They do not establish a bootable restore, guest filesystem or application consistency, or Active Directory recovery. Client filesystem freezing was disabled for its backup. A real isolated restore exercise remains outside the accepted V1 scope.

The backup transport was host-managed; the lab guests remained isolated. Exact addresses, storage paths, archive filenames and management details are withheld.

## Release boundary

The case study covers a simulated company on evaluation software, one domain controller and one workstation, three tested departmental representatives and two verified backup archives. It is neither a production availability design nor a comprehensive security assessment.

Automatic drive mapping was deferred; additional account sign-in issues were not root-caused. No further technical changes or repeat tests are part of this portfolio packaging.
