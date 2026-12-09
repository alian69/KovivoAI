# Rovix AI

A simple GitHub Pages download website for **Rovix AI**, an Android media-editing and processing app.

The website has one main purpose: explain the app and let visitors download the APK stored at the root of this repository.

## Repository files

Keep these files in the repository root:

```text
RovixAI/
├── index.html
├── README.md
├── LICENSE
├── Volume-Guard-icon.png
└── RovixAI.apk
```

- `index.html` — the complete responsive website. CSS is included in the file; no build tools or external libraries are required.
- `README.md` — project information and publishing instructions.
- `LICENSE` — MIT License for the website implementation and website documentation only.
- `Volume-Guard-icon.png` — the favicon and touch icon referenced by `index.html`.
- `RovixAI.apk` — the Android package downloaded by the website's main button.

The icon filename is intentionally `Volume-Guard-icon.png`, as requested. Do not rename it unless you also update the icon paths in `index.html`.

## About the Android app

Rovix AI is a native Android media editor built around a local media-processing engine. It combines standalone editing tools with larger creative workflows. Local editing does not require an account; optional online libraries and network tools need an internet connection.

### Main capabilities

- **Multi-track Studio:** arrange video, audio and image clips; use overlays, text, effects, transitions, keyframes, property curves and motion paths. The documented project also includes speed ramps and optional optical-flow rendering.
- **Photo Editor:** crop and transform images, adjust colour, composite layers, work with masks, develop supported RAW images, and use Clone/Heal retouching tools.
- **Video tools:** trim, split, join, convert, crop, resize, rotate, change speed, add supported subtitles and apply available filters.
- **Audio tools:** extract, trim, join, replace, mix, convert, normalize, equalize and filter audio.
- **Frame animation editor:** create frame-by-frame animations with drawing, onion-skin support, preview and export.
- **Batch and utility workflows:** process media, inspect media information and use the broader tool catalogue. The v1.4.2 source documentation lists 293 catalogue entries and 157 custom tool handlers.
- **Broadcast QC:** run an engineering preflight on supported media. This is not a formal delivery certification.

Feature availability depends on the exact APK build, input format and device. Do not assume every codec, filter or file type is supported by every operation.

## Offline and online behaviour

Rovix AI is **offline-first**, not an entirely network-free application:

- The core editing engine processes local media on the device.
- Local editing and export workflows are designed to work without an account or an internet connection.
- Optional media, font and emoji libraries and downloads require an internet connection.
- User-directed network and streaming tools can communicate with destinations selected by the user.

Do not describe the whole application as strictly offline while optional online features remain present.

## Compatibility notes

The v1.4.2 project documentation lists these requirements for the documented build:

- Android 7.0 or newer (API 24+).
- A 64-bit ARM Android device (`arm64-v8a`). A 32-bit-only device is not supported by the documented native build.
- Some media exports use software encoding rather than Android hardware video encoders. Long or high-resolution exports may therefore take longer and use more battery or generate additional heat.

These details describe the documented source build. Before publishing an APK, confirm that the actual `RovixAI.apk` matches the source version and architecture you intend to distribute.

## Download and install

1. Open the GitHub Pages website and tap **Download APK**.
2. Open `RovixAI.apk` from the device's Downloads folder or file manager.
3. If Android asks for permission to install apps from that source, allow the browser or file manager you used to open the APK. This is the Android unknown-source installation permission; it is not a request to disable Play Protect.
4. Complete the installation. You can turn the per-source installation permission off again afterwards.
5. Keep Google Play Protect enabled and allow it to scan the APK. If Play Protect reports the file as harmful or blocks the installation, do not bypass the warning. Stop and verify the APK with the publisher before distributing or installing it.

**Never tell visitors to turn off Play Protect.** A generated app, a self-signed APK, or an APK distributed outside Google Play is not automatically safe. The website does not certify the APK.

## GitHub Pages setup

1. Upload `index.html`, `README.md`, `LICENSE`, `Volume-Guard-icon.png` and `RovixAI.apk` to the root of the `main` branch (or the branch you plan to publish).
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the publishing branch and the `/ (root)` folder, then save.
5. After GitHub Pages finishes deploying, open:

   `https://alian69.github.io/RovixAI/`

The download button uses a relative link to `RovixAI.apk`. Keep that exact filename in the same root directory as `index.html`.

## Before publishing a new APK

- Confirm the APK was built from the source version described on the release page.
- Test installation and important editing/export workflows on real ARM64 Android devices, including a lower-memory phone.
- Check that the APK is signed with the intended release key and keep that key secure.
- Publish a SHA-256 checksum and signing-certificate fingerprint so visitors can verify the file they downloaded.
- Include all required third-party licence notices and source-code offers where applicable. The project's documentation identifies a GPL-enabled FFmpeg build and other native dependencies; review their exact licence obligations before distributing the APK.
- Keep the download page's compatibility and feature descriptions aligned with the APK actually uploaded.

## Important licensing scope

The `LICENSE` file applies to the website implementation and website documentation only. It does **not** place `RovixAI.apk`, the Android application source, FFmpeg, native libraries, or third-party assets under the MIT License. Those components retain their own licences and distribution requirements. In particular, comply with the licences and corresponding-source obligations applicable to the exact FFmpeg build and every bundled dependency.

## Website implementation

- Plain HTML and CSS in one file.
- Responsive layout for mobile and desktop.
- No JavaScript framework, backend, analytics or build step.
- Favicon path: `Volume-Guard-icon.png`.
- APK path: `RovixAI.apk`.
- Browser tap-highlight is disabled; buttons use a small custom press animation instead.
