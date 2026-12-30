# GW2 Manny Uploader

MannyUploader is a Guild Wars 2 Nexus addon that automatically uploads arcdps combat logs to dps.report and GW2Wingman. You can also upload to DonBot and post dps.report links in Twitch chat.

## Install

You need [Raidcore Nexus](https://raidcore.gg/gw2/nexus) and arcdps configured to save compressed `.zevtc` logs.

1. Download the Windows x64 ZIP from the [latest release](https://github.com/LoganWal/GW2-MannyUploader/releases/latest).
2. Extract `manny_uploader.dll` directly into `<Guild Wars 2>\addons\`.
3. Start the game and enable **MannyUploader** in Nexus.

In **Nexus options > MannyUploader**, check **Log folder**. It defaults to `<Guild Wars 2>\arcdps.cbtlogs`. If arcdps saves logs in subfolders, select **Include subdirectories**. Click **Save settings** after making changes.

## Uploads

Press **Alt+Shift+M** or click the quick-access icon to open the log list.

- **Show New** scans for logs written since the addon loaded.
- **Show Last 24 Hours** also picks up earlier logs from the past 24 hours. This can upload older fights.
- **Retry** retries a failed upload. **Reupload** sends the log again without posting to Twitch. **Rechat** resends the Twitch message.

Select fights to copy their dps.report links or a single DonBot aggregate link.

![MannyUploader settings and upload status for recent fights](docs/images/addon-overview.png)

## Destinations

**dps.report** and **GW2Wingman** are on by default. You can turn either off in the log list or options. GW2Wingman skips WvW logs.

When dps.report is on, GW2Wingman and DonBot wait for the report link. If the report fails, retry it to continue. When dps.report is off, both services receive logs directly.

### DonBot

Enable **DonBot**, enter your GW2 API key, click **Verify DonBot**, then choose a server. To share reports in Discord, enable **Auto post to Discord**.

### Twitch

Leave dps.report enabled. Click **Connect Twitch**, authorize your broadcaster account in the browser, then enable **Twitch**. Keep the authorization window off stream.

![Report links in Twitch chat](docs/images/twitch-chat.png)

Wine offers less protection for saved credentials. Before uninstalling, disconnect DonBot and Twitch in options.

## Troubleshooting

- **Missing logs?** Check the log folder and subdirectory settings. Confirm that arcdps is writing `.zevtc` files there.
- **Missing addon?** Check that `manny_uploader.dll` is directly inside `addons`, outside any ZIP subfolder.

[Report an issue](https://github.com/LoganWal/GW2-MannyUploader/issues) with the addon version, status text and steps to reproduce the problem. Omit API keys, tokens and personal information.

## Development

Build on Windows x64 with stable Rust, the MSVC toolchain and CMake 3.30 or newer.

```sh
cargo test --locked -p manny-uploader
cargo build --locked -p manny-uploader-addon --release --target x86_64-pc-windows-msvc
```

The DLL is in `target/x86_64-pc-windows-msvc/release/`.

[Third-party licenses](THIRD_PARTY_NOTICES.md)
