# COCELO URDF Exporter

**A SOLIDWORKS Add-in for turning CAD designs into URDF robot models.**

`v2.1.4` · `Windows x64` · `English / Korean`

Assign Parts and Assemblies to Links, review Joints, Axes, Mass and Inertia, then export URDF and Mesh files. Based on the open-source SOLIDWORKS URDF Exporter, this version improves configuration recovery, physical property calculations, STL save validation and usability.

[Download the 2.1.4 installer](https://github.com/jaykorea/solidworks-advanced-urdf-exporter/raw/refs/heads/main/COCELO_URDF_Setup.exe) · [SHA-256](COCELO_URDF_Setup.exe.sha256)

## What changed in 2.1.4

- Suppressed children of a selected Subassembly stay suppressed and no longer block Mass and Inertia calculations.
- Loaded hidden components still contribute to Mass. If a hidden component is unloaded or its status cannot be verified, the exporter stops to avoid partial results.
- If a component assigned directly to a Link is suppressed, review the Link selection before exporting.

## Features

| Feature | Description |
|---|---|
| Link / Joint configuration | Assign CAD Parts and Subassemblies; define Parent / Child relationships |
| Axis / Coordinate System | Use XYZ starts at local +Z, editable in Preview; automatic inference from supported CAD DOFs or a unique active Concentric Mate Axis |
| Mass / Inertia | Respect CAD Mass overrides, exclude suppressed children and review Center of Mass and Inertia |
| CSV configuration | Save and load Link structures and parameters; merge values into an existing configuration |
| Preview | Edit Joint and Link properties; inspect unassigned Parts and their Mass |
| URDF / Mesh export | Export URDF alone or with Meshes; validate STL save results |
| Resource paths | Choose `package://...` or relative `../meshes/...` paths |
| Localized guide | Choose English or Korean during setup; use the application and offline guide in the same language |

After creating a new Link structure from CSV, assign CAD Parts manually. Robotics terms such as Inertia, Joint and Axis remain in English in the Korean UI.

## Supported environment

| Item | Requirement / status |
|---|---|
| Operating system | Windows x64 |
| SOLIDWORKS | Installer targets **2025 or later** |
| Runtime-verified version | **SOLIDWORKS 2025 SP5** |
| Runtime | .NET Framework 4.8 or later |
| Installation | Administrator permission for Add-in registration |

SOLIDWORKS 2026 and later require separate runtime validation. If CAD cannot identify a supported DOF, an explicit Joint Type and a unique active Parent-Child Concentric Mate can supply the Axis for top-level components.

## Install and use

To verify your download, run the following command in PowerShell from the download folder and compare the result with the [published SHA-256](COCELO_URDF_Setup.exe.sha256).

```powershell
Get-FileHash .\COCELO_URDF_Setup.exe -Algorithm SHA256
```

1. Close SOLIDWORKS and run **COCELO_URDF_Setup.exe**.
2. Choose **English / Korean** and confirm the SOLIDWORKS installation folder.
3. Enable **Tools → Add-Ins → COCELO URDF Exporter**.
4. Open a Part or Assembly and select **Tools → COCELO URDF Export...**.
5. Configure Links and Joints, then select **Preview and Export...** to review and export.

Close SOLIDWORKS before updating, switching languages or uninstalling.

## User guide

Open the guide at the end of setup or through **COCELO URDF Exporter → Setup and user guide** in the Start menu. The guide follows your installation language and includes search, code copying, dark/light themes and print/PDF support.

Logs and Mass reports are stored in `%USERPROFILE%\cocelo_urdf_logs`.

## License

Based on the MIT-licensed [ros/solidworks_urdf_exporter](https://github.com/ros/solidworks_urdf_exporter). The installer includes the original copyright and license in `LICENSE` and dependency notices in `THIRD_PARTY_NOTICES.md`.
