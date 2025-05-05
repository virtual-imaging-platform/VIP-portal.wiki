# Versioning

To ensure consistency in managing VIP application versions and their Boutiques descriptors, we define:
- `$AppName`: a descriptor `name` field, may contain characters `[0-9A-Za-z]`, underscore `_` and space ` `. Other characters are not allowed.
- `$AppVersion`: a descriptor `tool-version` field, may contain characters `[0-9A-Za-z]`, underscore `_`, dot `.` and hyphen `-`. Other characters are not allowed.
- `$AppFilePrefix`: `$AppName` where space ` ` has been replaced with underscore `_`.

A boutiques descriptor file in [vip-apps-boutiques-descriptors](https://github.com/virtual-imaging-platform/vip-apps-boutiques-descriptors) must be named exactly: `$AppFilePrefix-$AppVersion.json`

## Convention for Boutiques Descriptor Versions

- The application version number remains unchanged.
- A suffix is added to indicate the version of the Boutiques descriptor.
- The first version of the descriptor has no suffix.
- Subsequent versions of the descriptor are incremented with the suffix "-1", "-2", etc.

### Example

If the **Freesurfer** application is version "6.5", then:
- The first version of the descriptor will be: "6.5", with descriptor filename `Freesurfer-6.5.json`.
- An updated descriptor version will be: "6.5-1", with descriptor filename `Freesurfer-6.5-1.json`.
- A second descriptor update will be: "6.5-2", with descriptor filename `Freesurfer-6.5-2.json`.
