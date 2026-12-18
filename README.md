# halcyon_r8q

Local manifest for Samsung Galaxy S20 FE 5G (`r8q`) on halcyon.
## Sync

```bash
repo init -u https://github.com/halcyonproject/manifest -b 17.0 --git-lfs
rm -rf .repo/local_manifests
git clone https://github.com/n666ir/local_manifests.git -b main .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```
## Adapt device to halcyon source

```bash
rm -rf device/samsung/r8q/lineage_r8q.mk
rm -rf device/samsung/r8q/device.mk
curl -L https://raw.githubusercontent.com/n666ir/halcyon_r8q.mk/main/halcyon-r8q.mk \
-o device/samsung/r8q/halcyon_r8q.mk
curl -L https://raw.githubusercontent.com/n666ir/device.mk/main/device.mk \
-o device/samsung/r8q/device.mk
sed -i 's/lineage_r8q/halcyon_r8q/g' device/samsung/r8q/AndroidProducts.mk

```
## (Optional; only do when build failed) Remove unnecesary packages (it's save to remove)

```bash
cd hardware/samsung/packages/
rm -rf AdvancedDisplay
rm -rf Doze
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
