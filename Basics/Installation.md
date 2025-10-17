```
DISCLAIMER: CURRENTLY ONLY SUPPORTED ON THE WINDOWS PLATFORM
```

## Requirements

### Compatible Unreal Version
- Unreal 5.3
- Unreal 5.4
- Unreal 5.5

All versions of Unreal Engine 5 can be downloaded through the [Epic Games Launcher](https://www.unrealengine.com/en-US/download).


### Python Editor Script Plugin

To enable the `Python Editor Script Plugin` dependency:
1. Open your Project, and choose **Edit > Plugins** from the main menu.
2. In the **Plugins** window, go to the **scripting** section.
3. Find the **Python Editor Script Plugin** in the right-hand panel, and check its **Enabled** box.
4. Then restart the editor.

For further details see [Scripting the unreal editor using python](https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python).
*(This plugin must be enabled on a per project basis)*

### GPU Support
```
DISCLAIMER: Hardware Acceleration is only available through CUDA / NVIDIA GPUs
```

#### NVIDIA
Transcription execution can be performed through the use of [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads).

With the following CUDA Library Requirements:
- [cuBLAS for CUDA 12](https://developer.nvidia.com/cublas)
- [cuDNN 8 for CUDA 12](https://developer.nvidia.com/cudnn)

## Plugin Installation

<details>
<summary>

# Precompiled Installation (Blueprint and C++ Projects)
</summary>

Get the [latest release](https://github.com/BCU-HCI/Accession/releases) of the precompiled plugin compatible with your target unreal version.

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

## Launching the Plugin

Once installed, upon launching the plugin for the first time, users will be prompted with an in-engine installation. This can take up to 10 minutes depending on network speeds. However, once the process is finished and in-engine dependencies installed the installation is complete.

Relaunching the editor once complete is recommened, to verify installation was successful. 