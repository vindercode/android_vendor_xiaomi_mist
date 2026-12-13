# Published vendor files

`stock-files.tsv` records the licenses of the selected OTA inputs. `stock-files.sha256` records their original OTA hashes. `published-files.sha256` verifies the files shipped in this repository.

The three `audio_effects_config.xml` files and the thermal and USB service init scripts use device-specific library or executable names to avoid conflicting Android install paths. These five files retain the stock license and copyright notices. The device tree's extraction fixups reproduce their published bytes from the verified OTA.
