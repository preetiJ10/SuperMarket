# SuperMarket Billing System - MSI Installer

This repository contains the WiX MSI installer project for the **SuperMarket Billing System**, a simple C++ console-based supermarket billing application.

---

## 📂 Project Structure

- `Product.wxs` – WiX source file defining the MSI installer.
- `SuperMarketInstaller.wixproj` – WiX project file for building the installer.
- `bin/` – Build output folder (MSI installer and logs). **Not included in GitHub via .gitignore.**
- `obj/` – Temporary object files used by the build process. **Not included in GitHub via .gitignore.**

---

## ⚙️ Prerequisites

To build the installer locally, you need:

- **Windows OS**  
- **Visual Studio** with **WiX Toolset Extension** installed  
- The compiled **SuperMarket Billing System `.exe`** from the C++ project (this installer expects the `.exe` path to match the one defined in `Product.wxs`).

---

## 🛠 Build Instructions

1. Open **Visual Studio** and load `SuperMarketInstaller.sln`.
2. Make sure the **SuperMarket Billing System `.exe`** exists in the path specified in `Product.wxs`.
3. Build the project (**Build → Rebuild Solution**).
4. The resulting `.msi` file will be generated in `bin\Debug\` or `bin\Release\`.

---

## 💻 Installation

1. Run the generated `.msi` file.
2. The program will be installed to:
