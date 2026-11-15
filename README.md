# Overview
**This is my personal GNOME ricing setup, designed to recreate a Pop!_OS-inspired desktop environment. It should work on most, if not all distributions, provided the required dependencies are available:**
- GNOME 50.5
- GNOME Extensions Manager
- GNOME Tweaks
- Conky

> [NOTE]
> This setup is primarily tested only for GNOME 50.5. Extension compatibility may vary across GNOME versions and distributions, but they'll be pretty similar regardless.

**Showcase:**
<img width="1920" height="1080" alt="Desktop" src="https://github.com/user-attachments/assets/de98667d-f526-4092-b19b-6c543bad0aa4" />

---

# Requirements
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
  - [Rastaban Conky Theme](https://www.gnome-look.org/p/1835282) (Already provided in the .config file)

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

```
extension-manager
```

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
./install.sh --color dark --size compact
```
This setup uses dark theme, retains the rim, compact size, and pretty much just the classic graphite color pallette.

There are also extra relevant syntaxes provided by vinceliuice (Graphite GTK Theme Creator) depending on your needs (for more details, you could visit [their repository](https://github.com/vinceliuice/Graphite-gtk-theme)):
```
-t, --theme VARIANT...  Specify theme color variant(s) [This setup uses default]
-c, --color VARIANT...  Specify color variant(s) [This setup uses dark]
-s, --size VARIANT...   Specify size variant [This setup uses compact]
-g, --gdm               Install GDM theme
-h, --help              Show help [For other commands]
```

If you wanted the default with nothing added, simply use this command instead:

```
./install.sh
```

To apply it, head over to GNOME Tweaks through terminal:

```
gnome-tweaks
```

Or again, you can find it through your own application search bar (Window/Super Key):
<img width="1125" height="467" alt="image" src="https://github.com/user-attachments/assets/4f361bb7-a663-481f-8311-d3511d06527d" />

Then head to appearance section, choose and then apply the theme:
<img width="965" height="565" alt="image" src="https://github.com/user-attachments/assets/202db538-2f16-43de-95e5-611e519596f9" />


**4. Installing and Applying Icon Theme**

Head over to the [GreyStone repository](https://codeberg.org/StormRosenaa/GreyStone) and install the tar.gz (you can choose either circle or classic)

Extract the tar.gz file on your file manager and copy the folder to move into ```~/.local/share/icons/``` and then open GNOME Tweaks to apply:

<img width="673" height="397" alt="image" src="https://github.com/user-attachments/assets/7e521762-9a48-4d40-ab51-a401e97828a4" />

<img width="961" height="616" alt="image" src="https://github.com/user-attachments/assets/2379fc50-2bcf-4981-92d8-1cef089c936f" />


**5. Installing and Applying Conky Theme**

First, find and install your desired conky theme on websites like [gnome-look](https://www.gnome-look.org/browse?cat=124&ord=latest) then extract the tar.gz/tar.xz file you've downloaded. Head over to files and move the extracted folder into ```~/.config/conky/``` and now you can use the theme right away! 

In this setup, I am using the [Rastaban theme by CLOSEBOX73X](https://www.gnome-look.org/p/1835282) and to run it, you'll need to use the command ```conky -c ~/.config/conky/foldername/nameoffile.conf``` so you want to target the .conf file provided in that specific conky theme.

To apply the theme this setup is using, you can just use the following command:
```
conky -c ~/.config/conky/Rastaban/Rastaban.conf & disown
```

To configure your conky theme, like its colors and stuff, you can open the .conf file on any text editor of your choice. You can simply install and use my setup from the repo though, it should have comments on which section to edit and what each section does. Hopefully that helps!

You can also enable autostart app for it, so it can automatically open every boot by copying the command for it. But because conky tends to bug when it is executed immediately after booting, it's best to add a delay before the conky initializes itself:

```
sh -c "sleep 5 && conky -c ~/.config/conky/Rastaban/Rastaban.conf"
```


**6. Fastfetch Configuration (Optional)**

First, you'll need to install fastfetch in your system.

Debian:

```
sudo apt update
sudo apt install fastfetch
```

Fedora / Red Hat:

```
sudo dnf install fastfetch
```

Arch Linux:

```
sudo pacman -S fastfetch
```

You can also use neofetch, but the config file used for fastfetch is incompatible with neofetch.

To customize your fastfetch, you can head find some custom configurations on [the fastfetch github topic](https://github.com/topics/fastfetch?l=css&o=asc&s=stars) or you can also use the setup I provided in the repository.

To apply the downloaded theme, you can head over to ```~/.config/fastfetch/``` and open the ```config.jsonc``` to paste the content from your downloaded config.jsonc file.

Extra note: If your fastfetch config has an ASCII art, it is usually paired with a secondary file with no extension that contains the ASCII art in that specific theme.

<img width="282" height="150" alt="image" src="https://github.com/user-attachments/assets/15ea8f04-6f24-44f2-8bae-d7e403f1645a" />

---

# Important Credits

[Wallpaper Art by Paroro](https://x.com/Parorou/status/2051685210408812648) (+ edits by me)

[Graphite GTK Theme by vinceliuice](https://github.com/vinceliuice/Graphite-gtk-theme)

[Greystone Icon Theme by Storm Rosenaa](https://codeberg.org/StormRosenaa/GreyStone)

[Rastaban Conky Theme by CLOSEBOX73X](https://www.gnome-look.org/p/1835282)


**Tested Distros:**
- Debian GNU/Linux (Sid)
- Ubuntu 26.04
