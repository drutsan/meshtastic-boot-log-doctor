# Meshtastic boot log doctor

**Open it:** https://drutsan.github.io/meshtastic-boot-log-doctor/

Paste a Meshtastic node's serial boot log and the page tells you why the LoRa radio did or did not start. Everything runs in your browser: the log is not uploaded anywhere.

It recognises:

- radio probe results and RadioLib codes, for example `-2` (`CHIP_NOT_FOUND`), `-705`, `-706` and `-707` (`SPI_CMD_FAILED`);
- an SX1268 started without its DIO3 TCXO voltage, which affects 2.5.21 and later ([meshtastic/firmware#12657](https://github.com/meshtastic/firmware/issues/12657));
- TCXO and crystal mismatches, SPI wiring faults, and a frequency outside the chip's range;
- region `UNSET`, brownout resets, reboot loops and crashes;
- Meshtastic critical error codes 1–13.

It also shows the build, region, frequency and pins it found, and copies a short English report you can paste into a GitHub issue or a forum post. The interface is in English and Russian.

## A wrong or missing diagnosis?

Open an issue with the log. Remove anything private first, such as node IDs or positions. The rules are in `app.js`: `parse()` reads the log and `diagnose()` builds the findings.

## Run it locally

It is a static page with no build step: open `index.html`, or serve the folder with any static server. It loads only its own `style.css` and `app.js`, so it also runs under a strict `script-src 'self'` Content Security Policy.

## License

MIT, see [LICENSE](LICENSE).

Unofficial community tool. It is not affiliated with or endorsed by Meshtastic LLC. Meshtastic® is a registered trademark of Meshtastic LLC.
