
Currently the plugin is only supported on windows, due to the [cppzmq]() dependency.

For use in projects the `Python Editor Script Plugin` is required (Per Project).

To enable the plugin dependency:
1. Open your Project, and choose **Edit > Plugins** from the main menu.
2. In the **Plugins** window, go to the **scripting** section.
3. Find the **Python Editor Script Plugin** in the right-hand panel, and check its **Enabled** box.
4. Then restart the editor.

For further details see [Scripting the unreal editor using python](https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python).

<details>
<summary>

# Precompiled Installation (Blueprint and C++ Projects)
</summary>

Get the [latest release](https://github.com/F-Dudley/OpenAccessibility/releases) of the precompiled plugin compatible with your target unreal version.

## Engine Install

You have to extract the downloaded release in your Unreal Engine 5 `Plugins/Marketplace` folder.\
Example: `C:\Program Files\Epic Games\UE_5.3\Engine\Plugins\Marketplace`

## Per Project Install

You have to extract the downloaded plugin release in the `Plugins` folder of your project. \
Example: `C:\Path\To\Your\Projects\Root\Plugins`

</details>

<details>
<summary>

# Installing the plugin source (C++ Projects only)
</summary>

Clone or download the plugin source into your projects `Plugins` folder.\
Install Visual Studio with the "C++ for Video Games Development" modules.\
Regenerate the projects solution file (right click on the `.uproject` and choose `Generate Visual Studio project files`).\
Open the Solution in Visual Studio and build it (`F5` by default).

</details>