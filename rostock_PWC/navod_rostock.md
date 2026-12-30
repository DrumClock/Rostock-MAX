# Rostock: bezpečné vypnutí přes M81 (RAMBo + CB1 nebo RPi 4)

**Co to dělá:** `M81`, menu displeje nebo tlačítko → kontrola topení a vychladnutí → odpočet 10 s → vypnutí Klipperu a Linuxu → **3 krátká pípnutí = můžeš vypnout hlavní vypínač**.

Tiskárna nemá PS_ON, proud vypínáš ručně. Do konfigurace proto `[output_pin PS_ON]` nepřidávej.

| Soubor | K čemu je |
|---|---|
| `M80_M81_power_supply.cfg` | makra, už upravená pro Rostock |
| `rostock_vypnuti.cfg` | tlačítko, položka v menu, start maker |
| `pipni` | skript pro pípnutí, stejný jako v kroku 4 |

---

## 1. Nahraj soubory

V Mainsailu (Stroj → soubory konfigurace) nahraj vedle `printer.cfg`:

- `M80_M81_power_supply.cfg`
- `rostock_vypnuti.cfg`

Pokud tam už starý `M80_M81_power_supply.cfg` je, nahraď ho. Nesmí být načtený dvakrát.

---

## 2. Uprav `printer.cfg`

Přidej nahoru:

```ini
[include M80_M81_power_supply.cfg]
[include rostock_vypnuti.cfg]
```

Makra potřebují sekci `[save_variables]`. Přes SSH zjisti, jestli ji už máš:

```bash
grep -rn "^\[save_variables" ~/printer_data/config
```

**Jen když se nic nevypíše**, přidej do `printer.cfg`:

```ini
[save_variables]
filename: ~/printer_data/config/variables.cfg
```

Ulož a dej **Firmware Restart**. Klipper musí naběhnout bez chyby.

---

## 3. Zkouška pípáku

V konzoli Mainsailu, po jednom:

```
SET_PIN PIN=beeper VALUE=1
```

```
SET_PIN PIN=beeper VALUE=0
```

- **Souvisle pípá:** pokračuj krokem 4.
- **Jen lupne nebo je ticho:** pípák je pasivní a skript ho nerozezní. Krok 4 vynech. Po `M81` pak počkej asi 30 s, než vypneš hlavní vypínač.

---

## 4. Skript pro pípnutí

Přes SSH. Zadej heslo:

```bash
sudo -v
```

Vlož celý blok najednou. Hodnoty jsou vyplněné pro CB1, na Raspberry Pi 4 změň `DOMOV` (viz část „Raspberry Pi 4 místo CB1“):

```bash
sudo tee /usr/lib/systemd/system-shutdown/pipni >/dev/null <<'EOF'
#!/bin/sh
DESKA=/dev/serial/by-id/usb-UltiMachine__ultimachine.com__RAMBo_640323738333517091C1-if00
PIN=PE6
DOMOV=/home/biqu

case "$1" in poweroff|test) ;; *) exit 0 ;; esac
sync
(sleep 6; for i in 1 2 3; do echo "set_digital_out pin=$PIN value=1"; sleep 0.15; echo "set_digital_out pin=$PIN value=0"; sleep 0.15; done) | timeout 12 $DOMOV/klippy-env/bin/python $DOMOV/klipper/klippy/console.py -b 250000 $DESKA
EOF
sudo chmod +x /usr/lib/systemd/system-shutdown/pipni
```

Vyzkoušej bez vypínání, po jednom příkazu:

```bash
sudo systemctl stop klipper
```

```bash
sudo /usr/lib/systemd/system-shutdown/pipni test
```

```bash
sudo systemctl start klipper
```

Má se ozvat 3 krátká pípnutí. Když se Mainsail potom nepřipojí, dej **Firmware Restart**.

---

## 5. Zkouška vypnutí

Tiskárna je studená a netiskne. Do konzole napiš:

```
M81
```

1. Proběhne odpočet 10 s.
2. Linux se vypne a ozve se 3 krátká pípnutí.
3. Vypni hlavní vypínač.

Znovu ji zapneš hlavním vypínačem.

---

## 6. Tlačítko (volitelné)

Spínací, bez aretace. Zapoj ho mezi **signál X-MIN (`PB6`)** a **GND**. Na +5V ho nepřipojuj.

- **Stisk mimo tisk:** spustí vypnutí.
- **Podržení při odpočtu:** vypnutí zruší.
- **Stisk během tisku:** zapne nebo vypne automatické vypnutí po `M81` na konci G-kódu.

Bez tlačítka vypínáš z menu displeje („Vypnout tiskarnu“) nebo příkazem `M81`. Sekci `[gcode_button PW_DET]` ale nemaž, makra ji potřebují.

---

## Raspberry Pi 4 místo CB1

Mění se jen složka uživatele. RAMBo, pípák, makra i tlačítko zůstávají stejné.

**1.** Zjisti složku uživatele, obvykle `/home/pi`:

```bash
echo $HOME
```

**2.** V bloku z kroku 4 změň před vložením jeden řádek:

```sh
DOMOV=/home/pi
```

**3.** V `RAMBO.cfg` uprav cestu, takhle funguje na CB1 i na RPi:

```ini
[virtual_sdcard]
path: ~/printer_data/gcodes
```

**4.** Najdi zbylé staré cesty, třeba v `moonraker.conf`, a oprav je:

```bash
grep -rn "/home/biqu" ~/printer_data/config
```

**5.** Pokud Klipper ohlásí nesouhlas verzí s MCU, nahraj do RAMBa nový firmware z RPi.

**Beze změny:** `DESKA`, `PIN=PE6`, `M80_M81_power_supply.cfg` a `rostock_vypnuti.cfg`.

RPi 4 potřebuje kvalitní napájení 5 V / 3 A.

---

## Když něco nefunguje

| Projev | Řešení |
|---|---|
| `Heater is ON` | nejdřív vypni topení (`TURN_OFF_HEATERS`) |
| čeká a nevypíná | ventilátor ještě chladí hotend, vypne se po vychladnutí |
| odpočet proběhne, Linux běží dál | zkus Shutdown v Mainsailu. Když nejde ani ten, chybí práva Moonrakeru |
| Linux se vypne, ale nepípne | zopakuj zkoušku v kroku 4. Nepípne ani tehdy, když Klipper před vypnutím hlásil chybu |

**Shutdown přímo v Mainsailu** také pípne, ale nečeká na vychladnutí. S horkým hotendem vypínej přes `M81`.

**Po nové instalaci systému** zopakuj krok 4.

---

## Stav ověření

- Tvůj `RAMBO.cfg` se s oběma soubory načetl v Klipperu bez chyby.
- V Klipperu bez připojené desky prošel `M81` (odpočet a příkaz k vypnutí), zrušení přes `M80` i odmítnutí při zapnutém topení.
- **Na skutečné tiskárně zatím nevyzkoušeno:** pípák, menu, tlačítko a samotné vypnutí CB1.
