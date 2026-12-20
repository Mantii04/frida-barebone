# frida-barebone

Minimal Frida builds via GitHub Actions - no local toolchain needed.

Target: Android arm (armv7) - e.g. Galaxy J3 2016 (SM-J320F, Unisoc SC9830, Android 7.1.2).

## Workflow

`.github/workflows/build.yml` checks out frida at a pinned tag with submodules,
installs the Android NDK, runs `./configure --host=android-arm` and `make`, and
uploads the resulting `frida-server` and gadget libraries as artifacts.

Run it from the Actions tab (workflow_dispatch) or on push.
