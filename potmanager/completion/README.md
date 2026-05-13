# PotManager Bash Completion

Script bash completion untuk aplikasi PotManager Docker Template Manager.

## Instalasi

```bash
# Instalasi otomatis
chmod +x potmanager/completion/install.sh
./potmanager/completion/install.sh

# Atau instalasi manual
source potmanager/completion/potmanager-completion.bash
```

## Penggunaan

```bash
./app.py <TAB>                    # Melengkapi command
./app.py inspect <TAB>            # Melengkapi nama honeypot
./app.py up <TAB>                 # Melengkapi honeypot atau --all
./app.py clean --all <TAB>        # Melengkapi opsi
```

## Uninstall

```bash
./potmanager/completion/uninstall.sh
```

## File yang Tersedia

- `potmanager-completion.bash` - Script bash completion
- `install.sh` - Script instalasi
- `uninstall.sh` - Script uninstall
- `README.md` - Dokumentasi ini

## Troubleshooting

Jika completion tidak bekerja:

1. Restart shell atau jalankan: `source ~/.bashrc`
2. Pastikan bash completion terinstall: `sudo apt-get install bash-completion`
3. Test manual: `source potmanager/completion/potmanager-completion.bash`
