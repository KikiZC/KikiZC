<p align="center">
  <img src="assets/banner.svg" alt="KikiZC: C# / .NET developer, Matrix, building with AI held to engineering standards" width="100%">
</p>

<p align="center">
  <img src="assets/stats.svg" alt="54k lines of C# in Nexum, 900+ tests across Nexum and MatrixSDK, 27 tagged releases, 3 platforms" width="100%">
</p>

## Nexum

A native [Matrix](https://matrix.org) client for Linux, Windows and Android.
End-to-end encryption, spaces, threads, voice calls, a tiled window layout, theme bundles and a versioned plugin API.

`C#` · `.NET 10` · `Avalonia` · `AGPL-3.0` · [Repository](https://git.action-games.cz/kikizc/MatrixClient)

<p align="center">
  <img src="assets/nexum-default.png" alt="Nexum main window with channels, chat and member list" width="100%">
</p>

<details>
<summary>Appearance bundles</summary>
<br>

| Catppuccin | Tokyo Night | Matrix |
|---|---|---|
| <img src="assets/nexum-catppuccin.png" alt="Nexum with the Catppuccin bundle"> | <img src="assets/nexum-tokyonight.png" alt="Nexum with the Tokyo Night bundle"> | <img src="assets/nexum-matrix.png" alt="Nexum with the Matrix bundle"> |

Screenshots use demo accounts, no real chats.

</details>

## Also

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/MatrixSDK">MatrixSDK</a></b><br>
      Matrix for C# / .NET, written from scratch. Olm/Megolm E2EE, cross-signing, secure backup, SAS verification. Nexum runs on it.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/NexumPlugins">NexumPlugins</a></b><br>
      The plugin catalog for Nexum, built on its versioned plugin API.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/Coseat">Coseat</a></b><br>
      A second cursor and keyboard for an AI agent on your own desktop, with its own focus, permissions, kill switch and audit log. Rust, a patched Wayland compositor, an MCP server and an Avalonia GUI.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://git.action-games.cz/kikizc/Trodypostor">Trodypostor</a></b><br>
      A social-deduction minigame as a Minecraft plugin (Paper API, Java 21), built for a friend's server.
    </td>
  </tr>
</table>

## How I work with AI

I write the specs and make the design calls; AI agents write and review code under that direction.

<p align="center">
  <img src="assets/process.svg" alt="Design first, tests, I read what ships, real releases" width="100%">
</p>

The commit history is public, AI co-author trailers included. [Coseat](https://git.action-games.cz/kikizc/Coseat) states the split in its README: the idea, requirements and testing are mine, the design documents and code are written by Claude.

<details>
<summary>Two bugs I fixed in the SDK</summary>
<br>

- [Forged room keys](https://git.action-games.cz/kikizc/MatrixSDK/commit/ce6b7d6): any sender could push a plaintext `m.room_key` and plant or overwrite an inbound Megolm session for any room. Room keys are now accepted only from Olm-decrypted payloads, with a regression test.
- [Audit batch](https://git.action-games.cz/kikizc/MatrixSDK/commit/6aaaad0): the SAS shared secret was being logged at debug level, concurrent sends could reuse a Megolm ratchet index (which other clients treat as a replay), and a POST retried after a 5xx could duplicate a side effect.

</details>

Earlier work: [CtrlPay](https://github.com/WeeeBuch/CtrlPay), a payment management system built in a team (C#, Avalonia), and [AND-the-game](https://github.com/KikiZC/AND-the-game), a logic-gate sandbox game (Python, Pygame). The source for everything above lives on my [self-hosted Forgejo](https://git.action-games.cz/kikizc), together with the [portfolio site](https://kikizc.action-games.cz).

---

<p align="center">
  Student of cybernetics and robotics, Czech Republic<br>
  <a href="https://kikizc.action-games.cz">kikizc.action-games.cz</a> · <a href="https://git.action-games.cz/kikizc">Forgejo</a> · <a href="mailto:kikizc@action-games.cz">kikizc@action-games.cz</a> · <a href="https://matrix.to/#/@kikizc:action-games.cz">@kikizc:action-games.cz</a>
</p>
