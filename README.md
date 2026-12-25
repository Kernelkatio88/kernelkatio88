Copyright KernelKatio

# PS5 14.22 – PUP entschlüsseln + entpacken (ein Payload)

Kombiniertes Payload für Firmware 14.22 (getestet against 13.60/etaHEN via das
SDK-Port-Vorbild; 14.22 via ElNino + ELF-Loader erreichbar). Es fasst die zwei
üblichen Schritte in **einem** Payload zusammen:

1. **Entschlüsseln** wie [zecoxao/ps5-pup-decrypt](https://github.com/zecoxao/ps5-pup-decrypt)
   – die Konsole wird über `/dev/pup_update0` (ioctl „Oracle“) themselves zum
   Entschlüsseln benutzt. Keine Schlüssel im Payload.
2. **Entpacken** wie [zecoxao/ps5-pup-unpacker](https://github.com/zecoxao/ps5-pup-unpacker)
   – direkt im selben Prozess, ohne Zwischen-Tool auf dem PC. Eigener
   Streaming-Inflate (`inflate.h`, RFC 1950/1951), da das SDK kein zlib
   exportiert.

## Ablauf auf der Konsole

- BLS-Header (`0x400`, Magic `0x32424C53`) aus `INPUT_PUP` lesen und per
  `encsrv_verify_blsheader` (`0xC0104401`) verifizieren
- pro BLS-Eintrag (`PS5UPDATE1.PUP`/`PS5UPDATE2.PUP`, Start =
  `block_offset * 512`):
  - inneren PUP-Header entschlüsseln (`0xC0184402`, `translate_type`)
  - `verify_segments` für `0xE0000000`- und `0xF0000000`-Segmente
    (`0xC0184403`/`0xC0184404`)
  - Segmente entschlüsseln (`0xC0184405`) bzw. blockbasiert über Tabellen
    (`0xC0284406`), Puffer `aligned_alloc(0x4000, ...)`
  - Ausgabe: `/mnt/usb0/<entryname>.dec`
- danach sofort `extract_pup()` auf der `.dec`-Datei:
  - Magic `0xEEF51454`, `segment_count` ab `0x20`, `pup_segment` (0x20 Bytes)
  - zlib-Segmente (flags & 8) inflaten, Blocktabellen (flags & 0x800,
    `32*blockCount` + `pup_block_info{offset,size}` je Block),
    `blockSize = 1 << (((flags & 0xF000) >> 12) + 12)`,
    `mask = (flags2 & 1) ? 0x1ff : 0xf`
  - `0xE0000000`/`0xF0000000` überspringen
  - ID→Dateinamen wie `PUP.cpp` (`eula.xml`, `kernel.bin`, `titania.bls`,
    `/dev/ssd0.system_b`, …), `unknown/<ID>.img`,
    `tables/<ID>_for_<ownerID>.img`
- Privilegien: das Payload hebt selbst `ucred`-authid/caps an
  (`kernel_set_ucred_authid`/`kernel_set_ucred_caps`) bis `/dev/pup_update0`
  auf geht (Kandidaten siehe Code, auf etaHEN-Testkonsole funktionierte
  `0x4801000000000013`). Ein zusätzlich laufendes kstuff-ng schadet nicht.

## Vorbereitung (USB-Stick, Wurzel)

```
/mnt/usb0/safe.PS5UPDATE.PUP     # 14.22-PUP von Sonys UpdateList.xml, SHA-256 prüfen!
```

## Bauen & Senden

```
wget https://github.com/ps5-payload-dev/sdk/releases/latest/download/ps5-payload-sdk.zip
sudo unzip -d /opt ps5-payload-sdk.zip
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
export PS5_HOST=<PS5-IP>    # z. B. 192.168.0.21
export PS5_PORT=9021        # elfldr / etaHEN

make        # pup1422_decrypt_unpack.elf
make test   # oder: socat -t 0 -TCP:$PS5_IP:9021 < pup1422_decrypt_unpack.elf
```

## Ausgabe

```
/mnt/usb0/PS5UPDATE1.PUP.dec            # entschlüsseltes PUP (Zwischenschritt)
/mnt/usb0/PS5UPDATE2.PUP.dec            # nur bei Recovery-PUP
/mnt/usb0/pup_extracted/PS5UPDATE1.PUP/ # entpackte Einzeldateien
  ├── 1_eula.xml
  ├── 5_kernel.bin
  ├── 11_titania.bls
  ├── tables/…_for_….img
  ├── dev/515_ssd0.system_b
  ├── unknown/<ID>.img
  └── …
/mnt/usb0/pup1422.log                   # komplettes Log (auch /data/pup1422.log)
```

`KEEP_DEC 0` in `pup_tool.c` löscht die `.dec` nach erfolgreicher Extraktion.

## Grenzen (unverändert gegenüber den Einzeltools)

- `ssd0.system_b`, `ssd0.system_ex_b`, `wlanbt.bin` werden nur entschlüsselt,
  wenn die **installierte** FW ≤ Ziel-PUP und gleiche Major-Version ist
  (z. B. 14.20 → 14.22 ok, 13.60 → 14.22 nicht).
- Nach dem PUP-Layer bleiben einzelne SELF-Segmente hardwaregebunden
  AES-verschlüsselt (Entropie ≈ 7,99 bit/Byte) – das ist kein Bug.
- Network-PUPs (`file_header.flags & 1`) werden abgelehnt.
- Für 14.22 braucht man einen Einstieg: ElNino (WebKit 14.00–14.23) →
  `ps5-payload-elfldr` (TCP 9021) bzw. etaHEN; das Payload selbst fordert dann
  die Rechte an.

## Credits

- zecoxao – ps5-pup-decrypt (Entschlüsselungslogik, ioctl-Nummern, SDK-Port
  inkl. `raise_privileges`) und ps5-pup-unpacker (Extraktionslogik, Namen)
- ps5-payload-dev – SDK, ELF-Loader, Deploy
- SpecterDev, LeGend, Scene-Collective/l0lhax/idc, LemonHaze – siehe
  Upstream-README

Nur für eigene Konsole/Forschung. Keine Sony-Binaries, Schlüssel oder
Firmware-Dateien in diesem Repo.
