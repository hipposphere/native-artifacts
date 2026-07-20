# Hipposphere native artifacts

Public distribution repository for precompiled native assets used by Hipposphere Dart and Flutter packages.

Artifacts are built by GitHub Actions in their source repositories and published here as GitHub Release assets. Release tags follow this convention:

```text
<package>-native-v<native-version>
```

For example:

```text
hippo_zstandard-native-v0.1.0
```

Each binary is accompanied by a `.sha256` checksum so consumers can verify it before use.
