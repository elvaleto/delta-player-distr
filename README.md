<div align="center">

# Delta Player

**Frame generation. RTX video enhancement. Moments worth saving.**

Video player for high-refresh displays, HDR films and a more visual way to navigate your videos.

[![Download Windows](https://img.shields.io/badge/Download-Windows-8bd5ca?style=for-the-badge)](https://github.com/elvaleto/delta-player-distr/releases/latest) [![All releases](https://img.shields.io/badge/All-releases-30363d?style=for-the-badge)](https://github.com/elvaleto/delta-player-distr/releases) [![Changelog](https://img.shields.io/badge/Changelog-Release%20History-3b82f6?style=for-the-badge)](CHANGELOG.md)

![Windows 11 x64](https://img.shields.io/badge/Windows%2011-x64-3878c7?style=flat-square) ![NVIDIA RTX](https://img.shields.io/badge/NVIDIA-RTX-76b900?style=flat-square&logo=nvidia&logoColor=white) ![RIFE](https://img.shields.io/badge/Interpolation-RIFE%20%2F%20Micro%20Riffe-a78bfa?style=flat-square) ![Renderers](https://img.shields.io/badge/Direct3D%2012-Vulkan-64748b?style=flat-square)

</div>

1. **Frame interpolation with NVIDIA VideoFX Frame Generation + scene-cut detection.**
   - Works on all NVIDIA RTX GPUs.
   - For AMD/Intel and weaker GPUs, **RIFE** and an ultra-lightweight shader neural network (**Micro Riffe**) are included - not on par with NVIDIA, of course, but they work everywhere.
2. **3D audio:** software-decodes **Dolby Atmos, DTS:X, MPEG-H**, and more directly on the PC with no receiver, converting them to binaural audio for regular headphones (**SOFA HRTF** support) or 3D audio for stereo speakers (experimental).
   - Built-in **3D visualizer** and **audio simulator** for testing and tuning speakers.
3. **Full display sync and VRR:** optionally set a minimum FPS (the player multiplies frames) so 24 fps video does not flicker or drop out of VRR.
4. **HDR and Dolby Vision:** dynamic tone mapping (**DTM**) matched to your display's brightness, full **Dolby Vision** (including **Profile 7 FEL**) over HDR10/scRGB, plus **HDR boost** - movies are often only 300-400 nits, and the player can pull out bright highlights to match your monitor's capabilities.
5. **Custom C++ and DirectX 12 engine** (plus a separate **Vulkan** build), multithreaded, with no heavy frameworks. Instant launch, fast seeking and timeline thumbnails, and GPU-drawn HUD and overlays (vectors and shaders).
6. **Handy extras:** auto-discovery of subtitles and audio tracks in subfolders, **Ambilight**, automatic black-bar cropping, timeline marks, and simultaneous audio output to multiple devices.

<table>
<tr>
<td colspan="2" valign="top">
<strong>Playback HUD</strong><br><br>
<a href="assets/hud.webp"><img src="assets/hud.webp" alt="Playback HUD: Dolby Vision color path, tone mapping, audio layout and timeline previews with chapters and marks" width="100%"></a>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<strong>3D audio simulator &amp; visualizer</strong><br><br>
<a href="assets/audio_simulator.jpg"><img src="assets/audio_simulator.jpg" alt="3D audio simulator and spatial visualizer: speaker layout radar, moving 3D object controls, binaural and transaural XTC modes, and live 3D sound field" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Frame generation controls</strong><br><br>
<a href="assets/settings.webp"><img src="assets/settings.webp" alt="Interpolation settings: RIFE on NVIDIA TensorRT CiG, frame-rate targets, multiplier and generation resolution" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>Pipeline diagnostics</strong><br><br>
<a href="assets/osd.webp"><img src="assets/osd.webp" alt="Render pipeline diagnostics: GPU shader fusion, Dolby Vision RPU tonemapping, ICC 3D LUT, optical flow scene detection and NVIDIA VFG" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Track routing & dual audio</strong><br><br>
<a href="assets/tracks.webp"><img src="assets/tracks.webp" alt="Audio track selection: primary and secondary track routing, dual audio outputs, stream formats and bitrates" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>Media information</strong><br><br>
<a href="assets/media-info.webp"><img src="assets/media-info.webp" alt="Media information panel: searchable stream details, Dolby Vision Profile 7 metadata, mastering display colorimetry and D3D12VA decoder" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Marks</strong><br><br>
<a href="assets/marks.webp"><img src="assets/marks.webp" alt="Marks: scene thumbnails grouped by video, with comments, timestamps and search" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>Watch history</strong><br><br>
<a href="assets/history.webp"><img src="assets/history.webp" alt="Watch history: video thumbnails, saved positions, progress bars and session dates" width="100%"></a>
</td>
</tr>
</table>

**Around the film:** Blu-ray ISO, Java menus & 3D MVC · M3U/M3U8 playlists · optional gamepad controls · searchable panels.

**Try it:** extract the **whole ZIP**, run `delta-player.exe` or the separate `delta-player-vulkan.exe`, and drop in a video. **F2** → settings; **F1** → controls. Portable data stays beside the app when `portable.ini` is present.

<details>
<summary>Compatibility</summary>

Windows 11 x64. Direct3D 12 requires Feature Level 12_1 / Shader Model 6.6; Vulkan is a separate executable. Features depend on the GPU, driver and display. Native NVIDIA VFG targets GeForce RTX 40/50, while RTX 20/30 uses an experimental compatibility layer; other interpolation methods have their own requirements. VRR depends on display and driver configuration. AMD and older GPU coverage remains limited.

</details>

## Delta Player features

### Architecture and render pipeline

```mermaid
flowchart LR
    A["<b>File / Source</b><br/>File, Blu-ray, URL"] --> B["<b>FFmpeg Engine</b><br/>Demux & Decode<br/>D3D12VA / CUDA / CPU"]
    B -->|Video Frames| C["<b>GPU Processing</b><br/>Color / HDR / Dolby Vision<br/>Frame Gen (VFG / RIFE)<br/>VSR, TrueHDR, Crop, Ambilight"]
    C -->|Finished Canvas| D["<b>D3D12 / Vulkan Swapchain</b><br/>Video + HUD / OSD Composition<br/>Presenter Pacing (VRR Flip)"]
    D --> E["<b>Display / Screen</b><br/>VRR / G-Sync & HDR Output"]

    B -.->|Audio PCM| F["<b>Audio Engine</b><br/>WASAPI / Main + N<br/>3D Audio & HRTF"]
    F -.-> G["<b>Audio Output</b><br/>Speakers / Headphones"]
```

- **File / Source**: Media file, Blu-ray ISO / BDMV folder, or network stream.
- **FFmpeg (Demux & Decode)**: Container demuxing and hardware (D3D12VA / CUDA) or CPU video decoding, audio decoding, and subtitle extraction.
- **GPU Processing**: Color conversions, Dolby Vision Profile 7 FEL reconstruction, HDR / Dolby Vision dynamic tone mapping (Spline, HDR boost, BT.2390), neural frame generation (NVIDIA VFG / RIFE), upscaling (VSR, TrueHDR), black-bar cropping, and Ambilight.
- **D3D12 / Vulkan Swapchain**: Video canvas composition with vector HUD/OSD and subtitles; Presenter pacing synchronized with display refresh rate (VRR flip model).
- **Display & Audio**: Tear-free playback on VRR/G-Sync and HDR displays alongside a Main WASAPI output and up to seven additional devices with 3D spatial processing.

### Video frame interpolation and refresh rate

- **Neural frame generation.** Choose NVIDIA Video Frame Generation (VFG), RIFE, or the lightweight Micro Riffe compute shader. Native VFG targets GeForce RTX 40/50 GPUs, with experimental compatibility support for RTX 20/30. RIFE runs through TensorRT on compatible NVIDIA GPUs. The Direct3D 12 build also offers DirectML and TensorRT with CUDA in Graphics (CiG).
- **Frame rate and scene cuts.** Target your display's refresh rate, a fixed frame rate, or a multiple of the source frame rate. Adjust the resolution used for generation to suit your GPU. Scene-cut detection can skip interpolation at cuts to avoid blending adjacent shots.
- **VRR and fixed-refresh playback.** Frame pacing supports variable refresh rate (VRR) on compatible displays. Configurable frame repeats let you target a minimum presentation rate or the highest multiple that fits the display refresh rate.

### HDR, Dolby Vision, and picture controls

- **HDR playback, Dolby Vision Profile 7 FEL & HDR boost.** Play HDR10, HLG, and Dolby Vision video—including full 12-bit Profile 7 FEL reconstruction and RPU dynamic metadata and display trims—with HDR10 or scRGB output. Adapt HDR to SDR or HDR displays with default Spline or BT.2390 tone mapping, optionally expand SDR (when TrueHDR is off) and low-peak HDR highlights up to the display peak with **Spline + HDR boost**, and let automatic output selection pick the right precision (`RGB10A2` / `RGBA16F` scRGB, including wide-gamut Cinema XYZ).
- **RTX Video Super Resolution and TrueHDR.** On compatible NVIDIA GPUs, RTX VSR can upscale video or apply denoise and deblur modes at source size. RTX Video HDR (TrueHDR) converts SDR video for an HDR display.
- **Ultrawide and image processing.** Automatic black-bar cropping adapts to changing aspect ratios. Ambilight adds a picture-matched glow around the video in the player. Picture controls include zoom, adaptive or bob deinterlacing, debanding, scaling filters, and ICC profiles for SDR.

### File formats, hardware decoding, and online playback

- **Local video, discs, and growing files.** Open MKV (Matroska), MP4, WebM, MOV, and MPEG transport streams (including H.264/AVC, H.265/HEVC, VP9, and AV1), play audio files such as FLAC, WAV, and MP3, view WebP media, or open Blu-ray ISO images, BDMV folders, MPLS playlists, and 3D MVC stereo sources with optional BD-J Java menus. Actively downloading or growing local files can be opened and played immediately, with keyframe-aligned seeking for unindexed MPEG-TS/PS streams.
- **GPU video decoding & Cinema JPEG 2000.** The portable Windows 11 x64 ZIP includes separate Direct3D 12 and Vulkan executables. Features GPU-accelerated decoding for DCI 2K / 4K 12-bit Cinema JPEG 2000 (`mjp2` / `xyz12le`) streams: **NVIDIA nvJPEG2000** (CUDA / zero-copy Direct3D 12 CUDA in Graphics) on NVIDIA GeForce, and **libgail (Vulkan Compute)** for AMD Radeon and Intel GPUs. Automatic decoding also checks codec profiles and hardware capabilities for standard D3D12 Video Acceleration (D3D12VA) or Vulkan Video, falling back gracefully to FFmpeg software decoding when needed.
- **Video on demand.** Open direct HTTP or HTTPS media links. The bundled YouTube resolver targets on-demand videos and can expose multiple qualities, separate audio and video streams, and storyboard previews where available. The player supports HTTP and SOCKS5 proxies and external providers through the Source API.

### Audio output and subtitles

- **3D audio, multi-device output, and speaker simulator.** Software-decode **Dolby Atmos** (TrueHD and E-AC-3 JOC), **DTS:X**, **Auro-3D**, and **MPEG-H** directly on the PC without an external receiver. Render spatial audio to regular stereo headphones with **Delta Binaural** or **Steam Audio** (using built-in or custom **SOFA HRTF** profiles), to stereo loudspeakers with experimental **Delta Transaural (XTC)** crosstalk cancellation, or via **Windows Spatial Audio**. Route the same track or different tracks to a Main WASAPI output and up to seven additional devices with independent per-device profiles, volume, and processing. Compatible single-output HDMI setups can pass through AC-3, E-AC-3, TrueHD, and DTS/DTS-HD/DTS:X bitstreams. Includes a built-in **3D visualizer** and **audio simulator** for testing and tuning speakers and headphones.
- **External tracks and dual subtitles.** Discover matching audio and subtitle files in subfolders and select tracks by preferred language. Display primary and additional subtitles together, with settings for placement, styling, and timing. Formats include SRT, ASS and SSA text subtitles and embedded PGS and VobSub bitmap subtitles.
- **Speed and sync.** Change playback speed from 0.1× to 3.0× with pitch preservation for PCM audio. Adjust audio and subtitle timing offsets while watching.

### Timeline, bookmarks, and playback controls

- **Timeline navigation & seek feedback.** Preview thumbnails on hover, jump to chapters, scrub through keyframes, and step forward or backward frame by frame, including generated frames. Choose how hotkey or gamepad seeks appear on screen (off, compact bottom-left time clock, or temporary timeline reveal) and copy the underlying source frame to the Windows clipboard at original resolution.
- **Marks and watch history.** Bookmark scenes with timestamps, thumbnails, and comments; search marks by file or comment and jump straight to the saved scene. The searchable watch history saves thumbnails and resume positions for local and network-share videos, with an **Ignored folders** list to exclude chosen directories.
- **Playlists & drag-and-drop.** Open multiple files or `.m3u`/`.m3u8` playlists (local, network, and HTTP/HTTPS with `#EXTINF` titles), or browse videos and `.webp` media in the current folder. Drag audio files onto an open video to either replace playback or add an external audio track, or drop subtitle files to load them right away. Choose whether playback advances, repeats, or stops at the end.
- **Controls, interface & diagnostics.** Customize HUD themes, keyboard shortcuts (including media keys for playlist navigation), mouse gestures, and optional gamepad bindings (off by default, with single-button or 2-button chords and optional background mode). Configure startup window sizing including fullscreen, inspect controls in the interactive **F1** help overlay, search **F2** settings in English or Russian across separate profiles, and view codec, color, tone-mapping, frame-rate, and audio routing details in the technical OSD and **F3** Media Information panel.
