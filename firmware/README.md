# Original firmware import

The recovered STM32CubeIDE archive was inspected and a cleaned import package prepared. It retains original source/configuration bytes and excludes generated Debug/Release outputs, local .metadata, and the machine-specific debug launch file.

Import the extracted `firmware/project_embed/` directory here, preserving the original structure, hidden project files, Drivers and license notices. The cleaned package contains 99 files. The source package is not yet committed by this documentation update.

Open the imported project using STM32CubeIDE's Existing Projects into Workspace import wizard. Confirm dependencies and compile locally before flashing. No independent build verification has been performed.
