<p align="center">
  <img src="assets/banner.svg" alt="KikiZC: C# / .NET developer, Matrix, games and tools, building with AI held to engineering standards" width="100%">
</p>

Student of cybernetics and robotics in the Czech Republic. I build software end to end: a Matrix client and
its SDK, a desktop-automation tool for AI agents, a Minecraft minigame. Mostly C# / .NET, with Rust and Java
where the job calls for them. Everything below is on my [self-hosted Forgejo](https://git.action-games.cz/kikizc).

`C#` · `.NET 10` · `Avalonia` · `ASP.NET Core` · `Rust` · `Java` · `Python` · `Linux` · `Matrix`

## Projects

<table>
  <tr>
    <td width="33%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/MatrixClient">Nexum</a></b><br>
      A native Matrix client for Linux, Windows and Android: E2EE, voice calls, tiled layout, theme bundles and a plugin API.<br>
      <sub><code>C#</code> · <code>Avalonia</code></sub>
    </td>
    <td width="33%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/Trodypostor">Trodypostor</a></b><br>
      A social-deduction minigame (think Among Us) as a Minecraft plugin, played on a friend's server.<br>
      <sub><code>Java 21</code> · <code>Paper API</code></sub>
    </td>
    <td width="33%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/Coseat">Coseat</a></b><br>
      A second cursor and keyboard for an AI agent on your own desktop, with its own focus, permissions, kill switch and audit log.<br>
      <sub><code>Rust</code> · <code>Wayland</code> · <code>MCP</code></sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/MatrixSDK">MatrixSDK</a></b><br>
      Matrix for C# / .NET, written from scratch: Olm/Megolm E2EE, cross-signing, secure backup, SAS verification.<br>
      <sub><code>C#</code> · <code>.NET</code></sub>
    </td>
    <td width="33%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/NexumPlugins">NexumPlugins</a></b><br>
      The plugin catalog for Nexum, built on its versioned plugin API.<br>
      <sub><code>C#</code></sub>
    </td>
    <td width="33%" valign="top">
      <b>Earlier work</b><br>
      <a href="https://github.com/WeeeBuch/CtrlPay">CtrlPay</a>, a payment management system built in a team, and
      <a href="https://github.com/KikiZC/AND-the-game">AND-the-game</a>, a logic-gate sandbox game.<br>
      <sub><code>C#</code> · <code>Python</code></sub>
    </td>
  </tr>
</table>

**Try Nexum:** [Linux and Windows builds](https://git.action-games.cz/kikizc/MatrixClient/releases) (tar.gz, MSI installer, zip), signed checksums included.

## How I work with AI

I write the specs and make the design calls; AI agents write and review code under that direction.

<p align="center">
  <img src="assets/process.svg" alt="Design first, tests, I read what ships, real releases" width="100%">
</p>

[Coseat](https://git.action-games.cz/kikizc/Coseat) and [Trodypostor](https://git.action-games.cz/kikizc/Trodypostor) state the split in their READMEs: the idea, requirements and testing are mine, the code is written by Claude.

## A closer look

<details>
<summary>Nexum</summary>
<br>

<p align="center">
  <img src="assets/stats.svg" alt="54k lines of C# in Nexum, 900+ tests across Nexum and MatrixSDK, 27 tagged releases, 3 platforms" width="100%">
</p>

<p align="center">
  <img src="assets/nexum-default.png" alt="Nexum main window with channels, chat and member list" width="100%">
</p>

| Catppuccin | Tokyo Night | Matrix |
|---|---|---|
| <img src="assets/nexum-catppuccin.png" alt="Nexum with the Catppuccin bundle"> | <img src="assets/nexum-tokyonight.png" alt="Nexum with the Tokyo Night bundle"> | <img src="assets/nexum-matrix.png" alt="Nexum with the Matrix bundle"> |

Screenshots use demo accounts, no real chats.

</details>

<details>
<summary>Trodypostor: how a match plays</summary>
<br>

<p align="center">
  <img src="assets/trodypostor-flow.svg" alt="A match: lobby, tasks that build a bridge, sabotage by the Traitor, meetings with a vote" width="100%">
</p>

One player is secretly the Traitor, everyone else builds a bridge by completing tasks, and the group votes players out in meetings. One command starts a match that runs to the end on its own. The map is configured in game, and the plugin was iterated on through live playtests with real players.

</details>

## Contact

- Email: [kikizc@action-games.cz](mailto:kikizc@action-games.cz)
- Matrix: [@kikizc:action-games.cz](https://matrix.to/#/@kikizc:action-games.cz)
- Portfolio: [kikizc.action-games.cz](https://kikizc.action-games.cz)
