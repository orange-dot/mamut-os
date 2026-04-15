# Bootstrap Manifest

This document records the initial `mamut-os` workspace bootstrap performed on
`2026-04-15`.

Bootstrap rules used:

- top-level ecosystem repos were cloned fresh from upstream git remotes
- no existing local clones were reused as sources
- `lionsos` was cloned with recursive submodule initialization
- remote metadata was captured before local detachment
- all remotes were then removed so the new workspace is local-only

Notes:

- `mamut-music-os` itself is a local-only repo with no upstream remote
- this manifest records exact upstream path, ref state, and commit for cloned
  repos and initialized submodules
- because this manifest is hosted inside `mamut-music-os`, it does not attempt
  to self-embed an exact commit SHA for this repo

| Path | Upstream | Ref | Commit |
| --- | --- | --- | --- |
| `l4v` | `https://github.com/seL4/l4v.git` | `master` | `15832558d77926b7e9ce15108ad22e2da4b03c68` |
| `lionsos` | `https://github.com/au-ts/lionsos.git` | `main` | `0db2cf659ad92fd129a6a58a4df7b7fc7ef44bd8` |
| `lionsos/dep/libmicrokitco` | `https://github.com/au-ts/libmicrokitco.git` | `detached` | `4bf88ee12c19823ff8c6d3122b6a298a5d8147ea` |
| `lionsos/dep/libnfs` | `https://github.com/sahlberg/libnfs.git` | `detached` | `c45e08d18589493a1a6818dec203ed23a20b85d4` |
| `lionsos/dep/libvmm` | `https://github.com/au-ts/libvmm.git` | `detached` | `f602a7cd138993bf7ea4ee669b999a24a99ad6eb` |
| `lionsos/dep/libvmm/dep/sddf` | `https://github.com/au-ts/sddf` | `detached` | `5febd61c5be1e719d3c51bddba63e258a433ac05` |
| `lionsos/dep/microdot` | `https://github.com/miguelgrinberg/microdot.git` | `detached` | `dac6df7a7a31390dc8970571b89cdb11e3be0041` |
| `lionsos/dep/micropython` | `https://github.com/micropython/micropython.git` | `detached` | `647c8b96cae7e202c7a020395b7cfe65e5b8ce04` |
| `lionsos/dep/micropython/lib/alif-security-toolkit` | `https://github.com/micropython/alif-security-toolkit.git` | `detached` | `63698efe8567eed115fe620d5e5de75f460310d7` |
| `lionsos/dep/micropython/lib/alif_ensemble-cmsis-dfp` | `https://github.com/alifsemi/alif_ensemble-cmsis-dfp.git` | `detached` | `04b3176a0031c945d4306db00663379e9b431e08` |
| `lionsos/dep/micropython/lib/arduino-lib` | `https://github.com/arduino/arduino-lib-mpy.git` | `detached` | `8312406d6cd1a19683500f153b33fba7a8414127` |
| `lionsos/dep/micropython/lib/asf4` | `https://github.com/adafruit/asf4` | `detached` | `84f56af13292d8f32c40acbd949bde698ddd4507` |
| `lionsos/dep/micropython/lib/axtls` | `https://github.com/micropython/axtls.git` | `detached` | `531cab9c278c947d268bd4c94ecab9153a961b43` |
| `lionsos/dep/micropython/lib/berkeley-db-1.xx` | `https://github.com/micropython/berkeley-db-1.xx` | `detached` | `0f3bb6947c2f57233916dccd7bb425d7bf86e5a6` |
| `lionsos/dep/micropython/lib/btstack` | `https://github.com/bluekitchen/btstack.git` | `detached` | `77e752abd6a0992334047a48038a5a3960e5c6bc` |
| `lionsos/dep/micropython/lib/cyw43-driver` | `https://github.com/georgerobotics/cyw43-driver.git` | `detached` | `dd7568229f3bf7a37737b9e1ef250c26efe75b23` |
| `lionsos/dep/micropython/lib/fsp` | `https://github.com/renesas/fsp.git` | `detached` | `e78939d32d1ccea9f0ba8bb42c51aceffd386b9b` |
| `lionsos/dep/micropython/lib/libffi` | `https://github.com/libffi/libffi` | `detached` | `3d0ce1e6fcf19f853894862abcbac0ae78a7be60` |
| `lionsos/dep/micropython/lib/libhydrogen` | `https://github.com/jedisct1/libhydrogen.git` | `detached` | `bbca575b62510bfdc6dd927a4bfa7df4a51cb846` |
| `lionsos/dep/micropython/lib/libmetal` | `https://github.com/OpenAMP/libmetal.git` | `detached` | `0cb7d293a7f25394a06847a28d0f0ace9862936e` |
| `lionsos/dep/micropython/lib/lwip` | `https://github.com/lwip-tcpip/lwip.git` | `detached` | `77dcd25a72509eb83f72b033d219b1d40cd8eb95` |
| `lionsos/dep/micropython/lib/mbedtls` | `https://github.com/ARMmbed/mbedtls.git` | `detached` | `107ea89daaefb9867ea9121002fbbdf926780e98` |
| `lionsos/dep/micropython/lib/mbedtls/framework` | `https://github.com/Mbed-TLS/mbedtls-framework` | `detached` | `94599c0e3b5036e086446a51a3f79640f70f22f6` |
| `lionsos/dep/micropython/lib/micropython-lib` | `https://github.com/micropython/micropython-lib.git` | `detached` | `34c4ee1647ac4b177ae40adf0ec514660e433dc0` |
| `lionsos/dep/micropython/lib/mynewt-nimble` | `https://github.com/micropython/mynewt-nimble.git` | `detached` | `42849560ba7906f023f61e5f7ff3709ba2c1dfca` |
| `lionsos/dep/micropython/lib/nrfx` | `https://github.com/NordicSemiconductor/nrfx.git` | `detached` | `7a4c9d946cf1801771fc180acdbf7b878f270093` |
| `lionsos/dep/micropython/lib/nxp_driver` | `https://github.com/hathach/nxp_driver.git` | `detached` | `fa5a554c7944d2a196626f8d3631e44943f9abcc` |
| `lionsos/dep/micropython/lib/open-amp` | `https://github.com/OpenAMP/open-amp.git` | `detached` | `1904dee18da85400e72b8f55c5c99e872a486573` |
| `lionsos/dep/micropython/lib/pico-sdk` | `https://github.com/raspberrypi/pico-sdk.git` | `detached` | `9a4113fbbae65ee82d8cd6537963bc3d3b14bcca` |
| `lionsos/dep/micropython/lib/pico-sdk/lib/btstack` | `https://github.com/bluekitchen/btstack.git` | `detached` | `501e6d2b86e6c92bfb9c390bcf55709938e25ac1` |
| `lionsos/dep/micropython/lib/pico-sdk/lib/cyw43-driver` | `https://github.com/georgerobotics/cyw43-driver.git` | `detached` | `c1075d4bc440422cf2b2fd12c64a1f53f77660ee` |
| `lionsos/dep/micropython/lib/pico-sdk/lib/lwip` | `https://github.com/lwip-tcpip/lwip.git` | `detached` | `0a0452b2c39bdd91e252aef045c115f88f6ca773` |
| `lionsos/dep/micropython/lib/pico-sdk/lib/mbedtls` | `https://github.com/Mbed-TLS/mbedtls.git` | `detached` | `5a764e5555c64337ed17444410269ff21cb617b1` |
| `lionsos/dep/micropython/lib/pico-sdk/lib/tinyusb` | `https://github.com/hathach/tinyusb.git` | `detached` | `86ad6e56c1700e85f1c5678607a762cfe3aa2f47` |
| `lionsos/dep/micropython/lib/protobuf-c` | `https://github.com/protobuf-c/protobuf-c.git` | `detached` | `abc67a11c6db271bedbb9f58be85d6f4e2ea8389` |
| `lionsos/dep/micropython/lib/stm32lib` | `https://github.com/micropython/stm32lib` | `detached` | `8b2bb4ef44fbfab5075ed9d09e83ddc3754b9257` |
| `lionsos/dep/micropython/lib/tinyusb` | `https://github.com/hathach/tinyusb` | `detached` | `5217cee5de4cd555018da90f9f1bcc87fb1c1d3a` |
| `lionsos/dep/micropython/lib/wiznet5k` | `https://github.com/andrewleech/wiznet_ioLibrary_Driver.git` | `detached` | `0803fc519ad7227e841287fb3638d6c8b2f111a1` |
| `lionsos/dep/musllibc` | `https://github.com/au-ts/musllibc.git` | `detached` | `ee77eeceaeabe97b5a1aed454683e9d39ee6c591` |
| `lionsos/dep/sddf` | `https://github.com/au-ts/sddf.git` | `detached` | `d1f5252ea64edab6087552eb4220e23c019c2fbe` |
| `lionsos/dep/wasm-micro-runtime` | `https://github.com/au-ts/wasm-micro-runtime` | `detached` | `66c110780991d2227cf7e5c50e928f1c9bac7e49` |
| `microkit` | `https://github.com/seL4/microkit.git` | `main` | `cbc4c9dbba20787badaf90cc852bb18064564d48` |
| `seL4` | `https://github.com/seL4/seL4.git` | `master` | `82a1a8f48f3d16fecb5398be9200007d59675ff9` |
| `sel4test` | `https://github.com/seL4/sel4test.git` | `master` | `6979c40390f0c7d6771bcf1be1dd6ec09c156fc4` |
