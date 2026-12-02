# vendor/samsung/sm8650-common

Shared Samsung sm8650 (pineapple) proprietary tree.

## Widevine keyprov prebuilts

`proprietary/vendor/` carries the 3-file widevine keyprov HAL:

    bin/hw/vendor.samsung.hardware.security.widevine.keyprov-service
    lib64/vendor.samsung.hardware.security.widevine.keyprov-V1-ndk.so
    etc/init/vendor.samsung.hardware.security.widevine.keyprov-service.rc

The e3q device stack (`vendor/samsung/e3q/e3q-vendor.mk`) copies all
three into the vendor image after the soong install (stamp `cp -f`), so
they take precedence over any module at the same path.

No audio or NFC prebuilts live here: the audio HAL is source-built
(`device/samsung/sm8650-common` + `hardware/qcom-caf/sm8650`) and the
NXP NFC HAL is source-built as well. The earlier dedicated prebuilts
fork (`proprietary_vendor_samsung_e3q_prebuilts`) is gone; its content
was consolidated here.

## Build policy

Every ROM built from this tree uses the userdebug flavour, and the ROM
zip itself is signed with release signing keys.

This is intentional: the build flavour stays userdebug so things such
as `adb root` still work on the flashed ROM, while the ROM zip's
signature is release-grade (signed with the release platform keys, not
the debug/test keys).

All latest ROM zips are pasted to the build box's Desktop only
(`~/Desktop` on the build box); no copies are kept anywhere else (the
former requirement of a dedicated roms/ folder is removed).

Maintainer: hause_wsf
