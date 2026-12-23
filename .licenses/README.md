# License records for selected vendor files

`stock-files.tsv` records the licenses of 97 selected OTA inputs. These records apply only to the listed paths. `stock-files.sha256` records their original OTA hashes. `published-files.sha256` verifies the corresponding files after extraction.

The three `audio_effects_config.xml` files and the thermal and USB service init scripts use device-specific library or executable names to avoid conflicting Android install paths. The USB gadget script `init.qcom.usb.rc` uses the Android product model in place of the stock shell helper. The power hints in `powerhint.xml` omit scheduler and CPU frequency requests that have no matching kernel interface. All seven modified files retain the original copyright and license notices. The device tree's extraction fixups reproduce the published files from the verified OTA.
