# Narnia for Omarchy

Five scenes take you from Lantern Waste to the Eastern Sea. Each 4K wallpaper has a silent intro that ends on the same view.

![Lantern Waste, the wardrobe, the Wood Between the Worlds and the Eastern Sea](screenshots/narnia.webp)

## Scenes

| Wallpaper | Intro |
| --- | --- |
| [Lantern Waste](backgrounds/1-lantern-waste.webp) | [The lamp catches light above a brook as the mist clears.](backgrounds/intros/1-lantern-waste.mp4) |
| [The Wardrobe](backgrounds/2-the-wardrobe.webp) | [The doors open onto a forest path. Sunlight spreads across the attic floor.](backgrounds/intros/2-the-wardrobe.mp4) |
| [The Wood Between the Worlds](backgrounds/3-the-wood-between.webp) | [A stag lifts its head from a pool as sunlight reaches the moss.](backgrounds/intros/3-the-wood-between.mp4) |
| [The Eastern Sea](backgrounds/4-the-eastern-sea.webp) | [A ship approaches the harbor below Cair Paravel at dawn.](backgrounds/intros/4-the-eastern-sea.mp4) |
| [The Wastes of Charn](backgrounds/5-the-wastes-of-charn.webp) | [The view pulls back from a dying red sun to the ruined avenue of Charn.](backgrounds/intros/5-the-wastes-of-charn.mp4) |

## Workspace 6

![Workspace 6 with btop, a terminal file tree and Cliamp](screenshots/workspace-6.webp)

| The Wood Between the Worlds | The Eastern Sea |
| --- | --- |
| ![A stag beside a pool during the intro](screenshots/wood-between.webp) | ![The desktop with Cair Paravel above the harbor](screenshots/eastern-sea.webp) |

## Use the theme

To install a local copy, run these commands from the theme folder:

```sh
ln -sT "$PWD" ~/.config/omarchy/themes/narnia
omarchy theme set Narnia
```

To choose a scene, press `Super + Ctrl + Space`. To play the next intro, run:

```sh
omarchy theme bg next
```

If intros are off, enable them before you change scenes:

```sh
omarchy theme bg intro enable
```

## Palette

The [palette](colors.toml) pairs parchment text `#ebddc0` with dark walnut `#201c16` for a contrast ratio of 12.6:1. The active window border fades from lamplight gold `#eab869` to leaf green `#a7c477`. Moss green `#414d34` marks selected text.
