# 🪟 Running the Installer on Windows

This page explains how to run the TidaLuna Installer on Windows.

> 💡 If you're looking for how to use the installer after launching it, see the [Quick Start guide](./Quick-Start).

---

## 📦 Step-by-Step Installation

1. Go to the [Releases page](https://github.com/jxnxsdev/TidaLuna-Installer/releases)

2. Download the file named:
   **`windows-x86_64.zip`**

   ![Download Release](images/github_compiled_download.png)

3. Extract the ZIP file
   Right-click → "Extract All..." or use a tool like 7-Zip.

4. Inside the extracted folder, you'll find the binary:
   `installer-windows.exe`

5. Run the installer by double-clicking it.

## ⚠️ Windows SmartScreen Warning

The first time you run the installer, you may see a Windows Defender SmartScreen warning.

Why does this Warning appear? Is the Installer unsafe? No, this warning is put in place by
Microsoft to warn against unsinged executables. Code signing is a way of making sure an executable
is made by the people who you think it is and not a 3rd party one sent to you by a malicious
actor.

Code signing costs hundrets of dollars a year and therefore is not financially feasable to do
for this installer.

### 🔷 What to do:

1. Click **"More info"**
   ![SmartScreen Warning](images/smartscreen.png)

2. Then click **"Run anyway"**
   ![SmartScreen More Info](images/smartscreen_more.png)

## ✅ What Happens Next

After running the installer:

- A browser window should automatically open to `http://localhost:3013`
- If it doesn't, open it manually in your browser
- You can now follow the [Quick Start guide](./Quick-Start) to install or uninstall TidaLuna
