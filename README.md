# steam-setup

Installs Valve's Steam client on Debian and Ubuntu (amd64) from Valve's official
apt repository. Steam is not redistributed here; apt downloads it from Valve and
keeps it updated.

```sh
sudo apt install steam-setup
sudo steam-setup
```

or use the **Install Steam** entry in the application menu.

Installing the package only configures Valve's repository. `steam-setup` enables
the i386 architecture and installs `steam-launcher`.

Removing the package also removes the repository entry it added, unless
`steam-launcher` has been installed.

This project is not affiliated with or endorsed by Valve. Steam is a trademark of
Valve Corporation.
