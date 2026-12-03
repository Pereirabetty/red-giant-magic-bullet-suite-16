<h1 align="center">Red Giant Magic Bullet Suite 16 - Color Grading and Finishing Plugins on Windows 10/11</h1>

<p align="center"><i>Magic Bullet Suite is a collection of color correction, finishing, and image cleanup plugins from Red Giant that run inside popular video editing and compositing hosts on Windows. It is used by editors, colorists, and motion graphics artists who want film-style looks, skin retouching, and noise reduction without leaving their timeline.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Red Giant Magic Bullet Suite 16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://pereirabetty.github.io/red-giant-magic-bullet-suite-16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Red Giant Magic Bullet Suite 16

Red Giant Magic Bullet Suite 16 is a bundle of GPU-accelerated video plugins for non-linear editors and compositors, published by Maxon (which acquired Red Giant), and it is distinguished from single-purpose color tools by combining color grading, denoising, skin smoothing, and a preset browser in one installable set. The suite covers the whole finishing stage rather than just one step of it, so a project does not need several unrelated vendors to reach a finished look.

The plugins were built for host applications such as Adobe Premiere Pro, After Effects, DaVinci Resolve, and Vegas Pro on Windows 10 and 11, and they operate on common footage formats like H.264, ProRes, R3D, and image sequences. On a typical editing machine the suite sits alongside the host editor rather than replacing it: you launch your editor, apply a Magic Bullet effect from the effects panel, and the result renders in the timeline with the same preview and export behavior as any other native plugin.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 20H2 or later) | Windows 11 64-bit |
| CPU | Intel or AMD quad-core, 2.4 GHz | 8-core or higher, 3.0 GHz+ |
| RAM | 8 GB | 16 GB or more |
| GPU | 2 GB VRAM, OpenGL 2.0 support | 4 GB+ VRAM, dedicated GPU |
| Storage | 4 GB free disk space | SSD with 10 GB free for cache |
| Host application | One supported 64-bit host (Premiere Pro, After Effects, Resolve, or Vegas Pro) | Latest version of the host with GPU acceleration enabled |

## What It Does

* Grades footage with the Mojo look engine, applying film-style color treatments and tint adjustments directly on the timeline.
* Removes digital noise and grain with Denoiser II while preserving fine detail in shadows and midtones.
* Smooths skin tones and reduces blemishes with Cosmo, targeting faces without softening the rest of the frame.
* Browsers and applies preset looks from the Looks preset library, letting editors preview hundreds of color styles in a grid.
* Adds optical glow, lens flares, and light leaks through the suite's finishing effects for compositing work.
* Renders effects on the GPU inside the host application so previews stay responsive during grading sessions.

## Why It's Useful

If you shoot in mixed lighting, the raw footage often looks flat and slightly green, and fixing that shot by shot in a built-in color panel takes hours. Magic Bullet's Mojo and Looks tools give you a starting grade in a couple of clicks, and you can then refine it, which turns a full day of correction into an afternoon.

Noise is the other common problem. Footage from smaller sensors or high ISO settings carries visible grain that becomes worse after compression for delivery. Denoiser II handles that step inside the editor, so you do not have to round-trip clips to a separate application just to clean them up.

Skin retouching is usually where editors lose the most time, because nudging blemishes frame by frame is tedious. Cosmo applies consistent skin smoothing across a clip, which keeps interviews and beauty footage looking natural while you focus on the grade itself.

## Getting Started

1. Download the Magic Bullet Suite 16 installer from the Red Giant or Maxon account page and run it on the Windows machine where your editor is installed.
2. Close your host application before installation, then reopen it after setup finishes so the plugins register.
3. Open your editor's effects panel and confirm the Magic Bullet folder appears in the list of available effects.
4. Drop a test clip onto the timeline and apply Mojo from the effect browser to see the look controls.
5. Open the Looks preset browser, pick a style, and adjust the intensity slider to confirm the grade renders correctly on export.

## Common Tasks

**Apply a film look to a clip.** Select the clip on the timeline, open the effects panel, and choose Magic Bullet Looks. Pick a preset from the browser and use the intensity slider to dial it back before rendering.

**Clean up noisy interview footage.** Drag Denoiser II onto the clip and set the noise profile to match the shot, then compare frames at 100 percent zoom. The effect runs in real time on a supported GPU.

**Smooth skin in a close-up.** Apply Cosmo to the clip and enable the skin tone mask so only faces are affected. Adjust the smoothing amount until blemishes fade without losing texture.

**Save a custom grade as a preset.** Once a Looks setup is tuned, save it from the preset menu so it can be reused across other clips in the project. Presets travel with the project file for the rest of the edit.

## FAQ

### Does Magic Bullet Suite 16 work inside DaVinci Resolve on Windows?
Yes. The suite supports Resolve on Windows 10 and 11 as a host, alongside Premiere Pro, After Effects, and Vegas Pro, so effects appear in Resolve's OpenFX or effect panel depending on the plugin.

### Can I install Magic Bullet Suite 16 on more than one Windows computer?
The license typically covers activation on two machines per user, which allows an editing desktop and a laptop. You can deactivate an old machine from your Maxon account if you move to a new one.

### Does Denoiser II slow down timeline playback?
Denoiser II uses GPU acceleration, so playback stays workable on a supported graphics card with enough VRAM. On integrated graphics or older GPUs you may need to render previews before playback is smooth.

### Are the Looks presets compatible with older Magic Bullet versions?
Presets saved in Magic Bullet Suite 16 generally open in later versions of the same suite. Presets from much older releases may need to be re-saved before they appear correctly in the browser.

## Notes

Magic Bullet, Mojo, Denoiser, Cosmo, and Looks are trademarks of Red Giant, a Maxon company. Windows is a trademark of Microsoft Corporation. Host application compatibility and licensing terms are set by the vendor and may change between releases.