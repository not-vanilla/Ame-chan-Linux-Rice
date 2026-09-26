# Overview
**This ricing setup should work in any distro, as long as it has:**
- GNOME 50.5
- GNOME Extensions Manager
- GNOME Tweaks
- Conky

**Showcase:**
<img width="1920" height="1080" alt="Desktop Showcase" src="https://github.com/user-attachments/assets/2f257ef3-8ece-4104-b29b-2a6fe6b54e0b" />

---

# Requirements:
There are a couple of requirements needed in order to make this Linux Ricing exactly the way it's shown.

**1. Important Extensions:**
  - User Themes (To Apply GTK Themes)
  - V-Shell (Allows a Vertical Workspace, just like in Pop!_OS)
  - Dash To Dock / Dash2Dock Animated (Adds a permanent dock)
  - Lockscreen Studio (Allow you to customize lockscreen)
  - AppIndicator and KStatusNotifierItem (Adds a system tray for background apps like Discord)

**2. Extra Extensions (Personal Additions):**
  - Desktop Cube (3D Desktop lol)
  - Extension List (Adds an icon to your topbar that shows your own extensions)
  - Burn My Windows (Adds effects on opening and closing windows)
  - Compiz Window Effect (Funny jiggle effects)
  - Coverflow Alt Tab (Adds a really cool animation to your Alt + Tab)
  - Customize Clock on Lockscreen (Self explanatory)

**3. GTK Theme and Conky Theme:**
  - [Graphite GTK Theme ](https://github.com/vinceliuice/Graphite-gtk-theme)
  - [Greystone Icon Theme](https://codeberg.org/StormRosenaa/GreyStone)
  - [Rastaban Conky Theme](https://www.gnome-look.org/p/1835282)

---

# Steps:
**1. Install Prerequisites**

Debian / Ubuntu / Mint:

```
sudo apt update
sudo apt install gnome-tweaks gnome-shell-extension-manager gnome-shell-extensions conky fastfetch sassc gnome-themes-extra gtk2-engines-murrine git
```

Fedora / Red Hat:

```
sudo dnf install gnome-tweaks extension-manager gnome-shell-extensions conky fastfetch sassc gnome-themes-extra gtk-murrine-engine git
```

Arch Linux:

```
sudo pacman -Syu --needed gnome-tweaks extension-manager gnome-shell-extensions sassc gnome-themes-extra gtk-engine-murrine git
```

**2. Installing Extensions**

After installing gnome-extension and Extensions Manager, you can either open it using terminal:

```extension-manager```

Or simply using application search bar (Window/Super button) to find it:
<img width="1125" height="467" alt="image" src="https://github.com/user-attachments/assets/d753c910-98a4-4312-a41a-78184f277dca" />

After opening the software, head to "Browse" section to search for the required Extensions (as listed above)
<img width="775" height="475" alt="image" src="https://github.com/user-attachments/assets/688fdc27-c3c6-4cbc-b9c3-74e47ef75ee2" />

Don't forget to enable the extensions after you've installed them! Configure them through the manager to your needs!
<img width="725" height="464" alt="image" src="https://github.com/user-attachments/assets/768383bf-5bdd-404c-a212-86b7280894ee" />

**3. Installing and Applying GTK Theme**

To install the Graphite GTK Theme, there's a built-in script that makes it easier to install to your system. 
First, clone the repository, change directory to the cloned repo, and then run the script.

```
git clone https://github.com/vinceliuice/Graphite-gtk-theme
cd Graphite-gtk-theme
./install.sh
```

There are also extra syntaxes provided by vinceliuice (Graphite GTK Theme Creator) depending on your needs:
```
-d, --dest DIR          Specify destination directory (Default: $HOME/.themes, with sudo: /usr/share/themes)

-n, --name NAME         Specify theme name (Default: Graphite)

-t, --theme VARIANT...  Specify theme color variant(s) [default|purple|pink|red|orange|yellow|green|teal|blue|all] (Default: grey)

-c, --color VARIANT...  Specify color variant(s) [standard|light|dark] (Default: All variants)

-s, --size VARIANT...   Specify size variant [standard|compact] (Default: standard variant)

-g, --gdm               Install GDM theme

-l, --libadwaita        Install link to gtk4 config for theming libadwaita

-u, --uninstall
-r, --remove            Uninstall/Remove themes or link for libadwaita

--tweaks                Specify versions for tweaks [nord|dracula|ferra|black|darker|rimless|normal]
                        (WORRING: 'nord', 'dracula', 'ferra' and 'darker' can not mix use with 'black'!)
                        1. nord:     Nord colorscheme version
                        2. dracula:  Dracula colorscheme version
                        3. ferra:    Ferra colorscheme version (https://github.com/casperstorm/ferra)
                        4. black:    Blackness colorscheme version
                        5. darker:   Darker (default|nord|dracula|ferra) color version (black option can not be darker)
                        6. rimless:  Remove the 2px outline about windows and menus
                        7. normal:   Normal sidebar style (Nautilus)
                        8. float:    Float gnome-shell panel style
                        9. colorful: Colorful gnome-shell panel style

--round                 Change theme round corner border-radius [Input the px value you want] (Suggested: 2px < value < 16px)
                          1. 3px
                          2. 4px
                          3. 5px
                          ...
                          13. 15px

-h, --help              Show help
```

So let's say you wanted a dark theme, a nord color palette, and rimless windows, then:

```./install.sh --theme nord --color dark --rimless```


Personally, this setup uses dark theme, retains the rim, and pretty much just the classic graphite color pallette, so the command is:

```./install.sh --color dark```

To apply it, head over to GNOME Tweaks through terminal:

```gnome-tweaks```

Or again, you can find it through your own application search bar (Window/Super Key):
<img width="1125" height="467" alt="image" src="https://github.com/user-attachments/assets/4f361bb7-a663-481f-8311-d3511d06527d" />

Then head to appearance section, choose and then apply the theme:
<img width="965" height="565" alt="image" src="https://github.com/user-attachments/assets/202db538-2f16-43de-95e5-611e519596f9" />


**4. Installing and Applying Icon Theme**

Head over to the [GreyStone repository](https://codeberg.org/StormRosenaa/GreyStone) and install the tar.gz (you can choose either circle or classic)

Extract the tar.gz file on your file manager and copy the folder to move into ```~/.local/share/icons/``` and then open GNOME Tweaks to apply:
<img width="673" height="397" alt="image" src="https://github.com/user-attachments/assets/7e521762-9a48-4d40-ab51-a401e97828a4" />
<img width="961" height="616" alt="image" src="https://github.com/user-attachments/assets/2379fc50-2bcf-4981-92d8-1cef089c936f" />

