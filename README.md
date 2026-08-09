# Altium Component Libraries & Device Sheets

This repository contains compiled integrated libraries, source library packages, and reusable device sheet symbols for PCB design in Altium Designer.

---

## Folder Structure

* **`2-Compiled Libraries/`**: Contains ready-to-use compiled Integrated Libraries (`.IntLib`). These contain both schematic symbols and PCB footprints bundled together.
* **`3-Source Library Packages/`**: Contains raw source files including schematic libraries (`.SchLib`), PCB footprint libraries (`.PcbLib`), and associated 3D models (`.step`). *Note: You do not strictly need these for standard PCB design, as all components are already compiled into the integrated libraries in folder `2-Compiled Libraries`.*
* **`5-Device Sheets/`**: Contains reusable modular schematic device sheet symbols.

---

## How to Set Up and Use

### 1. Installing Compiled Integrated Libraries (`.IntLib`)

To make components from **`2-Compiled Libraries`** available in your Altium workspace:

1. Open Altium Designer and locate the **Components** panel on the right.
2. Click the top-right menu icon (three horizontal lines) and select **Libraries Preferences...**

   ![Libraries Preferences Location](/Images/Components.png)

3. In the **Libraries Preferences** window, navigate to the **Installed** tab.
4. At the bottom, click **Install...** and browse to the location where you cloned this repository.
5. Update the **Library Path Relative To:** field at the bottom to point directly to your local `2-Compiled Libraries` folder path.

   ![Installed Libraries Configuration](/Images/LibrariesPreferences.png)

   > **Note:** Make sure to change the path to match your local clone directory (e.g., `C:\path\to\your\cloned-repo\2-Compiled Libraries`).

---

### 2. Using Reusable Device Sheets (`5-Device Sheets`)

To place modular, pre-designed schematic blocks from **`5-Device Sheets`**:

1. Open your Schematic Document (`.SchDoc`) in Altium.
2. Go to the top menu and select **Place** $\rightarrow$ **Device Sheet Symbol**.

   ![Place Device Sheet Symbol](/Images/DeviceSheetSymbol.png)

3. Browse to the **`5-Device Sheets`** directory in your cloned repository and select the desired sheet symbol.