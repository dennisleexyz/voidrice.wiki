Programs I use for everything:

This wiki will be a place for notes about the programs/software I do and
don't use. I will be updating this over time. All of the empty headings
are sections that I do eventually want to fill in.

Each section will begin with what I currently use in that category and
continue with notes about other programs in approximate descending order
of how likely I am to use them. This will just be my opinions about the
software really, not really explaining the software itself.

# Theming
I have a rudimentary dynamic wallpaper script set up.  Eventually I want
to have automatic day/night themes for everything.  Ideally this is done
through Xresources and GTK/Qt, to minimize complexity. Also automatic
display settings, via xbacklight and xrandr.

# Display Server
## X
Tearing is mitigated with a compositor (*xcompmgr*). Apparently bloated,
but works with every window manager and OS I might want to use, and
programs I already use like *xcape*, *xrandr*, *xbacklight*,...

## Wayland
Apparently doesn't tear and is less bloated. But doesn't support BSD,
and isn't supported by X-specific programs and most tiling window managers.

# OS/Distro
AUR is nice, but maybe I wouldn't miss it too much. Linux options
considered below all have GNU coreutils and glibc for pragmatic
compatibility reasons, but maybe I don't actually need them, idk.

## Manjaro
I'm currently using Manjaro i3 minimal with Calamares, but Manjaro is
literally unironically bloat and I won't be installing it again because
I just end up having to remove stuff like pamac, LightDM and Pale Moon.

## Void
Seems to be close to Debian in its level of freetardism (nonfree repo
disabled by default, and less strict with semi/partially free programs)
which is basically perfect for me personally. *xbps* and *xbps-src* seem
nice.

## Parabola
Was trying to use install this before I ended up installing Manjaro
instead. Seems like the install ISO was broken then and still broken
now. To get a few proprietary bits, I could probably go with one of 3
things.
- AUR
- Custom *pacman* repo
- Mix and match repos (franken-distro)
So I probably wouldn't go for Arch or other Arch-based distros.

## Gentoo
Seems nice, compiling packages to suit my needs, and can specify which
licenses I want to accept. But it seems like it'd be harder to maintain,
idk haven't looked too much into it.

## {Hyperbola|Open|Free}BSD
BSDs seem based, if I end up trying one without finding any
compatibility problems with all the software I want to run I'll probably
use it as my main OS.

# Window Manager
## i3
I use this one now, but I'd like to try an automatic tiler and hopefully
one where I can change the colors automatically without restarting.

## dwm
Seems closest to what I ultimately want, with stack-based layout and
patches for things like tab layout and swallow.

## bspwm
Shell-based config seems nice, and I like the idea of having separate
bar and hotkey daemon.

# Browser
Trying to manage configs and data for Chrome and Firefox based browsers
is seriously annoying. The IceCat config (should work on other
Firefox-based browsers) in this repo fixes some minor annoyances, but I
wish I could specify extensions to be installed without including the
actual executable.

I feel like a Firefox base is probably best for now, for things like
userChrome.css, containers, and some better extensions.

## IceCat
I actually ended up disabling LibreJS, TPRB, and the "Workarounds for
nonfree JS" because I got annoyed at them. Maybe I'll care more about my
privacy later and re-enable them, but for now, I guess I'm just using
non-spyware Firefox LTS with a bit of extra hardening. I've actually
found that it won't display some websites correctly though, so maybe
I'll switch to one of the options below.

I wasn't able to copy my profile from regular Firefox without issues at
first when I installed `icecat-bin` (AUR), which was on version 60. I
installed `icecat` (AUR) from source which is on version 68 and that
fixed everything.

Note: looks like the "Standard" content blocking is actually stronger
than "Strict" because the latter only blocks 3rd party tracking cookies,
while the former blocks all 3rd party cookies. I have it on "Strict" to
avoid breaking things I use.

### Addons
I have AdNauseam, Tridactyl, Redirect Bypasser, Invidition, Browserpass,
Linkificator, Dark Reader, and Buster.
* Note: The built-in content blocker seems to catch most (but not) things
  before they get to AdNauseam.
* Tridactyl is apparently the most full-featured addon for vim bindings
  within the new WebExtensions system.
* Privacy Redirect supports Chromium and has Instagram and Maps
  redirects, but the benefit of Invidition is selecting instances from a
  list and it's better for switching between instances because it
  redirects other instances to your preferred one, unlike Privacy
  Redirect.
* I used PassFF at first and it's apparently lighter. But unlike
  Browserpass, it doesn't support reading domain and username from the
  folder and file name, which is my preferred way of organization.

## Waterfox
Has a few extra features and reduced Mozilla garbage, but still probably
needs some user.js tweaks. I put this over LibreWolf for now because of
old addon support. But maybe that won't actually be useful to me, I'll
see.

## LibreWolf
Based on current versions of Firefox, which is probably best for
compatibility. Appears to be private enough to use without user.js
tweaks.

## qutebrowser
I think it's only a matter of time before I switch to this one, after
learning about some of the things it's capable of. Actually has a sane
way to configure it, and extensions are on the way!

## ungoogled-chromium
Probably the best and only completely private Chromium-based browser.

## Brave
This is my current backup browser and I don't expect it to become
anything more.

## Pale Moon

# Terminal Emulator
## st
The latest version `0.8.3` with *scroll* seems to have solved one of my
two complaints, which was how it truncated output when you made the
window narrower. If it can change color schemes without restarting, this
will become the perfect terminal for me.

## Alacritty, Termite
Live retheming and text rewrapping, but unfortunately no
support for Xresources/ligatures.

# File Manager
## lf
Fast, but I haven't quite gotten everything that I wanted from *ranger*
out of it. Bulkrename works with an external tool. Image previews can
probably be made to work, but I haven't really looked into it.

## ranger
Slow, but I find that it handles previews and file opening better than
*lf* for some file types.

# Password Manager
## pass
Works perfectly with dmenu and browsers.

## KeePass
KeePass is a decent FOSS option. It's serverless, so it's just a file;
sync it however you want. I used to use KeePassXC (desktop) and
KeePassDX (mobile), but there are tons of clients available for
everything.
