---
title: 'Installation'
taxonomy:
    category:
        - docs
---

**replication-manager** ships as a self-contained binary with no external library dependencies. Choose the method that fits your environment — all paths lead to the same monitoring daemon.

Two release lines are maintained: **4.0** (new installations) and **3.1** (bug fixes for existing 3.1 installations); the package repository has one component for each ([Repository](repository)). Check [GitHub Releases](https://github.com/signal18/replication-manager/releases) for the latest release or review the [changelog](/change-logs/features31).

| Section | Description |
|---|---|
| [Overview](overview) | Binary flavors (osc, pro, arb) and distribution types |
| [Embedded Binary](embedded-binary) | One-command install, no package manager required |
| [Repository](repository) | RPM and DEB packages via Signal18 apt/yum repo |
| [Docker](docker) | Official container images with all dependencies bundled |
| [Source](source) | Build from Go source for custom flavors |
| [Orchestrators](orchestrators) | Install OpenSVC, Kubernetes, and SlapOS for Pro provisioning |
| [What Was Installed](what-was-installed) | Files and directories created by each install method |
| [Install Dependencies](dependencies) | External tools — auto-detected, with optional path overrides |
