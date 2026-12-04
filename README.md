# System Rack

[Download the Windows x64 preview](../../releases/tag/v0.1.0)

System Rack is a Windows x64 host for processing stereo audio through a chain of VST effects. It supports VST3 and compatible 64-bit legacy VST effects.

## Windows installer

[Download System Rack Setup 0.1.1](../../releases/tag/v0.1.1). VB-CABLE by VB-Audio is included and selected by default. Windows requests administrator permission during Setup. After installing VB-CABLE, restart Windows and follow the audio routing instructions below. VB-CABLE is donationware, and contributions are welcome. [VB-Audio](https://vb-audio.com/Cable/)

## Portable ZIP and audio routing

1. Extract the ZIP and open `System Rack.exe`. If Windows reports a missing Visual C++ DLL, install the [Microsoft Visual C++ Redistributable for x64](https://aka.ms/vc14/vc_redist.x64.exe).
2. To process Windows system audio, install a virtual audio cable such as [VB-CABLE](https://vb-audio.com/Cable/) separately. Set Windows playback to **CABLE Input**.
3. In **Settings → Audio devices**, select **CABLE Output** as the input and your headphones or speakers as the output. Use the same sample rate on both endpoints. Select another input here if using a hardware source instead.
4. Click **+** and select an installed effect. Add custom plug-in directories through **Settings → Add plugin or folder**. The shortcuts for Pro-Q 4, SComp, and SMax require the corresponding VST3 to be installed separately.

The ZIP contains the host and these instructions. Audio drivers and plug-ins are installed separately. The app supports separately configured **Headphones** and **Monitors** profiles, Monitor FX, and session restoration.

## Compatibility

This is an x64 build for Windows desktop. The automated self-test ran on Windows 10. Windows 11 is the target for this preview and has not yet been verified on a Windows 11 installation.
