use this command to build images locally for testing:
cd into the addon-babybuddy/babybuddy directory and run

```
docker run \
  --rm \
  --privileged \
  -v ~/.docker:/root/.docker \
  -v "$(pwd)":/data \
  homeassistant/amd64-builder \
  	--all \
  	-t /data
```

(switch --all for --amd64 or any single arch do just build one)

To release a new version, see [how_to_release.md](how_to_release.md).
