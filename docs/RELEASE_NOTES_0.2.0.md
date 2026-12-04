# Velnix Editor 0.2.0 Release Notes

Velnix Editor 0.2.0 improves file opening and the Find dialog on Linux.

## Highlights

- **File → Open** accepts multiple files in one operation. Use Ctrl-click to
  select individual files or Shift-click to select a range. Files already open
  are shown in their existing tabs.
- The non-modal **Find** dialog stays above the editor window, so you can click
  back into the document and continue editing without covering the dialog.
- **Find Next** and **Cancel** no longer display leading underscores. Their
  keyboard mnemonics are still available.

## Downloads

The tagged GitHub Actions release builds Debian packages for both architectures:

- `velnix-editor_0.2.0_amd64.deb`
- `velnix-editor_0.2.0_arm64.deb`

Download the package for your architecture and compare its SHA-256 checksum
with the corresponding entry in `SHA256SUMS`. On Debian or Ubuntu, install it
with `sudo apt install ./velnix-editor_0.2.0_amd64.deb` (use the `arm64`
filename on ARM64).

## Build From Source

See [Installation and Packaging](INSTALL.md) for dependencies, build commands,
and instructions for producing a local Debian package.

## Known Limitations

Short documents in legacy encodings may be detected incorrectly. Use
**Reopen with Encoding** if needed. See [Known Limitations](KNOWN_ISSUES.md)
for the existing GB18030 Debug test failure and other limitations.

## License

Velnix Editor is distributed under the GNU General Public License version 3.
See [LICENSE](../LICENSE) and [Third-Party Notices](THIRD_PARTY_NOTICES.md).
