# Stejné cesty na Raspberry Pi i CB1

**Problém:** Raspberry používá `/home/pi`, CB1 `/home/biqu`. Konfigurace s celou cestou, třeba v `[include]`, pak funguje jen na jednom z nich.

**Řešení:** symbolický odkaz, tedy druhé jméno pro stejnou složku. Na obou počítačích pak fungují **obě cesty** a v konfiguraci nemusíš nic měnit.

| Počítač | Skutečná složka | Přidaný odkaz |
|---|---|---|
| Raspberry Pi | `/home/pi` | `/home/biqu` |
| CB1 | `/home/biqu` | `/home/pi` |

---

## 1. Podívej se, co tam je

Přes SSH:

```bash
ls -l /home
```

Na Raspberry má být jen `pi`, na CB1 jen `biqu`. Když tam už jsou obě jména a není u nich šipka `->`, jde o dvě skutečné složky. Pak nepokračuj.

---

## 2. Vytvoř odkaz

**Na Raspberry Pi:**

```bash
[ -e /home/biqu ] || sudo ln -s /home/pi /home/biqu
```

**Na CB1:**

```bash
[ -e /home/pi ] || sudo ln -s /home/biqu /home/pi
```

Když si systém řekne o heslo, zadej ho. Pokud odkaz nebo složka už existuje, příkaz nic neudělá.

---

## 3. Zkontroluj ho

```bash
ls -l /home
```

- Raspberry: `biqu -> /home/pi`
- CB1: `pi -> /home/biqu`

Ověř, že přes nové jméno vidíš konfiguraci tiskárny.

**Na Raspberry Pi:**

```bash
ls /home/biqu/printer_data/config
```

**Na CB1:**

```bash
ls /home/pi/printer_data/config
```

Musí se vypsat `printer.cfg` a ostatní soubory.

---

## 4. Restartuj Klipper

V Mainsailu dej **Firmware Restart**. Tohle teď funguje na obou počítačích:

```ini
[include /home/pi/printer_data/config/my_config/MACRO/M80_M81_power_supply.cfg]
```

---

## Dobré vědět

- **Nic se nekopíruje.** Soubory jsou na disku jen jednou, změna přes jednu cestu se projeví i v druhé.
- **Stačí to jednou.** Odkaz přežije restart i aktualizace. Po nové instalaci systému ho vytvoř znovu.
- **Platí pro všechno v počítači:** konfigurace, makra, skripty i programy. Cesty v nich měnit nemusíš.
- **Přihlášení se nemění.** Na CB1 se dál přihlašuješ jako `biqu`, na Raspberry jako `pi`.
- **Jiný uživatel:** pokud se na Raspberry nejmenuje `pi`, skutečnou složku vypíše `echo $HOME`. Použij ji v kroku 2 místo `/home/pi`.

---

## Odstranění odkazu

Nejdřív ověř přes `ls -l /home`, že u jména je šipka `->`. Příkaz piš **bez `-r` a bez lomítka na konci**.

**Na Raspberry Pi:**

```bash
sudo rm /home/biqu
```

**Na CB1:**

```bash
sudo rm /home/pi
```

Smaže se jen odkaz, soubory zůstanou.
