# cosmic-nix — NixOS Configurations for the COSMIC Desktop Environment

> Declarative NixOS flake configurations for machines running the **COSMIC** desktop environment (by System76).

## 📖 About This Repository

This repository contains **NixOS system configurations** specifically tailored for the [COSMIC desktop environment](https://cosmic.system76.com/) — a modern, productivity-focused desktop built with GTK, Rust, and Wayland.

Each machine in this repository is configured as a self-contained Nix flake, enabling fully reproducible system setups with declarative infrastructure.

## 🖥️ Host Machines

| Host | Description |
|------|-------------|
| **PD-G4BK722** | Desktop machine running COSMIC with SDDM, PipeWire, system76 drivers |
| **PD-JMP7YY2** | Laptop with COSMIC + Chrome Remote Desktop support (CRD module) |

## 🏗️ Repository Structure

```
cosmic-nix/
├── PD-G4BK722/                  # Desktop machine configuration
│   ├── flake.nix                # Flake entry point — NixOS Cosmic + nixvim
│   ├── configuration.nix        # Full system configuration
│   └── hardware-configuration.nix  # Auto-generated hardware profile
├── PD-JMP7YY2/                  # Laptop machine configuration
│   ├── flake.nix                # Flake entry point
│   ├── configuration.nix        # Full system config
│   ├── hardware-configuration.nix  # Auto-generated hardware profile
│   ├── crd.nix                  # Chrome Remote Desktop module
│   └── chrome-remote-desktop.nix.tempmal
├── journals/                    # System administration journal entries
│   ├── 2025_04_22.md
│   └── 2025_07_01.md
├── .vscode/settings.json        # VS Code workspace settings
├── LICENSE.md                   # MIT License
└── README.md                    # This file
```

## 🛠️ Technical Stack

| Component | Stack |
|-----------|-------|
| OS | NixOS 24.05 |
| Desktop Environment | COSMIC (via `nixos-cosmic` flake) |
| Window Manager | COSMIC native (GTK/Rust/Wayland) |
| Editor | nixvim (via `dc-tec/nixvim` flake) |
| Bootloader | systemd-boot + UEFI |
| Display Manager | SDDM (COSMIC greeter) |
| Audio | PipeWire + PulseAudio compatibility |
| Networking | NetworkManager |
| Timezone | America/New_York |
| Locale | en_US.UTF-8 |

## 🔧 Setup Instructions

### Prerequisites
- NixOS 24.05+ with flakes enabled
- UEFI boot with GPT partitioning
- Internet connection for initial setup

### Building a Configuration

```bash
# For PD-G4BK722 (desktop)
sudo nixos-rebuild switch --flake .#PD-G4BK722

# For PD-JMP7YY2 (laptop)
sudo nixos-rebuild switch --flake .#PD-JMP7YY2
```

### Adapting for Your Machine

1. Copy the desired host folder (`PD-G4BK722` or `PD-JMP7YY2`)
2. Rename it to your system's hostname
3. Generate your hardware config:
   ```bash
   nixos-generate-config --show-hardware-config > hosts/<hostname>/hardware-configuration.nix
   ```
4. Update the hostname in `configuration.nix`
5. Update the flake.nix to reference your hostname
6. Build and switch: `sudo nixos-rebuild switch --flake .#<hostname>`

## 📝 COSMIC Desktop Features

This configuration enables the full COSMIC experience including:
- **COSMIC Desktop Environment** — Native Rust/GTK/Wayland desktop
- **COSMIC Greeter** — Login screen via SDDM
- **nixvim Integration** — Neovim with NixOS module support
- **System76 Driver Support** — Hardware acceleration and power management
- **Full Application Suite** — Firefox, VS Code, Bitwarden, GitKraken, and more

## 📜 License

This project is licensed under the [MIT License](LICENSE.md).

## 🤝 Contributing

These configurations are personal and hardware-specific. Feel free to fork and adapt them for your own setup. Open an issue if you encounter problems or have suggestions for improvements.
