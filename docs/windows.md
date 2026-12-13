The following are the steps to get this working on windows.

### 1. Enable WSL2

Open PowerShell as Administrator:

```powershell
wsl --install
wsl --set-default-version 2
```

### 2. Install Docker Desktop with the WSL2 backend

1. Install Docker Desktop: https://www.docker.com/products/docker-desktop/
2. Settings → General → check **"Use the WSL 2 based engine"**
3. In Docker Desktop settings → **Resources → WSL integration**, enable your WSL distribution (e.g., Ubuntu)

### 3. Install usbipd-win

```powershell
winget install usbipd
```

## Per-session: attach the MIRROR

After putting the device in download mode, do the following step in an admin powershell:
Find the device:

   ```powershell
   usbipd list
   ```

   The MIRROR should appear as an NXP serial downloader if you entered download mode correctly.
3. Attach it:

   ```powershell
   usbipd attach --wsl --busid <BUSID>
   ```


```bash

From there. pick back up in the standard README, just make sure to use a WSL terminal instead of powershell or your normal terminal.

## Additional resources

- [usbipd-win documentation](https://github.com/dorssel/usbipd-win)
- [WSL2 USB support](https://docs.microsoft.com/en-us/windows/wsl/connect-usb)
- [Docker Desktop WSL2 backend](https://docs.docker.com/desktop/windows/wsl/)
