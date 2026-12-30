# Fixing My Wireshark Install

**Date:** December 29, 2026

## Problem 1: Install failed
**Error:** `Installer failed with exit code: 1603`

**Fix:** I opened Terminal as admin and installed the Visual C++ Redistributable first. Then I installed Wireshark again and it worked.

    winget install Microsoft.VCRedist.2015+.x64
    winget install WiresharkFoundation.Wireshark

## Problem 2: No networks showed up
**Error:** "No packet capture driver is installed"

**Fix:** I installed Npcap from npcap.com and opened Wireshark again.

## What I learned
- Some programs need other software first. This is called a dependency.
- Read the whole error message. The second one told me the fix.
- A packet is a small piece of network traffic.
- Port 443 is used for HTTPS, which means secure websites.
