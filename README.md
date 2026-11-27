# Clean-Room Proprietary Vendor Tree for Xiaomi Mi Pad 3 (`cappu`) — LineageOS 17.1

Automatically extracted via recursive ELF (`DT_NEEDED` + `.rodata` `dlopen` + firmware path) closure analysis (`scan_cappu_vendor_closure.py`) from Xiaomi's official [`MIUI V10.2.1.0.NCICNXM`](https://xiaomifirmware.com/firmware/cappu/v10-2-1-0-ncicnxm/) (`Xiaomi/cappu/cappu:7.0/NRD90M/V10.2.1.0.NCICNXM:user/release-keys`) system image, following [LineageOS Proprietary Blobs guidelines](https://wiki.lineageos.org/proprietary_blobs).

- **Total Proprietary Files**: `420` (`164` 32-bit `.so`, `148` 64-bit `.so`, `48` vendor daemons/executables, `49` firmware/config files; `144 MB`)
- **PowerVR DDK Parity**: `vendor/lib64/libsrv_um.so` verified at `1.7@4167538`, matching [`Abobo7/android_kernel_xiaomi_cappu`](https://github.com/Abobo7/android_kernel_xiaomi_cappu) (`drivers/misc/mediatek/gpu/gpu_rgx/1.7ED4167538`)
