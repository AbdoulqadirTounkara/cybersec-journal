# Lab 1: Setting Up Kali Linux

**Date:** December 29, 2026

## What did I set up?
I set up Kali Linux in VirtualBox on my Windows PC. I used the ready-made Kali image, so I didn't have to install it from scratch. I gave it 2GB of RAM.

## What is a snapshot, and why did I take one?
A snapshot is like a save point in a game. It saves the VM exactly how it is. I took one called "clean install" so I could break things and go back.

## Breaking it on purpose
**What I ran:** `sudo rm /usr/bin/ls`

**What happened:** The `ls` command stopped working. [Add the error message if you remember it, or delete this.]

**Why it broke:** `ls` is a small program stored in `/usr/bin`. I deleted the file, so Linux had nothing to run.

**How I fixed it:** I restored my "clean install" snapshot, and `ls` worked again.

## What is NAT, and why did I use it?
NAT lets my VM use the internet through my PC. I used it so I can update Kali and install tools. Host-only has no internet, so I will use that later for practice targets.

## What confused me or went wrong?
- I didn't know where to change the RAM. It is in Settings > System.
- I wasn't sure if I should use NAT or host-only.
- I tried to learn how to take a snapshot from the command line, then found it in the Machine menu.

## What's next?
- Start CompTIA A+ Core 1
- Practice more Linux commands
