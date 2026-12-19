<p align="center">
  <a href="https://ifbars.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
      <img src="assets/header-light.svg" width="100%" alt="ifBars. Independent software engineer. Game technology, developer tooling, and security.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ifbars.github.io"><b>website</b></a>
  &nbsp;·&nbsp;
  <a href="https://barsstudio.com/"><b>Bars Studio</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ifBars?tab=repositories"><b>repositories</b></a>
</p>

I work across game technology, developer infrastructure, and security, and ship most of it through [Bars Studio](https://barsstudio.com/).

That includes reverse-engineering Unity games, designing APIs that hold up across Mono and IL2CPP, building malware analysis for mods, and writing tools that make difficult systems easier to work with.

### Main projects

<table>
  <tr>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/ifBars/S1API">S1API</a></h4>
      <p>An open-source modding API for Schedule I. One codebase covers both Mono and IL2CPP, so mod authors can focus on their content instead of digging through the game.</p>
      <p><sub><a href="https://ifbars.github.io/S1API/">docs</a> · <a href="https://github.com/ifBars/S1API/releases">releases</a></sub></p>
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/ifBars/MLVScan">MLVScan</a></h4>
      <p>A malware scanner for MelonLoader and BepInEx mods. It checks assemblies for malicious patterns before they run, and the same engine works right in your browser, no uploading your files.</p>
      <p><sub><a href="https://mlvscan.com/">mlvscan.com</a> · <a href="https://github.com/ifBars/MLVScan.Core">engine</a></sub></p>
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/ifBars/S1DedicatedServers">S1DedicatedServers</a></h4>
      <p>Dedicated servers for Schedule I. They run headless and server-authoritative, with admin tools, a remote console, and a mod API for both server and client side.</p>
      <p><sub><a href="https://www.s1servers.com/">s1servers.com</a> · <a href="https://docs.s1servers.com/">docs</a></sub></p>
    </td>
  </tr>
</table>

### More projects

- [blender-agent-studio](https://github.com/ifBars/blender-agent-studio): a free, open-source Blender plugin for Codex and Claude Code. You get back an editable `.blend` and the Python that built it.
- [S1Interop](https://github.com/ifBars/S1Interop): an experimental compiler toolchain for Schedule I mods. Write plain C# once and build for both Mono and IL2CPP, with no hand-maintained wrapper library in between.
- [UEWorkshopScanner](https://github.com/ifBars/UEWorkshopScanner): an experimental malware scanner for Unreal Engine Workshop maps. I started it after malicious MECCHA CHAMELEON maps used Blueprint code to download and run malware. It scans locally, before the map ever loads.
- [SteamNetworkLib](https://github.com/ifBars/SteamNetworkLib): an object-oriented Steam networking library for Schedule I mods.

Plenty more mods, tools, and experiments over in my [repositories](https://github.com/ifBars?tab=repositories).

### What I'm currently up to

- Building C# tools, Unity mods, and APIs that expand what developers can create
- Keeping modding infrastructure fast and reliable across game updates and both runtimes
- Developing security tooling for real-world Unity games and mods

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ifbars&label=profile%20views&color=183246&style=flat" alt="Profile views">
</p>
