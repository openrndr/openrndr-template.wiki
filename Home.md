# Tips

### nixOS

For those using nixOS, you can use `nixGLIntel ./gradlew run` or `nixGLNvidia ./gradlew run` instead of `./gradlew run`. See [nixGL](https://github.com/nix-community/nixGL).

# Issues

### Failed to locate library: liblwjgl.dylib

If trying to run an openrndr-template program inside IntelliJ Idea on an ARM Mac throws

    Caused by: java.lang.UnsatisfiedLinkError: Failed to locate library: liblwjgl.dylib

it is possible that Idea is using the wrong Java JDK. To fix it:

- In Idea, go to `File > Project Structure`
- Click on the dropdown next to `SDK`
- Try a different JDK you may have already installed or click `Download JDK`
  - Choose a recent JDK for example from Vendor: Eclipse Temurin
  - Click `Download`
- Close the dialog, wait for re-indexing and try running the program again.

# Updating the template from <= 0.4.5 to >=0.5.0

Template updates are usually trivial, but with `openrndr-template` switching to `openrndr` / `orx` v0.5.0 or higher `build.gradle.kts` has been greatly simplified and the folder structure changed. 

By following these steps you should be able to update in a moment:

0. Either back up your project (zip the folder) or commit all changes locally to git so you can easily undo if something goes wrong.
1. Note down:
  - From `settings.gradle.kts`:
    - `rootProject.name`
  - From `build.gradle.kts`:
    - `group`
    - `version`
    - `applicationMainClass`
    - used orx'es that are not part of the [basic bundle](https://github.com/openrndr/orx/blob/feature-variants/orx-module-catalog/build.gradle.kts#L77).
    - custom `dependencies { }` you added to your project
    - custom `repositories { }` you added to your project
2. Clone the `openrndr-template`, switch to the `next-version` branch and copy the following files/folders to the project you are updating:
  - `buildSrc/`
  - `gradle/`
  - `build.gradle.kts`
  - `gradle.properties`
  - `gradlew`
  - `gradlew.bat`
  - `settings.gradle.kts`
3. Re-apply your project customizations from step 1:
  - open `gradle.properties` and based on what you noted down, update:
    - `project.name`
    - `project.group`
    - `project.version`
    - `applicationMainCLass`
  - `build.gradle.kts`
    - add used orx'es that are not part of the basic bundle with `implementation(orx.???)`
    - add custom dependencies you added to your project

# Repository branches

There are 3 main branches in this repository:

- [master](https://github.com/openrndr/openrndr-template/tree/master): uses the latest stable releases of openrndr and orx.
- [next-version](https://github.com/openrndr/openrndr-template/tree/next-version): uses the latest alpha / beta releases of openrndr and orx.
- [snapshot](https://github.com/openrndr/openrndr-template/tree/snapshot): uses locally built, unreleased versions of openrndr and orx to test coming features or for development.