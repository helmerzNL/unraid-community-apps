<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="icons/helmerznl.png">
  <img src="icons/helmerznl.png" alt="Logo van helmerzNL: een glanzende schijf op een donkere tegel" width="128">
</picture>

# Unraid Community Applications templates by Helmer

**De zelf te hosten apps van helmerzNL en Flux76, en de 3D-printtools Spoolman en HaspelSync, klaar om te installeren uit de app-store van Unraid.**

Templates voor de [Unraid](https://unraid.net) Community Applications-store: DiscVault, 3D Print Pricing, MealieShopper, HitRadar, Doorbell Map en NAS Storage Analyzer, en Spoolman en HaspelSync (door anderen gemaakt, hier verpakt), elk als stabiele en als beta-app die naast elkaar draaien.

🇳🇱 **Nederlands** · 🇬🇧 [English](README.md)

[![Platform](https://img.shields.io/badge/platform-Unraid-F15A2C?logo=unraid&logoColor=white)](#snel-starten)
[![Self-hosted](https://img.shields.io/badge/self--hosted-Docker-2496ED?logo=docker&logoColor=white)](#de-apps)
[![Talen](https://img.shields.io/badge/languages-NL%20%7C%20EN-lightgrey)](#wat-kan-het)

[![Laatste commit](https://img.shields.io/github/last-commit/helmerzNL/unraid-community-apps)](https://github.com/helmerzNL/unraid-community-apps/commits)
[![Commitactiviteit](https://img.shields.io/github/commit-activity/m/helmerzNL/unraid-community-apps)](https://github.com/helmerzNL/unraid-community-apps/graphs/commit-activity)
[![Licentie](https://img.shields.io/github/license/helmerzNL/unraid-community-apps)](LICENSE)
[![Forks](https://img.shields.io/github/forks/helmerzNL/unraid-community-apps?style=social)](https://github.com/helmerzNL/unraid-community-apps/forks)
[![Sterren](https://img.shields.io/github/stars/helmerzNL/unraid-community-apps?style=social)](https://github.com/helmerzNL/unraid-community-apps/stargazers)
[![Issues](https://img.shields.io/github/issues/helmerzNL/unraid-community-apps)](https://github.com/helmerzNL/unraid-community-apps/issues)
[![Bijdragers](https://img.shields.io/github/contributors/helmerzNL/unraid-community-apps)](https://github.com/helmerzNL/unraid-community-apps/graphs/contributors)

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-flux76-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/flux76)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-flux76-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/flux76)

[Templates](templates/) · [Home Assistant-versie](https://github.com/helmerzNL/home-assistant-addons) · [Een fout melden](https://github.com/helmerzNL/unraid-community-apps/issues/new/choose)

<table>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/helmerzNL/DiscVault"><img src="icons/discvault.png" width="72" alt=""><br><b>DiscVault</b></a><br><sub>Collectie van 4K UHD, Blu-ray en dvd</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/Flux76HQ/3dprint_pricing"><img src="icons/printpricing.png" width="72" alt=""><br><b>3D Print Pricing</b></a><br><sub>Kostprijs en voorraad voor 3D-printen</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/helmerzNL/MealieShopper"><img src="icons/mealieshopper.png" width="72" alt=""><br><b>MealieShopper</b></a><br><sub>Van weekmenu naar boodschappenmandje</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/helmerzNL/Doorbell-Map"><img src="icons/doorbell-map.png" width="72" alt=""><br><b>Doorbell Map</b></a><br><sub>Wijkkaart voor deur-aan-deuracties</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/helmerzNL/NAS-Storage-Analyzer"><img src="icons/nas-storage-analyzer.png" width="72" alt=""><br><b>NAS Storage Analyzer</b></a><br><sub>Opslaganalyse van je shares, alleen-lezen</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/Donkie/Spoolman"><img src="icons/spoolman.png" width="72" alt=""><br><b>Spoolman</b></a><br><sub>Voorraad van je filamentspoelen (door Donkie)</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/Rdiger-36/HaspelSync"><img src="icons/haspelsync.png" width="72" alt=""><br><b>HaspelSync</b></a><br><sub>AMS van Bambu Lab gelijk met Spoolman (door Rdiger-36)</sub></td>
  </tr>
</table>

</div>

---

## Inhoud

- [Waarom Unraid Community Applications templates by Helmer?](#waarom-unraid-community-applications-templates-by-helmer)
- [Wat kan het?](#wat-kan-het)
- [De apps](#de-apps)
- [Snel starten](#snel-starten)
- [Configuratie](#configuratie)
- [Beheer](#beheer)
- [Data en back-ups](#data-en-back-ups)
- [Architectuur](#architectuur)
- [Stabiel en beta](#stabiel-en-beta)
- [Meewerken](#meewerken)
- [Privacy en beveiliging](#privacy-en-beveiliging)
- [Steun Unraid Community Applications templates by Helmer](#steun-unraid-community-applications-templates-by-helmer)
- [Licentie](#licentie)

## Waarom Unraid Community Applications templates by Helmer?

Elk van deze apps heeft een Docker Compose-bestand, maar op Unraid installeer je apps uit de Community Applications-store, met een formulier
in plaats van een YAML-bestand. Deze templates vullen dat formulier voor je in: het image, de poort, de data-map en de paar instellingen die
ertoe doen, met uitleg in het Engels en het Nederlands. Elke app heeft ook een beta-template met een eigen map en poort, zodat je kunt
proberen wat eraan komt zonder aan je stabiele installatie te komen.

## Wat kan het?

- **Acht apps op één plek**: DiscVault, 3D Print Pricing, MealieShopper, HitRadar, Doorbell Map en NAS Storage Analyzer, plus Spoolman en HaspelSync voor je
  3D-printer, allemaal in de store als *Helmer's Repository*. Spoolman en HaspelSync zijn door anderen gemaakt; deze repository verpakt ze alleen.
- **Stabiel en beta naast elkaar**: elke beta heeft een eigen naam, data-map en poort, zodat beide tegelijk draaien.
- **Weinig in te vullen**: verstandige standaardwaarden, verplichte velden alleen waar een app niet zonder kan, en elk geheim gemaskeerd in
  het formulier.
- **Updates zonder op deze repository te wachten**: de templates volgen de meebewegende tags `latest` en `beta`, dus een nieuwe release van
  een app bereikt je via de eigen updatecheck van Unraid.
- **DiscVault met zijn database**: de template installeert de DiscVault-launcher, die PostgreSQL en de rest van de stack voor je opzet.
- **amd64 en arm64**: elk image is publiek en voor beide gebouwd.
- **Jij houdt de regie**: elke app draait in een eigen container en bewaart zijn gegevens in een eigen appdata-map.

## De apps

HitRadar verzamelt muziekhitlijsten met bulkimports, opgeslagen analyses en
alleen-lezen MCP. Installeer [HitRadar](templates/hitradar.xml) op poort 7272
met `/mnt/cache/appdata/hitradar`, of [HitRadar (beta)](templates/hitradar-beta.xml)
op 7273 met `/mnt/cache/appdata/hitradar-beta`. Beide gebruiken de gepubliceerde
`ghcr.io/helmerznl/hitradar`-image, respectievelijk `latest` en `beta`.
Dit zijn hostpoorten; web en MCP gebruiken in beide containers poort 7272.

| App | Wat het doet | Image | Poort | Data-map |
|---|---|---|---|---|
| [**DiscVault**](templates/discvault.xml) | Beheer van je collectie 4K UHD, Blu-ray en dvd (installeert de DiscVault-launcher, zie [Architectuur](#architectuur)) | `ghcr.io/helmerznl/discvault-launcher:latest` | 6080 | `/mnt/user/appdata/discvault`, `discvault-postgres`, `discvault-launcher` |
| [**DiscVault (beta)**](templates/discvault-beta.xml) | De ontwikkelversie | `ghcr.io/helmerznl/discvault-launcher:beta` | 6081 | `/mnt/user/appdata/discvault-beta`, `discvault-beta-postgres`, `discvault-beta-launcher` |
| [**3D Print Pricing**](templates/printpricing.xml) | Kostprijscalculator en voorraadbeheer voor een 3D-printbedrijf | `ghcr.io/flux76hq/3dprint_pricing:latest` | 6280 | `/mnt/cache/appdata/printpricing` |
| [**3D Print Pricing (beta)**](templates/printpricing-beta.xml) | De ontwikkelversie | `ghcr.io/flux76hq/3dprint_pricing:beta` | 6281 | `/mnt/cache/appdata/printpricing-beta` |
| [**MealieShopper**](templates/mealieshopper.xml) | Van weekmenu in Mealie naar je boodschappenmandje | `ghcr.io/helmerznl/mealieshopper:latest` | 5959 | `/mnt/cache/appdata/mealieshopper` |
| [**MealieShopper (beta)**](templates/mealieshopper-beta.xml) | De ontwikkelversie | `ghcr.io/helmerznl/mealieshopper:beta` | 5960 | `/mnt/cache/appdata/mealieshopper-beta` |
| [**Doorbell Map**](templates/doorbell-map.xml) | Wijkkaart van huizen die wel of geen bezoek aan de deur willen | `ghcr.io/helmerznl/doorbell-map:latest` | 9888 | `/mnt/user/appdata/doorbell-map` |
| [**Doorbell Map (beta)**](templates/doorbell-map-beta.xml) | De ontwikkelversie | `ghcr.io/helmerznl/doorbell-map:beta` | 9889 | `/mnt/user/appdata/doorbell-map-beta` |
| [**NAS Storage Analyzer**](templates/nas-storage-analyzer.xml) | Opslaganalyse van je shares, per share, map en bestandstype, alleen-lezen | `ghcr.io/helmerznl/nas-storage-analyzer-aio:latest` | 6480 | `/mnt/cache/appdata/nas-storage-analyzer` |
| [**NAS Storage Analyzer (beta)**](templates/nas-storage-analyzer-beta.xml) | De ontwikkelversie | `ghcr.io/helmerznl/nas-storage-analyzer-aio:beta` | 6481 | `/mnt/cache/appdata/nas-storage-analyzer-beta` |
| [**Spoolman**](templates/spoolman.xml) | Voorraad van je filamentspoelen voor de 3D-printer, door [Donkie](https://github.com/Donkie/Spoolman) | `ghcr.io/donkie/spoolman:latest` | 7912 | `/mnt/cache/appdata/spoolman` |
| [**Spoolman (beta)**](templates/spoolman-beta.xml) | De ontwikkelversie (`edge`, gebouwd vanaf de `master`-branch) | `ghcr.io/donkie/spoolman:edge` | 7913 | `/mnt/cache/appdata/spoolman-beta` |
| [**HaspelSync**](templates/haspelsync.xml) | Houdt Spoolman gelijk met de AMS van een Bambu Lab-printer, door [Rdiger-36](https://github.com/Rdiger-36/HaspelSync) | `ghcr.io/rdiger-36/haspelsync:latest` | 4000 | `/mnt/user/appdata/haspelsync` |
| [**HaspelSync (beta)**](templates/haspelsync-beta.xml) | De ontwikkelversie (`dev`, gebouwd vanaf de `main`-branch) | `ghcr.io/rdiger-36/haspelsync:dev` | 4001 | `/mnt/user/appdata/haspelsync-beta` |

Alle images zijn publiek en gebouwd voor amd64 en arm64. **3D Print Pricing** is één container: sinds versie 0.26.23 is de database een
SQLite-bestand in de data-map, dus er hoeft niets anders geïnstalleerd te worden. De hostpoort is 6280 (de container luistert op 6080) omdat
DiscVault 6080 gebruikt. **Spoolman** luistert in de container op 8000 en krijgt hostpoort 7912, de poort waarop de 3D-printtools hem verwachten.

## Snel starten

### Uit de store

1. Open in Unraid **Apps** en zoek de app; de beta-versies hebben *(beta)* in hun naam.
2. Kies **Install** en vul de (weinige) verplichte velden in, zie [Configuratie](#configuratie).
3. Pas toe en open daarna de webinterface via het icoon van de app op het tabblad **Docker**.

### Met de hand

Download het XML-bestand dat je wilt uit [`templates/`](templates) naar `/boot/config/plugins/dockerMan/templates-user/` op je
Unraid-server, kies daarna op het tabblad **Docker** *Add Container* en kies de template in de lijst *Template*.

### Eerste start

Voor **HitRadar** zijn een eigen HTTPS-adres met hostnaam en een willekeurige
setupcode van minstens 32 tekens verplicht. Maak de code met `openssl rand -hex 32`.
Laat je reverse proxy naar de backendpoort doorsturen en open het ingestelde
HTTPS-adres, niet de HTTP-WebUI-snelkoppeling. Kies daar een aanmeldmethode:
een passkey, gebruikersnaam en wachtwoord met authenticator-MFA
(`HITRADAR_PASSWORD_ENABLED`), of OpenID Connect. OIDC stel je in de
setupwizard in, of met de optionele terugvaloptie `HITRADAR_OIDC_*`.
De lokale data-map moet schrijfbaar zijn voor UID/GID 99:100; de container
draait zonder root, privileged mode of Docker-socket. `/healthz` controleert
de gezondheid; `/api/version` toont versie en build. Maak een kopie van de
volledige map, met `auth.key`, terwijl de app gestopt is. HitRadar's
ZIP-backups bevatten alleen hitlijstgegevens, geen accounts.

- **DiscVault**: de eerste start duurt een paar minuten, terwijl de launcher de images ophaalt en de database aanmaakt. Doorloop daarna de
  onboarding en maak je passkey (of, met wachtwoordinlog aan, je gebruikersnaam, wachtwoord en authenticator-app).
- **3D Print Pricing**: open de app en doorloop de onboarding: de setupcode die je invulde, je naam, een passkey of een wachtwoord, en de
  herstelcodes. Een wachtwoord werkt op elk adres, passkeys vragen om een https-adres met een domeinnaam.
- **MealieShopper**: bij de eerste start loopt hij je door de beveiliging en de koppelingen met Mealie en je supermarkten.
- **Doorbell Map**: open de kaart met `/beheer` erachter, typ de setupcode en kies een gebruikersnaam met een wachtwoord of, op een https-adres,
  een passkey. Een wachtwoord werkt op elk adres, ook `http://<server>:9888` in je eigen netwerk; passkeys vragen om een https-adres met een domeinnaam.
- **NAS Storage Analyzer**: lees de setup-token in de log (zoek `setup_token`), open `http://<server>:6480`, maak de beheerder met een
  wachtwoord en een authenticator-app, en voeg je shares toe met hun pad, bijvoorbeeld `/mnt/user/media`.
- **Spoolman**: open `http://<server>:7912` en voeg je filamenten en spoelen toe. Hij heeft geen eigen inlog, dus houd poort 7912 binnen je
  thuisnetwerk.
- **HaspelSync**: open `http://<server>:4000`; stel onder **Settings** meteen een wachtwoord in en het Spoolman-adres (`http://<server>:7912` voor
  de Spoolman-app), en voeg daarna je printers toe met serienummer, IP-adres en toegangscode.

## Configuratie

Alles stel je in het formulier van de template in, waar elk veld zichzelf uitlegt. Wat elke app nodig heeft:

| App | Verplicht | Goed om te weten |
|---|---|---|
| DiscVault | De mappen (de standaardwaarden zijn prima) en **Timezone** (`TZ`) | Voor passkeys: **Passkey domain** (`RP_ID`) en **Passkey addresses** (`RP_ORIGINS`); leeg betekent localhost, en dat werkt alleen op de server zelf. **Password sign-in** (`LEGACY_AUTH_ENABLED`) zet je zelf aan. Blijven ze leeg, dan maakt de launcher het PostgreSQL-wachtwoord en het JWT-geheim bij de eerste start, in `/config/stack.env`. De launcher geeft de `DISCVAULT_OIDC_*`-variabelen nog niet door, dus de template biedt OpenID Connect niet aan. Ook `DISCVAULT_INSTALLATION_COUNT` (de anonieme dagelijkse melding dat de server draait) geeft hij niet door: de eigenaar zet die in de app uit, met **Deze server meetellen** onder *Voorkeuren > Verzamelaars > Anonieme installatietelling*. |
| 3D Print Pricing | **App data** op een lokale schijf (zie [Data en back-ups](#data-en-back-ups)), **Setup code** (`SETUP_CODE`) en **Session secret** (`SESSION_SECRET`). Beide hebben geen standaardwaarde: maak ze met `openssl rand -hex 8` en `openssl rand -hex 32` | Voor passkeys: `RP_ID` en `RP_ORIGINS`. Pushmeldingen vragen om een VAPID-sleutelpaar; het veld legt uit hoe je dat maakt. |
| MealieShopper | **App data** op een lokale schijf (zie [Data en back-ups](#data-en-back-ups)) | Elk ander veld is optioneel: bij de eerste start loopt de app je door de beveiliging en de koppeling met Mealie. Een koppeling met Mealie die je in de app maakt, gaat voor de velden. Onder *Show more settings*: het beginuur en venster van de aanbiedingenrun (sinds 4.33.0 betekent leeg elke dag een ander tijdstip tussen 07:30 en 09:00; een installatie van daarvoor houdt zijn `5` tot je het veld leegmaakt), de AH-prijsindex, productfoto's alvast ophalen, recepten uit de aanbiedingen, hoe lang je ingelogd blijft, het auditlogboek, SQLite (WAL en mmap) en telemetrie, elk op de standaardwaarde van de app. |
| NAS Storage Analyzer | **App data** op een lokale schijf en **Encryption key** (`NASSA_ENCRYPTION_KEY`, maak hem met `openssl rand -base64 32` en bewaar een kopie: hij versleutelt de opgeslagen SMB-wachtwoorden) | De shares onder `/mnt/user` worden alleen-lezen op hetzelfde pad doorgegeven; **Shares group** (`NASSA_SHARES_GID`, 100) laat de app shares van `nobody:users` lezen. De container draait PostgreSQL, de webinterface en de scan-worker samen (het all-in-one image van de app) en krijgt `--shm-size=256m`. Passkeys vragen om **Passkey domain**, **Passkey addresses** en https. |
| Doorbell Map | **Setup code** (`SETUP_TOKEN`, minstens 16 tekens, bijvoorbeeld `openssl rand -hex 12`) en **Session secret** (`SESSION_SECRET`, bijvoorbeeld `openssl rand -hex 32`) | **Origin** (`ORIGIN`) is optioneel sinds versie 1.0.35: leeg volgt de kaart het adres waarop hij wordt geopend; vul hem in (precies zoals in de adresbalk) als hij alleen op dat adres hoort te werken. Ook **Passkey domain** (`RP_ID`) is optioneel: leeg betekent de hostnaam van Origin of van het adres in de browser, en dat klopt bijna altijd. |
| Spoolman | **App data** op een lokale schijf (zie [Data en back-ups](#data-en-back-ups)) | **Nightly backup** (`SPOOLMAN_AUTOMATIC_BACKUP`, aan), **Log level** en **Update check**. **PUID**/**PGID** (99/100) laten hem schrijven als `nobody:users`; achter een reverse proxy **Base path**, **Allowed origins (CORS)** en **Allowed host names**. |
| HaspelSync | Niets: het Spoolman-adres, de printers en het wachtwoord stel je in de webinterface in | Hij draait als `nobody:users` (`--user 99:100`), dus zijn appdata-mappen moeten schrijfbaar zijn voor 99:100, zoals Unraid ze maakt. Unraid moet de printers bereiken op poort 8883 en 990. Een andere hostnaam dan het IP-adres of een `.local`-naam voeg je eerst toe onder **Settings**, *Allowed host names*. |

Houd een session secret vast als hij eenmaal is ingesteld: een nieuwe waarde logt iedereen uit.

## Beheer

| Taak | Hoe |
|---|---|
| Starten, stoppen, herstarten | Tabblad **Docker**: klik op het icoon van de app |
| Bijwerken | Tabblad **Docker**: *Check for updates*, pas daarna de update van de app toe. De launcher van DiscVault werkt bij het starten ook de rest van zijn stack bij |
| Terug naar de vorige versie | Bewerk de container en zet bij **Repository** een versietag in plaats van `latest`; de tags staan op de pakketpagina van de app (de *Registry*-link van de template). DiscVault: zet **Release channel** op `manual` en de tag (bijvoorbeeld `v26.10.17`) bij **DiscVault image** |
| Logboek | Tabblad **Docker**: het icoon van de app, dan *Logs* |

- **Health check:** DiscVault antwoordt op `/api/next/health`, 3D Print Pricing en MealieShopper op `/healthz`, Doorbell Map op `/api/auth/status`, NAS Storage Analyzer op `/readyz`, Spoolman op `/api/v1/health` en HaspelSync op `/api/auth/state`.
- **Grootste upload:** 3D Print Pricing accepteert STL- en 3MF-bestanden tot 50 MB (**Largest upload (MB)**, `MAX_UPLOAD_MB`). Wat voor een
  app staat (een reverse proxy, een CDN) moet minstens zoveel toelaten. De andere apps noemen hun grens in hun eigen README.
- **Updatecheck:** 3D Print Pricing, MealieShopper en Spoolman melden de eigenaar dat er een nieuwere release is; ze werken zichzelf nooit bij en
  sturen niets over je installatie mee. Bij alle drie zet je hem in de template uit.

Een release die de database heeft gewijzigd, draait misschien niet op een oudere versie: ga dan terug door de back-up van voor de update
terug te zetten.

## Data en back-ups

Elke app bewaart alles in zijn eigen data-map (zie [De apps](#de-apps)); een beta heeft een eigen map.

| App | Wat erin staat |
|---|---|
| DiscVault | `discvault`: posters, profielen en back-ups. `discvault-postgres`: de PostgreSQL-database. `discvault-launcher`: de status van de launcher, het gegenereerde Compose-bestand, de gegenereerde geheimen en de opstartlogboeken |
| 3D Print Pricing | `db/`: de database, één SQLite-bestand. `uploads/`: de geüploade STL- en 3MF-bestanden |
| MealieShopper | De database en `secret.key` |
| Doorbell Map | De huizen, de gebruikers met hun wachtwoorden en passkeys, instellingen en de automatische back-ups van de app |
| NAS Storage Analyzer | `postgres/`: de PostgreSQL-database. De encryptiesleutel staat er niet in: bewaar hem bij je template-instellingen |
| Spoolman | De database `spoolman.db`, de nachtelijke kopieën in `backups/` en de logboeken |
| HaspelSync | `printers` (de printers, instellingen, vak-koppelingen en API-sleutels, als JSON-bestanden) en `logs` |

De mappen van 3D Print Pricing, MealieShopper, NAS Storage Analyzer en Spoolman moeten op een **lokale schijf staan, niet op `/mnt/user`**: een database hoort
niet op die FUSE-share (SQLite kan er gegevens verliezen, PostgreSQL wordt er traag). Daarom staan deze templates standaard op de cachepool
(`/mnt/cache/appdata/<app>`; zonder cachepool `/mnt/diskN/appdata/...`). De container van 3D Print Pricing waarschuwt bij het starten als de map
op zo'n bestandssysteem staat.

**Back-up:** kopieer de mappen van een app terwijl de app gestopt is, met de hand of met de appdata-back-up die je al gebruikt; een draaiende
database is geen consistente kopie. Bij DiscVault horen daar de containers van zijn stack bij, PostgreSQL ook. DiscVault en 3D Print Pricing
hebben ook een back-up in de app zelf (DiscVault: **Beheer → Backup**, ook volgens schema; 3D Print Pricing: *Instellingen → Systeem*); daarmee
verhuis je ook een installatie van of naar Docker Compose of Home Assistant.

**Terugzetten:** stop de app, zet de mappen terug en start hem weer, of gebruik het terugzetten in de app.

De template van 3D Print Pricing is voor nieuwe installaties; een bestaande installatie op de PostgreSQL-releases wordt door de app zelf
overgezet, zie zijn handleiding (*Overstap naar SQLite*).

## Architectuur

```mermaid
flowchart LR
    R[App-repository<br/>release] -->|publiceert| I[(ghcr.io<br/>latest, beta, versies)]
    T[Deze repository<br/>templates/*.xml] --> CA[Community Applications<br/>store]
    CA -->|Install| U[Tabblad Docker van Unraid]
    I -->|pull| U
    U --> C[App-container<br/>data-map]
```

Een template is een formulier voor één container: welk image, welke poort, welke mappen en welke variabelen. Het image zelf komt uit de
eigen repository van de app, die het bouwt en publiceert; deze repository beschrijft alleen hoe je het op Unraid draait.

**DiscVault** heeft een PostgreSQL-database naast de app nodig en de store kan zo'n afhankelijkheid niet vastleggen. Daarom installeert de
template de [DiscVault-launcher](https://github.com/helmerzNL/DiscVault-Launcher): een container die de hele stack (PostgreSQL, API, worker,
MCP) via de Docker-socket aanmaakt en bijwerkt en op één poort aanbiedt. Die socket geeft de launcher controle over Docker op je server; de
template zegt dat.

```mermaid
flowchart LR
    B[Browser] -->|poort 6080| L[DiscVault-launcher]
    L -->|Docker-socket| S[Stack: PostgreSQL, API, worker, MCP]
    L -->|"stuurt / en /mcp door"| S
```

| Onderdeel | Doel |
|---|---|
| `templates/<app>.xml` | De stabiele template van een app, met de hand bijgehouden |
| `templates/<app>-beta.xml` | De beta-template, gegenereerd uit de stabiele |
| `icons/` | De app-iconen die de store toont, en `helmerznl.png` voor het profiel van de maintainer |
| `ca_profile.xml` | Het profiel van de maintainer in de store |
| `sources.json` | Per app: de repository, het image en wat de beta-template anders doet |
| `scripts/`, `tests/` | De controles en de beta-generator, die de CI bij elke pull request draait |

## Stabiel en beta

| | Stabiel | Beta |
|---|---|---|
| Template | `templates/<app>.xml` | `templates/<app>-beta.xml`, gegenereerd |
| Image-tag | `latest` | `beta` (Spoolman: `edge`, HaspelSync: `dev`) |
| In de store | *DiscVault* | *DiscVault (beta)*, gemarkeerd als beta |
| Poort | de poort van de app | één hoger |
| Data-map | `.../appdata/<app>` | `.../appdata/<app>-beta` |

Een beta kan de database aanpassen op een manier die de stabiele versie niet kan lezen: zet een beta nooit op de data-map van de stabiele
app. De beta van DiscVault heeft ook een eigen Compose-projectnaam en netwerk, zodat beide stacks naast elkaar draaien. De templates gebruiken
de meebewegende tags, dus een nieuwe release van een app vraagt hier niets: de repository van de app bepaalt wat `latest` en `beta` zijn.
Spoolman en HaspelSync hebben geen tag `beta`: hun beta's volgen `edge` (gebouwd vanaf de `master`-branch van Spoolman) en `dev` (de `main`-branch
van HaspelSync), vastgelegd als `beta_tag` en `beta_branch` in `sources.json`.

## Meewerken

Bijdragen zijn welkom. Pull requests gaan naar `main`, de branch die de store leest. Voor fouten en ideeën over de templates open je een
[issue](https://github.com/helmerzNL/unraid-community-apps/issues/new/choose); een probleem in een app zelf hoort bij die app (de
*Support*-link van zijn template).

```bash
python scripts/check_templates.py              # elke template compleet, geheimen gemaskeerd, unieke namen en poorten, Engels en Nederlands
python scripts/check_templates.py --registry   # ook: bestaan de tags latest en beta op ghcr.io (vraagt netwerk)
python scripts/derive_beta.py --check          # de beta-templates kloppen met hun stabiele templates (zonder --check: opnieuw maken)
python -m unittest discover -s tests
xmllint --noout templates/*.xml ca_profile.xml
```

Pas alleen de stabiele template van een app aan; de beta-template wordt gegenereerd door `scripts/derive_beta.py` (naam, `beta`-tag, de
`Beta`-vlag waarmee de store hem labelt, eigen map, poort plus één, een verborgen variabele die het BETA-label laat zien, en een melding). De CI
faalt als een beta-template is afgedreven.

### Versies

De templates gebruiken de meebewegende tags `latest` en `beta`, dus Unraid biedt een update
zelf aan zodra er een nieuw image is. Wat wel bijgewerkt wordt is het veld `<Changes>`, het wijzigingslogboek dat de store toont: de bovenste regel
noemt de versie die de template levert. `scripts/sync_versions.py` schrijft dat, pas als het image van die versie gepubliceerd is; voor een beta is
dat `<nieuwste release>-beta.<bouwtijd>`, met een link naar wat er sinds die release veranderde. `derive_beta.py` bewaart het eigen veld `<Changes>`
van de beta-template. Elke 6 uur draait een geplande Claude Code-taak het
script op `main` en opent of werkt één pull request bij vanaf de branch `automation/update-versions`; merge die om de versies in de store te zetten.

```bash
python scripts/sync_versions.py --check        # welke versies zouden worden vastgelegd
python scripts/sync_versions.py                # leg ze vast
```

Een app toevoegen: zet hem in `sources.json` (met zijn `versions`), schrijf `templates/<key>.xml` (kopieer een bestaande), zet het icoon in `icons/<key>.png` en
draai `scripts/derive_beta.py` en `scripts/check_templates.py`.

### De vermelding in de store (alleen de eigenaar)

De repository staat in de store als *Helmer's Repository*: een template die op `main` is toegevoegd of gewijzigd, verschijnt na de volgende
cataloguscompilatie. Opnieuw indienen:

1. Zorg dat de repository publiek is, een `LICENSE` en `ca_profile.xml` heeft (dat is zo) en dat tweestapsverificatie op GitHub aanstaat.
2. Open <https://ca.unraid.net/submit>, start een inzending voor deze repository, draai **Validate** en **Scan** en los de meldingen hier op.
3. Dien in. Een support-topic op het Unraid-forum is aanbevolen maar niet verplicht; heeft een app er een (DiscVault wel), dan komt de URL in
   het veld `Support` van de template van die app.

## Privacy en beveiliging

- De apps draaien op je eigen server: geen account bij ons, geen analytics, geen tracking. De templates voegen niets toe dat contact maakt
  met wie dan ook; met wie een app verbinding maakt, staat in zijn eigen README.
- Elk geheim is gemaskeerd in het formulier; `scripts/check_templates.py` keurt een template met een ongemaskeerd geheim veld af.
- De DiscVault-launcher krijgt de Docker-socket, en daarmee controle over Docker op je server.
- NAS Storage Analyzer krijgt `/mnt/user` alleen-lezen: hij leest mappen en de grootte en datums van bestanden, en kan niets op je shares veranderen.
- Spoolman heeft geen eigen inlog en HaspelSync vraagt pas om een wachtwoord als je er een instelt: houd beide binnen je thuisnetwerk en stel
  het wachtwoord van HaspelSync meteen na de eerste start in.
- Zet voor toegang van buitenaf een reverse proxy met https voor een app; passkeys vragen sowieso om een https-adres met een domeinnaam.
- Meld een kwetsbaarheid vertrouwelijk via een [security advisory](https://github.com/helmerzNL/unraid-community-apps/security/advisories/new),
  nooit in een openbaar issue.

## Steun Unraid Community Applications templates by Helmer

De templates en de apps zijn gratis. Heb je er iets aan? Met een koffie houd je de ontwikkeling gaande.

<a href="https://buymeacoffee.com/flux76"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="40"></a>
<a href="https://ko-fi.com/flux76"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Steun me op Ko-fi" height="40"></a>

## Licentie

[MIT](LICENSE) © 2026 Helmer Zandbergen. De licentie geldt voor de templates en scripts in deze repository, niet voor de apps die ze installeren.

---

<div align="center">
<sub>Met ❤️ gemaakt in Nederland door <a href="https://flux76.com">Flux76</a></sub>
</div>
