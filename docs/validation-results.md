# Validation results

[Back to case study](../README.md)

## Acceptance record

Core V1 verification was completed on December 26–27, 2026 (ET). The evidence is retrospective: no tests were newly run for this portfolio package.

| ID | Check | Accepted result |
|---|---|---|
| V01 | Domain join log | Fresh join completion status 0x0 |
| V02 | Secure channel after restart | True |
| V03 | HR representative authentication and HR share access | Allowed |
| V04 | HR → Finance | Denied |
| V05 | HR → IT | Denied |
| V06 | Finance representative authentication and Finance share access | Allowed |
| V07 | Finance → HR | Denied |
| V08 | Finance → IT | Denied |
| V09 | IT representative authentication and IT share access | Allowed |
| V10 | IT → HR | Denied |
| V11 | IT → Finance | Denied |
| V12 | HR temporary file write/read/cleanup | Passed |
| V13 | Finance temporary file write/read/cleanup | Passed |
| V14 | IT temporary file write/read/cleanup | Passed |
| V15 | HR representative standard-user check | No local Administrators SID; administrative operation denied (0x80070005) |
| V16 | DC01 archive compression and VMA verification | Passed |
| V17 | CLIENT01 archive compression and VMA verification | Passed |
| V18 | Automatic drive mapping | Deferred; GPO reached HR representative, no mapping observed |

## Departmental matrix

![Nine accepted outcomes, three own-department allows and six cross-department denials](../assets/access-matrix.svg)

The nine outcomes are the three successful department-share access observations plus six expected denials. The three write checks are a subset of the own-department paths, not three additional unique permission combinations. No claim is made that every employee or nested folder was checked.

Read/write workflow: verify the temporary file does not exist; create only the approved test file; read back its contents; remove only that file; confirm it is gone. No permanent employee data was used in the tests.

The direct UNC paths are the authoritative access test targets, independent of drive-mapping automation.

See [sanitized evidence](../evidence/README.md) for representative source excerpts and coverage boundaries.
