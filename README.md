# Minecraft Server Setup

Minecraft Java Edition serveri seadistamine ja haldamine koos sõbraga. Eesmärk oli luua privaatne mänguserver kus sõbrad saavad koos mängida.

## Stack

- **Tarkvara**: PaperMC / Spigot (Minecraft Java Edition)
- **OS**: Windows / Linux
- **Java**: OpenJDK 17+
- **Võrk**: Port forwarding ruuteril

## Mida teeb

- Jooksutab Minecraft multiplayer serverit
- Haldab mängijate õigusi ja banne
- Toetab pluginaid lisafunktsionaalsuse jaoks

## Seadistus

### 1. Java installimine

```bash
# Linux
sudo apt install openjdk-17-jre-headless -y
java -version
```

### 2. Serveri allalaadimine

```bash
mkdir minecraft-server && cd minecraft-server
wget https://papermc.io/api/v2/projects/paper/versions/1.20.1/builds/196/downloads/paper-1.20.1-196.jar -O server.jar
```

### 3. Esimene käivitamine

```bash
java -Xmx2G -Xms1G -jar server.jar nogui
```

Muuda `eula.txt` failis:
```
eula=true
```

### 4. Serveri konfiguratsioon (`server.properties`)

```properties
server-port=25565
max-players=10
gamemode=survival
difficulty=normal
white-list=true
motd=Viktor's Minecraft Server
```

### 5. Port forwarding

Ruuteri halduspaneelil suunata port **25565** (TCP/UDP) serveri sisemisele IP-le (nt `192.168.1.100`).

### 6. Mängijate haldus

```bash
# Whitelist
/whitelist add Mängijanimi
/whitelist remove Mängijanimi

# Admin õigused
/op Mängijanimi

# Bann
/ban Mängijanimi põhjus
```

### 7. Automaatne käivitamine (Linux)

```bash
# start.sh
#!/bin/bash
java -Xmx2G -Xms1G -jar server.jar nogui
```

```bash
chmod +x start.sh
# Cron reboot korral
@reboot /home/kasutaja/minecraft-server/start.sh
```

## Õpitud

- Java serverirakenduse installimine ja haldamine
- Konfiguratsioonifailide muutmine
- Port forwarding ja võrgu põhitõed
- Kasutajate haldus ja õiguste süsteem
- Serveri ressursside haldamine (RAM allocation)
