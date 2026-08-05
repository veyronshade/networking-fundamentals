# Windows Explorer and Settings Walkthrough

**Roadmap:** Week 3, Phase 1: Foundations  
**Operating system:** Windows 11  
**Status:** Completed  

## Roadmap Context

This walkthrough was the Windows practical activity for Week 3 of my Junior SOC Analyst roadmap.

The purpose was to verify that I could navigate important areas of a current Windows 11 system and document what I located. This was a basic competency walkthrough, not an investigation or an advanced administration lab.

## Objective

The objective was to:

- Navigate the available drives and common user folders through File Explorer.
- Read full Windows paths.
- inspect basic file and folder properties.
- Locate system specifications and storage information in Windows Settings.
- Navigate selected areas of Control Panel.
- Produce a concise record of the completed walkthrough.

## Environment

- **Operating system:** Windows 11
- **System type:** 64-bit operating system, x64-based processor
- **Available drives:** Local Disk (`C:`) and Local Drive (`G:`)
- **Access:** Both drives opened successfully with normal authorized access

The Windows account name has been replaced with `<username>` in the paths below for privacy.

## Prior Knowledge

Before this walkthrough, I had completed the TryHackMe **Windows Fundamentals 1** room at 100%.

That room introduced Windows editions, the desktop and graphical interface, the Windows file system, user accounts and profiles, common folders, Settings, and Control Panel.

Week 3 did not repeat the room. Instead, I used that prior knowledge during a short practical verification on my current Windows 11 system.

## Practical Walkthrough

### File Explorer and Drives

I opened File Explorer and navigated to **This PC**.

Two drives were available:

- Local Disk (`C:`)
- Local Drive (`G:`)

I opened both drives successfully. No access block was encountered.

This confirmed that I could identify the available storage drives and move between them through File Explorer.

### Common User Folders and Windows Paths

I located and opened the five required common user folders.

| Folder | Path observed |
|---|---|
| Desktop | `C:\Users\<username>\OneDrive\Desktop` |
| Documents | `C:\Users\<username>\OneDrive\Documents` |
| Downloads | `C:\Users\<username>\Downloads` |
| Pictures | `C:\Users\<username>\OneDrive\Pictures` |
| Videos | `C:\Users\<username>\Videos` |

Desktop, Documents, and Pictures were stored under the OneDrive portion of the user profile. Videos and Downloads was located directly under the user profile.

The observed paths followed the standard Windows pattern of beginning with a drive letter, such as `C:`, followed by folders separated with backslashes.

### File and Folder Properties

I opened Properties for one PDF document and one folder.

#### File properties

| Property | Value observed |
|---|---|
| Type | WPS PDF Document (`.pdf`) |
| Location reported in Properties | `C:\Users\<username>\Documents` |
| Size | 36.5 KB (37,409 bytes) |
| Size on disk | 40.0 KB (40,960 bytes) |
| Date modified | Saturday, 11 April 2026, 01:37:50 |

The file's reported size and size on disk were different.

> ![File Properties](./screenshots/file-screenshot.png)


#### Folder properties

| Property | Value observed |
|---|---|
| Location reported in Properties | `C:\Users\<username>\Videos` |
| Size | 14.2 GB (15,342,588,774 bytes) |
| Size on disk | 14.2 GB (15,348,097,024 bytes) |
| Contents | 2,830 files and 43 folders |


This part of the walkthrough showed that Properties can provide basic metadata such as type, location, size, size on disk, modification date, and contained-item counts.

> ![Folder Properties](./screenshots/folder-screenshot.png)

### Windows Settings

In Windows Settings, I visited:

- **System → About**
- **System type**
> ![System Information](./screenshots/system-about-info.png)

- **Device specifications**

> ![Device Information](./screenshots/device-info.png)

- **Windows specifications**

> ![Windows Specifications](./screenshots/windows-specs.png)


- **System → Storage**
- Storage information for the `C:` drive

> ![System Storage](./screenshots/system-storage.png)

The system type displayed was:

> 64-bit operating system, x64-based processor

I located the required system and storage information without recording sensitive device or product identifiers in this note.

### Control Panel

I opened Control Panel and navigated to:

- **System and Security**
- **Programs → Uninstall a program**
- **User Accounts → User Accounts**

> ![Control Panel](./screenshots/control-panel.png)


I also navigated through the available display options:

- Category
- Large icons

> ![Control Panel](./screenshots/large-icon.png)

- Small icons

> ![Control Panel](./screenshots/small-icons.png)

I only viewed these locations. I did not uninstall, change, or configure anything.

## Key Observations

- Two accessible drives were present: `C:` and `G:`.
- All five required common user folders were located.
- Desktop, Documents, and Pictures used OneDrive-based paths.
- Videos was located directly under the user profile.
- The full Downloads path was not recorded.
- File Properties displayed type, location, size, size on disk, and modification date.
- Folder Properties displayed location information, storage size, and contained file and folder counts.
- The inspected PDF had different values for size and size on disk.
- System specifications and `C:` storage information were accessible through Settings.
- The required System, Programs, and User Accounts areas were accessible through Control Panel.
- I confirmed that I could navigate both Settings and Control Panel, but I did not record a separate comparison of their purposes.
- No part of the walkthrough was blocked.

## Why This Matters for a SOC Analyst

This walkthrough supports basic Windows endpoint competency.

A Junior SOC Analyst needs to be able to navigate a Windows system efficiently, recognize common user locations, locate files, inspect basic metadata, and find system or storage information.

The walkthrough provided introductory practice in:

- Navigating a Windows endpoint through File Explorer.
- Recognizing local and OneDrive-based user paths.
- Locating common files and folders.
- Inspecting basic file and folder metadata.
- Finding device specifications and storage information.
- Locating basic administrative areas in Control Panel.

These are foundational navigation skills. No log analysis, incident investigation, threat detection, or advanced Windows administration was performed.

## Evidence

The following evidence was produced during the walkthrough:

- A screenshot confirming TryHackMe Windows Fundamentals 1 at 100%.

> ![TryHackMe - Windows Fundamentals; Part-1](./screenshots/room-complete.png)

- A screenshot confirming navigation to the common user folders, including Downloads.
- Screenshots covering **System → About** and **System → Storage**.
- A screenshot confirming Control Panel navigation and its view options.
- Screenshots of file and folder property values.


## Reflection

The TryHackMe room gave me the introductory knowledge, while this walkthrough required me to locate the same types of areas on my current Windows 11 system.

My main practical takeaway was that common user folders can appear in different locations on the same system. Desktop, Documents, and Pictures were under OneDrive, while Videos was directly under the user profile.

I also confirmed that the Properties window provides useful basic metadata about a file or folder, including its location, storage size, modification date, and contained-item counts.

This was an introductory verification exercise, but it helped connect previous Windows learning to practical navigation on a real system.

## Scope Boundary

This walkthrough was limited to:

- File Explorer
- Available drives
- Common user folders and paths
- File and folder Properties
- Windows Settings
- Control Panel
