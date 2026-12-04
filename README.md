# Bürokat

Your whole business in one box: CRM and invoicing (Dolibarr), files and
calendars (Nextcloud), online office (Collabora), website (Joomla) and Git
(Gitea), behind one control panel, on a server you own.

Product page: [www.burokat.com](https://www.burokat.com)  
Check `releases` to download ISO files.

This release is a complete operating system. Boot the ISO, answer two
questions, and the machine comes up with every app running. No internet
connection is needed during installation: everything is on the ISO.

## Control Panel

### Dashboard

![Dashboard](./docs/dashboard.en.png)

### Applications

![Applications](./docs/apps.en.png)

## Downloads

| File                              | Use it for                                  |
| --------------------------------- | ------------------------------------------- |
| `burokat-0.1.0-x86_64.iso`        | New installs: write to a USB stick or attach to a virtual machine |
| `burokat-0.1.0-x86_64.iso.sha256` | Checking that the download is complete and unchanged |

Check the download before you use it. Keep both files in the same folder:

```bash
sha256sum -c burokat-0.1.0-x86_64.iso.sha256
```

It should print `OK`. On Windows, run
`Get-FileHash burokat-0.1.0-x86_64.iso` in PowerShell and compare the result
with the contents of the `.sha256` file.

## What you need

- A 64-bit (x86_64) PC or virtual machine. UEFI and legacy BIOS both work.
- Recommended: 4 CPU cores, 8 GB RAM and a 64 GB disk. The system and apps
  take about 15 GB before you add any data.
- A USB stick of at least 8 GB, for installing on real hardware.
- A wired network with DHCP (a normal office or home router).

> **The disk you install to is erased completely.** Use a machine, or a disk,
> that holds nothing you need.

## Installing

1. **Write the ISO to a USB stick** with [Fedora Media Writer](https://fedoraproject.org/workstation/download),
   [balenaEtcher](https://etcher.balena.io/) or `dd`. Copying the file onto the
   stick does not work. For a virtual machine, attach the ISO as a CD/DVD.
2. **Boot from it.** On most PCs a key such as F12, F11 or Esc opens the boot
   menu at power-on.
3. **Choose the disk.** A text screen lists the disks that can be used (the
   USB stick is left out). Enter its number, then type `ERASE` to confirm.
4. **Choose the admin password.** It needs at least 10 characters: letters,
   digits and `!#$%&()*+,-./:;<=>?@^_{|}~`. Spaces, quotes and backslashes are
   not allowed. The keyboard layout on this screen is US English. Keep this
   password safe. It signs you in to the control panel and to the machine
   itself as `admin`.

The rest runs on its own and takes a few minutes. The machine then restarts
into Bürokat. Remove the USB stick when it does.

On the first start Bürokat sets itself up and loads the apps, which takes a
few more minutes. When it is ready, the screen shows the address of the
control panel.

## First steps

1. **Make the names work on your network.** Each app has its own address
   under `burokat.lan` (for example `cloud.burokat.lan`). Either set your
   router's DHCP "DNS server" to the Bürokat machine and enable Bürokat's
   built-in DNS (see below), or add the names to the hosts file of each
   computer:

   ```
   192.168.1.50 burokat.lan cloud.burokat.lan office.burokat.lan erp.burokat.lan cms.burokat.lan git.burokat.lan
   ```

   Replace `192.168.1.50` with the address shown on the Bürokat screen.
2. **Install the certificate.** Open `http://burokat.lan/ca.crt`, or the
   control panel's **Certificate** page, and follow the steps for your device.
   This is needed once per device so that browsers trust Bürokat.
3. **Sign in** at `https://burokat.lan` as `admin` with the password you chose
   during installation. From the control panel you can add users and choose
   which apps each one may use.

| Address                      | App                     |
| ---------------------------- | ----------------------- |
| `https://burokat.lan`        | Control panel           |
| `https://cloud.burokat.lan`  | Files and calendars     |
| `https://erp.burokat.lan`    | CRM and invoicing       |
| `https://cms.burokat.lan`    | Website                 |
| `https://git.burokat.lan`    | Git (SSH on port 2222)  |

### Built-in DNS (optional)

Sign in on the machine's console or over SSH as `admin`, open
`/var/lib/burokat/.env` with `sudo`, and remove the `#` in front of these two
lines and fill in the machine's address:

```
COMPOSE_PROFILES=dns
BUROKAT_LAN_IP=192.168.1.50
```

Then run:

```bash
sudo firewall-cmd --permanent --add-service=dns && sudo firewall-cmd --reload
sudo burokat restart
```

Finally, set your router's DHCP "DNS server" to the machine's address. Every
device on the network then finds Bürokat by name.

## Looking after the machine

Sign in on the console or over SSH as `admin`:

| Command                        | What it does                              |
| ------------------------------ | ----------------------------------------- |
| `sudo burokat info`            | Address, version and where things are     |
| `sudo burokat status`          | Whether the services and apps are running |
| `sudo burokat logs [app]`      | Recent log messages                       |
| `sudo burokat restart`         | Restart all apps                          |
| `sudo burokat backup`          | Make a backup now                         |
| `sudo burokat upgrade FILE`    | Install an update file                    |
| `sudo burokat rollback`        | Go back to the previous version           |

Backups run every night at 02:30 and are stored in `/var/backups/burokat`.
Copy them to another place regularly. A backup on the same disk does not
protect you if the disk fails.

## Updating

Later releases include an update file, `burokat-os-<version>.ociarchive`, next
to the ISO. You don't need to reinstall. Copy the file to the machine (for
example on a USB stick), then run:

```bash
sudo burokat upgrade /path/to/burokat-os-<version>.ociarchive
sudo systemctl reboot
```

Your data and settings are kept. If something is wrong after the update,
`sudo burokat rollback` and a restart return to the version you had before.

## Good to know

- The time zone is set to Europe/Istanbul and the network to DHCP. Give the
  machine a fixed address in your router so that the names above keep
  pointing to it.
- The firewall allows only SSH, HTTP, HTTPS and Git over SSH (port 2222).
