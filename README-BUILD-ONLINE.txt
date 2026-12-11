AutoFishing26 - build helper

I could not compile a tested JAR in the current environment because it has Java 21 only, no Gradle installation, and no network access to download Java 25/Gradle/Fabric dependencies.

This project includes .github/workflows/build.yml to build on GitHub Actions using Java 25 and Gradle. To use it:
1. Create a new GitHub repository and upload the contents of this folder (including the hidden .github folder).
2. Open the repository's Actions tab and run "Build AutoFishing26" (or push to main/master).
3. Open the completed workflow run, download the artifact named "autofishing-26.2".
4. Inside the downloaded artifact, copy autofishing-0.1.0.jar into your Minecraft 26.2 Fabric instance's mods folder.
5. Install Fabric API for Minecraft 26.2 in that same instance.

Important: this is still a prototype and has not been compiled or tested in-game here. Screen-color thresholds and the minigame state machine may need adjustment for the actual server UI. Check the server's rules before using automation.
