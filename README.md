# elish UEFI port

This repository contains only the Xiaomi Pad 5 Pro Wi-Fi (`elish`, SM8250-AC)
platform overlay for Mu-Silicium. It is not a complete EDK2 checkout and does
not include vendor firmware binaries.

## Base checkout

Use the matching upstream tree at commit
`1f6a1520f84c699a6f748e7b0b0ee72b79c7997b`:

```sh
git clone --recurse-submodules https://github.com/xVanTuring/uefi-pipa.git uefi-elish-base
git -C uefi-elish-base checkout --detach 1f6a1520f84c699a6f748e7b0b0ee72b79c7997b
git -C uefi-elish-base submodule update --init --recursive
git clone https://github.com/elish-XNU/elish-uefi.git elish-uefi
mkdir -p uefi-elish-base/Platforms/Xiaomi uefi-elish-base/Resources/Configs
cp -a elish-uefi/Platforms/Xiaomi/elishPkg uefi-elish-base/Platforms/Xiaomi/
cp elish-uefi/Resources/Configs/elish.toml uefi-elish-base/Resources/Configs/
cd uefi-elish-base
python3 build_uefi.py -d elish
```

Elish vendor binaries and DTBs must be extracted from matching device firmware
locally; they are not redistributed here. The pinned upstream checkout and this
overlay are separate repositories by design.

The source is experimental and the UEFI firmware build has not yet been
validated on the tablet. See the porting notes for the remaining checks and the
main [UniXNU-elish repository](https://github.com/elish-XNU/UniXNU-elish) for
the Beta v2 device sources and bring-up status.
