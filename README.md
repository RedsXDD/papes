# Papes

Repo of animated wallpapers i found using a search engine

# Using with swww and hyprland on NixOS

```nix
# flake.nix
inputs = {
  papes = {
    url = "github:RedsXDD/papes";
    flake = false;
  };
}
```

```nix
# home.nix
wayland.windowManager.hyprland = {
  settings.exec-once = [
    "swww img $(find ${inputs.papes}/images | shuf -n1)" # Display random wallpaper from wallpapers
  ];
};
```

<!-- WALLPAPER_GALLERY -->
# Wallpaper Gallery
| | | 
|---|---|
| <img src="images/00.gif" width="400"> | <img src="images/01.gif" width="400"> |
| <img src="images/02.gif" width="400"> | <img src="images/03.gif" width="400"> |
| <img src="images/04.gif" width="400"> | <img src="images/05.gif" width="400"> |
| <img src="images/06.gif" width="400"> | <img src="images/07.gif" width="400"> |
| <img src="images/08.gif" width="400"> | <img src="images/09.gif" width="400"> |
| <img src="images/10.gif" width="400"> | <img src="images/11.gif" width="400"> |
| <img src="images/12.gif" width="400"> | <img src="images/13.gif" width="400"> |
| <img src="images/14.gif" width="400"> | <img src="images/15.gif" width="400"> |
| <img src="images/16.gif" width="400"> | <img src="images/17.gif" width="400"> |
<!-- END_WALLPAPER_GALLERY -->
