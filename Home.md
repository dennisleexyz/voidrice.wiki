This wiki will be a place for notes about the programs/software I do and don't use. I will be updating this over time.

Each section will begin with what I currently use in that category and continue with notes about other programs in approximate descending order of how likely I am to use them. This will just be my opinions about the software really, not really explaining the software itself.

# Distro
Arch-based distros are the only ones on my radar really. I like having up-to-date software in the repos and AUR support on top of that, and I haven't seen anything that would make me want to give that up. But really, all distros are the same anyway.
## Manjaro
I installed Manjaro i3 Minimal with Calamares. I will probably go the Arch way next time, considering that I ended up just uninstalling things like pamac, LightDM and Pale Moon. Also, I will probably be on a different window manager by then (more on that later).
## Parabola
I was going to switch to this one at first, but I had some issues getting it installed. But I will in all likelihood be on this one next time around.
## Arch/Artix
I figure that even for the proprietary stuff, I can just add Arch or Manjaro mirrors to the pacman config in Parabola. So these are only options if that doesn't work or if Parabola gives me issues, really.

# Browser
Trying to manage configs and data for Chrome and Firefox based browsers is seriously annoying. The Icecat config (should work on other Firefox-based browsers) in this repo fixes some minor annoyances, but I wish I could specify extensions to be installed without including the actual executable.
## Icecat
I actually ended up disabling LibreJS, TPRB, and the "Workarounds for nonfree JS" because I got annoyed at them. Maybe I'll care more about my privacy later and re-enable them, but for now, I guess I'm just using non-spyware Firefox LTS with a bit of extra hardening. I wasn't able to copy my profile from regular Firefox without issues at first when I installed `icecat-bin` (AUR), which was on version 60. I installed `icecat` (AUR) from source which is on version 68 and that fixed everything. Note: looks like the "Standard" content blocking is actually stronger than "Strict" because the latter only blocks 3rd party tracking cookies, while the former blocks all 3rd party cookies. I have it on "Strict".

For addons, I have AdNauseam, Tridactyl, Redirect Bypasser, Privacy Redirect, PassFF, Linkificator, Dark Reader, and Buster.
* The built-in content blocker seems to catch most (but not) things before they get to AdNauseam, so I'll probably pick one or the other.
## qutebrowser
I think it's only a matter of time before I switch to this one, after learning about some of the things it's capable of. Actually has a sane way to configure it, and extensions are on the way!
## ungoogled-chromium
## Brave
## LibreWolf
## Waterfox
## Pale Moon
# Terminal Emulator
## st
Two minor annoyances have left me to consider the other options: no text rewrapping on window resize, and no live retheming.
## Alacritty
## Termite
## Kitty