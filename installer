#!/bin/bash
# setup.sh — installs Mythryl's Universal Linux Updater
# Usage: sudo ./setup.sh

set -e

RED='\033[0;31m'
NC='\033[0m'

if [ $EUID -ne 0 ]; then
    echo '** ERROR => Must be run with sudo'
    exit 1
fi



BASE_URL="https://raw.githubusercontent.com/Mythryl-dev/Linux_universal_updater/refs/heads/main"

# 1) Install the updater itself (in /usr/local/bin, the standard place for local admin scripts)
wget -O /usr/local/bin/update "$BASE_URL/Update.sh"
chmod 755 /usr/local/bin/update

# 2) Install the icon so the menu entry resolves on ANY desktop environment,
#    not just ones that already ship the Breeze theme
mkdir -p /usr/share/icons/hicolor/scalable/apps
wget -O /usr/share/icons/hicolor/scalable/apps/system-software-update.svg \
     "$BASE_URL/icon/system-software-update.svg"

# 3) Ship the LGPL license text along with the icon, as the license requires
mkdir -p /usr/share/doc/mythryl-updater
wget -O /usr/share/doc/mythryl-updater/LICENSE-LGPL-3.0.txt \
     "$BASE_URL/icon/LICENSE-LGPL-3.0.txt"

# 4) Create the menu entry
cat > /usr/share/applications/mythryl-updater.desktop <<'EOF'
[Desktop Entry]
Name=Mythryl's Universal Updater
Comment=Multi-Distro Update Utility
Exec=sudo /usr/local/bin/update
Icon=system-software-update
Terminal=true
Type=Application
Categories=System;Utility;
EOF
chmod 644 /usr/share/applications/mythryl-updater.desktop

# 5) Refresh icon caches so the new icon shows up immediately
update-desktop-database /usr/share/applications 2>/dev/null || true
gtk-update-icon-cache -q /usr/share/icons/hicolor 2>/dev/null || true

echo -e "${RED}Installed. Launch it from your app menu or run 'sudo update'.${NC}"
