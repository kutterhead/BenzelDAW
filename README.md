<div align="center">
  <img src="images/BenzelDAW.png" width="100" alt="BenzelDAW logo">
  <h1>BenzelDAW 2.0 · Basic</h1>
  <p><strong>From the first note to the final mix</strong></p>
  <p>Windows x64 &nbsp; · &nbsp; Audio &amp; MIDI &nbsp; · &nbsp; VST3 &nbsp; · &nbsp; Free edition</p>
  <p>
    <a href="https://github.com/kutterhead/BenzelDAW/releases/download/v2.0/BenzelDAW-2.0-Basic-Windows-x64.zip"><strong>Download BenzelDAW 2.0 Basic for Windows</strong></a>
    &nbsp; · &nbsp;
    <a href="https://github.com/kutterhead/BenzelDAW/releases">All releases</a>
  </p>
  <p>
    Optional AI extensions:
    <a href="https://github.com/kutterhead/BenzelDAW/releases/tag/benzbrain-v1.0"><strong>BenzBrain</strong></a>
    &nbsp; · &nbsp;
    <a href="https://github.com/kutterhead/Benzel-ACE-Step-Server"><strong>ACE-Step Server</strong></a>
  </p>
</div>

![Audio and MIDI tracks arranged on the BenzelDAW timeline](images/arreglo.png)

**BenzelDAW** is a digital audio workstation by **Benzel Label Studios**. Play a MIDI instrument using your computer keyboard, record a guitar part over it, and arrange the clips into a song. You can compose, record, and mix without enabling any AI services.

Expand your creative possibilities with optional AI extensions for music generation, stem separation, audio processing, MIDI generation, and more.

## Get started

1. Download the ZIP and **extract all files** to a folder you can write to. Keep the subfolders alongside `BenzelDAW.exe`.
2. Launch `BenzelDAW.exe` and select your audio device under **Adjusts → Audio**.
3. Select a MIDI track, load an instrument, and turn on **QWERTY MIDI** to play using your computer keyboard.
4. Enable **Draw pattern mode**, drag across an empty section of the track to create a clip, then double-click the clip to open it. Draw a few notes, press **Play**, and save your project with **Ctrl+S**.

The `resources` folder includes user manuals in English and Spanish.

## Compose and edit

![Editing notes and modulation curves in the Piano Roll](images/piano.png)

- **Piano Roll** — Adjust note length and velocity, quantize performances, and edit modulation curves for compatible instruments.
- **Audio** — Record takes, split clips, and automate volume and pan for each clip.
- **Instruments** — Shape sounds with FT-Sampler, stack instruments with Layer Instrument, or load your own VST3 plugins.
- **Projects** — Save your session as a `.bzl` file or export a ZIP containing the project and its media.

## Mix and add effects

![Mixer channels with level controls and meters](images/mezcla.png)

Route tracks through **16 buses and 2 sends**. Group your drums on one bus, share a reverb across several vocal tracks, and adjust levels in the mixer. Built-in effects include EQ, compression, delay, phaser, reverb, and limiting.

## Optional AI extensions

BenzelDAW can be expanded with separately downloadable AI components. These extensions are optional and are not included in the Basic installation package.

### BenzBrain 1.0

A local AI processing engine that integrates with BenzelDAW to provide additional creative and audio processing tools.

- Text-to-audio generation.
- Six-stem audio separation.
- AI-assisted MIDI generation.
- Audio-to-MIDI transcription.
- Audio classification and tagging.
- Speech recognition.
- Noise reduction and audio enhancement.
- Audio super-resolution.

**[Download BenzBrain 1.0 for Windows x64](https://github.com/kutterhead/BenzelDAW/releases/tag/benzbrain-v1.0)**

#### Installation

1. Download all numbered archive parts from the release.
2. Place all parts in the same directory.
3. Open the first archive part (`.001`) using 7-Zip.
4. Extract the `BenzBrain` folder into your BenzelDAW installation directory.
5. Launch BenzelDAW.

The resulting directory structure should include:

    BenzelDAW/
    ├── BenzelDAW.exe
    ├── BenzBrain/
    │   ├── BenzBrain.exe
    │   ├── BenzBrain_Data/
    │   ├── Licenses/
    │   └── license.txt
    ├── resources/
    └── native/

BenzBrain uses local AI models and requires additional storage, memory, and processing resources.

**Powered by Stability AI**

### ACE-Step Server

An optional AI music generation server that extends BenzelDAW with advanced music creation capabilities.

- Text-to-music generation.
- AI-generated instrumental and vocal music.
- Prompt-based music creation.
- Integration with BenzelDAW through a dedicated server.

**[Get ACE-Step Server](https://github.com/kutterhead/Benzel-ACE-Step-Server)**

Follow the installation instructions and hardware requirements provided in its repository.

### LM Server

Language model functionality requires a separately configured LM Server.

> **Note:** BenzelDAW Basic works independently. No AI extension, external server, or AI model is required for standard composition, recording, editing, and mixing.

## System requirements

| Component | Requirement |
| --- | --- |
| Operating system | 64-bit Windows on an x64 processor |
| Storage | About 95 MiB to download and 187 MiB once extracted. Allow extra space for recordings and projects. |
| Audio | An audio output device for playback and an audio input for recording external sources |
| Optional | MIDI controller and Windows x64 VST3 plugins |
| AI extensions | Additional storage, RAM, and processing resources depending on the selected extension |

The storage requirements listed above apply to BenzelDAW Basic only.

## Downloads

| Component | Version | Download |
| --- | --- | --- |
| **BenzelDAW Basic** | 2.0 | [Windows x64](https://github.com/kutterhead/BenzelDAW/releases/download/v2.0/BenzelDAW-2.0-Basic-Windows-x64.zip) |
| **BenzBrain** | 1.0 | [Windows x64](https://github.com/kutterhead/BenzelDAW/releases/tag/benzbrain-v1.0) |
| **ACE-Step Server** | Separate repository | [View repository](https://github.com/kutterhead/Benzel-ACE-Step-Server) |

## Terms of use

BenzelDAW Basic is free for personal, educational, and commercial use. You can install it on multiple computers you own or control. The license has no expiration date or renewal requirement.

- **Your music** — You retain your rights to your original work. You can sell, stream, and monetize your productions without crediting Benzel Label or paying it royalties.
- **Included sounds and presets** — You can use them in commercial recordings. You may not redistribute them as standalone resources, even if modified, or claim an included example project as your own.
- **Sharing** — Share the [official download link](https://github.com/kutterhead/BenzelDAW/releases). Redistributing the software requires written authorization from Benzel Label.

Read the [full End User License Agreement](license.txt). Third-party components have their own terms. The Windows package includes notices in `resources/ThirdPartyLicenses`.

### AI extensions and third-party licenses

BenzBrain and ACE-Step Server are distributed separately and are subject to their own licensing terms.

BenzBrain includes third-party AI models and libraries. Their corresponding licenses and attribution notices are provided in the `BenzBrain/Licenses` directory.

Users are responsible for complying with the applicable licenses and usage restrictions of each AI model and for ensuring they have the necessary rights to process and distribute their content.

---

**Benzel Label Studios** · [info@benzellabel.com](mailto:info@benzellabel.com) · [Report an issue](https://github.com/kutterhead/BenzelDAW/issues)
