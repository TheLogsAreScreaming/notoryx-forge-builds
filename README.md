# NOTORYX Forge builds

Build machines for NOTORYX Forge. This repo holds only the build workflows:
each run fetches the source from GitLab, builds, and uploads the results to
the releases project, where people download Forge:
https://gitlab.com/notoryx1/notoryx-forge-releases

- **Release build**: installers for Mac, Windows, Linux and Raspberry Pi. Run
  it with a tag (for example `v0.1.0-test.11`) to publish a release.
- **Firmware pack**: every day, checks for new official Meshtastic (Beta) and
  MeshCore firmware and publishes a new Forge firmware pack when there is one.

Firmware files are unchanged copies of the official releases. NOTORYX Forge
isn't made by or affiliated with Meshtastic or MeshCore.
