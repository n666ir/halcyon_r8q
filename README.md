# halcyon_r8q

Local manifest for Samsung Galaxy S20 FE 5G (`r8q`) on halcyon.
## Sync

```bash
repo init -u https://github.com/halcyonproject/manifest -b 17.0 --git-lfs
rm -rf .repo/local_manifests
mkdir .repo/local_manifests
curl -fL \
https://raw.githubusercontent.com/n666ir/halcyon_r8q/main/manifest.xml \
-o .repo/local_manifests/manifest.xml
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```
## Adapt device to halcyon source

```bash
rm -rf device/samsung/r8q/lineage_r8q.mk
rm -rf device/samsung/r8q/device.mk
curl -fL \
https://raw.githubusercontent.com/n666ir/halcyon_r8q/main/halcyon-r8q.mk \
-o device/samsung/r8q/halcyon_r8q.mk
curl -fL \
https://raw.githubusercontent.com/n666ir/halcyon_r8q/main/device.mk \
-o device/samsung/r8q/device.mk
sed -i 's/lineage_r8q/halcyon_r8q/g' device/samsung/r8q/AndroidProducts.mk

```
## (Do when build failed) Remove non-mandatory dependencies (ROM still working without them)

```bash
python3 -c 'from pathlib import Path; import re; p=Path("device/samsung/sm8250-common/common.mk"); s=p.read_text(); s=re.sub(r"(?ms)^ifneq \(\$\(TARGET_IS_TABLET\),true\)\nPRODUCT_PACKAGES \+= \\\n\s+(?:AdvancedDisplay|SamsungDoze|FlipFlap)\nendif\n?", "", s); p.write_text(s)'
rm -rf hardware/samsung/packages/{AdvancedDisplay,Doze,FlipFlap}
```

## Shipping GMS

```bash
export WITH_GMS=true
```

## Build

```bash
source build/envsetup.sh
lunch halcyon_r8q-cp2a-userdebug
mka carthage
```
