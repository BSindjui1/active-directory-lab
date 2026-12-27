# Sanitized validation evidence

[Back to case study](../README.md)

These excerpts come from existing lab screenshots, not newly run tests or recreated terminals. Cropping and opaque masks remove unnecessary management UI, account-specific filenames, storage paths and prompts. The captions describe the outcomes in the accepted V1 record; the cropped terminals do not independently identify each employee session.

## Domain join and authentication

The accepted private checkpoint records a successful CLIENT01 domain join (fresh NetSetup.log status `0x0`) and a post-restart `Test-ComputerSecureChannel` result of `True`. These values are transcribed from that checkpoint, not shown here as recreated screenshots. The three representative departmental sign-ins and access outcomes are recorded in the [validation table](../docs/validation-results.md).

## HR representative

**Permitted operation:** temporary HR file creation, readback, removal and `Test-Path` returning `False`.

![HR temporary file write, readback and cleanup](hr-write-cleanup.png)

**Expected denials:** Finance and IT shares.

![HR session's Finance and IT access-denied messages](hr-denials.png)

## Finance representative

**Permitted operation:** temporary Finance file write, readback, removal and `Test-Path` returning `False`.

![Finance temporary file write, readback and cleanup](finance-write-cleanup.png)

**Expected denials:** HR and IT shares.

![Finance session's HR and IT access-denied messages](finance-denials.png)

## IT representative

**Permitted operation:** temporary IT file write and readback.

![IT temporary file write and readback](it-write-readback.png)

**Cleanup:** removal and `Test-Path` returning `False`.

![IT temporary file cleanup](it-cleanup.png)

**Expected denials:** HR and Finance shares.

![IT session's HR and Finance access-denied messages](it-denials.png)

The denial excerpts contain explicit permission-denied messages followed by path-not-found errors. The former are the evidence for the expected denial; the latter alone would not establish authorization behavior.

## Standard-user privilege check

The accepted HR session lacked local administrator membership. The original `fltmc` result below confirms that this administrative operation was denied.

![Administrative operation rejected with error 0x80070005](standard-user-denial.png)

## Backup archive integrity

DC01: Zstandard test returned exit code zero, and the decompression/verification pipeline returned zero for both commands.

![DC01 compression test exit code zero](dc01-compression.png)

![DC01 archive verification exit codes zero and zero](dc01-vma.png)

CLIENT01: both compression and VMA verification returned successful exit codes.

![CLIENT01 compression and VMA verification exit codes](client01-integrity.png)

The byte counts displayed in these compression-test excerpts refer to decompressed data, not the compressed archive sizes in the [recovery record](../docs/recovery-and-limitations.md). These are archive integrity checks; no restore was performed.

## Documentation boundary

Raw screenshots, private source links, credentials, real network addresses and unredacted infrastructure details are excluded. The architectural visualization and access matrix are original summaries of the accepted scope, not additional test evidence. Automatic drive mapping remains deferred.
