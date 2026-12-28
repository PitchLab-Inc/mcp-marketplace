# PitchLab plugin

Connects [PitchLab](https://pitchlab.app) to Claude and Codex. After adding it and
signing in, you can ask your AI app to look up your facilities and rosters, build and
edit coaching programs, and assign them to players.

This repository is a plugin marketplace for both tools. It holds only the address of
PitchLab's hosted server and the listing details. The server runs in PitchLab's cloud,
and your data stays behind your PitchLab sign-in.

## Requirements

- A PitchLab account that coaches at a facility.
- Claude (website or desktop app), or the ChatGPT desktop app.

## Add it in Claude

1. Open **Plugins** in the sidebar, or **Customize**, then **Plugins**.
2. Select **Add**, then **Add marketplace**, and enter:

    ```text
    PitchLab-Inc/mcp-marketplace
    ```

3. Select the **PitchLab** plugin and add it.
4. Connect it. **PitchLab** is listed under **Connectors**: on the plugin's page, in
   **Customize**, and in the tools menu below the message box in a new chat. Select
   **Connect**.
5. Your browser opens PitchLab. Sign in and approve the connection.

Anthropic's guide,
[Find and add a plugin](https://claude.com/docs/plugins/overview#find-and-add-a-plugin),
shows these screens.

You do this once. After that PitchLab works in Claude on the website, in the desktop
and mobile apps, in Cowork and in Claude Code.

On a Team or Enterprise plan an Owner adds the plugin for the organization, and each
member then connects with their own PitchLab sign-in. Nobody shares a connection.

## Add it in ChatGPT

This works in the ChatGPT desktop app, on the **Codex** side.

1. Open **Plugins**.
2. Select **Add**, then **Add a marketplace**.
3. In **Source**, enter the line below. Leave the other fields empty.

    ```text
    PitchLab-Inc/mcp-marketplace
    ```

4. Select **Add marketplace**, then install the **PitchLab** plugin.
5. Your browser opens PitchLab. Sign in and approve the connection.
6. Switch to **Codex** and start a new chat.

A plugin added this way lives on your computer. It is not available on chatgpt.com, in
the mobile app, or on the **ChatGPT** side of the desktop app.

## Check that it works

Start a new chat and ask:

> Check my PitchLab connection and greet me.

It should reply with your PitchLab name.

## Add it from a file

If you can't add the marketplace, download `pitchlab-<version>.zip` from the
[latest release](https://github.com/PitchLab-Inc/mcp-marketplace/releases/latest). In
Claude, open **Plugins**, select **Add**, then **Upload plugin**. In the ChatGPT desktop
app, open **Plugins**, select **Add**, then **Upload plugin archive**. Then connect and
approve as above. A plugin added from a file doesn't update itself: download the new
file when a version is released.

## Already connected PitchLab by hand?

If you added PitchLab earlier by typing in a server address, remove that connection
before adding the plugin. Otherwise every PitchLab tool shows up twice.

- **Claude:** open **Customize**, then **Connectors**, and remove the **PitchLab**
  connector you added.
- **ChatGPT desktop app:** open **Settings**, then **Plugins**, then the **MCPs** tab,
  and remove **pitchlab**.

Developers who used a terminal command can remove it the same way; see
[For developers](#for-developers).

## Updating

New PitchLab tools appear without updating the plugin. Start a new chat, or restart the
app, to see them.

## For developers

Claude Code, from a terminal:

```sh
claude plugin marketplace add PitchLab-Inc/mcp-marketplace
claude plugin install pitchlab@pitchlab
```

Then enter `/mcp` in Claude Code, choose **pitchlab** and sign in. A plugin installed
this way stays on that computer. Adding it in the Claude app instead puts it on your
account, and Claude Code picks it up from there.

Codex, from a terminal:

```sh
codex plugin marketplace add PitchLab-Inc/mcp-marketplace
codex plugin add pitchlab@pitchlab
```

This is the same as adding the marketplace in the ChatGPT desktop app. Restart the app
afterwards to see it there.

To remove a connection you added by hand with a server address:

```sh
claude mcp remove pitchlab --scope user
```

```sh
codex mcp remove pitchlab
```

To pick up changes to the plugin itself, or to remove it:

```sh
claude plugin marketplace update pitchlab
```

```sh
claude plugin uninstall pitchlab@pitchlab
```

```sh
codex plugin marketplace upgrade pitchlab
```

## Development

| File                                          | Contents                             |
| --------------------------------------------- | ------------------------------------ |
| `.claude-plugin/marketplace.json`             | The marketplace listing Claude reads |
| `.agents/plugins/marketplace.json`            | The marketplace listing Codex reads  |
| `plugins/pitchlab/.claude-plugin/plugin.json` | Plugin details for Claude            |
| `plugins/pitchlab/.codex-plugin/plugin.json`  | Plugin details and listing for Codex |
| `plugins/pitchlab/.mcp.json`                  | The address of PitchLab's server     |
| `plugins/pitchlab/assets/logo.png`            | The icon                             |

The Codex files deliberately use the `.codex-plugin` layout, not a root `plugin.json`.
Codex limits a plugin in the newer layout to 64,000 bytes of tool descriptions and hides
the tools that don't fit, and PitchLab has more than fit.

Everything here is public. Never add code, keys, tokens or environment files.

Check a change before opening a pull request:

```sh
claude plugin validate .
claude plugin validate ./plugins/pitchlab
```

When the plugin changes, raise `version` in both `plugin.json` files to the same number.
Installed copies only update when the version changes.

## Releasing

Changes reach users when a pull request merges into `main`. To roll back, revert the
merge and raise the version again.

Each version also gets a [GitHub release](https://github.com/PitchLab-Inc/mcp-marketplace/releases)
tagged with the version, such as `v0.3.0`, with the plugin attached as a zip file. Build
the file from the repository's root, using the version in `plugin.json`:

```sh
cd plugins/pitchlab
zip -X -q -r ../../pitchlab-0.3.0.zip .
```

## Support and privacy

- Help: <https://pitchlab.app/contact>
- Privacy: <https://pitchlab.app/privacy>
- Terms: <https://pitchlab.app/terms>
