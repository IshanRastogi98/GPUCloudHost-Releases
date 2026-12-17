## GPUCloudHost v1.0.0 (Windows x64)

First self-contained Windows `.msi` release of **GPUCloudHost**. Bundles the host runtime directly inside the installer and automatically configures WSL2 Ubuntu on first launch.

### What's Included
- **Self-contained MSI installer:** Bundles the `GPUCloudHost` runtime (no Git clone, Node.js, or Rust required on the host).
- **Production Control-Plane default:** Pre-configured for `https://gpu-cloud-pi.vercel.app`.
- **Automated WSL2 Bootstrap & Doctor:** Installs Node.js 20, `cloudflared`, and runtime dependencies inside Ubuntu, compiles the daemon, and verifies Docker + GPU/CUDA passthrough before starting.
- **Embedded Operator Console (`127.0.0.1:4001`):** Live CPU/RAM/GPU telemetry, job-type toggles, Safe Drain & Exit, one-click **Copy Error** buttons, and external diagnostic links opening in your default Windows browser.
- **In-App Reconfigure & Apply:** Update your Control-Plane URL or host secret directly from the setup screen and re-run Doctor without restarting.

### Prerequisites
- Windows 10/11 (64-bit) with **WSL2 (Ubuntu)** initialized
- **Docker Desktop for Windows** running with WSL2 Ubuntu integration enabled
- **NVIDIA Windows Driver** (for GPU hosts)

### Download & Verification

| File | Size | SHA-256 |
| :--- | :--- | :--- |
| `GPUCloudHost_1.0.0_x64_en-US.msi` | `3.84 MiB` | `62C444792DF553045775B0345EBB8E3AE3451E08006163F66353DFC6F2FBB544` |

Verify in PowerShell before running:
```powershell
(Get-FileHash .\GPUCloudHost_1.0.0_x64_en-US.msi -Algorithm SHA256).Hash -eq "62C444792DF553045775B0345EBB8E3AE3451E08006163F66353DFC6F2FBB544"
```

> **Windows SmartScreen:** This build is unsigned. After confirming the checksum returns `True`, click **More info -> Run anyway** if SmartScreen prompts.
