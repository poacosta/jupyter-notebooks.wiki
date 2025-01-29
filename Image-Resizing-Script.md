Simple bash script for batch image resizing using ImageMagick.

## Prerequisites
```bash
sudo apt install imagemagick
```

## Script
```bash
#!/bin/bash

mkdir -p resized
for img in *.jpg *.jpeg *.png; do
    [ -f "$img" ] || continue
    convert "$img" -resize 200x200 "resized/$img"
done
```

## Usage
1. Save as `resize.sh`
2. Make executable: `chmod +x resize.sh`
3. Run in images directory: `./resize.sh`

## Notes
- Creates `resized/` directory
- Maintains aspect ratio
- Processes jpg, jpeg, and png files
- Skips if no matching files