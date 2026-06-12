# 📸 Foldra – Quick Overview

**Foldra** is a lightweight macOS menu bar app that automatically keeps your Desktop and Downloads folder clean. It works quietly in the background, sorting new files the moment they appear.

### Key Features
* **🔒 100% Local & Private:** All processes—including text recognition (OCR) and file analysis—run entirely locally on your Mac. **No data** is ever uploaded to external servers.
* **Real-Time Sorting:** Instantly monitors your folders and organizes images, PDFs, and Word documents as soon as they arrive.
* **On-Device OCR:** Automatically reads text from screenshots and documents locally on your Mac via Apple's built-in On-Device AI to categorize them accurately.
* **Custom Rules:** Easily create filters in the dashboard based on file types or keywords to target specific folders.
* **Smart Auto-Mode:** If no custom rule matches, Foldra auto-sorts files into smart categories like *Coding*, *Finance*, *Communication*, or *General*.
* **Smart Image Compression:** Converts heavy default macOS PNG screenshots into high-efficiency JPEGs, saving up to 80% disk space.
* **Hybrid Clipboard:** Screenshots are immediately synced to your clipboard. Pressing `Cmd + V` works perfectly in Finder (as a file) and inside apps like Slack or WhatsApp (as a direct image).

### Pro Features
* **Word-to-PDF Conversion:** Automatically converts incoming `.docx` files into clean PDFs in the background.
* **⚡ Ghost-Mode:** Intercepts screenshots, copies them to your clipboard, and **deletes them instantly** from your disk. Foldra safely caches them in a hidden temporary folder for 60 seconds so you can paste them anywhere, then vaporizes them completely.

### ⚠️ Important Setup Note
* **If opening the app does not work do this:** xattr -cr /.... drag and drop the app into the terminal
* **LibreOffice Required:** For perfect Word-to-PDF conversion (High-Fidelity), the app utilizes LibreOffice in the background. Simply download the free macOS version (Intel or Apple Silicon) and drop it into your Applications folder. If LibreOffice is missing, the app automatically switches to a simpler macOS-native fallback system.
