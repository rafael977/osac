# OS as Code

A local Ansible project for managing this machine.

Install Ansible on Fedora and run the playbook from this directory.

```sh
sudo dnf install ansible-core
ansible-galaxy collection install -r requirements.yml
ansible-playbook local.yml -K
```

The `base` role installs the core Fedora package groups. Run `ansible-playbook local.yml -K --tags base --check` to preview that role.

The optional `noctalia` role adds the Terra repository and installs Umbriel, Noctalia, Noctalia Greeter, greetd, Luciole, Ghostty and supporting desktop packages. It configures the `default_session` of `/etc/greetd/config.toml` to run `/usr/bin/noctalia-greeter-session` as `greetd`. Run the role explicitly using its tag.

```sh
ansible-playbook local.yml -K --tags noctalia
ansible-playbook local.yml -K --tags all,noctalia
```

On the first run, check mode previews the Terra configuration and graphical boot target. It skips package installation and greetd configuration and enablement until their prerequisites are in place.

The role enables greetd as the display manager and sets `graphical.target` as the default boot target. The new display manager takes effect at the next reboot. In your Umbriel configuration, add `noctalia` to `[general].autostart` and point the terminal keybinding to `ghostty`. See the [Umbriel setup guide](https://docs.noctalia.dev/noctalia/compositor-settings/umbriel/).

The `apps` role installs Flatpak, enables the system-wide Flathub repository and installs Firefox.

```sh
ansible-playbook local.yml -K --tags apps
```
