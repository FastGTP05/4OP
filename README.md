# 4OP comma four development installer

Installer URL:

```text
https://raw.githubusercontent.com/FastGTP05/4OP/installer/4op
```

Read the [installation instructions](https://github.com/FastGTP05/4OP/blob/4OP/INSTALL_4OP.md)
before replacing your current installation. Source is on branch `4OP`; this
branch only distributes the installer. It is a development build with no
physical-device or onroad validation.

The binary is comma's official ARM64 nightly installer with only the reserved
repository/branch strings changed to `FastGTP05/4OP`, branch `4OP`. Executable
instructions are unchanged. `4op.json` records source and output SHA-256 hashes.
The preparation script is on the source branch at
`tools/release/prepare_4op_installer.py`. Retains the original MIT license.
