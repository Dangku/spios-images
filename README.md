# SPIOS system images

This repository publishes system images and signed catalogs for the Network image installer in [SPIOS](https://github.com/Dangku/spios).

| Board | Systems | Catalog release |
| --- | --- | --- |
| Banana Pi BPI-AI2H | Armbian, Yocto | [bpi-ai2h](https://github.com/Dangku/spios-images/releases/tag/bpi-ai2h) |
| Banana Pi BPI-AI2N | Armbian, Yocto | [bpi-ai2n](https://github.com/Dangku/spios-images/releases/tag/bpi-ai2n) |

Each catalog release provides a signed system list and a signed image catalog for each system. Image catalogs point to the corresponding dated release assets and record their sizes and SHA-256 hashes. Use the trusted SPIOS catalog public key to verify each catalog's accompanying Minisign signature.

Browse [all releases](https://github.com/Dangku/spios-images/releases) for dated image releases and their `SHA256SUMS` files. Downloads are public.
