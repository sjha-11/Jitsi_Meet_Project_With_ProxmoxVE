# 🌐 Network Infrastructure & App Deployment Lab

A hands-on lab documenting the full process of building network infrastructure and deploying a real application on top of it — using **Proxmox** for virtualization, **ContainerLab** for network topology simulation, **Jitsi Meet** as the deployed application, and **Zrok** to expose it to the public internet.

[![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?style=flat)](https://www.proxmox.com/)
[![ContainerLab](https://img.shields.io/badge/ContainerLab-Network%20Topology-1D63ED?style=flat)](https://containerlab.dev/)
[![Jitsi Meet](https://img.shields.io/badge/Jitsi-Meet-1B7CD4?style=flat)](https://jitsi.org/)
[![Zrok](https://img.shields.io/badge/Zrok-Public%20Exposure-00B386?style=flat)](https://zrok.io/)
[![Open Source](https://img.shields.io/badge/Powered%20By-Open%20Source-brightgreen?style=flat)](#-credits--acknowledgments)

---

## 📖 About This Project

This repository walks through a complete network infrastructure lab — from simulating a network topology, to spinning up a virtual machine, to deploying and publicly exposing a real application: **[Jitsi Meet](https://jitsi.org/)**, a free and open-source video conferencing platform.

Every stage is documented with a screen-recorded video, and the deployment step also has a companion slide deck. The goal is a **reproducible, visual reference** for the whole pipeline — infrastructure, virtualization, deployment, testing, and public access — all in one place.

## 🗺️ Workflow

```mermaid
flowchart LR
    A["🧩 ContainerLab
    Topology Creation"] --> B["🖥️ Proxmox
    VM Creation"]
    B --> C["🚀 Deploy
    Jitsi Meet"]
    C --> D["🧪 Test in
    Browser"]
    D --> E["🌍 Expose Publicly
    via Zrok"]
```

**Contents:** About · Workflow · Tech Stack · Video Walkthroughs · Deployment Guide · Credits · Repository Structure

---

## 🛠️ Tech Stack

| Tool | Role in this project |
|---|---|
| **[Proxmox VE](https://www.proxmox.com/)** | Virtualization platform — creates and manages the VM that hosts the app |
| **[ContainerLab](https://containerlab.dev/)** | Container-based network topology simulation |
| **[Jitsi Meet](https://jitsi.org/)** | Open-source video conferencing app — the application being deployed |
| **[Zrok](https://zrok.io/)** | Secure tunneling tool used to expose the app to the public internet |

---

## 🎥 Video Walkthroughs

Each step below is recorded as a screen capture, packaged as a `.rar` archive in this repository.

> **Note:** Clicking a link downloads the archive — extract it with [7-Zip](https://www.7-zip.org/) (Windows), [WinRAR](https://www.win-rar.com/), or [The Unarchiver](https://theunarchiver.com/) (macOS) to get the video file inside.

| # | Step | Description | Download |
|---|---|---|---|
| 1 | **ContainerLab Topology Creation** | Building the network topology used throughout this lab | [⬇ Download](./ContainerLab%20Topology%20Creation.rar) |
| 2 | **Proxmox VM Creation** | Spinning up the virtual machine that will host the app | [⬇ Download](./Proxmox%20Vm%20Creation.rar) |
| 3 | **Deploying the Jitsi Meet App** | Installing and configuring Jitsi Meet inside the VM | [⬇ Download](./Deploying%20the%20JitsiMeet%20app.rar) |
| 4 | **Opening the Project After Deployment** | Opening the deployed app in the browser and testing it | [⬇ Download](./Open%20the%20project%20after%20deployment.rar) |
| 5 | **Exposing the App with Zrok** | Making the app publicly accessible using Zrok | [⬇ Download](./Exposure%20teh%20App%20with%20Zrok.rar) |

---

## 📊 Deployment Guide (Presentation)

A step-by-step slide deck covering the Jitsi Meet deployment process, for a quick visual reference alongside the videos:

📁 **[Jitsi_Meet_Deployment.pptx](./Jitsi_Meet_Deployment.pptx)**

---

## 🙏 Credits & Acknowledgments

This lab deploys **[Jitsi Meet](https://github.com/jitsi/jitsi-meet)**, a free and open-source video conferencing platform. All credit for the underlying application goes to the Jitsi community and its contributors — this repository only documents the infrastructure and deployment process built around it.

📄 The source link is also documented directly in [`JitsiMeet_SourceCode_Github_Link.txt`](./JitsiMeet_SourceCode_Github_Link.txt).

---

## 📂 Repository Structure

```
.
├── .gitattributes
├── ContainerLab Topology Creation.rar
├── Deploying the JitsiMeet app.rar
├── Exposure teh App with Zrok.rar
├── JitsiMeet_SourceCode_Github_Link.txt
├── Jitsi_Meet_Deployment.pptx
├── Open the project after deployment.rar
├── Proxmox Vm Creation.rar
└── README.md
```

---

<p align="center"><i>Built as a hands-on lab in network infrastructure and application deployment.</i></p>
