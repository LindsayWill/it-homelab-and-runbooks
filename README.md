# it-homelab-and-runbooks

# Overview
Built an isolated virtualized Windows Server environment to practice core Tier 1 / Tier 2 systems administration workflows, including Domain Controller promotion, DNS configuration, Organizatioal Unit (OU) structuring, and Group Policy (GPO) enforcement.

# Lab Architecture
-**Domain Controller:** `DC01.lab.local` (Windows Server)
-**Domain Controller:** `192.168.10.0/24`
-**DC01 Static IP:** `192.168.10.10`
-**Primary DNS:** `127.0.0.1` (Loopback / Self-hosted AD-integrated DNS)
-**Network Isolation:** `DC01.lab.local` (Windows Server)
