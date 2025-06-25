# 🛠️ Troubleshooting FFE

Ran into a problem with FFE? Don’t worry — most issues have simple solutions. Below is a list of common problems and how to fix them.

> ⚠️ Support may be limited at this time, I apologize for the inconvenience. 

## ❌ “Key File Not Found” Error

**Cause:**  
FFE couldn’t find your `main_key.key` file in the current install directory.

**Fix:**

- Make sure `main_key.key` is in the **root** of your installation folder.

C:\Users[YourUsername]\AppData\Local\Programs\FFE [Version Number]

- If you just reinstalled or updated FFE, follow the [Key Transfer Guide](link-to-key-guide) to move your key file over.

## ❌ Nothing Happens After Selecting “Encrypt” or “Decrypt”

**Cause:**  
This usually means no file was selected or the path input was invalid.

**Fix:**

- Make sure you selected a file using the popup file window (don’t cancel it).
- If typing the file path manually, double-check it’s valid and includes the full filename and extension (e.g., `C:\Users\Me\Documents\MyFile.txt`).

## ❌ Encrypted File Not Showing Up

**Cause:**  
FFE may not have permission to write to the selected directory, or the encryption process failed silently.

**Fix:**

- Try encrypting a file from a simpler location like your Desktop or Downloads folder.
- Make sure the output file isn’t being blocked by antivirus or security software.
- Check that you have enough disk space (FFE needs at least ~55 MB).

## ❌ “This App Can’t Run on Your PC”

**Cause:**  
You're trying to run FFE on an unsupported system or missing dependencies.

**Fix:**

- Make sure you’re on **Windows 7 or newer (x86/x64)**.
- Ensure **Microsoft Visual C++ 2015 Redistributable (14.0.23026)** is installed:
[Download it here](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

## 🐛 Using a Beta and It’s Broken?

Beta builds can be buggy or unstable — that’s the point. If you're using a beta version:

- Check the [FFE-Development GitHub](https://github.com/AVXAdvanced/FFE-Development) for known issues.
- Only use beta builds with **non-important files**.
- Report any bugs by opening a GitHub issue — include your FFE version and a short description of what happened.

## Still Stuck?

FFE is a solo dev project and support is limited. If nothing above works, feel free to open an issue on GitHub — I’ll try to get back when I can.

Thanks for using FFE, and hang in there — most problems are easier to fix than they seem. 💪
