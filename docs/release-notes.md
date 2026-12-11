---
sidebar_label: 'Release notes'
title: DNA Connector release notes
description: "Version history and change details for the Fiserv DNA Connector, including new features, improvements, and bug fixes."
tags:
  - Reference
  - All
  - DNA Connector
---

# DNA Connector release notes

## What is it?

This page documents version history for the Fiserv DNA Connector, including new features, improvements, and bug fixes by release.

## 26

### 26.0.1

2026 March

### What's new

:eight_spoked_asterisk: CON-1618 Fixed a problem with Query function not working by updating to .Net and update to Microsoft SQL Client.

:eight_spoked_asterisk: CON-1631 Changed the SMAConvertDNATemplate modules to use the OpCon Rest-API to insert tasks instead of using SMADDI. The insert also includes a job type selection (Windows or ACS).

:eight_spoked_asterisk: CON-2498 Fixed a problem where the decrypted Oracle password appeared in the log following connection failure.

:eight_spoked_asterisk: CON-2499 Changed SQL strings to parameterized values instead of using concantenation.

:eight_spoked_asterisk: CON-2500 Fixed a problem where drive mapping passwords are written to the log files.

:eight_spoked_asterisk: CON-2502 Fixed a problem where timeout or lost session leads to unhandled exception.

:eight_spoked_asterisk: CON-2503 Fixed a problem with LostSessionTimeoutSeconds.

:eight_spoked_asterisk: CON-2504 Fixed a problem when stop session check crashes the connector and leaves orphaned SQWRT.

:eight_spoked_asterisk: CON-2505 Fixed a problem when child process wait is inverted and output read order can deadlock.

:eight_spoked_asterisk: CON-2506 Fixed a problem in INI files when AdditionalErrorCheck value is ignored.

:eight_spoked_asterisk: CON-2507 Fixed a problem in match error-words mask against raw messages.

:eight_spoked_asterisk: CON-2508 Fixed a problem in help doc samples -P date formats.

:eight_spoked_asterisk: CON-2509 Fixed a problem in that -EffectiveDate only checked for length and not a real date value.

:eight_spoked_asterisk: CON-2510 Fixed a problem where APPL decription containing an apostraphe fails.

:eight_spoked_asterisk: CON-2511 Fixed a problem where switch with an empty value crashes before log is opened.

:eight_spoked_asterisk: CON-2512 Fixed a problem validating Oracle connection file and handle decryption errors.

### 26.0.0

2026 March

### What's new

:eight_spoked_asterisk: Added ACS integration support via a new environment variable that provides a file path for submitting status requests when the connector communicates with ACS.

### Why this matters

ACS integration support allows the DNA Connector to submit status requests through ACS, enabling environments where the connector communicates with ACS rather than directly with OpCon.

### Bug fixes

:white_check_mark: Fixed response file name collision in concurrent DNA jobs where two jobs running simultaneously on different machines could generate identical temporary response file names when sharing the same OS process ID.
