There are multiple options to paste the emojis automatically on Wayland.

## Option 1 (Should work for all desktop environments)

Automatically paste content on other apps is not possibile on Wayland without an additiona configuration.

Smile relies on [dotool](https://sr.ht/~geb/dotool/), which is way easier to set-up compared to alternatives like `ydotool`.


### Step 1: install `dotool`

Packages are available for Arch and other system, read more here:
https://sr.ht/~geb/dotool/

1. Download `dotool`

```
git clone https://git.sr.ht/~geb/dotool
```

2. Install requirements

```bash
# Ubuntu
sudo apt install go libxkbcommon-devel scdoc

# Fedora
sudo dnf install go libxkbcommon-devel scdoc
```

3. Build and install

```bash
cd dotool
./build.sh && sudo ./build.sh install
sudo udevadm control --reload && sudo udevadm trigger
```

4. Add yourself to the input group

```bash
groupadd -f input
usermod -a -G input $USER
```

5. Restart the computer

### Step 2: Install the `smile-autopaste.service`



## Option 2 (GNOME)

Use the GNOME extension, requires Smile 2.4.0 or greater.

<a href="https://extensions.gnome.org/extension/6096/smile-complementary-extension" align="center">
  <img width="200" src="https://raw.githubusercontent.com/mijorus/smile/refs/heads/master/docs/gnome-extension.svg">
</a>