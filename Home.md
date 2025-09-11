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