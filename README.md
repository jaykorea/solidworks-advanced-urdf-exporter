# COCELO URDF Exporter

**A SOLIDWORKS Add-in for turning CAD designs into URDF robot models.**

`v2.1.2` · `Windows x64` · `English / Korean`

Assign Parts and Assemblies to Links, review Joints, Axes, Mass and Inertia, then export URDF and Mesh files. Based on the open-source SOLIDWORKS URDF Exporter, this version improves configuration recovery, physical property calculations, STL save validation and usability.

## Features

| Feature | Description |
|---|---|
| Link / Joint configuration | Assign CAD Parts and Subassemblies; define Parent / Child relationships |
| Axis / Coordinate System | CAD references or numeric XYZ in the Joint frame; supported DOF inference and automatic Origin +Z alignment |
| Mass / Inertia | Read CAD Mass overrides; calculate and review Center of Mass and Inertia |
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

SOLIDWORKS 2026 and later require separate runtime validation. Automatic Joint inference is available when CAD returns supported DOFs.

## Install and use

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

Based on the MIT-licensed [ros/solidworks_urdf_exporter](https://github.com/ros/solidworks_urdf_exporter). Original copyright and license notices are retained in [LICENSE](LICENSE); dependency notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
