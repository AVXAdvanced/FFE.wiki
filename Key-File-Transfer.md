# 🔑 Key File Transfer Guide (After Updating or Reinstalling FFE)

Whenever you **reinstall or update FFE**, your key files don’t carry over automatically. But don’t worry — transferring them is quick and easy. Just follow the steps below to keep everything working smoothly.

## 📥 Step 1: Install the New Version

Install the new version of FFE like you normally would. By default, the installation folder is:

C:\Users[YourUsername]\AppData\Local\Programs\FFE [Version Number]

> ⚠️ **IMPORTANT:** Don’t launch FFE yet — we still need to copy your key files over.

## 📁 Step 2: Find Your Old FFE Folder

Navigate to the installation folder of your **previous version** of FFE.  
It should look similar to this:

C:\Users[YourUsername]\AppData\Local\Programs\FFE [Old Version Number]

## 📂 Step 3: Copy the Key File

Inside the old folder, locate and copy this file:

main_key.key

That’s your encryption key — keep it safe!

## 📤 Step 4: Move It to the New Folder

Now go to the **new installation folder** of FFE:

C:\Users[YourUsername]\AppData\Local\Programs\FFE [New Version Number]


Paste `main_key.key` directly into the **root of this folder**.

## ✅ Step 5: You’re Done!

Launch FFE — if everything’s in place, it should start without any issues.

> ❌ **Getting a "Key File Not Found" error?**  
> Double-check that `main_key.key` is in the **root** of your new FFE folder — not inside a subfolder!

With this method, you don’t have to generate or share a new key with your friends every time you update. Easy and secure. 👍





