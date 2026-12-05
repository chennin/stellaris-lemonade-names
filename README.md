[![Get it from the Workshop](https://img.shields.io/badge/steam-%23000000.svg?style=for-the-badge&logo=steam&logoColor=white)](https://steamcommunity.com/sharedfiles/filedetails/?id=2948257189)

# About

Are you a determined exterminator born from robots sent to a landfill, populating the worst planets in the galaxy? This is the name list for you!

This is an update of [Lemon Names](https://steamcommunity.com/sharedfiles/filedetails/?id=2457917485) for 3.6+ with additional ship and planet names, because I ran out while using it.

# Compatibility

Not achievement compatible.

Load order doesn't matter.

# Credits

The mod was mostly generated using [Osiris' Namelist Mod Generator](https://github.com/Osiris1975/namelist-mod-gen)

FurtherReading for the original mod.

# Uploading

```
podman run --rm -v $PWD:/code:ro -v steamcmd-data:/data -v steamcmd-root:/root/.local/share/Steam -it docker.io/steamcmd/steamcmd:debian-13 \
  +login $STEAMUSER +workshop_build_item /code/steamcmd.txt +quit
```
