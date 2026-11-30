<div align="center">

<img src="assets/logo.png" alt="Nitrous mark" width="72">

# Nitrous — ANV15-41 Edition

**A personal Acer Nitro control-center fork, customized around the Ryzen 5 6600H and RTX 3050.**

Based on [Nitrous 0.20.0](https://github.com/jeremyaliparo/nitrous). This fork is maintained separately and is not an upstream release.

[Dashboard](#dashboard-preview) · [Features](#what-this-fork-includes) · [Build](#build-and-run) · [Safety](#hardware-safety)

</div>

---

## About this fork

This repository is my customized version of Nitrous for the Acer Nitro V 15 ANV15-41. It keeps the upstream hardware-control foundation and adds a redesigned dashboard, profile workflow, and setup experience.

- **Target laptop:** Acer Nitro V 15 ANV15-41
- **Processor:** AMD Ryzen 5 6600H
- **Graphics:** NVIDIA GeForce RTX 3050
- **Base version:** Nitrous 0.20.0
- **Platform:** Windows 10 or 11, x64

The interface and controls adapt to firmware capabilities. Other Acer Nitro models may work, but this fork is focused on the ANV15-41 and has not been verified across the wider model range.

## Dashboard preview

These are design captures from the customized build. Some readings are preview or local capture values; they are not a live hardware benchmark.

<div align="center">
<img src="assets/fork-dashboard.png" alt="Customized dashboard preview" width="32%">
<img src="assets/fork-gpu.png" alt="GPU page preview" width="32%">
<img src="assets/fork-theme.png" alt="Setup Theme preview" width="32%">
</div>

## What this fork includes

- **Redesigned dashboard:** dark, responsive layout with profile shortcuts, hardware gauges, and temperature history.
- **GPU page:** live driver telemetry and tuning controls. GPU clock ownership is opt-in; sleeping GPUs are not polled just to refresh the page.
- **Profiles:** save and apply power, fan, refresh-rate, and supported GPU settings; switch profiles from the tray.
- **Setup and appearance:** theme, accent, animation, and telemetry-refresh preferences in a compact settings page.
- **Acer controls:** firmware-backed power modes, fan control, battery options, display refresh, TrueHarmony, and keyboard lighting where the laptop exposes those features.
- **Tray and hotkeys:** keep the engine in the notification area and bring up the dashboard or switch modes with configurable hotkeys.

Available controls depend on the laptop firmware, drivers, and connected hardware. A missing control usually means the device does not expose that function to Nitrous.

## Build and run

This fork is distributed here as source code; build the `my-ui-clean` branch:

```powershell
git clone --branch my-ui-clean https://github.com/erebusperhaps/nitrous.git
cd nitrous
dotnet restore app\Nitrous.csproj
dotnet build app\Nitrous.csproj -c Release
```

Run `app\bin\Release\net10.0-windows\Nitrous.exe`. The app requests administrator access for hardware controls. Building requires the .NET 10 SDK; running requires the .NET 10 Desktop Runtime for x64.

## Hardware safety

Nitrous communicates with Acer firmware and Windows power controls. Use it only if you understand the settings you apply, and keep important work saved before changing firmware-backed modes.

- GPU clock writes are disabled until you explicitly enable Nitrous to manage them. Do not let Nitrous and another clock utility manage the GPU at the same time.
- Fan and power controls vary by BIOS and device. Confirm fan behavior after changing a mode.
- Use the app’s restore controls to return managed settings to their saved defaults. A forced **End task** cannot run graceful shutdown or restore firmware fan mode.
- This is an unofficial community project and is not affiliated with or endorsed by Acer.

## Updates

The updater is notify-only by default in this customized build. Update this fork by reviewing and rebasing its changes onto a newer upstream version; do not replace the custom build with an upstream executable and expect the customized interface to remain.

## Credits and license

Nitrous is based on the open-source [jeremyaliparo/nitrous](https://github.com/jeremyaliparo/nitrous) project. This fork retains the upstream license and third-party notices. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
