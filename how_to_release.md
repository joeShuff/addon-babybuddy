Home Assistant builds this fork's add-on from the `main` branch, so there is no image to publish.

1. Set `BABYBUDDY_REF` in `babybuddy/Dockerfile` to the full commit hash from joeShuff/babybuddy.
2. Bump `version` in `babybuddy/config.yaml`. Home Assistant only offers an update when this changes.
3. Merge into `main`. The update shows up in Home Assistant after **Check for updates** in the app store.
