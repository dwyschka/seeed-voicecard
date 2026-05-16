# ReSpeaker 6-Mic + Linux Voice Assistant Setup

> Tested on: Raspberry Pi (aarch64), Debian Trixie, Kernel 6.18, PipeWire 1.4.2  
> Assumes seeed-voicecard driver is already installed and card appears as `seeed8micvc`.

---

## Known Issues

### Race Condition: Channel Init

The AC108 driver has a known race condition on startup — if PipeWire opens the hardware before a first capture occurs, channels are disordered (only CH0 active, rest silent). Fix: run a dummy capture before PipeWire starts.

### Card Name

On Kernel 6.x the card registers as `seeed8micvc` (not `seeed8micvoicec` as in older kernels). Fix any references:

```bash
sudo sed -i 's/seeed8micvoicec/seeed8micvc/g' /etc/asound.conf
```

### Digital Volume

Default digital volume is 160/255 (~-15dB). Set to maximum:

```bash
for i in 1 2 3 4 5 6 7 8; do
  amixer -c seeed8micvc sset "CH${i} digital volume" 255
done
sudo alsactl store 1
```

---

## 1. Fix: Channel Init Before PipeWire

```bash
sudo tee /usr/local/bin/respeaker-init.sh << 'EOF'
#!/bin/bash
sleep 5
arecord -D hw:seeed8micvc -f S32_LE -r 16000 -c 8 -d 1 /dev/null 2>/dev/null
EOF
sudo chmod +x /usr/local/bin/respeaker-init.sh

sudo tee /etc/systemd/system/respeaker-init.service << 'EOF'
[Unit]
Description=ReSpeaker Channel Init
After=sound.target
Before=pipewire.service pipewire-pulse.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/respeaker-init.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable respeaker-init.service
```

---

## 2. ALSA Profile for PipeWire

Install the Seeed ALSA card profile so PipeWire uses the correct 8ch mapping:

```bash
# Profile set
sudo cp seeed-voicecard/pulseaudio/pulse_config_6mic/seeed-voicecard.conf \
  /usr/share/alsa-card-profile/mixer/profile-sets/

# Required path files
sudo tee /usr/share/alsa-card-profile/mixer/paths/seeed-8ch.conf << 'EOF'
[General]
priority = 100
description = Seeed 8ch Input

[Element Capture]
switch = mute
volume = merge
override-map.1 = all
override-map.2 = all-left,all-right
EOF

sudo tee /usr/share/alsa-card-profile/mixer/paths/seeed-2ch.conf << 'EOF'
[General]
priority = 100
description = Seeed 2ch Output

[Element Master]
switch = mute
volume = merge
override-map.1 = all
override-map.2 = all-left,all-right
EOF

# udev rule to assign profile to card
sudo tee /etc/udev/rules.d/91-seeed-voicecard.rules << 'EOF'
SUBSYSTEM=="sound", ACTION=="change", KERNEL=="card*", ATTR{id}=="seeed8micvc", ENV{ACP_PROFILE_SET}="seeed-voicecard.conf"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=sound
```

---

## 3. PipeWire Configuration

PipeWire must run at 16kHz to match the AC108 native rate, otherwise nodes stay suspended and recording hangs.

```bash
mkdir -p /home/pi/.config/pipewire/pipewire.conf.d/

cat > /home/pi/.config/pipewire/pipewire.conf.d/voice-assistant.conf << 'EOF'
context.properties = {
    default.clock.rate = 16000
    default.clock.allowed-rates = [ 16000 48000 ]
    default.clock.quantum = 1024
    default.clock.min-quantum = 32
    default.clock.max-quantum = 2048
}
EOF
```

---

## 4. Virtual Mono Mix Source

LVA (via the `soundcard` library) cannot natively mix 8 channels to mono. Create a virtual PulseAudio source via a systemd user service:

```bash
mkdir -p /home/pi/.config/systemd/user/

cat > /home/pi/.config/systemd/user/respeaker-mix.service << 'EOF'
[Unit]
Description=ReSpeaker Virtual Mix Source
After=pipewire-pulse.service
Requires=pipewire-pulse.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=/bin/sleep 3
ExecStart=/bin/bash -c '\
  pactl load-module module-null-sink \
    sink_name=respeaker_mix \
    sink_properties=device.description=ReSpeaker-Mix \
    rate=16000 channels=1 channel_map=mono && \
  pactl load-module module-loopback \
    source=alsa_input.platform-soc_sound.seeed-8ch \
    sink=respeaker_mix \
    rate=16000 channels=1 channel_map=mono && \
  pactl set-default-source respeaker_mix.monitor'
Environment=XDG_RUNTIME_DIR=/run/user/1000
Environment=PULSE_SERVER=/run/user/1000/pulse/native

[Install]
WantedBy=default.target
EOF

chown -R pi:pi /home/pi/.config/systemd
su - pi -c "XDG_RUNTIME_DIR=/run/user/1000 systemctl --user daemon-reload"
su - pi -c "XDG_RUNTIME_DIR=/run/user/1000 systemctl --user enable --now respeaker-mix.service"
```

Verify:

```bash
su - pi -c "XDG_RUNTIME_DIR=/run/user/1000 pactl list sources short"
# Should show: respeaker_mix.monitor  float32le 1ch 16000Hz  RUNNING
```

---

## 5. Linux Voice Assistant (.env)

```bash
# Audio — use PulseAudio default (respeaker_mix.monitor is set as default source)
AUDIO_INPUT_DEVICE=default

# Gain & noise suppression (WebRTC)
MIC_AUTO_GAIN=15
MIC_NOISE_SUPPRESSION=1
```

> Do not use `AUDIO_INPUT_DEVICE=respeaker_mix.monitor` directly — the `soundcard`
> library matches by display name, not PulseAudio source ID. Setting it to `default`
> works reliably because `respeaker_mix.monitor` is set as the PulseAudio default source.

---

## 6. Verify Audio Quality

```bash
# Record via ALSA directly (sanity check — speak while recording)
arecord -D ac108 -f S32_LE -r 16000 -c 8 -d 5 /tmp/raw8.wav
sox /tmp/raw8.wav -n stats 2>&1 | head -4
# CH1-CH6 should all show signal (RMS around -75 to -77 dB in silence)

# Record via PipeWire
su - pi -c "XDG_RUNTIME_DIR=/run/user/1000 pw-record \
  --target=alsa_input.platform-soc_sound.seeed-8ch \
  --rate=16000 --channels=6 /tmp/pw_test.wav" &
sleep 5 && kill $!
aplay /tmp/pw_test.wav
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `arecord -l` empty | DKMS build failed | Check `/var/lib/dkms/seeed-voicecard/0.3/build/make.log` |
| Only CH0 active, rest silent | Race condition on AC108 init | Ensure `respeaker-init.service` runs before PipeWire |
| PipeWire nodes stay SUSPENDED | Clock mismatch (48kHz vs 16kHz) | Set `default.clock.rate = 16000` in PipeWire config |
| `soundcard` stream hangs / Status 3 | PipeWire node never activates | Restart PipeWire after clock config change |
| `no soundcard with id X` | Wrong device name or service not yet loaded | Use `default` and set default source via `pactl` |
| `I2S SYNC error` in dmesg | Wrong card name in asound.conf | `sed -i 's/seeed8micvoicec/seeed8micvc/g' /etc/asound.conf` |
| Very quiet audio | Digital volume at 160/255 | Set all CH digital volumes to 255 via `amixer` |
| Multiple `respeaker_mix.monitor` entries | Service loaded multiple times | Unload all with `pactl unload-module` then restart service |
