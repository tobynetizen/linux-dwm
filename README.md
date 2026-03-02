## DWM Configuration
### Introduction
A simple patch that adds the following features:
- Full Gaps
- Nord Theme
- Precise Window Resizing

### Installation
To install this patch, navigate to your source directory for DWM, and run the following commands:
```sh
patch config.def.h < dwm-nord.diff
patch dwm.c < dwm-gaps.diff
```

## License
[CC0-1.0](https://raw.githubusercontent.com/tobynetizen/linux-dwm/refs/heads/main/LICENSE)
