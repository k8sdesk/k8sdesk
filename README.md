<p align="center">
  <img src="docs/images/icon.png" width="96" height="96" alt="K8sDesk icon">
</p>

<h1 align="center">K8sDesk</h1>

<p align="center">
  A fast, native Kubernetes client for Mac.<br>
  <a href="https://k8sdesk.github.io"><b>Website</b></a> ·
  <a href="https://github.com/k8sdesk/k8sdesk/releases/latest/download/K8sDesk_universal.dmg"><b>Download for Mac</b></a> ·
  <a href="https://github.com/k8sdesk/k8sdesk/releases">Releases</a> ·
  <a href="https://github.com/k8sdesk/k8sdesk/issues/new/choose">Report an issue</a>
</p>

![K8sDesk cluster overview](docs/images/overview.jpg)

K8sDesk works with the clusters already in your kubeconfig — EKS, GKE, AKS, k3s, kind, minikube and the rest. There is no account
to create and nothing to install in the cluster: it talks to the Kubernetes API from your Mac with the credentials `kubectl` uses.

This repository holds the **downloads** and the **issue tracker**. The source code is not public.

## Install

1. Download [**K8sDesk_universal.dmg**](https://github.com/k8sdesk/k8sdesk/releases/latest/download/K8sDesk_universal.dmg) (Apple Silicon and Intel, macOS 11 or later).
2. Open the DMG and drag **K8sDesk** into **Applications**.
3. Open K8sDesk from Applications. The first time, macOS says it can't verify the app:
   1. Close that message.
   2. Open **System Settings → Privacy & Security**, scroll to **Security**.
   3. Click **Open Anyway** next to K8sDesk, and confirm.

   This is needed once. Prefer the terminal? Run this instead, then open the app:

   ```bash
   xattr -dr com.apple.quarantine /Applications/K8sDesk.app
   ```

4. Pick a cluster. K8sDesk reads `$KUBECONFIG`, or `~/.kube/config`, the same way `kubectl` does.

If a cluster doesn't connect, check that `kubectl get nodes` works for that context in a terminal first. Clusters that sign in
through a helper (`aws`, `gke-gcloud-auth-plugin`, `kubelogin`…) need that helper installed.

### Updates

K8sDesk checks for a new version when it starts. When there is one, **Update available** appears in the bottom-right corner;
**Update and restart** downloads it, installs it and reopens the app. Updates are signed, and the app refuses any that aren't.

### Uninstall

Drag K8sDesk from Applications to the Trash. Its logs are in `~/Library/Logs/dev.k8sdesk.app`.

## What it does

| | |
|---|---|
| ![Pods list](docs/images/pods.jpg) | ![Pod details](docs/images/pod-details.jpg) |
| Every resource kind, with filters and health at a glance | Details, metrics, YAML and events for any object |

![Live logs](docs/images/logs.jpg)

- **Several clusters at once** — open one, or tick a few and view them together.
- **Overview that points at problems** — crashing pods, OOM risk, degraded workloads, node pressure, restart hotspots.
- **All resource kinds** — workloads, networking, config, storage, RBAC, CRDs and Helm releases.
- **Live logs** — multiple pods and containers, level counts, search, and readable formatting for JSON logs.
- **Shell and files** — a real terminal in any container, and a file browser to view, edit, upload and download.
- **YAML** — view the live object, edit it and apply.
- **Actions** — scale, rollout restart, delete, cordon, drain, trigger a CronJob, suspend and resume.
- **Traffic to your machine** — send a pod's traffic to a local port with [mirrord](https://metalbear.com/mirrord/).
- **AI assistant (optional)** — bring your own agent (Claude Code, Codex, Gemini CLI, Goose, OpenCode…). It can read the cluster
  to diagnose a problem; anything that changes the cluster asks you first. K8sDesk stores no API keys.
- **Keyboard first** — `⌘K` command palette, `/` to filter, `l` logs, `s` shell, `e` YAML.

## Privacy

Your kubeconfig and credentials stay on your Mac. K8sDesk talks to your clusters, and to GitHub to check for updates.
The AI assistant only runs if you set one up, and uses your own agent and login.

## Reporting a problem

[Open an issue](https://github.com/k8sdesk/k8sdesk/issues/new/choose) — bugs and feature requests both go here.

For a bug, a diagnostics file helps a lot: in K8sDesk click the **bug icon** at the bottom of the sidebar and save the report.
Look through it before attaching it, and never paste tokens, kubeconfigs or Secret values into an issue.
