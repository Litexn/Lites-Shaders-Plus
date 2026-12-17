<div align="center">

# Lite's Shaders+

**Sakura Edition** &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; v2.3

Preview a look, tune it in-game, and save it for the next time you play.

### [↓ Download Windows setup](https://github.com/Litexn/Lites-Shaders-Plus/releases/download/v2.3/Lites-Shaders-Plus-Setup-2.3.exe)

[Release notes](https://github.com/Litexn/Lites-Shaders-Plus/releases/tag/v2.3) &nbsp; · &nbsp; [Quick start](#quick-start) &nbsp; · &nbsp; [All seven themes](media/README.md) &nbsp; · &nbsp; [Verify the installer](#verify-the-installer)

<img src="media/sakura.png" width="840" alt="Sakura dashboard with the moonlit village, detected games and Start Game controls">

</div>

## Quick start

1. **Run the setup.** Choose presets and shortcuts. Lite Studio, game discovery and frame interpolation work offline. Extra shader packs, AI depth and optional NVIDIA neural rendering download separately.
2. **Pick a game.** The launcher scans your PC automatically. Select a detected game, choose a preset and press **Start Game**. Use windowed or borderless mode.
3. **Press <kbd>End</kbd> to edit.** Open **Shaders** and pick an effect. Use **Quick** for common settings or **Advanced** for the full list. Hold **Compare** to see the original frame.

<table>
<tr>
<td width="50%" valign="top">

**Choose your setup**

<a href="media/setup.png"><img src="media/setup.png" alt="Sakura installer with optional shader packs, presets, neural rendering and AI depth"></a>

</td>
<td width="50%" valign="top">

**Compare preset colors**

<a href="media/compare.png"><img src="media/compare.png" alt="Film Noir color preview with a draggable divider and preset thumbnails"></a>

</td>
</tr>
</table>

The color preview uses a reference scene. Click **Apply preset** when you're ready. Check lighting, depth and motion in the game itself.

## Keeping the game focused

**Playing Farming Simulator 25?** Pause the game to free the mouse, then press <kbd>End</kbd>. Press it again to close. If the game still minimizes, try Windowed mode.

Choose **Settings → General → Display → Menu focus** in the launcher. Changes apply the next time you open the menu.

| Mode | When to use it |
| --- | --- |
| **Auto** · default | Keeps FS25 and games covering the monitor focused. If another game minimizes as the menu opens, return to that window and try again. Lite remembers the fallback for that window during capture. |
| **Keep game focused** | Use mouse controls while the game stays active. Pause first because the game can still receive keyboard and raw mouse input. |
| **Standard** | Gives the menu keyboard focus for search and text entry. Use this if your game handles focus changes well. |

You can also edit shortcuts in the launcher under **Settings → Shortcuts**. Exclusive fullscreen can prevent overlays from appearing.

## Inside the shader editor

Search by name, star favorites or open **Recent**. Drag active shaders to change their order. The editor keeps up to 64 parameter edits for Undo and Redo until you switch presets, reload effects or reset a shader.

<p align="center">
  <a href="media/editor.png"><img src="media/editor.png" width="710" alt="Live Sakura editor over a motion test, with category navigation, shader cards and Lite Studio sliders"></a>
</p>

| Control | Action |
| --- | --- |
| <kbd>End</kbd> | Open or close the in-game menu |
| <kbd>Ctrl</kbd> + <kbd>F8</kbd> | Pause or resume capture and shaders |
| <kbd>Ctrl</kbd> + click a slider | Enter a precise value when the menu has keyboard focus |
| Right-click a setting | Reset that setting |

## Make it yours

<table>
<tr>
<td width="50%" valign="top">

**Seven themes**

<a href="media/README.md"><img src="media/themes.png" alt="Theme selector with Sakura, Aurora, Frost, Crimson, Nebula, Obsidian and Kyoto"></a>

Each theme remembers its own accent. Choose one in **Settings → General → Appearance**.

</td>
<td width="50%" valign="top">

**Three HUD layouts**

<a href="media/hud.png"><img src="media/hud.png" alt="Frost theme showing the Slim HUD and custom frame rate slider"></a>

Choose Compact, Detailed or Slim in **Settings → Performance**. Open the menu to reposition the HUD.

</td>
</tr>
</table>

### Frame generation

Lite uses DirectX 11 to interpolate captured frames. Start with **Adaptive at 2×** and try up to **5×** if your display and GPU have room. Higher multipliers can add latency or distort fast motion and text. The HUD counts submitted frames, including generated ones. Your display may show fewer.

The optional **DLSS 5** setting uses RenoDX for neural processing on compatible NVIDIA RTX hardware. Lite's frame generation operates independently. Game compatibility varies.

<details>
<summary><strong>Missing games, extra shaders and updates</strong></summary>

- **Missing game?** Select **Rescan games**. If it still doesn't appear, open the game and use **Add manually**.
- **Short shader list?** Enable **Load all installed shaders** in General settings and restart the app. Large libraries can take several minutes to compile. Individual third-party effects may fail to compile.
- **Updating?** Quit from the system tray and rerun setup. Existing presets and settings are kept. Unchecking a component leaves previously installed files in place.

</details>

## Verify the installer

The Windows installer is unsigned. Compare the SHA-256 value below with the file you downloaded. The [checksum file](https://github.com/Litexn/Lites-Shaders-Plus/releases/download/v2.3/SHA256SUMS.txt) is also attached to the release.

```powershell
Get-FileHash .\Lites-Shaders-Plus-Setup-2.3.exe -Algorithm SHA256
```

```text
c625d38cebd59582ff9ce6319852961b5119ce4e3d8156a3d822f6588a2e8222
```

---

Built on [Unishade](https://github.com/OMouta/Unishade) and [ReShade](https://reshade.me/). [Credits and third-party notices](NOTICES.md).
