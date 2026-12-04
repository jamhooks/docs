---
title: Quick start
description: Install JamHooks on a Linux machine and build a first call flow.
sidebar:
  order: 1
---

JamHooks is a visual editor for IVR call flows on [Jambonz](https://jambonz.org). You
build a flow from components (Menu, Play Prompt, Transfer, Conditional, AI Agent and
more). JamHooks stores and versions it, compiles it into Jambonz verbs, and serves it as
the webhooks a Jambonz application calls.

This page installs JamHooks on one Linux machine, for evaluation. To run it for real
callers, follow [Deployment](/reference/deployment/) afterwards.

## Run it

You need a Linux machine (or a Linux VM) with Docker Engine and the Docker Compose
plugin, 2.24 or newer, and an account in the [JamHooks Portal](https://jamhooks.app).

1. In the portal, register your company and start the trial on **Licenses**: its key is
   your license key. Then, on **Downloads**, choose **Create download token** and copy
   the token. It is shown once.
2. On the machine, run the installer as root:

   ```bash
   curl -fsSL https://jamhooks.app/install.sh | sudo bash
   ```

   It asks for the download token (paste it; it is not shown), the address Jambonz will
   reach JamHooks at and the Jambonz webhook secret (press Enter to set both later), and
   installs JamHooks into `/opt/jamhooks`.
3. Open `http://127.0.0.1:5001` and sign in as `admin`. The installer generated the
   password; it is `AUTH_ADMIN_PASSWORD` in `/opt/jamhooks/.env`:

   ```bash
   sudo grep AUTH_ADMIN_PASSWORD /opt/jamhooks/.env
   ```

The editor opens on the **License** page: paste the trial's key there
([License](/reference/license/) has the details).

:::note
JamHooks publishes its port on `127.0.0.1` only, so nothing beyond this machine can reach
it. From your own computer, open it through an SSH tunnel
(`ssh -L 5001:127.0.0.1:5001 <the machine>`, then `http://127.0.0.1:5001`). Before Jambonz
or anyone else can reach it, follow
[Deploying for real](/reference/deployment/#deploying-for-real).
:::

## Build a first flow

1. Choose **New Flow**, then **Load Example**, and pick one of the examples. Each is a
   complete flow you can take apart.
2. Click a component on the canvas to see its settings in the side panel. Components run
   top to bottom; a component with outcomes (a Menu's keys, a Conditional's rules) holds a
   branch per outcome.
3. Open **Simulate** and **Run** the flow with typed input, such as the digits a caller
   would press. Nothing is called; you see the path the call would take.
4. Click **Deploy** to save it. Every deploy is a version you can view and restore later.

[Building flows](/reference/flows/) explains every component and how branching works.

## Next

- [Connect Jambonz](/getting-started/connect-jambonz/) to take a real call on the flow.
- [Deployment](/reference/deployment/) before anyone else can reach the instance.
