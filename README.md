# GPUCloudHost Releases

**Quick Links:** [Download v1.0.0 (.msi)](https://github.com/IshanRastogi98/GPUCloudHost-Releases/releases/tag/v1.0.0) · [Control Plane](https://gpu-cloud-pi.vercel.app/) · [Release Notes](RELEASE_NOTES_v1.0.0.md) · [SHA-256 Checksums](SHA256SUMS.txt)

Official Windows installer releases for **GPUCloudHost** — the zero-trust host desktop app for [GPUCloud](https://gpu-cloud-pi.vercel.app).

> **Latest Release:** [`v1.0.0`](../../releases/tag/v1.0.0) · **File:** `GPUCloudHost_1.0.0_x64_en-US.msi` (`3.84 MiB`)

## System Requirements (Windows 10 / 11, 64-bit)

Before running the installer, make sure these prerequisites are ready on your machine:

1. **WSL2 with Ubuntu** — Run `wsl --install -d Ubuntu` in PowerShell (Admin), reboot if prompted, and open Ubuntu once to finish creating your Linux username and password.
2. **Docker Desktop for Windows** — Install and start Docker Desktop with **Use the WSL 2 based engine** and **Ubuntu** enabled under *Settings -> Resources -> WSL Integration*.
3. **NVIDIA Windows Driver** *(GPU hosts only)* — Install the latest NVIDIA Game Ready or Studio Driver on Windows. Do **not** install a separate Linux NVIDIA driver inside Ubuntu.

You do **not** need Git, Node.js, Rust, or `cloudflared` installed. The app automatically bootstraps Node.js 20, `cloudflared`, and the host runtime inside WSL2 Ubuntu on first launch.

## Installation & Setup

1. Download **`GPUCloudHost_1.0.0_x64_en-US.msi`** from the [Releases](../../releases/latest) page.
2. *(Recommended)* Verify the SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\GPUCloudHost_1.0.0_x64_en-US.msi -Algorithm SHA256
   ```
   Expected `v1.0.0` SHA-256:
   ```text
   62C444792DF553045775B0345EBB8E3AE3451E08006163F66353DFC6F2FBB544
   ```
3. Run the `.msi` installer.
   - *Windows SmartScreen notice:* Because this release is not yet code-signed with an EV certificate, Windows may show *"Windows protected your PC"*. After verifying the SHA-256 above, click **More info -> Run anyway**.
4. Open **GPUCloudHost** from the Start Menu.
5. Confirm the **Control-Plane URL** (`https://gpu-cloud-pi.vercel.app` by default), enter your host secret / onboarding token, and click **Start Setup**.
6. Once the automated **Doctor** checks pass, the app opens the local **Operator Console** (`http://127.0.0.1:4001`).

## Security & Privacy

- **Zero-DB Host:** GPUCloudHost stores no database credentials, user accounts, or payment keys on your machine.
- **Loopback-Only Console:** The Operator Console binds strictly to `127.0.0.1:4001` and is never exposed publicly.
- **Isolated Workloads:** Jobs run inside resource-limited Docker containers managed via Dockerode.

## Troubleshooting

- **Docker daemon unreachable:** Ensure Docker Desktop is running and *Settings -> Resources -> WSL Integration -> Ubuntu* is turned on, then click **Apply** in the app to re-run Doctor.
- **Need to change URL or secret:** Click **Reconfigure Control-Plane URL / Secret** on the setup screen, enter the new values, and click **Apply**.
- **Reporting an issue:** Use the **Copy Error** button on any setup or Operator Console error banner and open a GitHub Issue in this repository.
