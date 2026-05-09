cat > README.md << 'EOF'
# Pi 5 Headless Optimizasyon

Raspberry Pi 5 — Pi OS Lite 64-bit için SSH/Ethernet-only optimizasyon scripti.

## Kullanım

```bash
sudo bash pi5-optimize.sh
```

NetworkManager → systemd-networkd geçişi ile:

```bash
sudo SWITCH_NM=1 bash pi5-optimize.sh
```

## Ne Yapar?
- Gereksiz servisleri kapatır
- WiFi/Bluetooth kernel modüllerini blacklist'e alır
- Swap'ı tamamen kapatır
- /tmp ve /var/log RAM'e alır
- SD kart yazma işlemlerini minimuma indirir
EOF
