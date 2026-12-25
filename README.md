# ArkaDesk

Windows x64 remote desktop client based on [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/c8fcee54fa301850cbe22190e0c2dc38ba4f67bf). Independent alpha, not an official RustDesk distribution.

Clone with `git clone --recurse-submodules https://github.com/Matinsojoudi/ArkaDesk-Windows.git`. The upstream snapshot retains the pinned hbb_common submodule. Upstream automation is excluded except for the Windows build dependencies.

## Windows portable alpha

Under Actions, open ArkaDesk Windows and choose Run workflow, or push to main. Download the ArkaDesk-Windows-x64 artifact from a successful run. Extract the ZIP and verify ArkaDesk.exe with PowerShell `Get-FileHash .\ArkaDesk.exe` against the included SHA256 file. Builds are unsigned. Test on two consenting Windows devices, verify accept, reject, disconnect and file transfer. No dedicated server is configured. Check network settings before use.

## License

The derived client is AGPL-3.0. See [LICENSE](LICENSE) and [upstream documentation](README.upstream.md). The original MIT notice under docs/original covers only the initial repository files. Preserve upstream notices and provide corresponding source when distributing builds.

The initial source import and manual runs on main also publish a GitHub prerelease after verifying the checksum and Windows x64 file type.
