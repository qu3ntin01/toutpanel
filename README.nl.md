<div align="center">

# ToutPanel

**Het webhostingpaneel voor Linux en Windows: sites, PHP, databases, e-mail, DNS, SSL, beveiliging en back-ups vanuit één webinterface, in 10 talen.**

Nginx · Apache · Caddy · OpenLiteSpeed · LiteSpeed Enterprise · IIS · PHP 5.6 → 8.5 · MariaDB · MySQL · PostgreSQL · MongoDB · Postfix / Dovecot · BIND / PowerDNS / Knot · Let's Encrypt · WAF / ToutWAF · firewall · Docker · multi-tenant · multi-server

![Versie](https://img.shields.io/badge/version-0.9.13-2b5fd9?style=flat-square)
![Kanaal](https://img.shields.io/badge/canal-d%C3%A9veloppeur-f59e0b?style=flat-square)
![Systemen](https://img.shields.io/badge/syst%C3%A8mes-Linux%20%7C%20Windows-0f172a?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.9%20%E2%86%92%203.14-3776ab?style=flat-square)
![Talen](https://img.shields.io/badge/langues-10-8b5cf6?style=flat-square)
![Persoonlijke editie](https://img.shields.io/badge/%C3%A9dition%20Personnelle-gratuite-10b981?style=flat-square)

[Français](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Nederlands** · [Português](README.pt.md) · [Русский](README.ru.md) · [中文](README.zh.md) · [العربية](README.ar.md)

[Installeren](#volledige-installatie) · [Nieuw in 0.5](#nieuw-in-05) · [Functies](#functies) · [Wat is getest](#wat-echt-getest-gesimuleerd-of-niet-getest-is) · [CMS](#cms) · [Schermafbeeldingen](#schermafbeeldingen) · [Thema's](#themas) · [Edities](#edities) · [Architectuur](#architectuur) · [Eerste start](#eerste-start) · [Probleemoplossing](#probleemoplossing) · [Bekende beperkingen](#bekende-beperkingen)

**Version 0.9.13** · kanaal **stabiel** · 2026-12-19

</div>

![ToutPanel-dashboard, thema Horizon](screenshots/nl/dashboard.webp)

---

## Wat is ToutPanel?

ToutPanel verandert een vers geïnstalleerde server in een **complete webhostingplatform**, bediend vanuit de browser. Eén opdracht installeert het paneel en de bijbehorende service; de stack (bijvoorbeeld Nginx, PHP-FPM, MariaDB, Redis of Valkey, Certbot, Fail2ban, of de stack die u zelf samenstelt: profielen, versies, webserver, FTP, mail, DNS, versnellers) kiest u daarna in de configuratieassistent of met `toutpanel stack`. Vervolgens maakt u met een paar klikken uw sites, databases, mailboxen, DNS-zones en certificaten aan, zonder één configuratiebestand te bewerken.

Het is bedoeld voor wie **zijn eigen sites** host (gratis Persoonlijke editie, zonder sleutel of registratie) en voor **bureaus en hostingproviders** die hosting doorverkopen: reseller- en klantaccounts, plannen en quota, facturatie, white label, multi-server en hoge beschikbaarheid (bèta) (edities Professioneel en Enterprise).

Uw gegevens blijven **op uw server**: geen externe lettertypen of CDN in de interface, geen enkele aanroep naar de licentieserver zolang er geen licentie is geactiveerd.

**Deze README is bewust volledig en eerlijk.** Elke functie is gemarkeerd als *(ontwikkelaarskanaal)* wanneer ze dat is, als **Pro** wanneer ze een betaalde editie vereist, en elke sectie vermeldt wat door de tests **echt is uitgevoerd** en wat alleen met simulaties of helemaal niet is getest. De tabel [Wat echt getest, gesimuleerd of niet getest is](#wat-echt-getest-gesimuleerd-of-niet-getest-is) zet dit samen, en de [Bekende beperkingen](#bekende-beperkingen) noemen de voorbehouden. Is een functie voor u cruciaal, valideer ze dan op een testserver vóór productie.

> **Deze repository bevat geen broncode.** Ze publiceert alleen wat nodig is om het paneel te installeren: de installatieprogramma's `install.sh` en `install.ps1`, het gecompileerde paneel (`dist/`, Python-wheels met alleen bytecode), de release-notities, de licentie en `version.json`.

## Snelle installatie

**Linux** (als `root`, bij voorkeur op een vers geïnstalleerde server). De opdracht bevat `--lang nl`: het installatieprogramma spreekt dan Nederlands (en het paneel start in het Nederlands).

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --lang nl
```

**Windows** (PowerShell **als beheerder**; via `iwr | iex` wordt de taal gekozen met de variabele `TOUTPANEL_LANG`):

```powershell
$env:TOUTPANEL_LANG = "nl"
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

Aan het einde toont het script de URL van het paneel (met de **geheime ingang**), het beheerdersaccount en de link naar de **configuratieassistent**. Alles kan ook met opties worden gekozen: firewall (`--firewall`), een specifieke versie (`--version`), taal (`--lang`), map (`--home`, standaard `/var/toutpanel`) en een wachtwoord dat niet in de proceslijst verschijnt (`TOUTPANEL_PASSWORD`, `--password-file`, `--password-stdin`). Het installatieprogramma installeert alleen het paneel: de stack (webserver, PHP, databases, mail, DNS…) kiest u daarna in de configuratieassistent of met `toutpanel stack`. De **[installatieassistent](https://toutpanel.com/installation-assistant)** genereert de opdrachtregel met keuzemenu's. Details, vereisten, poorten en probleemoplossing: [Volledige installatie](#volledige-installatie).

## Overzicht

| | |
|---|---|
| **Systemen** | Linux: Debian 11+, Ubuntu 20.04+, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux 8+, Fedora, met andere families in een beperkte stack (openSUSE, Arch, Alpine, Amazon Linux…) en een getoond **ondersteuningsniveau** (`toutpanel compat`); Windows: 10, 11 en Server 2016 tot 2025 worden aangekondigd; wat echt is getest, per Windows-versie en per paneelversie, staat onder „Geteste systemen” (pagina gegenereerd uit de testrapporten) · **volledig traject in een virtuele machine doorlopen onder 26 versies**: Ubuntu 22.04, 24.04 en 26.04, Debian 11, 12 en 13, AlmaLinux en Rocky Linux 8 tot 10, CentOS Stream 9 en 10, Fedora 43 en 44, openSUSE Leap 15.6, Leap 16.0 en Tumbleweed, Alpine 3.20 tot 3.24, Arch Linux, Amazon Linux 2023; RHEL (dezelfde pakketten als AlmaLinux en Rocky) is niet rechtstreeks getest; details in de sectie „Stand van het bewijs” (zie [Compatibiliteit van de distributies](#compatibiliteit-van-distributies)) |
| **Webservers** | Nginx, Apache, Nginx + Apache, **Caddy**, **OpenLiteSpeed** (LSPHP, LSCache), **LiteSpeed Enterprise** (commercieel product, echt getest met de officiële proefperiode: zie de [beperkingen](#bekende-beperkingen); `toutpanel stack apply --web litespeed` vereist `--accept-litespeed-license`), IIS (basis); Apache + mod_php (getest op AlmaLinux 10; PHP-FPM blijft de meest geïsoleerde modus) |
| **Softwarestack** | **samensteller**: profielen, versies, schema, hervatbare installatie, werkelijke status; versnellers (OPcache, JIT, Redis / Valkey, Memcached, Varnish, Brotli, Zstandard, HTTP/3) |
| **PHP** | 5.6 tot 8.5 naast elkaar, 138 extensies in de catalogus, één versie per site, `php.ini` en FPM-pool per site |
| **Applicaties** | runtimes Node.js, Python (WSGI / ASGI), Ruby, Go, Java, .NET met versie per site, systemd, PM2, Passenger; Docker en Compose; atomaire Git-deployment |
| **Databases** | MariaDB, MySQL (distributie, of 8.4 / 9.x van Oracle), Percona Server, PostgreSQL, MongoDB, SQLite, Redis / Memcached per account |
| **FTP, DNS, mail** | FTP: ingebouwd, Pure-FTPd, ProFTPD, vsftpd, alleen SFTP · DNS: BIND, PowerDNS, Knot · mail: Postfix + Dovecot, Exim · telkens één engine tegelijk, omschakelen met terugdraaien · webmail Roundcube, SnappyMail, SOGo |
| **Firewall en beveiliging** | beheerde firewall (nftables, ufw, firewalld, CSF, iptables) **of upstream**, vergrendelingsbeveiliging; Fail2ban; ingebouwde WAF, ModSecurity, ToutWAF; antimalware; isolatie van accounts (**gedeeltelijk equivalent** van CageFS) |
| **CMS** | <!--c:pub-->1119<!--/c--> CMS'en en applicaties in de catalogus (<!--c:pub_verified-->1119<!--/c--> geverifieerd: <!--c:pub_free-->1118<!--/c--> gratis, <!--c:pub_paid-->1<!--/c--> commercieel), versie naar keuze, gevolgde installaties en updates |
| **Interface** | **interface in 10 talen**, 13 lichte / donkere thema's (**Horizon** standaard), vrije accentkleur, **16 begeleide assistenten**, **Diagnose met 844 controles**, toegankelijkheid gericht op WCAG 2.1 AA (**niet geaudit**) |
| **Documentatie** | geschreven in het Frans; vertaald naar het Engels, Duits, Spaans, Italiaans, Nederlands, Portugees, Russisch, Chinees en Arabisch: de documentatie bestaat in elk van deze 9 talen; op 14 november 2026 waren de recente gidsen over mailengines nog niet vertaald en waren ongeveer twintig pagina's (vooral de gegenereerde referenties) gemarkeerd als „vertaling mogelijk verouderd”; de gegenereerde referentiepagina's laten nog niet vertaalde meldingen in het Frans |
| **Installatieprogramma's** | `install.sh` en `install.ps1` in 10 talen (standaard Engels, `--lang` / `--fr`…, `TOUTPANEL_LANG`, taal van het systeem), installatie van alleen het paneel (de stack volgt met `toutpanel stack`), firewallopties, specifieke versie (`--version`), [installatieassistent](https://toutpanel.com/installation-assistant) die de opdracht genereert |
| **Automatisering** | REST-API (1269 OpenAPI-operaties), CLI `toutpanel`, ondertekende webhooks, scripts vóór / na acties, Ansible en Terraform, **Marketplace met 2391 integratiemodules** (volwassenheid getoond) |


## Nieuw in 0.5

**0.5.0** was de **stabiele** versie (branch [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main)) (vóór de huidige stabiele **0.9.11**); ze neemt de pre-releases **0.5.0b1** (sectie **Analytics**) en **0.5.0b2** (**ToutWAF-integratie**, SSL aangestuurd vanuit ToutWAF) over en voegt de **sectie "Webserver" van ToutWAF** en **beveiligingsfixes** na een onafhankelijke review toe. Elke regel zegt wat echt is en wat niet: "nieuw in 0.5" betekent echt en getest, maar minder beproefd dan de functies van 0.4.

| Nieuw | Volwassenheid en voorbehouden |
|---|---|
| **Analytics** (Monitoring › Analytics): **zelf gehoste** bezoekersstatistieken, naar het voorbeeld van Google Analytics — bezoekers online, herkomst van het verkeer, publiek, pagina's, gebeurtenissen, doelen en trechters, technische rapporten, vergelijking van periodes, filters, CSV- / JSON-exports, e-mailrapporten, waarschuwingen, deelbare link met alleen-lezentoegang; **standaard zonder cookies, IP-adres nooit bewaard** | **nieuw in 0.5**: engine en API getest (≈ 560 tests); volledige scenario's in een **echte Chromium** tegen een **echt paneel** (130 bezoekers, 427 paginaweergaven, 54 controles gelijk aan de grondwaarheid); tracker alleen beproefd onder Chromium (Safari en Firefox niet getest); exacte duur en realtime vereisen de tracker, met alleen logboeken krijgt u paginaweergaven; zonder cookies geen terugkerende bezoekers van dag tot dag |
| **Wereldkaart**: 236 landen, zoom, continenten, gegroepeerde steden, geanimeerde aankomsten in realtime, lichte en donkere thema's | **nieuw in 0.5**: vloeiendheid gemeten met softwarematige rendering, **niet op een echte grafische kaart** |
| **DB-IP-geolocatie** geïnstalleerd door het paneel (landen, steden, netwerken; CC BY 4.0, maandelijkse update) | **nieuw in 0.5**: lezer gevalideerd op de **echte** database Landen; databases **Steden en Netwerken** alleen gevalideerd op synthetische bestanden; zonder database zijn de landen "onbekend" |
| **Proxy-variant**: de tracker wordt door de site zelf geserveerd (tegen adblockers) | Nginx en Apache gevalideerd met **echte servers**; Caddy: alleen rendering en syntaxis; **OpenLiteSpeed, LiteSpeed Enterprise, IIS niet ondersteund** (code met de hand te plakken) |
| **ToutWAF-integratie**: aanmaken van sites vanuit ToutWAF (beperkt API-token dat bij het koppelen wordt overhandigd, herhaling zonder dubbelen via `Idempotency-Key`, gepubliceerd schema van het aanmaakformulier), **SSL aangestuurd vanuit ToutWAF** (ToutWAF beëindigt de HTTPS, de SSL-pagina van het paneel beheert de certificaten in ToutWAF), globale schakelaar en schakelaar per server van het cluster, **sectie "Webserver" van ToutWAF** (vooraf gedefinieerd token met beperkt bereik, `GET /api/capabilities`, `GET /api/sites/{id}`, voortgang van taken, `toutpanel waf connect --ssl toutwaf|panel`, `toutpanel waf status`) | **nieuw in 0.5**: getest tegen een **gesimuleerde ToutWAF** die het contract volgt zoals beschreven door de ontwikkelaars (≈ 500 tests); **niets beproefd tegen een echte ToutWAF** (noch de sectie "Webserver", noch het aangestuurde SSL); routes voor vernieuwing, HTTPS-opties en mogelijkheden van de certificaten-API van ToutWAF nog te bevestigen; SSL-interface niet geverifieerd in een browser |
| **Beveiligingsfixes** (onafhankelijke review, twee rondes): uitbreiding van het bereik van een API-token (aanwezig sinds 0.4.0), samengesteld ToutWAF-token, logboeken en TLS-privésleutel van een site, Analytics-gegevens van een verwijderde site, lezen van `X-Forwarded-For`, idempotentie per token, ingestielimieten van Analytics | **echt**: één regressietest per fix; detail en ernst in het [wijzigingslogboek](CHANGELOG.md); review niet uitputtend (validatie van vhost-directives, ReDoS van de parsers niet onderzocht) |
| **Vertalingen**: interface en servermeldingen in de 10 talen, Analytics-pagina van de documentatie in 9 talen | documentatie: de gidspagina's zijn vertaald in elk van de andere 9 talen; op 14 november 2026 zijn de recente gidsen over mailengines nog niet vertaald en zijn ongeveer twintig pagina's (vooral de gegenereerde referenties) gemarkeerd als mogelijk verouderd |

## Nieuw in 0.4

**0.4.0** is de **vorige stabiele** versie (de versies 0.4.0b1 en 0.4.0b2 waren pre-releases van het kanaal `dev`). Elke functie draagt haar volwassenheid: **stabiel**, **experimenteel** (echt en getest, maar minder beproefd of met aangegeven beperkingen) of **binnenkort** (zichtbaar, grijs weergegeven, nooit gesimuleerd). De rechterkolom zegt wat gereserveerd of beperkt is; het eerlijke detail van elk punt staat in de bijbehorende sectie van de [Functies](#functies). **De rijpheidsniveaus in deze tabel zijn die van 0.4**; de huidige stand (OpenLiteSpeed, Exim, de FTP-engines, Zstandard, HTTP/3 en .NET zijn sinds 0.6.1 niet meer experimenteel) staat in de [Bekende beperkingen](#bekende-beperkingen).

| Nieuw | Volwassenheid en voorbehouden |
|---|---|
| **Gelijktijdig HTTP en HTTPS** voor het paneel (8888 / 8443, in het begin een zelfondertekend certificaat); Let's Encrypt-certificaat voor het paneel met autoriteit naar keuze, DNS-01, wildcard en **hot reload** | stabiel; getest met Pebble (ACME-testserver), niet met het echte Let's Encrypt |
| **Installatie van een specifieke versie**: `--version X.Y.Z`, `--list-versions`; **map `/var/toutpanel` standaard** | stabiel |
| **Firewall beheerd door het paneel of upstream**, eigen pagina, te openen poorten, **vergrendelingsbeveiliging van 60 s** | stabiel; regels getest met echte nftables / iptables in een privé-netwerknaamruimte |
| **Stack-samensteller**: profielen, versies, architectuurschema, schatting van geheugen / schijfruimte, **eerste-configuratieassistent in 9 stappen**, pagina **Softwarestack** | stabiel |
| **DNS-engines**: BIND, PowerDNS, Knot DNS (omschakelen met migratie van zones en DNSSEC-sleutels, terugdraaien) | stabiel; getest met de echte daemons onder Ubuntu 24.04 |
| **Mail-engines**: Postfix + Dovecot, externe relay, **Exim + Dovecot**; **FTP-engines**: ingebouwd, **Pure-FTPd, ProFTPD, vsftpd, alleen SFTP** | Postfix en ingebouwde FTP: stabiel; Exim en de andere FTP-engines: **experimenteel** |
| **Webservers**: **OpenLiteSpeed** (LSPHP, LSCache), **Caddy**, **LiteSpeed Enterprise** (omschakelen van / naar Nginx, Apache, "beide" met terugdraaien) | **experimenteel**; OpenLiteSpeed en Caddy echt getest onder Ubuntu 24.04; **LiteSpeed Enterprise heeft nooit kunnen starten** (proeflicentie geweigerd), alleen de officiële installatie en de validatie van de configuratie zijn echt uitgevoerd |
| **Versnellers**: OPcache, JIT, APCu, Redis / Valkey, Memcached, FastCGI-cache, Brotli; **Varnish, Zstandard, HTTP/3** (waaronder Nginx van nginx.org, installeerbaar met vangrails) | Varnish, Zstandard, HTTP/3: **experimenteel**; overige: stabiel |
| **Databases**: MariaDB 10.6 → 11.8, **MySQL 8.4 / 9.x** (Oracle-repository), **Percona Server**, PostgreSQL 13 → 18; **databasewachtwoorden versleuteld in rust** | MySQL van Oracle en Percona: **experimenteel** (tijdens onze tests nooit geïnstalleerd of gestart) |
| **Isolatie van accounts**: PHP-FPM-service per account in een eigen cgroup-slice, systemd-hardening, **isolatie van het bestandssysteem** (bind mounts + bubblewrap) | opties, **standaard uitgeschakeld**; **gedeeltelijk equivalent van CageFS** (gedeelde kernel en netwerk); niet getest: SELinux enforcing met deze isolatie (SELinux Enforcing is zonder deze isolatie gevalideerd op AlmaLinux, zie [Beveiliging](#section-12)), cgroup v2 met werkelijk toegepaste limieten, volledige server onder systemd |
| **Runtimes per site** (Node.js, Python, Go, Java, Ruby, .NET), **WSGI / ASGI**, **PM2**, **Passenger** | echt: Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; Go, Java, .NET gesimuleerd; Ruby niet gecompileerd |
| **Statistieken**: GoAccess, **AWStats**, Matomo; **staging** met database en synchronisatie in beide richtingen | GoAccess, AWStats en staging (MariaDB) echt getest; Matomo **nooit beproefd** tegen een echte instantie |
| **Back-ups**: AES-256-GCM-versleuteling, native incrementele back-ups, bestemmingen **rsync** en **Borg**, profiel "volledige server", gedeeltelijke back-up / strikte modus, herstelproef | rsync en Borg 1.2.8 echt getest; restic, S3, B2 en rclone **gesimuleerd**; rsync / Borg en restic: **Pro** |
| **Berichtenverkeer**: verzendlimiet van PHP-`mail()`, **DMARC per domein**, **BIMI**, **DANE**, MTA-STS / TLS-RPT, **SpamAssassin**, **SOGo**, wachtrij en CalDAV / CardDAV getest | SOGo **experimenteel** (`sogod` nooit uitgevoerd); VMC-keten van BIMI en DNSSEC-ondertekening niet geverifieerd |
| **Migratie**: volledige **ISPConfig**-import (SSH, archief, SQL-dump), overdracht van een site of domein tussen klanten, **uitgebreide migratie van accounts tussen servers** (mail, FTP, cron, SSL, plan) | **Pro**; cPanel / Plesk / DirectAdmin getest op **nagemaakte** archieven; nooit getest op twee fysieke servers |
| **Hoge beschikbaarheid**: zwevend IP keepalived / VRRP, gedeelde opslag NFS / GlusterFS, Dovecot-replicatie, geschiedenis per node, Zabbix-sjabloon, **uitgebreide automatische reparatie** | **Pro** · **bèta**; configuraties gevalideerd door de echte tools, **geen enkele failover tussen twee machines getest** |
| **Authenticatie**: SSO SAML / OIDC / LDAP getest tegen testproviders, WebAuthn getest met een virtuele authenticator, **verhard TLS**, **waarschuwingen bij ongebruikelijke aanmelding** aan de accounthouder | SSO: **Pro**; geen enkele productie-identiteitsprovider of fysieke sleutel getest |
| **Diagnose** (Systeem › Diagnose): **844 controles**, **90 automatische reparaties** met voorbeeldweergave, **16 begeleide** configuratieassistenten met echte test | planning van de Diagnose: **Pro**; een deel van de controles is getest met gesimuleerde services |
| **Servermeldingen vertaald** in alle 10 talen; **externe ToutWAF**; uitgebreide compatibiliteit met distributies; **meertalig installatieprogramma** met stackopties | stabiel; enkele dynamisch samengestelde berichten blijven in het Frans |
| **Marketplace** met 2391 integratiemodules (facturatie, gateways, monitoring, CI/CD, IaC, SSO, DNS / CDN, back-up, thema's, API-clients…) | **1770 „Stabiel”**, elk met zijn getoonde niveau: 63 echt, 96 officieel, 1611 contract (nepserver gebouwd uit de officiële specificatie, **geen echt account**); 621 niet gepromoveerd (bèta of **gegenereerd**, nooit met de echte dienst uitgeprobeerd) |
| Apache + mod_php | stabiel sinds 0.7 (getest op AlmaLinux 10; geen pool per gebruiker: PHP-FPM blijft de meest geïsoleerde modus) |

Details en beperkingen: [Bekende beperkingen](#bekende-beperkingen) · [CHANGELOG.md](CHANGELOG.md).

## Functies

Het plan volgt de **20 secties** van een referentiekader voor een compleet hostingpaneel (van het niveau van cPanel / Plesk / ISPConfig / DirectAdmin tot geavanceerde functies), daarna het ecosysteem. In elke sectie zegt de regel "**Echt / beperkingen**" eerlijk wat is uitgevoerd en wat niet. Gedetailleerde documentatie van elke pagina: **[toutpanel.com/docs](https://toutpanel.com/docs/)** (ook door het paneel aangeboden onder `/help/` wanneer ze tijdens de installatie is gebouwd, met contextuele hulp op elke pagina).

<a id="section-1"></a>

### 1. Accounts, gebruikers en multi-tenant

- Hiërarchie **beheerder → reseller (Pro) → klant → subgebruiker**; een reseller ziet en maakt alleen aan wat binnen zijn eigen bereik valt.
- **Fijnmazige RBAC**: rechten per module en per actie, doorsnede van rol, plan, toegangsprofiel en bovenliggende account; ingebouwde profielen **Volledig, Ontwikkelaar, Boekhouder, Webmaster, Alleen-lezen** en aangepaste profielen.
- **Plannen en quota**: schijfruimte, inodes, verkeer, sites, domeinen, databases (en grootte per database), maildomeinen en mailboxen, geplande taken, FTP-accounts, DNS-zones, back-ups, subgebruikers; quota worden geteld en blokkeren bij het aanmaken. Het maandelijkse verkeer schakelt de site niet uit: het zorgt voor een waarschuwing, facturatie van de overschrijding en automatische opschorting als u dat inschakelt.
- **Resourcelimieten per account**: eigen systeemgebruiker, systemd-slice (CPU, geheugen, I/O, processen) toegepast op geplande taken, Git-deployments, applicaties, terminal en Redis- / Memcached-instanties; **alleen op PHP-verzoeken met de isolatie "PHP-FPM-service per account"** (optie, standaard uitgeschakeld). Limiet van gelijktijdige verbindingen per site: **alleen Nginx**.
- **Opschorting** en heractivering, handmatig of automatisch (onbetaald, quota-overschrijding na een respijtperiode).
- **Aanmelden "als"** (impersonatie), vastgelegd in het auditlogboek en beperkt in de tijd.
- **Overdracht** van een site of een domein van de ene klant naar de andere: bestanden, FTP, back-ups, databases, DNS-zones, maildomeinen, geplande taken, staging, Compose-projecten; bestandseigendom, vhost en PHP-FPM-pool opnieuw gegenereerd, quota gecontroleerd, voorbeeldweergave vóór uitvoering.
- **Massaal aanmaken** (tot 500 accounts), **CSV-import / -export** (1.000 regels, bescherming tegen formule-injectie, UTF-8 / UTF-16 / Windows-1252), **interne notities** en filterbare **labels** (tags).

> **Echt / beperkingen**: de hiërarchie, de rechten, de quota, de opschorting en de overdracht worden gedekt door API-tests, en de profielen worden route voor route gecontroleerd. `setquota` (schijf- en inodequota van het bestandssysteem) is alleen met een mock-uitvoerder geverifieerd en veronderstelt een bestandssysteem dat met `usrquota` is gemount. Echte cgroups v2 met toegepaste limieten zijn niet getest. De opschorting van een account op de master wordt niet doorgevoerd naar de spiegelaccounts op de nodes; sites die op een node worden gehost, kunnen niet tussen klanten worden overgedragen.

<a id="section-2"></a>

### 2. Authenticatie en toegang tot het paneel

- **2FA TOTP** met back-upcodes, afdwingbaar per rol of per plan; **WebAuthn- / FIDO2-beveiligingssleutels en passkeys** (inbegrepen in de Persoonlijke editie).
- **Enterprise-SSO (Pro)**: **OpenID Connect** (discovery, PKCE), **SAML** (metadata, replay-bescherming, groep → rol), **LDAP / Active Directory** (LDAPS / StartTLS met **certificaatverificatie standaard**); een SSO-aanmelding kent nooit standaard de beheerdersrol toe.
- **Toegangsbeperking** van het paneel via een whitelist van IP-adressen / CIDR en per land (GeoIP, MaxMind-database zelf aan te leveren), met **weigering om een regel op te slaan die de beheerder zou buitensluiten**.
- **Bescherming tegen brute force**: blijvende blokkering per IP en per account, constante responstijd, zelfgehoste **ALTCHA-captcha** na N mislukte pogingen, Fail2ban-jail van het paneel, waarschuwing bij een reeks mislukte pogingen.
- **Sessies**: lijst, intrekking (ook door de beheerder), absolute vervaltijd en vervaltijd bij inactiviteit.
- **Wachtwoordbeleid**: lengte, tekenklassen, veelvoorkomende woorden, gebruikersnaam, **Have I Been Pwned** met k-anonimiteit (uitschakelbaar), geschiedenis, verloop; **herstel** via een ondertekende link voor eenmalig gebruik.
- **Aanmeldlogboek** en **waarschuwingen bij ongebruikelijke aanmelding** (nieuw IP-adres, nieuw land, nieuw apparaat) naar de beheerder **en de accounthouder** (per account uitschakelbaar, e-mail of sms).
- **Paneel via HTTPS**: gelijktijdig HTTP en HTTPS, in het begin een zelfondertekend certificaat met SAN (opnieuw gegenereerd als het adres verandert), daarna **Let's Encrypt voor de hostnaam van het paneel** (ZeroSSL, Buypass of aangepaste ACME, DNS-01 en wildcard) met hot reload; **geheime ingang** in de URL (zonder die antwoordt het paneel met 404).

> **Echt / beperkingen**: TOTP, blokkering, sessies, wachtwoordbeleid: getest. **WebAuthn**: getest met een virtuele authenticator van Chromium (echte registratie en aanmelding), **niet met een fysieke sleutel**. **OIDC**: getest tegen een echte lokale OIDC-server (PKCE geverifieerd, vervalste tokens geweigerd); **SAML**: getest met een test-identiteitsprovider (31 tests: geldige, verlopen, opnieuw afgespeelde, vervalste assertie…); **LDAP**: getest tegen een echte OpenLDAP (`slapd`); **geen enkele echte identiteitsprovider** (Keycloak, Entra ID, Okta…) is uitgeprobeerd. Het **nieuwe land** wordt gedetecteerd met een echte MaxMind-testdatabase. Let's Encrypt voor het paneel: getest met **Pebble** + certbot 5.8 + BIND, **niet** met de echte dienst. De SAML-bibliotheek (`python3-saml` + `xmlsec1`) is optioneel; het paneel start zonder.

<a id="section-3"></a>

### 3. Web en sitehosting

- **Sites met één klik**: multi-domein, aliassen, **geparkeerde domeinen**, **doorgestuurde** domeinen, **wildcard** (`*.voorbeeld.nl`), PHP-FPM, statisch, reverse proxy, applicaties. Een subdomein is een domeinnaam van de site of een aparte site.
- **Webservers**: vhosts voor **Nginx, Apache, Nginx + Apache, Caddy, OpenLiteSpeed, LiteSpeed Enterprise of IIS**, gegenereerd uit Jinja2-sjablonen en **gevalideerd vóór het herladen** (`nginx -t`, `apachectl -t`, `caddy validate`…), met terugkeer naar de laatste geldige vhosts bij een fout; **omschakelen** Nginx ↔ Apache ↔ "beide" ↔ Caddy ↔ OpenLiteSpeed ↔ LiteSpeed met terugdraaien; functies die een server niet nabootst (ingebouwde WAF, ModSecurity, landfiltering, `.htaccess`…) worden **gemeld**, nooit stilzwijgend genegeerd.
- **PHP met meerdere versies** 5.6 → 8.5 naast elkaar (Sury, PPA ondrej, Remi, windows.php.net), één versie en **één PHP-FPM-pool per site**, onder de gebruiker van het account; **`php.ini` per site** (13 toegestane directives waaronder `disable_functions` en `open_basedir`, gevalideerd tegen injectie), **138 extensies** in de catalogus (beheerd per PHP-versie, beheerder), ionCube, **FPM-parameters** (`pm`, `max_children`, `start_servers`, timeouts, `max_requests`…).
- **Applicatieruntimes**: Node.js, Python (**WSGI / ASGI**: gunicorn, uvicorn, hypercorn, daphne, waitress), Ruby, Go, Java, .NET, met **runtimeversie per site** (officiële downloads geverifieerd met SHA-256, `uv` voor Python, nooit compileren; nvm, pyenv, enz. gedetecteerd), **systemd**-unit, **PM2**, **Phusion Passenger** (Nginx en Apache), proxy naar een poort of een Unix-socket (WebSocket inbegrepen), herladen zonder onderbreking, `toutpanel runtimes`.
- **Reverse proxy** naar een poort of een socket, **load balancing** (round robin, `least_conn`, `ip_hash`).
- **Redirects** 301 / 302 (met of zonder query, reguliere expressies), HTTPS afdwingen, canonieke `www`-host.
- Aangepaste **HTTP-headers** (CSP, X-Frame-Options…) en **HSTS** (instelbare duur, `includeSubDomains`, `preload` met bevestiging en voorafgaande controle).
- **Aangepaste Nginx- / Apache- / Caddy-directives per vhost** (beheerder): schrijven, opnieuw genereren, de server testen, **automatisch herstel** als de server ze weigert.
- Met wachtwoord **beveiligde mappen** (bcrypt) en toegangsregels per IP, aangepaste **foutpagina's**, **hotlink-bescherming**, **onderhoudsmodus** (503 met `Retry-After`, toegestane IP's).
- **HTTP/2**, **HTTP/3 / QUIC** (native met Caddy en OpenLiteSpeed; met een voor QUIC gecompileerde Nginx, of Nginx van nginx.org installeerbaar vanaf de pagina Versnellers met simulatie, back-up en terugdraaien; onmogelijk met Apache alleen), **Brotli**-compressie (als de module bestaat), **Gzip**, **Zstandard**.
- **Cache**: FastCGI-cache (Nginx), **OPcache**, **Redis / Valkey**, **Memcached**, **Varnish** (alleen HTTP), LSCache (OpenLiteSpeed en LiteSpeed Enterprise), met **legen vanuit het paneel** (knop "Cache legen" per site en per versneller).
- **Staging (preproductie)**: kloon van een site (bestanden + database), URL-vervanging **zonder wp-cli** (inclusief geserialiseerde PHP-waarden), uitgesloten tabellen, synchronisatie **naar productie, vanuit productie of in beide richtingen** (bestanden: de nieuwste wint; database regel voor regel samengevoegd op primaire sleutel, conflictregel naar keuze, **verwijderingen worden nooit doorgevoerd**), voorafgaande back-up aan beide kanten.
- Configureerbare **hoofdmap van de site** (`public/`, `web/`…), **toegangs- en foutlogboeken per site** live raadpleegbaar en downloadbaar (logrotate-rotatie).
- **Verkeersstatistieken** met drie engines: **GoAccess**, **AWStats**, **Matomo** "voor deze site"; **bandbreedtebewaking** per site, maand per maand.

> **Echt / beperkingen**: Nginx: vhosts geserveerd door een **echte Nginx** en bevraagd met curl (redirects, 401 / 403, hotlink-bescherming, onderhoud, wildcard, foutpagina's). Apache: vhost gevalideerd met `apache2 -t`, **tijdens onze tests nooit echt geserveerd**; Nginx vóór Apache: nooit samen gestart; het omschakelen Nginx / Apache is getest met een mock-uitvoerder en de echte syntaxis van de vhosts. OpenLiteSpeed: een echte OpenLiteSpeed gestart die PHP, statische bestanden, redirects, authenticatie en LSCache serveert. **Caddy**: echte Caddy 2.11 (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, herladen zonder onderbreking) onder Ubuntu 24.04; RHEL-familie, echte ACME niet uitgevoerd. **LiteSpeed Enterprise**: officiële proefperiode echt uitgevoerd op AlmaLinux 9 en Debian 12 (zie [beperkingen](#bekende-beperkingen)). `disable_functions` / `open_basedir`: geverifieerd met een echte PHP-FPM. Installatie van PHP-versies vanuit de repositories: tijdens onze tests niet uitgevoerd (internet). **Runtimes**: echt voor Node 20, Python 3.12, gunicorn, uvicorn, PM2 en Nginx + Passenger; **Go en Java gesimuleerd** (.NET 8: echte ASP.NET Core-applicatie), Ruby niet gecompileerd, systemd-unit van een applicatie niet gestart. **HTTP/3**: echte Nginx 1.31-binary die HTTP/3 serveert aan een QUIC-client; de installatie van het nginx.org-pakket en de terugkeer naar de Nginx van de distributie zijn uitgevoerd onder Ubuntu 24.04. Brotli hangt af van de Nginx-module. Memcached en Varnish (VCL gecompileerd door `varnishd` 7.1): echt uitgevoerd, en Varnish vóór Nginx (cache, purge, update, verwijdering) is uitgevoerd op AlmaLinux 9 en Debian 12. **GoAccess en AWStats**: echt uitgevoerd; **Matomo**: uitgeprobeerd met een echte instantie 5.14 (injectie van de tag door Nginx), de rest van zijn API is gesimuleerd. **Staging**: getest op een echte MariaDB-instantie, het samenvoegen regel voor regel geldt alleen voor MySQL / MariaDB (PostgreSQL en SQLite worden gekopieerd zonder URL-vervanging). HTTP/3 van Apache en de FastCGI-cache van Apache bestaan niet.

<a id="section-4"></a>

### 4. SSL / TLS

- **Let's Encrypt**, **ZeroSSL** (EAB), **Buypass**, aangepaste ACME-server; validatie via **HTTP-01** en **DNS-01** (schrijven van de TXT in BIND / PowerDNS of bij Cloudflare, OVH, Route53), **wildcard**-certificaten, **SAN- / multidomein**-certificaten (alle namen, aliassen en geparkeerde domeinen van de site).
- Dagelijkse **automatische verlenging** met herladen van de betrokken services (webserver, mail, FTP, paneel) en **waarschuwing bij mislukken**; **waarschuwingen vóór het verlopen** na 30 / 14 / 7 / 1 dagen (instelbaar).
- **Import** van commerciële certificaten (CRT, sleutel, keten, **PFX**) en **genereren van een CSR** (RSA / EC, SAN, privésleutel blijft op de server); zelfondertekende certificaten; pagina **Certificaten** met geldigheid, uitgever en vervaldatum van alle certificaten.
- **SSL voor services**: mail (SNI Postfix / Dovecot), FTP / FTPS, paneel, hostnaam.
- **Verhard TLS**: Mozilla-profielen (modern = alleen TLS 1.3, intermediate standaard, oud), gevalideerde aangepaste cipher suites, instelbare **OCSP stapling**, curves en DH ffdhe2048, `ssl_session_tickets off`, HSTS per site.

> **Echt / beperkingen**: getest met **Pebble** (ACME-server van Let's Encrypt), de echte certbot 5.8 en een echte BIND: HTTP-01, DNS-01, wildcard, verlenging, mislukking, EAB. **Er is geen enkele uitgifte bij het echte Let's Encrypt, ZeroSSL of Buypass uitgevoerd.** DNS-01 vereist dat de zone van het domein door het paneel (of een geconfigureerde provider) wordt beheerd. TLS: geverifieerd met een echte Nginx, `openssl s_client` (werkelijk aangeboden protocollen en suites per profiel), een echte OCSP-responder en `apache2 -t`; de aanpassing aan OpenLiteSpeed en Caddy is niet getest; geen post-quantumcryptografie. FTP-certificaten worden niet bewaakt door de vervalwaarschuwingen.

<a id="section-5"></a>

### 5. DNS

- Zones geserveerd door **BIND, PowerDNS of Knot DNS** (telkens één lokale server tegelijk; omschakelen met migratie van zones en DNSSEC-sleutels, terugdraaien) of doorgezet naar een provider.
- **14 recordtypen**: A, AAAA, CNAME, MX, TXT, SRV, NS, CAA, PTR, TLSA, DS, SSHFP, HTTPS, SVCB, met fijnmazige validatie; **zonesjablonen** toegepast bij het aanmaken (variabelen `{domain}`, `{ip}`, `{mail}`…).
- **DNSSEC**: automatische ondertekening (BIND `dnssec-policy`, Knot KASP, PowerDNS), DS en DNSKEY getoond voor de registrar, handmatige rotatie (BIND, Knot; **PowerDNS: rotatie buiten het paneel**).
- **Secundaire servers** via TSIG (AXFR + NOTIFY), automatisch op de nodes van het park (**Pro**).
- **Externe providers** via API: **Cloudflare, OVH, Route 53, PowerDNS** (zones doorzetten en importeren); externe zones: lijst, export (BIND, CSV, JSON) en **propagatiecontrole met `dig`**.
- **BIND-import / -export**, TTL per record en per zone, **automatische serienummers** (`JJJJMMDDnn`), **reverse DNS (PTR)** van de IP's van de server, **propagatiecontrole** (1.1.1.1, 8.8.8.8, 9.9.9.9 en lokale server) en validatie van de syntaxis (`named-checkzone` vóór het herladen).
- **Automatische mailrecords**: MX, SPF, DKIM, DMARC, SRV IMAP / SMTP / POP3, `autoconfig` / `autodiscover`, MTA-STS, TLS-RPT, CalDAV / CardDAV; IPv6, internationale namen (IDN), mailhost buiten de zone.

> **Echt / beperkingen**: echte BIND, PowerDNS en Knot (`named-checkzone`, `dig`, omschakelcyclus BIND → PowerDNS → Knot die dezelfde DS behoudt). De **API's van Cloudflare, OVH, Route 53 en PowerDNS zijn met een gesimuleerd transport getest**, nooit met de echte diensten. Het **cluster van secundaire servers** heeft nooit met twee echte DNS-servers gedraaid. De PTR is alleen effectief als het adresblok aan u is gedelegeerd: het paneel kan dit niet bij uw provider aanvragen. De propagatiecontrole controleert de typen PTR, TLSA, DS, SSHFP, HTTPS en SVCB niet.

<a id="section-6"></a>

### 6. E-mail

- **Postfix + Dovecot + OpenDKIM**, Rspamd of SpamAssassin, **Exim + Dovecot** naar keuze (subset van Postfix, aangegeven beperkingen), externe relay; domeinen, **mailboxen met quota**, **aliassen**, **doorsturingen**, **catch-all-adres**, **mailinglijsten** (mlmmj), **autoresponder met datumbereik**, **Sieve-filters** (begeleide regels of script, ManageSieve), IMAP / POP3 via TLS, submission 587 / 465.
- **Webmail** Roundcube, SnappyMail of **SOGo** met één klik geïnstalleerd, met **rechtstreekse aanmelding vanuit het paneel**.
- **SPF, DKIM** (genereren, **rotatie met dubbele publicatie**), **DMARC per domein** (`none` / `quarantine` / `reject`, `pct`, `rua`, `ruf`, `sp`, `adkim`, `aspf`, `fo`, **begeleide opbouw**), **MTA-STS** en **TLS-RPT**, **BIMI** (SVG-logo gehost door het paneel, alleen gepubliceerd met een afdwingend DMARC op 100 %), **DANE** (TLSA `3 1 1` voor de mailpoorten, **rotatie in twee stappen**).
- **Antispam** Rspamd (instellingen per domein en per mailbox, leren van spam / ham) of aangestuurde **SpamAssassin** (spamd, `spamass-milter`, `user_prefs` per mailbox; amavis onder Debian / Ubuntu), **ClamAV-antivirus**, **greylisting**, **RBL / DNSBL**, globale **whitelists en blacklists**, per domein of per mailbox.
- **Beperking van het verzendvolume**: per mailbox, per plan en standaard (geauthenticeerde SMTP-gebruiker, via Rspamd) **en limiet van PHP-`mail()` per site en per account** (`sendmail`-envelop van het paneel: logboek, plafonds over 1 u en 24 u, waarschuwing, bescherming tegen header-injectie) zodat een gehackte site niet spamt.
- **Uitgaande relay / smarthost**, **wachtrij** (flush, opschorten, verwijderen), **logboek en tracering van een bericht**, **autoconfiguratie** van clients (Outlook, Thunderbird), **fetchmail**, **CalDAV / CardDAV** (Radicale), **bewaking van de IP-reputatie** (blacklists, op alle publieke adressen van de server en de uitgaande IP's van de nodes).

> **Echt / beperkingen**: de wachtrij is getest met een **echte Postfix**; Dovecot: configuratie gevalideerd met `doveconf`; CalDAV / CardDAV: **echte Radicale 3.8**; SpamAssassin: echte `spamassassin --lint`, `spamd` en `spamc`; PHP-`mail()`: envelop echt uitgevoerd met de echte `mail()` van PHP. Exim 4.97 + Dovecot (DATA-ACL tegen een echte Rspamd 3.8) en SpamAssassin met amavisd-new en `spamass-milter` vóór een echte Postfix: echt uitgevoerd onder Ubuntu 24.04. **Gesimuleerd**: Rspamd (behalve in die test), ClamAV, mlmmj, fetchmail; **SOGo**: echt uitgevoerd op AlmaLinux 9 en Debian 12 (aanmelden, mail, agenda). BIMI: de **keten van het VMC-certificaat wordt niet geverifieerd**; DANE: de DNSSEC-ondertekening wordt niet geverifieerd (DANE heeft alleen zin met DNSSEC). De limiet van PHP-`mail()` **ziet geen** script dat rechtstreeks `sendmail` aanroept of een SMTP-verbinding opent. Met Exim: geen berichttracering en geen mailinglijsten; met SpamAssassin: geen verzendlimiet per mailbox en geen greylisting. Ontvangen DMARC-rapporten worden niet geanalyseerd. De automatische DNS-publicatie veronderstelt dat de zone door het paneel wordt beheerd. Een betrouwbare mailserver veronderstelt een vast publiek IP, een correct reverse DNS en geopende poorten 25 / 465 / 587.

<a id="section-7"></a>

### 7. Databases

- **MariaDB (10.6 → 11.8), MySQL, Percona Server, PostgreSQL (13 → 18), MongoDB, SQLite**: databases, gebruikers en **privileges** (volledig, alleen-lezen, aangepast), **externe toegang toegestaan per IP** (firewallregel, `bind-address`, `pg_hba.conf`; `0.0.0.0/0` geweigerd).
- **Adminer** (MySQL en PostgreSQL) en **phpMyAdmin** (MySQL) installeerbaar in versies naar keuze met gecontroleerde PHP-compatibiliteit, **eenmalige aanmelding (SSO) vanuit het paneel**; **pgAdmin is niet geïntegreerd**.
- **Import / export** (gzip on-the-fly), **geplande dump** (geplande taak), **onderhoud** (controle, reparatie, optimalisatie, analyse), **groottequota** per database (privileges ingetrokken en daarna hersteld, waarschuwing).
- **Keuze van de DBMS-versie** (officiële repositories van MariaDB en PostgreSQL, wijziging van de hoofdversie met **voorafgaande back-up**, geen downgrade); MySQL 8.4 / 9.x (Oracle-repository) en Percona: telkens één engine van de MySQL-familie tegelijk.
- **Extra servers** (Docker), **Redis / Memcached per account** (geïsoleerde instantie, Unix-socket, `maxmemory` van het plan, cgroup-slice van het account).
- **Replicatie (Pro)**: MariaDB / MySQL (GTID) en PostgreSQL (streaming), opdrachtenassistent **en** door het paneel uitgevoerde replicatie, handmatige promotie of **automatische failover** met herschrijven van de host van de databases.
- **Databasewachtwoorden versleuteld in rust** (Fernet, sleutel van het paneel meegenomen in de back-up), lijsten zonder wachtwoord, **expliciete en gelogde onthulling**.

> **Echt / beperkingen**: SQLite: echt. **MariaDB**: een echte instantie dient voor de tests van staging en van de Diagnose, maar de SQL-beheerlaag (gebruikers, privileges, quota) is vooral getest met een **gesimuleerde SQL-uitvoerder**; **PostgreSQL: gesimuleerd**; MongoDB (optionele module `pymongo`): getest met een nepclient en, als het image aanwezig is, een echte `mongod` 7 in Docker. MySQL van Oracle en Percona: pakketten en repositories geverifieerd, werking onder het paneel uitgeprobeerd op privé-instanties (MySQL 8.4 / 9.7 / innovation, Percona 8.0 / 8.4), **installatie via de pakketbeheerder nooit uitgevoerd**. De replicatie is **nooit tussen twee echte servers opgezet**, en de automatische failover is geen consensus. De **root-inloggegevens van de engines worden onversleuteld opgeslagen in `settings.json`** (rechten 0600); `mongodump` toont het wachtwoord als opdrachtargument.

<a id="section-8"></a>

### 8. Bestanden en toegang

- **Bestandsbeheer**: upload, **CodeMirror-editor** met syntaxiskleuring, rechten (`chmod`) en eigenaar (`chown`), zip- / tar-archieven, **zoeken** op naam en in de inhoud, **prullenbak**, **schijf- en inodegebruik per map**, slepen en neerzetten, **rechten en eigenaar met één klik herstellen**.
- **Ingebouwde FTP- / FTPS-server** (meerdere accounts, beperkte map, rechten, quota, toegestane IP's, logboek) of **Pure-FTPd, ProFTPD, vsftpd, alleen SFTP** (accounts van het paneel gesynchroniseerd, omschakelen met terugdraaien).
- **SFTP / SSH in een chroot per gebruiker** (`sshd`-drop-in gevalideerd met `sshd -t` met terugdraaien, bind mounts), **beperkte shell** via jailkit of `rbash`, **SSH-sleutels** (ed25519, ECDSA, RSA ≥ 2048).
- **Webterminal** (bash onder Linux, PowerShell onder Windows; een klant blijft onder de gebruiker van zijn account).
- **Schijf- en inodequota** per account, **WebDAV** met de FTP-accounts.

> **Echt / beperkingen**: FTPS: **echte handshake** met gevalideerd certificaat; terminal: echte bash in PTY; jailkit: echte `jk_init` / `jk_jailuser` en echte opgesloten shell wanneer jailkit is geïnstalleerd; WebDAV: echte `wsgidav` (optionele modules `wsgidav` + `a2wsgi`). Alternatieve FTP-engines: echt uitgevoerd onder Ubuntu 24.04, **RHEL-familie niet beproefd**. Echte `sshd` nooit opnieuw gestart door de tests; `setquota`: zie sectie 1. De Windows-terminal is vereenvoudigd zonder de module `pywinpty`.

<a id="section-9"></a>

### 9. Applicaties en deployment

- **Installatieprogramma met één klik**: catalogus van **<!--c:pub-->1119<!--/c--> CMS'en en applicaties** (zie [CMS](#cms)), waaronder WordPress, Joomla, Drupal, PrestaShop, Nextcloud, Laravel, Symfony, Matomo, Dolibarr, Moodle, phpBB, MediaWiki, Ghost.
- **WP Toolkit**: wp-cli, updates van de core, van plug-ins en van thema's, hardening, klonen, **detectie van kwetsbare installaties** (Wordfence Intelligence-feed), kritieke waarschuwing.
- **Git-deployment**: clone en update (HTTPS met token of SSH met deploy key per site), branch, tag of commit, **ondertekende GitHub- / GitLab-webhooks**, **post-deploymentscripts**, geplande verversing, **atomaire deployment** (`releases/`, `shared/`, link `current`, terugdraaien).
- **Composer, npm, pip** gestart vanuit een site (whitelist `install` / `ci` / `update`, onder de gebruiker van het account).
- **Docker**: containers, images, **netwerken, volumes**, schijfruimte en opruimen, gevalideerde `docker run`, **Docker Compose**-projecten per account met proxysite en weigering van gevaarlijke YAML (privileged, socket, gevoelige mounts).
- **Assistenten** "website", "applicatie-installatie", "Git-deployment", "PHP" (zie [sectie 19](#section-19)).

> **Echt / beperkingen**: Git: echte `git` op een lokale repository (clone, update, ondertekende webhook, atomaire deployment op een echt bestandssysteem); **echte GitHub en GitLab nooit benaderd**. Echte `npm` en `pip` onder de gebruiker van de site; Composer: niet uitgevoerd (geen phar in de testomgeving). Docker: containers, images, netwerken en volumes getest met een mock-uitvoerder en, wanneer een daemon antwoordt, een echte Docker-cyclus. **CMS-installaties: gesimuleerde downloads**, behalve WordPress (echte installatie met wp-cli, Nginx, PHP-FPM en MariaDB) en Matomo (assistent "applicatie"); de andere applicaties van de catalogus zijn niet echt geïnstalleerd.

<a id="section-10"></a>

### 10. Geplande taken

- **Visuele editor** veld voor veld en **ruwe cron-syntaxis** gesynchroniseerd, voorbeeld van de volgende 5 uitvoeringen, snelkoppelingen (`@daily`…), typen: een adres bezoeken, een opdracht uitvoeren, een site of een database back-uppen.
- **Uitvoering onder de gebruiker van het account of van de site, nooit als root** voor een klant: de opdracht wordt **geweigerd** in plaats van als root uitgevoerd; `root` is voorbehouden aan de beheerder, met bevestiging en vermelding in het auditlogboek; cgroup-limieten van het account toegepast.
- **Planner** naar keuze: intern (APScheduler, standaard), **systemd-timers** (`OnCalendar`, `Persistent=true`) of `/etc/cron.d`, met omkeerbaar terugdraaien.
- **E-mailmelding** (nooit / bij fout / altijd), **uitvoeringsgeschiedenis** (status, duur, code, begin van de uitvoer), **door het plan afgedwongen minimale frequentie**, onmiddellijke uitvoering, **assistent** met proefrun.

> **Echt / beperkingen**: de vergelijking met de echte `systemd-analyze calendar` (18 expressies) en `systemd-analyze verify` zijn echt; **een systemd-timer is nooit echt afgegaan**. Met de interne planner **draaien de taken niet wanneer het paneel is gestopt** (inhalen van minder dan 5 minuten bij het herstarten); er is geen import van een bestaande crontab. Onder Windows worden taken van klanten geweigerd.

<a id="section-11"></a>

### 11. Back-ups en herstel

- **Granulariteit**: site, database, map of bestand, mailbox, maildomein, account, **hele server**; back-up op verzoek en **planningen** met **GFS**-retentie (dagelijks, wekelijks, maandelijks).
- **Native engine (zip), inbegrepen in alle edities**: archieven met SHA-256-som en CRC-controle, optionele **AES-256-GCM-versleuteling** (wachtzin, standaard, per bestemming, per planning of per back-up), **incrementele back-ups** (een volledige en daarna incrementele, herstel van de staat van elke back-up, retentie die ketens behoudt). Bestemming: lokale map.
- **Externe bestemmingen (Pro)**: **rsync** (map of SSH, harde links `--link-dest` of versleutelbare archieven), **Borg** (versleuteld, gededupliceerd, lokaal of SSH), **restic** (versleuteld, gededupliceerd: S3 en compatibele, SFTP, Backblaze B2, en via rclone FTP / Google Drive / OneDrive / Dropbox / WebDAV). Geheimen versleuteld in de database, nooit teruggegeven door de API.
- **Profiel "Volledige server (inclusief configuratie)"**: gegenereerde vhosts, PHP-FPM-pools, certificaten en sleutels, DKIM, mail, DNS, FTP, crontabs, firewallregels en gegevens van het paneel; **versleuteld archief verplicht**, **begeleid herstel** op een nieuwe server (simulatie, vervangen bestanden bewaard als `.pre-restore-…`, services herladen). Bevat **noch het systeem, noch de pakketten, noch de bestandseigenaren**.
- **Granulair herstel** (het archief doorbladeren, bestanden kiezen, ter plaatse of in een map) en **self-service door de klant**, met gecontroleerd bereik; **automatische veiligheidsback-ups** vóór een risicovolle bewerking (herstel, verwijdering, installatie, update van een DBMS).
- **Een mislukte database-dump wordt niet genegeerd**: "gedeeltelijke" back-up gemeld (badge, waarschuwing) of geweigerd in **strikte modus**; **integriteitscontrole** (SHA-256, CRC, `restic check`), **herstelproef** (dumps opnieuw geïmporteerd in een tijdelijke database, steekproef van bestanden gecontroleerd met een som) en **wekelijks rapport** (standaard uitgeschakeld), **waarschuwingen bij mislukken**.
- Optionele **snapshots** van Btrfs, ZFS of LVM om het lezen tijdens een back-up te bevriezen.

> **Echt / beperkingen**: native archieven, versleuteling, incrementele ketens, profiel volledige server: echt uitgevoerd; **rsync** (lokale map en SSH via een tijdelijke `sshd`) en **Borg 1.2.8** (lokaal en SSH): echt, **nooit naar een echte externe server**; Borg 2.x niet getest. **restic, S3, Backblaze B2 en rclone: opdrachten gegenereerd en geverifieerd met een mock-uitvoerder, nooit uitgevoerd tegen een echte repository of dienst.** Snapshots ZFS / LVM / Btrfs en herstelproef MySQL / PostgreSQL: gesimuleerde uitvoerder of DBMS; `zfs send` is niet geïmplementeerd. De **bestandsnaam van het versleutelde archief is onversleuteld** (doel en datum); rsync "tree" plaatst **onversleutelde** bestanden; een verloren wachtzin maakt de archieven onleesbaar. De volledige server past de firewall niet automatisch opnieuw toe. Externe back-ups, restic, Borg en rsync vereisen de editie **Pro**; niet te verwarren met de rsync- / lsyncd-synchronisatie van de hoge beschikbaarheid, die geen back-upbestemming is.

<a id="section-12"></a>

### 12. Serverbeveiliging en isolatie

- **Firewall** nftables, firewalld, UFW, CSF of iptables (automatische detectie) **beheerd door ToutPanel of upstream** (cloud-beveiligingsgroep, firewall van de hostingprovider: het paneel raakt dan geen enkele regel aan en toont de **bij de provider te openen poorten**); regels, IP-lijsten, vooraf gedefinieerde services, luisterende poorten en blootstelling, **basisbescherming tegen DDoS** (SYN per IP, verbindingslimiet, detectie van scans), **vergrendelingsbeveiliging van 60 s**: zonder bevestiging wordt de wijziging door de server zelf ongedaan gemaakt.
- **Fail2ban**: jails SSH, Postfix, Dovecot, FTP, paneel en WordPress (`wp-login.php`, `xmlrpc.php`), bans weergegeven, toegevoegd, verwijderd, filtertest.
- **Ingebouwde WAF** (SQL-injecties, XSS, RCE, directory traversal, scanners, bots, snelheid, automatische ban; blokkering per land **Pro**) en **ModSecurity + OWASP CRS** per site, regels per site uitschakelbaar (**Pro**); **ToutWAF**, de WAF / reverse proxy van de ontwikkelaar, aanbevolen engine (**Pro**), lokaal of **extern** op een andere server; **BunkerWeb** en **SafeLine** (Docker) blijven beschikbaar.
- **Antimalware**: ClamAV, Linux Malware Detect, YARA, en **ImunifyAV / Imunify360 als het al is geïnstalleerd** (het paneel installeert het nooit); quarantaine, herstel, geplande scan (Pro). **Rootkitdetectie** (rkhunter, chkrootkit), **integriteit** van systeembestanden (debsums, `rpm -Va`, AIDE) en van bestanden van het paneel.
- **Kwetsbaarheidsscan**: WordPress (Wordfence-feed) en, **buiten WordPress**, de **OSV**-database (Joomla, Drupal, PrestaShop, OpenCart, Laravel, Symfony, TYPO3, Craft CMS, Pimcore, Silverstripe, Grav, Matomo, Django, Flask, Ghost, Strapi…) plus `composer audit`, `npm audit` en `pip-audit` onder de gebruiker van het account.
- **Isolatie van accounts**: een **systeemgebruiker per account**, PHP-FPM-pool per site, **PHP-FPM-service per account in een eigen cgroup-slice** (optie `per-account`, **standaard uitgeschakeld**), **systemd-hardening** (`PrivateTmp`, `ProtectSystem`, `NoNewPrivileges`, systeemaanroepfilter…), **isolatie van het bestandssysteem per account** (bind mounts alleen-lezen, minimale `/etc`, privé `/tmp`, `/proc` en `/run`, bubblewrap voor de shell, de terminal, de taken en de deployments; optie, standaard uitgeschakeld). **Dit is een gedeeltelijk equivalent van CageFS**: de kernel en het netwerk blijven gedeeld (zie de beperkingen).
- **AppArmor** (lokale profielen Nginx, PHP-FPM, BIND) en **SELinux** (contexten en booleans automatisch gedeclareerd op de Red Hat-familie; **gevalideerd in Enforcing op AlmaLinux 9.8 en 10.2**, zie hieronder); **GeoIP-blokkering** van bezoekers (Nginx, **Pro**); **automatische beveiligingsupdates** (`unattended-upgrades`, `dnf-automatic`) en waarschuwing voor openstaande updates.
- **AlmaLinux-laboratorium (SELinux Enforcing)**: AlmaLinux 9.8 en 10.2 met SELinux Enforcing gevalideerd in een echt QEMU-laboratorium (4 oktober 2026: 69/69 en 68/68 controles, 0 AVC-weigeringen, inclusief herstart; zonder KVM, één enkele node, parcours beperkt tot Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld); Rocky Linux, RHEL, Fedora niet uitgevoerd; Apache, OpenLiteSpeed, Exim, ProFTPD, vsftpd, PostgreSQL, multi-server, ToutWAF, Docker en de PHP-FPM-isolatie per account met SELinux niet gedekt. Het laboratorium vond, en liet herstellen, **13 defecten specifiek voor de RHEL-familie**, waaronder: de context van het DH-bestand van Nginx (Nginx werd niet meer herladen zodra een certificaat was geplaatst); `/var/vmail`, aangemaakt na de declaratie van de context zonder `restorecon` (Dovecot kon niet schrijven, mail bleef in de wachtrij); de logboeken van het paneel onleesbaar voor fail2ban (de service startte niet meer na een herstart van de machine); `semanage` dat `/run/toutpanel-fpm` weigerde (equivalentie `/run` = `/var/run`); een declaratie van de contexten per patroon in plaats van **één enkele `semanage import`-transactie** (vijf minuten in emulatie); Dovecot en OpenDKIM niet geactiveerd bij het opstarten; rspamd ontbrak in AlmaLinux en EPEL (repository `rspamd.com` toegevoegd); Postfix zonder Berkeley DB op AlmaLinux 10 (`lmdb`-tabellen in plaats van `hash`); `firewalld` ontbrak in cloud-images (geïnstalleerd met `--firewall on`). Detail: sectie SELinux van de pagina [Installatie onder Linux](https://toutpanel.com/docs/installation/linux/#selinux-alma-rocky-rhel-fedora) van de documentatie.
- **Verzegeld auditlogboek** (geketende HMAC, dagelijkse ankers, ondertekende export) van alle acties: wie, wat, wanneer, vanaf welk IP-adres; kaart "Aanbevelingen" op de pagina Beveiliging.

> **Echt / beperkingen**: regels en anti-DDoS-script gevalideerd met `nft -c`, firewall getest met echte nftables en iptables in een **privé-netwerknaamruimte**; echte `apparmor_parser`; **isolatie** getest met echte processen onder voor de test aangemaakte systeemgebruikers, een echte PHP-FPM en een gegenereerde unit gestart door een **echte systemd** (in een naamruimte); `disable_functions` / `open_basedir` geverifieerd met een echte PHP-FPM; WAF: echte configuratietest (`nginx -t`, normaal verzoek 200, vier nepaanvallen geblokkeerd met 403). **Gesimuleerd**: Fail2ban, firewalld, CSF, ClamAV, rkhunter, automatische updates, ImunifyAV (gesimuleerde CLI), SELinux-opdrachten van de unittests (mock-uitvoerder; ze worden alleen in het AlmaLinux-laboratorium hierboven echt uitgevoerd). **Niet getest**: **SELinux in enforcing-modus met de isolatie en de PHP-FPM-isolatie per account**, Rocky Linux, RHEL en Fedora, **echte cgroups v2 met toegepaste limieten**, een hele server onder echte systemd, ToutWAF (console, extern), BunkerWeb en SafeLine. **Grenzen van de isolatie**: gedeelde kernel (een kernelkwetsbaarheid omzeilt alles), netwerk niet per account gefilterd, `open_basedir` beperkt de door PHP gestarte opdrachten niet, databases bereikbaar met de inloggegevens van de site; geen service per account en geen isolatie onder Windows en OpenLiteSpeed. De **ingebouwde WAF analyseert de body van POST-verzoeken niet**; GeoIP-blokkering vereist de module `geoip2` en een MaxMind-database, en werkt alleen op HTTP-niveau. ModSecurity wordt onder OpenLiteSpeed niet toegepast. De OSV-scans hangen af van toegang tot `api.osv.dev` (uitschakelbaar).

<a id="section-13"></a>

### 13. Monitoring en waarschuwingen

- **Aanpasbaar dashboard**: **23 widgets** (CPU, RAM, schijven, I/O, load, netwerk, services, quota, memo, back-ups, tickets…), indeling opgeslagen per gebruiker; **historische monitoring** van de server (meting elke 60 s, 7 dagen) en **per account** (CPU, geheugen, processen), **geschiedenis per node** van het park, verbruikende processen gegroepeerd per account.
- **Status van de services** met **automatische herstart** bij een crash (beveiliging tegen lussen, opzettelijke stops gerespecteerd), start bij het opstarten.
- **Uptime**: HTTP(S)-probes met verwachte code en **trefwoord**, statistieken 24 u / 30 d, incidenten, waarschuwing en daarna herstel; 3 probes in de Persoonlijke editie.
- **Waarschuwingen**: schijf vol, quota bereikt, service gestopt, certificaat dat verloopt, **IP op blacklist**, back-up mislukt, deployment mislukt, ongebruikelijke aanmelding, failover van hoge beschikbaarheid, geblokkeerde PHP-verzendingen…; **kanalen**: e-mail, **sms** (Twilio, OVHcloud, Brevo), **Telegram** (officiële of zelfgehoste Bot API), webhooks **Slack, Discord, Microsoft Teams** of generiek JSON met gebeurtenisfilter; kopie van de waarschuwingen aan de accounthouder.
- **Analytics**: bezoekersstatistieken van sites (bezoekers online, herkomst, publiek, wereldkaart, pagina's, gebeurtenissen, doelen, trechters, technische rapporten), standaard zonder cookies en zonder IP-adres te bewaren; bronnen: toegangslogboeken en JavaScript-tracker; DB-IP-geolocatie; exports, e-mailrapporten, waarschuwingen, delen (**nieuw in 0.5**, zie [Nieuw in 0.5](#nieuw-in-05)).
- **Logviewer** (paneel, sites, webservers, MySQL, systeem, mail, Let's Encrypt, `journalctl -u`), live volgen en zoeken.
- **Prometheus-export** `/metrics` (**Pro**), downloadbaar **Grafana-dashboard** en **Zabbix-sjabloon** (6.0 en 7.0, YAML of JSON), `UserParameter`-bestand.

> **Echt / beperkingen**: het verzenden van e-mail (SMTP, STARTTLS, authenticatie) is getest tegen een **echte lokale SMTP-server**; Telegram, Slack, Discord, sms: **gesimuleerd HTTP-endpoint**, geen enkel echt bericht verzonden. Het **Zabbix-sjabloon is niet in een echte Zabbix geïmporteerd**; het Grafana-dashboard is niet in een echte Grafana geïmporteerd. Waarschuwingen worden alleen verzonden als ten minste één kanaal is geconfigureerd. Uptime: alleen HTTP (geen TCP- of ping-probe). De lijst van bewaakte services is vast.

<a id="section-14"></a>

### 14. Serverbeheer

- **Services**: starten, stoppen, herstarten, herladen, activeren bij het opstarten; **systeemupdates** (apt, dnf / yum, pacman, apk, zypper: beveiliging, automatisch, herstart vereist, geschiedenis); **update van het paneel** per kanaal stabiel / dev / aangepast met voorafgaande back-up, gezondheidscontrole en **automatisch terugdraaien**.
- **IP-adressen**: inventaris IPv4 / IPv6, blijvende extra IP's (netplan, NetworkManager, ifupdown), dedicated IP's per site of per account, gedeelde IP's; **hostnaam, NTP, tijdzone, swap**.
- **Keuze en omschakeling van componenten**: webserver (Nginx, Apache, beide, Caddy, OpenLiteSpeed, LiteSpeed Enterprise), PHP-versie, DBMS-versie, DNS-, mail- en FTP-engines, versnellers: allemaal met terugdraaien.
- **Taakwachtrij** van het paneel (prioriteit, gelijktijdigheid, annuleren, opnieuw starten, opschonen), **automatische reparatie** (ongeldige vhosts en PHP-FPM-pools, ontbrekende sockets, gestopte services, verlopen certificaten, hoofdmappen met root als eigenaar; beveiliging van 3 pogingen per uur), **Diagnose** (zie [sectie 19](#section-19)).
- **Multi-server (Pro)**: een **hoofdpaneel (master)** stuurt aparte web-, mail-, DNS- en database-**nodes** aan (inschrijving via token, vastgepind certificaat, spiegelaccounts, per rol gerouteerde resources, doorgegeven bewerkingen).

> **Echt / beperkingen**: het omschakelen Nginx / Apache / "beide" start en stopt de services echt in de volgorde die de poorten vrijgeeft, maar is alleen getest met een mock-uitvoerder en de echte syntaxis van de vhosts; de updates van het systeem en van het paneel zijn getest met `apt` in leesmodus, gesimuleerde git / pip, **geen enkele echte update vanuit de publieke repository**; de netwerkopdrachten (`ip addr add`) zijn niet uitgevoerd. Multi-server is getest met **gesimuleerde nodes in hetzelfde proces**, **nooit tussen twee echte machines**. Het opnieuw starten van een taak bestaat alleen in het geheugen (verloren bij een herstart van het paneel). De automatische reparatie dekt de mail-, DNS- en databaseconfiguraties niet.

<a id="section-15"></a>

### 15. Hoge beschikbaarheid en schaalbaarheid *(Pro)*

> **Bèta**: hoge beschikbaarheid en multi-server zijn alleen in een simulator beproefd (nodes, VRRP, NFS, GlusterFS en replicatie gesimuleerd); er is geen failover tussen twee echte machines geprobeerd. Het is geen beschikbaarheidsgarantie voor productie.

- **Load balancing** tussen webnodes: webgroepen (site aangemaakt op elk lid, frontend als proxysite, gewichten, standby, gezondheidscontrole en waarschuwing).
- **Zwevend IP keepalived / VRRP**: instanties, prioriteiten, `track_script`, virtueel adres, bewaking van de houder en waarschuwing bij failover.
- **Gedeelde opslag**: door het paneel aangemaakte **NFS**-export, client-assistent NFS / **GlusterFS** (gerepliceerd volume, verplichte bevestiging), **CephFS** (alleen mounten); periodieke rsync- of realtime lsyncd-**bestandssynchronisatie**.
- **Databasereplicatie** MariaDB / PostgreSQL met automatische failover; automatische **secundaire DNS** en **secundaire MX**; **gerepliceerde mail** (Dovecot-replicatie).
- **Live accountmigratie** tussen servers (TTL verlaagd, kopie, onderhoud, hersynchronisatie, DNS-omschakeling, relay van de oude site).

> **Echt / beperkingen**: alleen `keepalived -t`, `exportfs`, `doveconf -n`, `nginx -t` en `apache2 -t` worden echt uitgevoerd; **nodes, NFS, GlusterFS, VRRP, Dovecot-replicatie, databasereplicatie: gesimuleerd, nooit getest tussen twee echte machines**. De webgroep heeft een **enkele frontend** (zonder keepalived een single point of failure); het hoofdpaneel (master) blijft **enkelvoudig**; het paneel beheert het **mounten** van Ceph maar maakt geen Ceph-cluster aan; de automatische databasefailover is geen consensus (geef de voorkeur aan Patroni of MaxScale bij hoge eisen); de live migratie kopieert via archieven (geen differentiële rsync) en betreft alleen sites, databases en zones.

<a id="section-16"></a>

### 16. Migratie *(import: Pro; export vrij)*

- **Importers**: **cPanel**, **Plesk**, **DirectAdmin**, **ISPConfig** (SQL-dump `dbispconfig`, archief of **directe SSH-verbinding**, voorbeeld met groottes, filter per klant), **shared hosting** (FTP / FTPS / SFTP en externe `mysqldump`), **IMAP-mailboxen** (imapsync of ingebouwde terugval); voorafgaande inspectie, JSON- en **CSV**-rapport met fouten en incompatibiliteiten, veilige extractie van archieven (anti zip-slip, decompressiebommen).
- **Accountoverdracht tussen servers van hetzelfde paneel**: sites, databases, DNS-zones, **maildomeinen** (mailboxen, DKIM-sleutels, berichten), FTP-accounts, geplande taken, certificaten, siteinstellingen, plan en limieten; geschatte grootte, **proefrun**, **hervatten** na mislukking, **SHA-256-integriteitscontrole**, optie om DNS-records bij te werken.

> **Echt / beperkingen**: ISPConfig: getest op een realistische dump en met een echte lokale `sshd`; **cPanel, Plesk en DirectAdmin: getest op nagemaakte archieven** met de volledige structuur, **niet op echte back-ups**; shared hosting en IMAP: **gesimuleerd**; overdracht tussen servers: **nooit getest op twee fysieke servers**. De berichten gaan via een HTTPS-archief (geen rsync / SSH tussen nodes), geïmporteerde FTP-wachtwoorden worden opnieuw gegenereerd en geïmporteerde cron-taken uitgeschakeld, PHP-extensies en "one-click"-applicaties worden niet overgenomen, fetchmail wordt niet gemigreerd, PostgreSQL-databases in het `pg_dump -Ft`-formaat van cPanel worden handmatig overgenomen. Let's Encrypt-certificaten worden gekopieerd als handmatige certificaten: geef ze opnieuw uit na het omschakelen van de DNS.

<a id="section-17"></a>

### 17. API en automatisering

- **REST-API** die de interface dekt (1269 OpenAPI-operaties gemeten op deze versie): **de hele interface steunt erop**; **tokens met scope** (scopes) en **beperking per IP-adres**; **OpenAPI- / Swagger**-documentatie (`/api/docs`, `/api/redoc`, voorbehouden aan de beheerder).
- **Beheer-CLI** `toutpanel`: levenscyclus van het paneel (poort, ingang, wachtwoord, update, licentie, node) en scriptbare bedrijfsopdrachten met `--json` (`site`, `account`, `db`, `mail`, `dns`, `backup`, `cron`, `ftp`, `task`, `stack`, `firewall`, `waf`, `runtimes`, `diag`, `isolation`, `caddy`, `litespeed`…). De CLI dekt niet alles wat de API doet.
- **Ondertekende uitgaande webhooks** (HMAC, nieuwe pogingen, quota) en **gebeurtenissen** (aanmaken of verwijderen van account, site, domein, database, zone, factuur…); **scripts vóór / na acties** (een mislukkend pre-script blokkeert de actie).
- **Ansible, Terraform, OpenTofu, Pulumi, Helm**: infrastructuurmodules van de **Marketplace** (*bèta*: getest tegen een echt demopaneel, niet tegen een productie-infrastructuur); geen eigen Terraform-provider (de generieke REST- of `http`-provider wordt gebruikt).

> **Echt / beperkingen**: enkele routes nemen de aanmaakvelden niet over bij wijzigen. De API-referentie is in het Frans.

<a id="section-18"></a>

### 18. Commercieel, facturatie en doorverkoop *(Pro)*

> **Bèta**: betalingen via Stripe en PayPal (nooit tegen de echte diensten geprobeerd, geen echte betaling) en de modules WHMCS, Blesta en HostBill (simulator of nepklassen, nooit in de echte software). De native facturatie (facturen, btw, herinneringen) is getest.

- **Native facturatie**: plannen, facturen (btw, pro rata, nummering, herinneringen, PDF), betalingen via **Stripe, PayPal, overschrijving**, onbetaalde facturen en **automatische opschorting**, **gebruiksrapporten** en verbruiksgebaseerde facturatie (CSV, overschrijdingsregels op de factuur).
- **Automatische provisioning bij bestelling** (`POST /api/billing/provision` en ondertekende bestelwebhook): account, site, DNS-zone, maildomein en database in één bewerking; rechtstreekse aanmelding (SSO) vanuit het klantenportaal.
- **Integraties**: modules WHMCS, Blesta, HostBill, FOSSBilling, WooCommerce, PrestaShop, Easy Digital Downloads… van de **Marketplace** (zie hieronder).
- **White label** voor resellers: naam, logo (via adres of letter, **geen bestandsupload**), kleuren, voettekst, support, **aangepast domein van het paneel** met Let's Encrypt; aanpasbare **transactionele e-mails** (globale sjablonen van de beheerder); **supporttickets** (bijlagen, interne notities, SLA, resellerbereik); **mededelingen** gericht op rol, plan of account.

> **Echt / beperkingen**: de native facturatie is getest (pro rata, btw, nummering, herinneringen, documenten). **Stripe en PayPal zijn getest met gesimuleerde transporten, nooit tegen de echte diensten**. **WHMCS: module getest tegen een WHMCS-simulator geschreven op basis van de documentatie, nooit in een echte WHMCS**; **Blesta en HostBill: modules alleen getest met nepklassen (bèta), nooit in de echte producten**; ClientExec: alleen structureel. **FOSSBilling, WooCommerce, PrestaShop 8.1.7 en Easy Digital Downloads 3.7.1: modules geïnstalleerd en uitgevoerd in het echte platform.** De **200 betalingsgateways van de Marketplace zijn "gegenereerd"** op basis van de publieke documentatie van elke leverancier: **nooit getest tegen de echte diensten**. De uitgifte van het certificaat van een aangepast domein wordt door de tests niet uitgeoefend; e-mailsjablonen zijn niet per reseller aanpasbaar.

<a id="section-19"></a>

### 19. Gebruikerservaring

- **Responsieve interface** bruikbaar op mobiel (inklapbaar menu, aanraakdoelen); **donkere modus** (licht, donker of systeem); **13 thema's** en vrije accentkleur ([Thema's](#themas)).
- **Meertalig**: **interface in 10 talen** (français, English, español, Deutsch, italiano, português, Nederlands, русский, 中文, العربية met schrift van rechts naar links; 8.039 interfaceteksten); **door de server teruggegeven berichten vertaald** in alle 10 talen (5.649 berichtsjablonen, voor 100 % vertaald in de 9 andere talen volgens de controletool) evenals de **catalogus van de Diagnose**; installatieprogramma's in 10 talen; **documentatie** vertaald voor 78 % van de pagina's (75 van de 96) in elk van de 9 andere talen dan het Frans, Engels inbegrepen.
- **Globaal zoeken** `Ctrl+K` (sites, domeinen, zones, maildomeinen, mailboxen, aliassen, databases, FTP, accounts, taken, back-ups, applicaties) gefilterd op uw rechten; **contextuele hulp** op elke pagina.
- **16 configuratieassistenten** stap voor stap, voor niet-experts: website (domein + SSL + DNS + database + FTP + back-up in één stap), database, FTP-account, gebruiker / klant, e-mail, automatische back-up, geplande taak, Git-deployment, applicatie-installatie, PHP, beveiligingshardening, waarschuwingen, bescherming (WAF), HTTPS, DNS-zone, firewall. Elke assistent legt uit, valideert live, toont **"Dit gaat er gebeurd worden"**, past toe met **terugdraaien** bij mislukken, **test daarna echt** (verbinding, aflevering van een bericht, certificaat, nepaanvallen…) en stelt een automatische reparatie voor.
- **Diagnose** (Systeem › Diagnose): **844 controles** in **15 categorieën** (netwerk, DNS, web, systeem, paneel, mail, back-ups, databases, beveiliging, FTP / SFTP, Docker, geplande taken, applicaties, prestaties, diensten van derden), **90 automatische reparaties** met voorbeeldweergave en bevestiging, **7 profielen** ("Mijn site wordt niet weergegeven", "Mijn e-mails komen niet aan", "De server is traag"…), geschiedenis met vergelijking, export in JSON / CSV / Markdown / HTML; **planning met waarschuwing: Pro**.
- **Hulpmiddelen**: DNS-controle, HTTP-test en headers, SSL-certificaat, ping, traceroute, poorttest, SMTP-test, WHOIS.
- **Toegankelijkheid**: volledig toetsenbord, link naar de inhoud, modale vensters met focusval, ARIA-rollen, aankondigingen voor schermlezers, hoog contrast, `prefers-reduced-motion`. De interface **streeft naar** niveau AA van WCAG 2.1.

> **Echt / beperkingen**: **de WCAG AA-conformiteit is niet aangetoond**: er is geen volledige audit (axe, Lighthouse, schermlezer) uitgevoerd; de tests controleren de aanwezigheid van de attributen in de bronnen en het contrast van de badges. De assistenten worden waar mogelijk met echte diensten getest (echte Postfix / Dovecot in een privéstack, echte `named-checkzone` en `dig`, echte nftables in een privénaamruimte, echt normaal verzoek en nepaanvallen tegen een WAF, echte `git` op een lokale repository); **gesimuleerd**: echte Fail2ban en firewall, automatische updates, installatie van PHP-extensies met `apt`, GitHub, Let's Encrypt-certificaat (lokale test-CA); SFTP / S3 van een back-upassistent niet van begin tot eind getest. De knop "Assistent" verschijnt niet in de koptekst van de pagina Sites (die een eigen aanmaakassistent heeft) noch in die van de Store; de assistenten voor waarschuwingen, beveiliging, WAF en firewall zijn voorbehouden aan de beheerder; de SMTP-test, ping en traceroute van de Diagnose worden weinig door de tests uitgeoefend; enkele dynamisch samengestelde berichten blijven in het Frans; een deel van de Diagnose is getest met gesimuleerde fail2ban, firewall, `apt`, PostgreSQL, MongoDB en systemd.

<a id="section-20"></a>

### 20. Compliance en governance

- **AVG**: **export van de gegevens van een klant** (dossier, sites, database-dumps, Maildir, DNS-zones) als archief, **volledige verwijdering** (opschonen en anonimiseren van facturen, auditlogboeken en aanmeldingen), verwijderverzoek door de klant, **register van verwerkingen** (JSON of Markdown).
- Configureerbare **retentie en rotatie van logboeken** (audit, aanmeldingen, taken, uptime, monitoring, antimalware, webhooks, exports, sitelogboeken, logboek van het paneel).
- **Verzegeld auditlogboek** (geketende HMAC) exporteerbaar en verifieerbaar, met dagelijkse **externe verankering** (append-only-bestand, syslog, webhook: **Pro**); **traceerbaarheid van de toegang van de hostingprovider** tot de gegevens van klanten (gevoelige leesacties gelogd, e-mail aan de klant).
- **Afdwingbaar wachtwoord- en 2FA-beleid**: complexiteitsregels, geschiedenis, verloop; 2FA verplicht per rol of per plan.

> **Echt / beperkingen**: de standaardretentie is **90 dagen** voor audit en aanmeldlogboek: verhoog ze zelf als u 12 maanden moet bewaren; ze dekt alleen de logboeken van het paneel (niet de systeemlogboeken FTP / SSH / mail buiten de logrotate van de sites). **"Gelokaliseerde gegevenshosting": geen technische functie**: het veld "gegevensregio" is een informatieve tekst die in het register wordt overgenomen; het paneel is zelfgehost, dus uw gegevens blijven op uw server, maar niets legt bijvoorbeeld de regio van een externe back-upbestemming vast. "**Onvervalsbaar**" is alleen waar met een externe verankering: een lokale systeembeheerder zou de keten en de lokale ankers kunnen herschrijven. Er is geen instelling "2FA verplicht voor iedereen" met één klik (vink de betrokken rollen aan).

---

### Voorbij de 20 secties

#### Softwarestack, installatieprogramma en configuratieassistent

- **Stack-samensteller**: startprofielen (enkele site, meerdere sites, hostingprovider, hoge prestaties, applicatie, alleen mail, alleen DNS, node, LAMP…) aangepast aan het gedetecteerde geheugen, keuze van webserver, PHP, databases, FTP, mail, DNS, beveiliging, runtimes en tools; **architectuurschema** bij elke keuze bijgewerkt (export SVG / PNG), geheugen en schijfruimte geschat, automatische instellingen evenredig aan het RAM.
- **Dezelfde engines, drie ingangen**: de **configuratieassistent** (9 stappen), de pagina **Instellingen › Softwarestack** (werkelijke status, toevoegen, versie wijzigen) en `toutpanel stack plan | apply` (opdrachtregel en automatisering). **Hervatbare en idempotente** installatie: een mislukte stap wordt nooit als geslaagd geteld; componenten "binnenkort" zijn zichtbaar maar worden geweigerd, zonder simulatie.
- **Versnellers** (eigen pagina): OPcache, JIT, APCu, Redis / Valkey, Memcached, FastCGI-cache, Brotli; **Varnish**, **Zstandard**, **HTTP/3** met werkelijke status, geheugen, instellingen, "Cache legen" en getoonde beperkingen.
- **Compatibiliteit van distributies** met ondersteuningsniveaus (`toutpanel compat`); **meertalig installatieprogramma** `install.sh` / `install.ps1`.

#### CMS

- **CMS-pagina**: catalogus van **<!--c:pub-->1119<!--/c--> CMS'en en webapplicaties**, waarvan **<!--c:pub_verified-->1119<!--/c--> geverifieerd** (bron van de versies bevraagd, downloadURL gecontroleerd): **<!--c:pub_free-->1118<!--/c--> gratis** en **<!--c:pub_paid-->1<!--/c--> commercieel**; zoeken, filters per categorie, type (PHP, Node.js, Python, Go, Java, .NET, statisch) en distributie, label "gereed" of "ontbrekende vereisten".
- **Keuze van de versie**: standaard de laatste stabiele, alle gepubliceerde versies (pre-releases op verzoek); fiche met geverifieerde vereisten, bestaande of nieuwe site, submap, automatisch aangemaakte database, beheerdersaccount en taal, live opvolging.
- **Gecentraliseerde installaties**: detectie op alle sites (ook buiten het paneel), geïnstalleerde versie en laatste versie, banner met updates; **back-up**, **update** met voorafgaande back-up en terugdraaien, **Alles bijwerken**, **klonen**, opnieuw installeren, verwijderen, logboek, automatische minor-updates per installatie.
- **Commerciële software**: fiche met uitgever, richtprijs en aankoopinks; installatie vanuit het **door de uitgever geleverde pakket** (upload, pad of privé-URL) en zijn licentiesleutel.
- **Lokaal opzoeken van versies**: het paneel bevraagt zelf de officiële bronnen (wordpress.org, GitHub, Packagist, npm, PyPI, sites van de uitgevers), cache van 6 u, **twee keer per dag** (05:23 en 17:23, instelbaar); waarschuwing via de meldingskanalen.

#### WAF, Store, Marketplace en personalisatie

- **WAF**: zie [sectie 12](#section-12). Engine **ToutWAF** installeerbaar vanuit het paneel met het officiële installatieprogramma (kanaal stabiel of dev, console op `:9443`, synchronisatie van de sites, update met terugdraaien) of met `toutpanel waf install toutwaf`; **externe ToutWAF**: het paneel verbindt zich met een ToutWAF op een andere server (sites aangemeld via de REST-API, certificaat van de console vastgepind met vingerafdruk, versleuteld token, 80 / 443 beperkt tot alleen ToutWAF).
- **Store** gekoppeld aan de catalogus van toutpanel.com: applicaties, serversoftware (apt, dnf, pacman, apk, zypper, winget), **modules** (gevalideerd manifest, SHA-256 verplicht, hot loading), thema's; upload van een lokale zip, offlinemodus.
- **Marketplace van integraties**: **2391 modules** (800 oorspronkelijke modules en 1591 uit officiële specificaties gegenereerde API-connectors), verdeeld over families (betalingsgateways, CI/CD, monitoring, Docker Compose-sjablonen, thema's, meldingen, back-up, infrastructure as code, SSO, automatisering, DNS / CDN, CMS-extensies, facturatie / provisioning, registrars, API-clients…). **Volwassenheid en validatieniveau getoond op elke fiche**: **1770 „Stabiel”**, waarvan **63 „echt”** (thema's uitgevoerd in een echt ToutPanel-paneel), **96 „officieel”** (uitgevoerd tegen de officiële software, image of emulator van de leverancier, bijvoorbeeld Grafana, Keycloak, WordPress of `stripe-mock`) en **1611 „contract”** (uitgevoerd tegen een nepserver gegenereerd uit de officiële OpenAPI-specificatie van de leverancier, **geen echt account**); **621** zijn niet gepromoveerd (bèta, of gegenereerd op basis van de publieke documentatie van de leverancier en **nooit met de echte dienst uitgeprobeerd**). Cijfers van 1 november 2026 (`scripts/lab/reports/stabilite-marketplace-2026-11-01.md`).
- **Aanpassing**: 13 thema's, vrije accentkleur, dichtheid, logo, CSS, menulinks, Jinja-sjablonen van de vhosts en van de e-mails, exporteerbaar thema.

## Stand van het bewijs op 14 november 2026

Deze sectie vat samen, op basis van de herhaalbare rapporten in `scripts/lab/reports/` en de tests in `tests/`, wat **echt is uitgevoerd** en wat niet. Ze **gaat voor** op de oudere tabellen verderop („Wat echt getest, gesimuleerd of niet getest is”, „Bekende beperkingen”), waarvan meerdere regels uit oktober dateren en niet allemaal actueel zijn. „Beproefd” betekent: uitgevoerd met de echte software of de officiële testserver van de dienst; „emulator”: een door een derde geschreven compatibele dienst; „niet beproefd”: nooit uitgevoerd. Het paneel toont „Validatie bezig” voor alles wat niet van begin tot eind is herhaald.

| Gebied | Echt beproefd | Beperkingen, niet beproefd |
|---|---|---|
| **Linux: installatie** | Volledig traject (minimale installer, paneel, stack Nginx + PHP + MariaDB, site met database, zelfondertekend SSL, systeemupdate, herstart, verwijdering) in een QEMU-virtuele machine onder **26 versies**: Ubuntu 22.04, 24.04, 26.04; Debian 11, 12, 13; AlmaLinux en Rocky Linux 8, 9, 10; CentOS Stream 9, 10; Fedora 43, 44; openSUSE Leap 15.6, 16.0, Tumbleweed; Alpine 3.20 tot 3.24; Arch Linux; Amazon Linux 2023 (ToutPanel 0.7.5, 25 oktober tot 1 november 2026) | RHEL niet rechtstreeks getest (dezelfde pakketten als AlmaLinux en Rocky); niet herhaald met 0.7.11; `aarch64` nooit getest; QEMU zonder hardwareversnelling: geen prestatiemeting |
| **Windows** | Windows (runs in virtuele machines, exacte versies onder „Geteste systemen”): installatie met `-Stack` (Nginx, PHP 8.5, MariaDB), PHP-site met database, zelfondertekend SSL, back-up en herstel, herstart, verwijdering, herinstallatie en update tussen versies | elk systeem dat onder „Geteste systemen” niet als „gevalideerd” staat, is niet getest; opties `-Waf*` niet getest; een eenmaal onder Windows Server 2022 waargenomen stop van Nginx na een herstart is niet gereproduceerd |
| **Webservers** | Nginx, Apache 2.4 (PHP-FPM, TLS, omleidingen), OpenLiteSpeed, Caddy 2.11, LiteSpeed Enterprise 6.3.7 (officiële proefperiode van 15 dagen, met WordPress), Varnish en HTTP/3 met echte servers onder Ubuntu 24.04, Debian 12 en AlmaLinux 9; OpenLiteSpeed 1.9.4: native ModSecurity-module (OWASP CRS 4.30.0) en Adminer / phpMyAdmin via de eigen lokale luisteraar; HTTP/3: nginx.org 1.31.8 en Caddy 2.11 met een echte QUIC-client (aioquic), en een overzicht van de compilatieopties van de Nginx van zes distributies | Gratis (Starter) en betaalde LiteSpeed-licenties niet getest; Caddy zonder echte ACME-uitgifte; Apache + mod_php alleen getest op AlmaLinux 10; HTTP/3 van OpenLiteSpeed en LiteSpeed niet getest met een QUIC-client; Apache heeft geen stabiele HTTP/3-module |
| **VPN** | WireGuard, OpenVPN, IPsec / IKEv2, L2TP / IPsec en SSTP (SoftEther) in een Debian 12-virtuele machine met volledige kernel, met Linux-clients: tunnel, verkeer, ingetrokken peer geweigerd; kill-switch gecontroleerd met WireGuard, OpenVPN en IPsec / IKEv2; AlmaLinux 9 (container): WireGuard, OpenVPN en strongSwan door het paneel geïnstalleerd, OpenVPN met tunnel, verkeer, intrekking en kill-switch, strongSwan IKEv2 actief; SSTP: `sstp-client` gebouwd uit de officiële broncode (gebrek gevonden en verholpen) | Geen echt apparaat (iOS, Android, Windows, macOS); andere distributies niet getest; kill-switch niet gecontroleerd met L2TP en SSTP; WireGuard-, IPsec-, L2TP- en SSTP-tunnels onmogelijk op de kernel van de AlmaLinux 9-testhost (geen WireGuard, geen XFRM, geen PPP) |
| **Ingebouwde WAF** | Officiële OWASP CRS 4.30.0-suite op een echte nginx (en Apache + mod_security2), „controle”-helft van 1.822 aanvallen die bij het schrijven van de regels nooit is bekeken: niveau 1, 79,7 % geblokkeerd (nginx) en 80,6 % (Apache) met 1,7 % onterechte weigeringen op 515 legitieme verzoeken; niveau 2, 86,1 % en 86,3 % met 4,3 % onterechte weigeringen | SQL-detectie (67 % op niveau 1) ver onder ModSecurity + CRS; zonder ModSecurity-connector wordt de body van verzoeken niet geanalyseerd (18,7 % van de suite); legitieme verzoeken door ons geschreven, nooit gemeten bij een echte hoster; OpenLiteSpeed en LiteSpeed niet gemeten |
| **ToutWAF, BunkerWeb, SafeLine** | ToutWAF 0.3.1 en 0.4.3-dev (publieke installer): applicatie aangemaakt, beleid gepubliceerd, aanval geblokkeerd, site verwijderd; BunkerWeb 1.6.5 en SafeLine 9.4.3 (officiële images onder Docker): site gesynchroniseerd, aanvallen geblokkeerd, gezond verzoek bediend. Blokkering gemeten op de OWASP CRS-suite: ToutWAF 23 %, BunkerWeb 73 % (een kwart van de suite), SafeLine 11 % (gebalanceerd niveau) | Deze percentages zijn geen garanties (SafeLine werkt niet met signaturen); installatie van ToutWAF door het paneel onder Debian 12: proef in een virtuele machine met een gesimuleerde Pro-licentie, sindsdien niet herhaald |
| **Gemeenschappelijke licentie ToutPanel + ToutWAF** | Code van de licentiesite op een wegwerpdatabase en een echte ToutWAF 0.4.3-dev: gratis Free+-sleutel geactiveerd, plan door beide producten herkend, één enkel activeringsaccount | Productie-licentieserver, echte sleutel, betaalde pakketten: niet getest |
| **Certificaten** | Pebble (HTTP-01, DNS-01 met BIND, EAB, vernieuwing, intrekking); echte Let's Encrypt (staging) tot aan de validatie (account, bestelling, uitdaging geweigerd omdat de naam niet van ons is); echte ZeroSSL: EAB-gegevens zonder account verkregen, ACME-account aangemaakt en bestelling geopend bij ZeroSSL | Geen volledige uitgifte bij een openbare autoriteit (een bereikbare openbare naam is nodig); ZeroSSL laat de uitdaging voor een onbereikbare naam eindeloos in behandeling: het paneel begrenst het wachten nu op 15 minuten en legt het uit; Buypass verwijderd, de dienst is stopgezet |
| **DNS** | Echte BIND, PowerDNS en Knot; PowerDNS-API tegen een echte PowerDNS; cluster van 2 tot 4 servers (TSIG, DNSSEC) met echte daemons in netwerknaamruimten, daarna op een Debian 12-virtuele machine | Route 53: emulator (moto); Cloudflare en OVH: officiële schema's van hun API's, geen echt account; nooit op afzonderlijke fysieke machines |
| **Mail** | Postfix + Dovecot + OpenDKIM, Exim + Dovecot, Rspamd, ClamAV (EICAR-bestand), Roundcube, SOGo en Stalwart met echt verzenden en IMAP-lezen; webmail: update van een Roundcube 1.6 met zijn gegevens (geen rij verloren) onder Apache, Ubuntu 24.04 en AlmaLinux 9 (elk 37 controles); Mox, Mailu, Modoboa en iRedMail door het paneel geïnstalleerd en omgeschakeld met echte daemons (elk 52 tot 76 geslaagde controles) | Stalwart alleen onder Debian 12 herhaald; een betrouwbare mailserver vereist een publiek IP, reverse DNS en open poorten (hier niet controleerbaar); mailcow: test niet afgerond (schijf- en kernelgrenzen van de testmachine), blijft „in validatie”; elke mailengine is op slechts één systeem getest (Debian 12 of Ubuntu 24.04), zonder echte externe server |
| **Databases** | Echte MariaDB, MySQL, Percona Server en PostgreSQL; replicatie van MariaDB en PostgreSQL en Galera-cluster tussen echte instanties in netwerknaamruimten | Nooit tussen twee fysieke machines; replicatie van Oracle MySQL en Percona niet ondersteund |
| **Back-ups** | restic naar map, REST, SFTP, WebDAV, SMB en S3 (officiële MinIO), rclone (S3, SFTP, WebDAV), Borg 1.2.8 en rsync via een echte `sshd`, ToutPanel Backup (Debian 12-virtuele machine); ToutPanel Backup: installatie via SSH (Debian 12 en AlmaLinux 10: elk 71 van 71 controles, systemd-container) en herstel vanuit het paneel (site, database, gekozen items, nieuw paneel) met de echte server, rest-server, restic en MariaDB; mail ter plaatse met een echte Dovecot en een echte Postfix, echte PostgreSQL en SQLite | Geen echt Amazon S3- of Backblaze B2-account (B2: S3-API tegen een emulator); rsync en Borg nooit naar een echte externe server; Borg 2.x niet getest; ToutPanel Backup op een andere echte machine, toepassen van de serverconfiguratie, SELinux enforcing, aarch64 en snapshots boven 2 GiB niet getest |
| **Applicaties (CMS)** | <!--c:panel_total-->1291<!--/c--> applicaties uit de catalogus door de echte dienst van het paneel geïnstalleerd en via HTTP gecontroleerd: <!--c:val_valide-->944<!--/c--> geïnstalleerd en antwoordend, <!--c:val_assistant-->175<!--/c--> met bereikbare installatiewizard, <!--c:val_echec-->70<!--/c--> mislukt, <!--c:val_nt-->101<!--/c--> hier niet testbaar | De overige <!--c:val_other-->347<!--/c--> dragen in het paneel niet de badge „Gevalideerd” („Validatie bezig”) |
| **Marketplace** | 2391 modules, waarvan 1770 „Stabiel”: 63 echt (thema's in een echt paneel), 96 officieel (officiële software, image of emulator van de leverancier), 1611 contract (nepserver gebouwd uit de officiële specificatie) | „Stabiel · contract” = geen echt account; 621 modules niet gepromoveerd (bèta of gegenereerd uit de documentatie, nooit met de echte dienst uitgeprobeerd) |
| **Betaling, SSO, 2FA** | Stripe tegen de officiële `stripe-mock`; PayPal tegen het officiële OpenAPI-schema; SSO tegen OpenLDAP, SimpleSAMLphp en Authelia; WebAuthn met een virtuele Chromium-authenticator | Geen echt Stripe- of PayPal-account, geen productie-identiteitsprovider, geen fysieke beveiligingssleutel |
| **Hoge beschikbaarheid** | DNS-cluster en databasecluster (rijen hierboven); synchronisatie van webgroepen met een echte sshd, rsync, rrsync en lsyncd 2.2.3 (sleutel met afgedwongen opdracht, waarborgen tegen een lege bron); promotie van een MariaDB-replica met twee echte 10.11-instanties; knooppuntgroepen (delen 1 en 2) in Linux-netwerknaamruimten: 13 storingen onder belasting, geen bevestigde schrijfactie verloren | VRRP-zwevend IP, GlusterFS, NFS en Dovecot-replicatie: nooit tussen twee echte machines getest; knooppuntgroepen: in validatie (één machine, geen afzonderlijke machines of echte DNS) |
| **Talen en documentatie** | Interface en servermeldingen in 10 talen; de documentatie bestaat in de 9 andere talen (hulpmiddel `scripts/docs_i18n.py`, pagina's nagelezen en daarna afgestempeld): een pagina waarvan de Franse bron sinds de vertaling is gewijzigd (vooral de gegenereerde referentiepagina's en enkele gidsen over mail en de Linux-repository) toont de banner „vertaling mogelijk verouderd”, en de recente gidsen over mailengines bestaan mogelijk alleen in het Frans met de banner „pagina niet vertaald” | Enkele aan serverzijde dynamisch samengestelde meldingen blijven in het Frans; geen enkele pagina wordt afgestempeld zonder vertaald en nagelezen te zijn |

## Wat echt getest, gesimuleerd of niet getest is

"Getest" betekent hier uitgevoerd door de automatische testsuite van het project (8.716 verzamelde tests voor deze versie) of door een handmatige controle die in het wijzigingslogboek is beschreven. De functietests zijn uitgevoerd onder **Ubuntu 24.04**; het volledige installatieparcours is bovendien uitgevoerd in virtuele machines onder **Ubuntu 22.04, Ubuntu 24.04, Debian 12 en Debian 13**, na een ouder SELinux-laboratorium onder **AlmaLinux 9.8 en 10.2** (zie de laatste regel). Deze tabel vat de bovenstaande secties samen.

| Domein | Echt getest | Gesimuleerd (mock-uitvoerder, nepdienst, gesimuleerd transport) | Niet getest |
|---|---|---|---|
| **Webservers** | echte Nginx die sites serveert (curl); `nginx -t`, `apache2 -t`; echte OpenLiteSpeed 1.7 / 1.8 / 1.9 (omschakelen van en naar Nginx, LSPHP, LSCache, HTTPS, HTTP/3); echte Caddy 2.8 tot 2.11 (omschakelen, HTTP/3, ACME tegen Pebble); echte Nginx 1.31 van nginx.org met HTTP/3, geïnstalleerd en daarna teruggedraaid; gecompileerde Zstandard-module; standaardfoutpagina's onder Caddy en OpenLiteSpeed | omschakelen Nginx / Apache / "beide" (mock-uitvoerder); Nginx vóór Apache | Apache echt geserveerd; Caddy / OpenLiteSpeed op Red Hat, Fedora, Arch, Alpine, SUSE; opstarten via systemd (Varnish inbegrepen); officiële apt-repository van Caddy; Caddy met een echte Let's Encrypt |
| **PHP en applicaties** | echte php-fpm (`-t`, `disable_functions`, `open_basedir`); Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; `npm`, `pip`; .NET 8 (ASP.NET Core-applicatie); WordPress met echte wp-cli; Docker (privé-daemon) | Go, Java; installatie van PHP-versies vanuit de repositories; CMS-installaties (downloads; alleen WordPress is echt) | Ruby (niet gecompileerd); systemd-unit van een gestarte applicatie |
| **SSL / TLS** | Pebble + certbot 5.8 + BIND; echte OCSP; `openssl s_client` | — | **echt Let's Encrypt, ZeroSSL, Buypass**; OpenLiteSpeed / Caddy met verhard TLS |
| **DNS** | echte BIND, PowerDNS, Knot; `named-checkzone`, `dig`; omschakelcyclus met DNSSEC | API's van Cloudflare, OVH, Route 53, PowerDNS; cluster van secundaire servers | **twee echte DNS-servers**; echte API's van de providers |
| **Mail** | echte Postfix (wachtrij, privéstack van de assistent); `doveconf`; Radicale 3.8; SpamAssassin / spamd / spamc; PHP-`mail()`; Exim 4.97 + Dovecot 2.3 (DATA-ACL tegen een echte Rspamd 3.8); SpamAssassin met amavisd-new en spamass-milter vóór een echte Postfix | Rspamd (behalve bij Exim), ClamAV, mlmmj, fetchmail | `sogod` (SOGo); VMC-keten van BIMI; DNSSEC-ondertekening voor DANE |
| **Databases** | SQLite; echte MariaDB-instanties (staging, Diagnose); `mongod` 7 onder Docker (indien aanwezig); Adminer 6.1.2 / phpMyAdmin 5.2.3 met echte PHP (relay van het paneel onder Nginx en Apache); MySQL 8.4 / 9.7 / innovation en Percona 8.0 / 8.4 (privé-instanties) | MariaDB- / MySQL-gebruikers en -privileges (gesimuleerde SQL); **PostgreSQL**; replicatie | **installatie van MySQL van Oracle en Percona via de pakketbeheerder**; replicatie tussen twee echte servers |
| **Bestanden en FTP** | echte FTPS-handshake; echte bash in PTY; jailkit; `wsgidav`; Pure-FTPd, ProFTPD, vsftpd en alleen SFTP (echte daemons) | `setquota`; echt herladen van `sshd` | Red Hat-familie voor de FTP-engines; volledige Windows-terminal |
| **Back-ups** | versleutelde, incrementele zip, volledige server; **rsync** (lokale SSH); **Borg 1.2.8** | **restic, S3, Backblaze B2, rclone**; Btrfs / ZFS / LVM; herstelproef MySQL / PostgreSQL | **echte restic- of S3-repository**; Borg 2.x; rsync naar een externe server |
| **Beveiliging en isolatie** | `nft -c`; nftables / iptables in een privénaamruimte; `apparmor_parser`; **isolatie** (echte processen, PHP-FPM, systemd 255 in een naamruimte); WAF (normaal verzoek + 4 nepaanvallen); **SELinux Enforcing op AlmaLinux 9.8 en 10.2** (QEMU-laboratorium, met echte fail2ban en firewalld) | Fail2ban, firewalld, CSF, ClamAV, rkhunter, automatische updates; ImunifyAV (gesimuleerde CLI); SELinux-opdrachten (unittests) | **SELinux enforcing met de isolatie en de PHP-FPM-isolatie per account**; **echte cgroups v2 met toegepaste limieten**; hele server onder systemd; ToutWAF, BunkerWeb, SafeLine |
| **Authenticatie** | OIDC (lokale server); SAML (test-IdP, 31 tests); LDAP (echte `slapd`); WebAuthn (virtuele Chromium-authenticator); TOTP, blokkering, sessies | — | **fysieke beveiligingssleutel**; echte identiteitsproviders |
| **Analytics** *(nieuw in 0.5)* | engine en API (≈ 560 tests); echte Chromium tegen een echt paneel (54 controles); tracker op een echte pagina; Proxy met echte Nginx en echte Apache; MMDB-lezer op de echte DB-IP-database Landen | DB-IP-databases Steden en Netwerken (synthetische bestanden); Caddy (alleen rendering en syntaxis) | Safari en Firefox; echte grafische kaart (vloeiendheid van de kaart); OpenLiteSpeed, LiteSpeed Enterprise, IIS (Proxy niet ondersteund) |
| **Monitoring** | lokale SMTP (STARTTLS); `/metrics` | Telegram, Slack, Discord, sms (gesimuleerde HTTP) | import van het Zabbix-sjabloon; import van het Grafana-dashboard |
| **Hoge beschikbaarheid en multi-server** | `keepalived -t`, `exportfs`, `doveconf -n` | nodes, NFS, GlusterFS, VRRP, dsync, databasereplicatie | **twee echte machines** |
| **Migratie** | ISPConfig (dump + echte lokale `sshd`); rsync | cPanel / Plesk / DirectAdmin (nagemaakte archieven); shared hosting; IMAP | echte back-ups van cPanel / Plesk / DirectAdmin; twee fysieke servers |
| **Facturatie en Marketplace** | FOSSBilling, WooCommerce, PrestaShop 8.1.7, Easy Digital Downloads 3.7.1; IaC-modules tegen een echt paneel | Stripe, PayPal; WHMCS-simulator; Blesta / HostBill (nepklassen) | **echte WHMCS, Blesta, HostBill, ClientExec**; **echte betalingsgateways**; echte Matomo |
| **Interface en toegankelijkheid** | Chromium-browser (WebAuthn, SAML, OIDC); node-tests van de componenten | — | **volledige WCAG-audit** (axe, Lighthouse, schermlezer) |
| **Distributies en architecturen** | Ubuntu 24.04 (functietests); **volledig installatieparcours** (minimale installer, paneel, standaardstack, PHP-site + database, zelfondertekend SSL, systeemupdate, herstart, de-installatie) in virtuele QEMU-machines zonder hardwareversnelling, één enkele node: **Ubuntu 22.04, Ubuntu 24.04, Debian 12 en Debian 13** (10 en 11 oktober 2026, telkens 68 controles van 68); ouder laboratorium **AlmaLinux 9.8 en 10.2 met SELinux Enforcing** (4 oktober 2026: 69/69 en 68/68 controles, 0 AVC-weigeringen, inclusief herstart; parcours beperkt tot Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld) | — | **AlmaLinux, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11, Ubuntu 26.04**: herkend door de installer, **tests lopen** (niet gevalideerd); **Apache, OpenLiteSpeed, Caddy, Exim, PostgreSQL, multi-server, ToutWAF en de PHP-FPM-isolatie per account** niet gedekt door het parcours in een virtuele machine; `aarch64`, Windows (minder beproefd dan Linux) |

De suite telt 8.716 verzamelde tests op het moment van schrijven; enkele hangen af van de uitvoeringsvolgorde (gedeelde staat). De markeringen "gesimuleerd" betekenen niet dat de functie onbruikbaar is: de logica en de gegenereerde opdrachten zijn geverifieerd, maar **niet hun uitvoering op de echte dienst**.

## Schermafbeeldingen

De 13 belangrijkste schermen staan hieronder in het Nederlands (`screenshots/nl/`); **de overige schermafbeeldingen zijn in het Frans**. Het [Franse README](README.md) gebruikt overal de Franse, het [Engelse README](README.en.md) die van `screenshots/en/`; de andere vertaalde README's (`README.<taal>.md`, wanneer ze zijn gepubliceerd) gebruiken die van hun eigen taal (`screenshots/<code>/`).

| | |
|---|---|
| ![Startpagina](screenshots/nl/dashboard.webp)<br>**Startpagina**: meters, tellers, aandachtspunten, licentie | ![Websites](screenshots/nl/sites.webp)<br>**Websites**: domeinen, type, hoofdmap, verkeer, SSL en acties |
| ![PHP](screenshots/php.webp)<br>**PHP**: versies 5.6 → 8.5 naast elkaar, ondersteuningsstatus, FPM-pools | ![Git-deployment](screenshots/git.webp)<br>**Siteinstellingen**: Git-deployment, SSL, redirects, beveiliging |
| ![DNS](screenshots/dns.webp)<br>**DNS**: BIND-zones of providers, sjablonen, DNSSEC, cluster | ![SSL-certificaten](screenshots/certs.webp)<br>**Certificaten**: geldigheid, uitgever, verlenging, certificaat van het paneel |
| ![Mailserver](screenshots/nl/mail.webp)<br>**Mailserver**: Postfix, Dovecot, OpenDKIM, poorten en tabbladen | ![Webmail](screenshots/webmail.webp)<br>**Webmail**: Roundcube of SnappyMail met één klik geïnstalleerd |
| ![Databases](screenshots/nl/databases.webp)<br>**Databases**: MariaDB, PostgreSQL, MongoDB, SQLite, Redis | ![Bestanden](screenshots/files.webp)<br>**Bestanden**: editor, archieven, prullenbak, rechten, gebruik |
| ![CMS](screenshots/cms.webp)<br>**CMS › Installeren**: <!--c:pub_verified-->1119<!--/c--> geverifieerde CMS'en en applicaties, zoeken, filters, label "gereed" | ![Installatiefiche](screenshots/cms-app.webp)<br>**Fiche van een CMS**: geverifieerde vereisten, keuze van de versie, doelsite, database |
| ![CMS-installaties](screenshots/cms-installed.webp)<br>**CMS › Installaties**: versies, beschikbare updates, back-up, klonen | ![WAF › Engine](screenshots/waf-engine.webp)<br>**WAF › Engine**: ToutWAF aanbevolen, ingebouwde WAF, BunkerWeb, SafeLine |
| ![Terminal](screenshots/terminal.webp)<br>**Terminal**: interactieve bash- / PowerShell-shell in de browser | ![Applicaties](screenshots/apps.webp)<br>**Applicaties**: WordPress, Joomla, Drupal, PrestaShop, Nextcloud… |
| ![Store](screenshots/software.webp)<br>**Store**: serversoftware, modules en thema's met één klik | ![Beveiliging](screenshots/nl/security.webp)<br>**Beveiliging**: aanbevelingen, firewall, anti-DDoS, Fail2ban |
| ![WAF](screenshots/nl/waf.webp)<br>**WAF**: beschermingen, drempels, engines, GeoIP, aanvalslogboek | ![Monitoring](screenshots/monitor.webp)<br>**Monitoring**: CPU, geheugen, netwerk, load en schijf over 1 u → 7 d |
| ![Accounts](screenshots/accounts.webp)<br>**Accounts**: resellers, klanten, plannen, toegangsprofielen | ![Servers](screenshots/nodes.webp)<br>**Servers**: hoofdpaneel (master), nodes, routering, migratie |
| ![Updates](screenshots/updates.webp)<br>**Updates**: pakketten van het systeem (beveiliging) en van het paneel | ![Instellingen](screenshots/settings.webp)<br>**Instellingen**: toegang, poort, geheime ingang, HTTPS, interface |
| ![Configuratieassistent](screenshots/nl/setup.webp)<br>**Configuratieassistent**: thema, hoofdkleur, dichtheid, direct voorbeeld | ![Horizon](screenshots/horizon.webp)<br>**Horizon**, standaardthema |

**Nieuw in 0.4**: schermafbeeldingen van een demoserver (documentatieadressen):

| | |
|---|---|
| ![Assistent: serverprofiel](screenshots/setup-profil.webp)<br>**Configuratieassistent, stap Profiel**: startprofielen, gedetecteerd geheugen, aanbevolen profiel | ![Assistent: samenstelling van de stack](screenshots/nl/setup-pile.webp)<br>**Samenstelling van de stack**: keuze per categorie, architectuurschema, validatie en geschatte resources |
| ![Installatie van de stack](screenshots/pile-progression.webp)<br>**Installatie van de stack**: voortgang, stappen, hervatten na een fout | ![Assistent: firewall](screenshots/setup-pare-feu.webp)<br>**Assistent, stap Firewall**: beheerd door ToutPanel of upstream, poorten die worden geopend |
| ![Softwarestack](screenshots/pile-etat.webp)<br>**Instellingen › Softwarestack**: werkelijke status, geïnstalleerde versies, schema van deze server | |
| ![Versnellers](screenshots/accelerators.webp)<br>**Versnellers**: OPcache, JIT, APCu, Redis, Memcached, FastCGI, Varnish… met status, geheugen en beperkingen | ![OpenLiteSpeed](screenshots/openlitespeed.webp)<br>**OpenLiteSpeed**: installatie, LSPHP, omschakelen van de webserver, WebAdmin |
| ![Firewall](screenshots/nl/firewall.webp)<br>**Beveiliging › Firewall**: engine, beheermodus, vergrendelingsbeveiliging, regels | ![Blootgestelde poorten](screenshots/firewall-ports.webp)<br>**Luisterende poorten en blootstelling**: blootgesteld, beperkt, beschermd |
| ![Upstream firewall](screenshots/firewall-amont.webp)<br>**Upstream firewall**: bij de provider te openen poorten, om te kopiëren of te downloaden | |
| ![DNS-engines](screenshots/dns-engines.webp)<br>**DNS › Engine**: BIND, PowerDNS, Knot DNS, externe provider | ![Mail-engines](screenshots/mail-engines.webp)<br>**Mailserver › Engine**: Postfix, Exim, externe relay |
| ![FTP-engines](screenshots/ftp-engines.webp)<br>**FTP › Engine**: ingebouwd, Pure-FTPd, ProFTPD, vsftpd, SFTP | ![Externe ToutWAF](screenshots/waf-remote.webp)<br>**Externe ToutWAF**: paneel gekoppeld aan een ToutWAF op een andere server |
| ![Distributiebanner](screenshots/compat.webp)<br>**Startpagina**: banner "distributie met beperkte stack" volgens het ondersteuningsniveau | |

**Pagina's toegevoegd voor 0.4.0**: dezelfde conventies (demoserver, documentatieadressen):

| | |
|---|---|
| ![Diagnose](screenshots/nl/diagnostic.webp)<br>**Systeem › Diagnose**: 844 controles, begeleide trajecten, categorieën, direct zoeken | ![Diagnose: resultaat met reparatie](screenshots/diagnostic-run.webp)<br>**Resultaat van een diagnose**: waarschijnlijke oorzaken, technisch bewijs met gemaskeerde geheimen, **automatische reparatie** |
| ![Voorbeeld van een automatische reparatie](screenshots/diagnostic-fix.webp)<br>**Automatische reparatie**: exact voorbeeld van wat wordt gewijzigd, impact, ongedaan maken mogelijk | ![Startpagina: assistenten](screenshots/assistants.webp)<br>**Startpagina › "Wat wilt u doen?"**: stap voor stap begeleide assistenten |
| ![Venster van een assistent](screenshots/nl/assistant.webp)<br>**Begeleide assistent** (hier: gebruiker): stappen, contextuele hulp, modus Eenvoudig of Geavanceerd | ![Testscherm van een assistent](screenshots/assistant-test.webp)<br>**Echte test na toepassing**: resultaat per controle, waarschijnlijke oorzaak, reparatie met één klik |
| ![Hoge beschikbaarheid](screenshots/ha.webp)<br>**Hoge beschikbaarheid** *(Pro)*: zwevend IP keepalived, servers en prioriteiten, houder van het adres | ![Serverpark](screenshots/fleet.webp)<br>**Monitoring › Serverpark** *(Pro)*: beschikbaarheid, CPU, geheugen, schijf en load per server |
| ![Servers](screenshots/nodes.webp)<br>**Servers** *(Pro)*: hoofdpaneel (master), web- / mail- / DNS-nodes, status, vastgepinde TLS-vingerafdruk | ![Isolatie van accounts](screenshots/isolation.webp)<br>**Accounts › Instellingen › Accountisolatie** *(optie, standaard uitgeschakeld)*: PHP-FPM per account, systemd-hardening, isolatie |
| ![Caddy](screenshots/caddy.webp)<br>**Instellingen › Webserver: Caddy**: omschakelen met terugdraaien, HTTPS, niet-ondersteunde functies | ![LiteSpeed Enterprise](screenshots/litespeed.webp)<br>**LiteSpeed Enterprise**: licentie, officiële installatie, LSPHP |
| ![Marketplace](screenshots/marketplace.webp)<br>**Store › Modules**: Marketplace van integraties (facturatie, monitoring, SSO, CI/CD, DNS / CDN…) | ![Versleutelde back-ups](screenshots/nl/backups.webp)<br>**Back-ups**: versleutelde archieven (AES-256-GCM), volledig of incrementeel |
| ![Versleuteling van back-ups](screenshots/backups-encryption.webp)<br>**Versleuteling van back-ups**: wachtzin versleuteld bewaard, waarschuwing bij verlies, versleuteling standaard of verplicht | ![Back-upplanningen](screenshots/backups-plans.webp)<br>**Planningen**: bereik, retentie, bestemming, incrementeel |
| ![Ongebruikelijke aanmeldingen en SSO](screenshots/login-alerts.webp)<br>**Instellingen › Beveiliging**: waarschuwingen bij ongebruikelijke aanmelding, SSO OIDC / SAML | ![SSO](screenshots/sso.webp)<br>**SSO** *(Pro)*: LDAP / Active Directory, OpenID Connect, SAML 2.0 |

**Op mobiel** past de interface zich aan (inklapbaar menu, scrollbare tabellen):

<table>
<tr>
<td align="center"><img src="screenshots/dashboard-mobile.webp" width="240" alt="Startpagina op mobiel"><br><b>Startpagina</b></td>
<td align="center"><img src="screenshots/sites-mobile.webp" width="240" alt="Sites op mobiel"><br><b>Websites</b></td>
</tr>
</table>

> Schermafbeeldingen gemaakt op een demoserver (Ubuntu 24.04, documentatieadres 192.0.2.2, voorbeelddomeinen). Op deze demoserver zijn bepaalde statussen **gesimuleerd** (er draait geen enkele echte service): isolatie van accounts (systemd, cgroups), Caddy, serverpark en zwevend IP, databases, mail, WAF en catalogus van de Marketplace; de diagnoses en de assistenten worden daarentegen echt uitgevoerd. Schermafbeeldingen in andere talen staan in `screenshots/<taal>/` (en, de, es, it, nl, pt, ru, zh, ar).

## Thema's

### 13 thema's, uw kleur

Een nieuwe installatie gebruikt **Horizon**: hemel met blauw-cyaan verloop, zwevende doorschijnende menu- en bovenbalk, actieve pil met blauw-paars verloop die de gekozen kleur volgt, zeer vette blauwe titels. **Aanpassing › Uiterlijk**: kies een ander ontwerp, daarna **elke accentkleur** (12 voorinstellingen, pipet of code `#RRGGBB`). Het paneel leidt hieruit knoppen, links, actief menu, badges, verlopen en grafieken af, met behoud van een contrast van minstens 4,5:1. Elk thema bestaat in **licht en donker**, respecteert hoog contrast en talen van rechts naar links; het voorbeeld is direct, er wordt niets opgeslagen vóór "Ontwerp opslaan". Dichtheid, hoeken, lettertype, breedte, positie van het menu, pictogrammen en animaties zijn ook instelbaar, per gebruiker of standaard voor iedereen; het thema kan worden geëxporteerd en geïmporteerd.

![Keuze van thema en kleur](screenshots/custom.webp)

| | | |
|---|---|---|
| ![Horizon](screenshots/theme-horizon.webp)<br>**Horizon** *(standaard)* · `#2b5fd9` | ![Klassiek](screenshots/theme-classique.webp)<br>**Klassiek** · `#2563eb` | ![Aurora](screenshots/theme-aurora.webp)<br>**Aurora** · `#2563eb` |
| ![Wolk](screenshots/theme-nuage.webp)<br>**Wolk** · `#5b5bd6` | ![Minimal](screenshots/theme-minimal.webp)<br>**Minimal** · `#18181b` | ![Nacht](screenshots/theme-nuit.webp)<br>**Nacht** · `#0369a1` |
| ![Terminal](screenshots/theme-terminal.webp)<br>**Terminal** · `#15803d` | ![Gloss](screenshots/theme-gloss.webp)<br>**Gloss** · `#7c3aed` | ![Nevel](screenshots/theme-nebuleuse.webp)<br>**Nevel** · `#8b5cf6` |
| ![Obsidian](screenshots/theme-obsidian.webp)<br>**Obsidian** · `#22c55e` | ![Nordic](screenshots/theme-nordic.webp)<br>**Nordic** · `#14b8a6` | ![Ember](screenshots/theme-ember.webp)<br>**Ember** · `#f97316` |
| ![Executive](screenshots/theme-executive.webp)<br>**Executive** · `#10b981` | | |

<sub>Vermelde kleur: standaardaccent van het thema in lichte modus, vrij aanpasbaar.</sub>

Het thema, de modus, de **hoofdkleur** en de **dichtheid** worden ook al in de **configuratieassistent** gekozen (stap Voorkeuren), met direct voorbeeld; dit zijn de standaardwaarden van alle accounts, waarna ieder zijn eigen keuzes kan maken.

## Edities

Het programma is voor alle edities hetzelfde: een **licentiesleutel** activeert de geavanceerde functies op een bepaalde server. Een nieuwe installatie werkt in de Persoonlijke editie, zonder registratie of internetverbinding.

| Aanbod (sinds 1 november 2026) | Prijs | Sleutel | Capaciteit |
|---|---|---|---|
| **Free** | gratis, zonder tijdslimiet | geen | 3 sites, 1 server; zakelijk gebruik toegestaan |
| **Free+** | gratis | account + gratis sleutel | 5 sites, 1 server |
| **Essentiel / Pro / Agency** | betaald (prijzen excl. btw op [toutpanel.com/tarifs](https://toutpanel.com/tarifs)) | verplicht | 20 sites / onbeperkt / onbeperkt en 5 servers; **dezelfde premiumfuncties** |
| **Enterprise** | op offerte | verplicht | limieten en support volgens contract |

Prijzen, quota en voorwaarden van elk aanbod zijn die op [toutpanel.com/tarifs](https://toutpanel.com/tarifs); bij verschil geldt de website. De vroegere edities (Persoonlijk, Professioneel, Enterprise) blijven gelden met hun limieten.

De Persoonlijke editie is **compleet**: sites, PHP met meerdere versies, databases, mail, DNS, SSL, ingebouwde WAF, lokale back-ups (**AES-256-GCM-versleuteling en incrementele back-ups inbegrepen**), monitoring, handmatige Diagnose, begeleide assistenten (stappen die een Pro-functie raken blijven voorbehouden), klantaccounts en subgebruikers, WebAuthn, AVG-tools, API en CLI. Voorbehouden aan de betaalde edities zijn:

<details>
<summary><b>Exacte lijst van de functies Professioneel / Enterprise</b></summary>

| Functie | Persoonlijk | Professioneel |
|---|---|---|
| Sites | 3 (Free) / 5 (Free+) | onbeperkt (of volgens de licentie) |
| Uptime-probes | 3 | onbeperkt |
| Uitgaande webhooks | 2 | onbeperkt |
| Keuze van de WAF-engine (ToutWAF, BunkerWeb, SafeLine) | ingebouwde WAF | ✓ |
| ModSecurity + OWASP CRS | — | ✓ |
| Multi-server: nodes, hoge beschikbaarheid, live migratie | — | ✓ (bèta) |
| Webgroepen en DNS-cluster | — | ✓ |
| Databasereplicatie | — | ✓ |
| Facturatie, gateways, WHMCS, provisioning | — | ✓ (WHMCS, gateways: bèta) |
| White label voor resellers | — | ✓ |
| Aangepast domein van het paneel | — | ✓ |
| Support (tickets) | — | ✓ |
| Mededelingen | — | ✓ |
| Reselleraccounts | — (klanten en subgebruikers: ✓) | ✓ |
| SSO LDAP / OpenID Connect / SAML | — (WebAuthn: ✓) | ✓ |
| Blokkering per land (GeoIP) | — | ✓ |
| Geplande antimalware | handmatige scan | ✓ |
| Externe back-ups (S3, SFTP, B2, rsync SSH, rclone) | lokale opslag (versleutelde en incrementele archieven inbegrepen) | ✓ |
| Engines restic, Borg en rsync | — | ✓ |
| Prometheus-export `/metrics` | — | ✓ |
| Import vanuit cPanel, Plesk, DirectAdmin, ISPConfig, shared hosting, IMAP | — (export: ✓) | ✓ |
| Premiummodules van de store | — | ✓ |
| Externe verankering van het auditlogboek | — (AVG-export en -opschoning: ✓) | ✓ |
| Geplande diagnoses met waarschuwing | handmatige diagnose | ✓ |

</details>

- De betrokken onderdelen dragen een badge **Pro**; de pagina's blijven raadpleegbaar, alleen aanmaken en wijzigen zijn voorbehouden.
- Activering: **Instellingen › Licentie › Een sleutel activeren** (`TP-XXXXX-XXXXX-XXXXX-XXXXX`) of `toutpanel licence activate <sleutel>`. Het ondertekende token wordt lokaal geverifieerd: de licentie werkt offline (dagelijkse hervalidatie, respijtperiode van 15 dagen).
- Als de licentie verloopt of niet meer geldig is, **valt het paneel terug op de Persoonlijke editie zonder iets te verwijderen**.

Prijzen en aankoop: **[toutpanel.com/tarifs](https://toutpanel.com/tarifs)** · details: [Edities en licentie](https://toutpanel.com/docs/guide/editions/).

## Architectuur

```mermaid
flowchart TB
    U["Browser<br/>beheerder · reseller · klant"] -->|"HTTP :8888 / HTTPS :8443 + geheime ingang"| P
    V["Bezoekers"] -->|"HTTP / HTTPS 80 · 443"| W
    subgraph S["Uw server"]
        P["<b>ToutPanel-paneel</b><br/>FastAPI + Uvicorn · SQLite<br/>planner · ingebouwde FTP · REST-API"]
        subgraph PILE["Door het paneel aangestuurde services"]
            W["Nginx / Apache / Caddy* / OpenLiteSpeed / LiteSpeed* / IIS"]
            F["PHP-FPM 5.6 → 8.5"]
            D[("MariaDB · MySQL · PostgreSQL<br/>MongoDB · Redis")]
            M["Postfix / Exim · Dovecot · OpenDKIM"]
            B["BIND / PowerDNS / Knot (DNS)"]
            X["systemd · firewall (of upstream)<br/>Fail2ban · Docker"]
        end
        R[("/www/wwwroot<br/>hoofdmappen van de sites")]
        P ==>|"gegenereerde en geteste configuraties"| PILE
        W --> R
        F --> R
    end
    P -. "API met token" .-> N["Andere ToutPanel-servers<br/>(nodes, multi-server)"]
```

| Component | Rol |
|---|---|
| **Paneel** | FastAPI-applicatie geserveerd door Uvicorn (systemd-service `toutpanel` onder Linux, geplande taak `ToutPanel` onder Windows). Webinterface zonder externe afhankelijkheden, REST-API, taakplanner, ingebouwde FTP-server. |
| **Webstack** | Nginx en/of Apache (OpenLiteSpeed met LSPHP; Caddy en LiteSpeed Enterprise; IIS onder Windows) met PHP-FPM; het paneel schrijft de vhosts vanuit zijn sjablonen, test ze en herlaadt daarna de service. De **stack-samensteller** kiest de software en laat die evolueren. |
| **Services** | MariaDB / MySQL / PostgreSQL / MongoDB, Postfix (of Exim) / Dovecot / OpenDKIM, BIND (of PowerDNS, Knot), FTP (ingebouwd of Pure-FTPd, ProFTPD, vsftpd), Fail2ban, firewall, Docker: door het paneel aangestuurd via hun eigen native tools. |
| **CLI `toutpanel`** | Beheer van het paneel (poort, ingang, wachtwoord, update, licentie…) en scriptbare bedrijfsopdrachten (`--json`). |


```
<home>  (/var/toutpanel of C:\toutpanel)
├── data/      SQLite-database van het paneel, settings.json, sleutels, install-info.txt
├── logs/      panel.log en logboeken van de sites
├── vhost/     gegenereerde vhosts (als de native map van de webserver ontbreekt)
├── ssl/       certificaten van de sites en van het paneel
├── backup/    lokale back-ups
├── src/       kloon van deze repository (kanalen, tags, toutpanel update)
└── venv/      Python-omgeving van het paneel
/www/wwwroot   hoofdmap van de sites (C:\toutpanel\wwwroot onder Windows)
```

## Volledige installatie

### Vereisten

| | Linux | Windows |
|---|---|---|
| **Systemen** | **volledig** niveau: Debian 11 en hoger, Ubuntu 20.04 en hoger, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux / CloudLinux 8 en hoger, Fedora · **beperkt** niveau (het paneel werkt, sommige functies ontbreken): Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux, openSUSE / SLES, Arch, Alpine, Devuan · zie [Compatibiliteit van distributies](#compatibiliteit-van-distributies) | Windows 10, 11 · Windows Server 2016, 2019, 2022, 2025 (minimaal build 14393) |
| **Rechten** | `root` (of `sudo`) en `bash` | PowerShell 5.1+ **als beheerder** (winget niet nodig) |
| **Python** | 3.9 tot 3.14 (door het script geïnstalleerd als de distributie het levert) | door het script geïnstalleerd (3.12, python.org) als het ontbreekt |
| **Geheugen** | minimaal 1 GB (alleen paneel), 2 GB aanbevolen met MariaDB en PHP | idem |
| **Schijf** | 2 GB vrij + uw sites | idem |
| **Netwerk** | uitgaande HTTPS-toegang (GitHub, PyPI, repositories van de distributie, Let's Encrypt); vast publiek IP en reverse DNS voor mail | idem (python.org, nginx.org, windows.php.net, MariaDB) |

Architecturen: `x86_64` en `aarch64` (andere: beperkt niveau). Installeer bij voorkeur op een **vers geïnstalleerde** server. Op een server waar Nginx, Apache of MariaDB al zijn geconfigureerd, raakt het installatieprogramma ze niet aan (het installeert alleen het paneel): het paneel detecteert ze en schrijft zijn vhosts in hun native map zonder de rest aan te raken.

### Compatibiliteit van distributies

Het installatieprogramma en het paneel detecteren de distributie (`/etc/os-release`, architectuur) en tonen een **ondersteuningsniveau**: `toutpanel compat` geeft de bekende distributies weer, `toutpanel check` geeft dat van uw server, en een banner op de startpagina waarschuwt wanneer het niveau niet "volledig" is. Er is **nooit een versieplafond**: een nieuwere versie van een bekende familie wordt behandeld als de laatst bekende.

| Niveau | Betekenis | Voorbeelden |
|---|---|---|
| **Volledig** | de complete stack is voorzien (webserver, PHP met meerdere versies, databases in versies naar keuze, mail, firewall, automatische updates) | Debian 11+, Ubuntu 20.04+ (LTS en tussenversies), AlmaLinux / Rocky / RHEL / CentOS Stream / Oracle Linux 8+, CloudLinux 8 en 9, Fedora, Raspberry Pi OS 64-bit |
| **Beperkt** | het paneel werkt, maar sommige functies ontbreken of vragen ingrijpen (systeem aan het einde van zijn levensduur, init zonder systemd, ontbrekende repositories van derden, 32-bitsarchitectuur); niet-blokkerende waarschuwing | Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux 2 en 2023 (telkens één PHP), openSUSE / SLES, Arch en afgeleiden, Alpine, Devuan, Kali |
| **Niet ondersteund** | onbekend, te oud of onveranderlijk (immutable) systeem: het installatieprogramma meldt het en stopt | Fedora CoreOS / Silverblue, MicroOS, Flatcar, Gentoo, NixOS, Void |

"Volledig" beschrijft het door het paneel **voorziene** niveau, geen garantie: de tabel hieronder zegt wat **echt van begin tot eind is getest** (laboratoriumrapporten van 10 en 11 oktober 2026); de functies afzonderlijk zijn uitgeprobeerd onder Ubuntu 24.04 (zie [Bekende beperkingen](#bekende-beperkingen)). Python 3.9+ wordt geleverd als het systeem te oud is (recent pakket van de distributie of autonome Python geverifieerd met SHA-256, met uw toestemming).

**Van begin tot eind geteste systemen**: standaardparcours in een virtuele QEMU-machine (officieel image geverifieerd met controlesom, minimale installer, paneel, standaardstack Nginx + PHP + MariaDB, PHP-site met database, zelfondertekend SSL, systeemupdate, herstart, de-installatie); zonder hardwareversnelling (emulatie: geen enkele prestatiemeting), één enkele node, minimaal "cloud"-image.

| Systeem | Stand |
|---|---|
| Ubuntu 22.04 LTS | **van begin tot eind getest** (10 oktober 2026) |
| Ubuntu 24.04 LTS | **van begin tot eind getest** (10 oktober 2026) |
| Debian 12 (bookworm) | **van begin tot eind getest** (11 oktober 2026) |
| Debian 13 (trixie) | **van begin tot eind getest** (10 oktober 2026) |
| AlmaLinux 9 en 10 | herkend, **tests lopen**; alleen een ouder SELinux-laboratorium (4 oktober 2026, vóór de minimale installer) is uitgevoerd en moet opnieuw worden gedaan |
| AlmaLinux 8, Rocky Linux 8 tot 10, CentOS Stream 9 en 10, Fedora 43 en 44, openSUSE Leap 15.6 en 16.0, openSUSE Tumbleweed, Amazon Linux 2023, Alpine 3.20 tot 3.24, Arch Linux, Debian 11, Ubuntu 26.04 LTS | herkend, **tests lopen** (niet gevalideerd) |
| Windows 10 / 11, Windows Server | buiten dit laboratorium; minder beproefd dan Linux |

### Linux

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash
```

Om het script te lezen voordat u het uitvoert:

```bash
curl -sSLO https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh
less install.sh
sudo bash install.sh
```

De installatie duurt 3 tot 6 minuten, afhankelijk van de verbinding.

**Installatieassistent.** Alle opties (account, poorten, map, firewall, ToutWAF op afstand, versie, taal…) worden met keuzemenu's gekozen op **[toutpanel.com/installation-assistant](https://toutpanel.com/installation-assistant)**, dat de opdrachtregel genereert en live controleert (geheimen verschijnen er nooit in leesbare tekst in).

**Een specifieke versie installeren.** De standaardopdracht installeert de laatste stabiele versie; met `--version` kiest u een andere (lijst: `--list-versions`). Pre-releases worden op het kanaal `dev` gepubliceerd en worden geïnstalleerd met `--channel dev`:

```bash
# de laatste stabiele versie
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash
# een specifieke versie (lijst: --list-versions)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --list-versions
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --version 0.4.0
# de laatste pre-release (kanaal dev)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/dev/install.sh | sudo bash -s -- --channel dev
```

**Interactief menu.** Gestart in een terminal zonder modusoptie presenteert het script ToutPanel, detecteert een bestaande installatie en biedt aan: **installeren** (alleen het paneel: de stack kiest u daarna in de configuratieassistent), eventueel in **nodemodus**; of, als het paneel er al is, **bijwerken**, **volledig opnieuw installeren** of **verwijderen**. Het stelt ook de vraag over de **firewall** (ToutPanel / upstream / later) en stelt **geen vragen meer over de stack** (profiel, PostgreSQL…): die kiest u in de configuratieassistent. Zonder terminal (automatisering, `--yes`) stelt het geen vragen: het installeert, of werkt bij als het paneel aanwezig is (firewall "later", geen stack).

**Wat het script doet:**

1. installeert zo nodig Python 3.9+ en maakt de virtuele omgeving `<home>/venv` aan;
2. installeert **geen stack**: kies die daarna in de configuratieassistent of met `toutpanel stack`;
3. kloont deze repository naar `<home>/src`, **verifieert de SHA-256-som** van de wheel die bij de Python van het systeem past en installeert die;
4. maakt een willekeurig **beheerdersaccount** en een geheime **toegangs-URL** aan;
5. registreert de **systemd-service** `toutpanel`;
6. stelt de **firewall** in volgens `--firewall`: `on` (ToutPanel beheert hem en opent de nodige poorten), `off` (upstream firewall: geen systeemregels, lijst van de bij de provider te openen poorten), vraag in een terminal, anders "later" (er wordt niets aangeraakt);
7. configureert **SELinux** (Alma, Rocky, RHEL, Fedora) of **AppArmor** (Debian, Ubuntu, SUSE);
8. toont een samenvatting, opgeslagen in `<home>/data/install-info.txt` (alleen leesbaar voor root).

#### Opties van `install.sh`

| Optie | Beschrijving | Standaard |
|---|---|---|
| `--stack`, `--profile`, `--web`, `--php`, `--php-default`, `--php-ext`, `--php-fallback`, `--db`, `--redis`, `--accel`, `--ftp`, `--mail`, `--postgres`, `--dns`, `--security`, `--runtime`, `--tools`, `--install-mode`, `--roles`, `--stack-file`, `--no-tuning`, `--accept-litespeed-license`, `--waf bunkerweb\|safeline`, `--waf toutwaf` zonder `--waf-console` | **verouderd: geaccepteerd maar genegeerd** (met een waarschuwing die de gelijkwaardige opdracht `toutpanel stack …` geeft): het installatieprogramma installeert alleen het paneel; kies de stack in de configuratieassistent of met `toutpanel stack plan \| apply`, die dezelfde opties accepteren (waarden: zie de tabel hieronder) | geen effect |
| `--firewall on\|off\|ask` | wie de firewall beheert: ToutPanel (`on`), een upstream firewall zonder systeemregels (`off`), vraag (`ask`); zonder terminal of waarde: "later"; nooit gewijzigd door een update | vraag in een terminal |
| `--firewall-engine nft\|ufw\|firewalld\|csf\|iptables` | engine van de door ToutPanel beheerde firewall | gedetecteerd |
| `--dry-run` | toont de gedetecteerde distributie, de map en de geplande opdrachten, zonder iets te wijzigen (zonder root) | nee |
| `--waf toutwaf --waf-console URL` | **externe ToutWAF**: koppelt het paneel aan een ToutWAF die op een andere server is geïnstalleerd (geen lokale installatie), met `--waf-origin-ip`, `--waf-origin-addr`, `--waf-cert-mode import\|acme`, `--waf-server-id`, `--waf-fingerprint` of `--waf-trust-first-use`, `--waf-restrict` (80 / 443 beperkt tot ToutWAF); het token wordt gegeven via `--waf-token-file BESTAND` of `--waf-token-stdin` (nooit als argument) | nee |
| `--node` | **node**modus voor multi-server: paneel alleen via HTTPS, inschrijvingstoken, API-URL en TLS-vingerafdruk getoond (in te voeren op de master: Systeem › Servers › Toevoegen) | nee |
| `--master URL` | met `--node`: URL van het hoofdpaneel (master) | — |
| `--port N` | **HTTP**-poort van het paneel | `8888` |
| `--https-port N` | **HTTPS**-poort van het paneel (het paneel luistert op HTTP **en** HTTPS; in het begin zelfondertekend certificaat) | `8443` |
| `--version X.Y.Z` | installeert deze gepubliceerde versie (ook `vX.Y.Z`, `0.4.0b1` of `0.4.0-beta.1`; variabele `TOUTPANEL_VERSION`); een pre-release impliceert het kanaal `dev`; versie niet gevonden of zonder wheel voor uw Python: stop vóór elke wijziging met de lijst van versies; een downgrade vraagt om bevestiging (behalve `--yes`) | laatste van het kanaal |
| `--list-versions` | toont de gepubliceerde versies (nieuwste eerst) en sluit af, zonder iets te installeren | |
| `--random-port` | willekeurige poort tussen 20000 en 39999 | |
| `--username NAAM` | naam van het beheerdersaccount | willekeurig `admin_xxxxxx` |
| `--password WW` | beheerderswachtwoord (zichtbaar in `ps` en de shellgeschiedenis: geef de voorkeur aan de drie volgende opties) | 16 willekeurige tekens |
| `TOUTPANEL_PASSWORD` | omgevingsvariabele die het wachtwoord geeft (behouden door `sudo -E`); een optie gaat voor op de variabele | — |
| `--password-file BESTAND` | leest het wachtwoord op de eerste regel van een bestand (onder Linux voorbehouden aan de eigenaar: `chmod 600`) | — |
| `--password-stdin` | leest het wachtwoord van de standaardinvoer (eerste regel; onbruikbaar met `curl \| bash`) | — |
| `--entrance /pad` | beveiligde ingang van de URL | willekeurig `/tp_xxxxxxxxxx` |
| `--home DIR` | map van het paneel (een bestaande installatie in de oude standaard `/www/toutpanel` wordt gedetecteerd en behouden) | `/var/toutpanel` |
| `--source DIR` | installeren vanuit een lokale map (kopie van deze repository met `dist/`) | kloon van de branch |
| `--branch NAAM` | te downloaden Git-branch | `main` |
| `--channel stable\|dev` | updatekanaal, opgeslagen in het paneel | `stable` |
| `--update` | werkt een bestaande installatie bij (automatisch gedetecteerd): back-up van de gegevens, nieuwe code, databasemigratie, herstart | auto |
| `--reinstall` | forceert een volledige installatie, ook als het paneel aanwezig is | nee |
| `--uninstall` | verwijdert het paneel (sites en databases behouden, paneelgegevens gearchiveerd) | nee |
| `--yes`, `-y` | geen vragen (menu en bevestigingen) | nee |
| `--lang xx` | taal van het installatieprogramma en beginstaal van het paneel: `en`, `fr`, `de`, `es`, `it`, `pt`, `nl`, `ru`, `zh`, `ar` | taal van het systeem, anders `en` |
| `--en`, `--fr`, `--de`, `--es`, `--it`, `--pt`, `--nl`, `--ru`, `--zh`, `--ar` | snelkoppelingen voor `--lang` | |
| `-h`, `--help` | toont de hulp van het script | |

Er geldt telkens één wachtwoordbron (twee opties worden vóór elke wijziging geweigerd). Zonder enige bron biedt een interactieve terminal "automatisch genereren (aanbevolen)" of "invoeren" (zonder echo, met bevestiging); zonder terminal of met `--yes` wordt een wachtwoord gegenereerd en aan het einde getoond. Een opgegeven wachtwoord wordt niet getoond en niet in de samenvatting of `install-info.txt` geschreven, en een update wijzigt het nooit.

**Waarden van de stackopties voor `toutpanel stack plan` en `toutpanel stack apply`** (het installatieprogramma controleert ze niet meer):

| Optie | Waarden |
|---|---|
| `--web` | `nginx`, `apache`, `nginx-apache`, `caddy`, `openlitespeed` (`:1.9`, `:1.8`, `:1.7`), `litespeed` (`:6.3`, `:6.2`, `:6.1`, `:6.0`; LiteSpeed Enterprise, commercieel, vereist `--accept-litespeed-license`), `none` |
| `--php` / `--php-default` / `--php-ext` | versies gescheiden door komma's (`8.3,8.4`, van 5.6 tot 8.5) / standaardversie / `minimal`, `standard`, `full` |
| `--db` | `mariadb` (`:10.6`, `:10.11`, `:11.4`, `:11.8`), `mysql` (`:8.4`, `:9.7`), `percona` (`:8.0`, `:8.4`), `postgresql` (`:13` tot `:18`), `none` |
| `--accel` | `opcache`, `jit`, `apcu`, `redis`, `memcached`, `fastcgi-cache`, `varnish`, `brotli`, `zstd`, `http3`, `ioncube` |
| `--ftp` | `builtin`, `pureftpd`, `proftpd`, `vsftpd`, `sftp`, `none` |
| `--mail` | `postfix`, `postfix-clamav`, `postfix-light`, `exim`, `stalwart`, `modoboa`, `mailcow`, `relay`, `none` |
| `--dns` | `bind`, `powerdns`, `knot`, `external`, `none` |
| `--security` | `firewall`, `fail2ban`, `modsecurity`, `clamav`, `toutwaf` |
| `--runtime` / `--tools` | `nodejs`, `python`, `go`, `ruby`, `java`, `docker` / `certbot`, `git`, `composer`, `phpmyadmin`, `adminer`, `restic`, `goaccess` |
| `--install-mode` / `--roles` | `single-server`, `single-site`, `multi-site`, `multi-server` / `web`, `db`, `mail`, `dns` |

Een component die in de gekozen editie of het gekozen kanaal niet beschikbaar is, wordt netjes geweigerd door `toutpanel stack`, zonder iets te installeren.

Voorbeelden:

```bash
sudo bash install.sh                                   # minimale installatie: alleen het paneel
sudo bash install.sh --port 7443 --https-port 7444
sudo bash install.sh --firewall on --yes               # ToutPanel beheert de firewall
sudo bash install.sh --firewall off --yes              # upstream firewall: lijst van de bij de provider te openen poorten
sudo bash install.sh --dry-run                         # simulatie
sudo bash install.sh --username ik --password-file /root/wachtwoord.txt --entrance /mijn-toegang
sudo bash install.sh --node --master https://master.voorbeeld.nl:8888   # server aangestuurd door een master
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --yes --random-port
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --channel dev
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --nl   # installatieprogramma in het Nederlands
```

De stack plaatst u daarna, in de configuratieassistent (`#/setup`) of met `toutpanel stack` (`plan` wijzigt niets):

```bash
toutpanel stack plan --profile lamp
toutpanel stack apply --yes --profile lamp --php 8.3,8.4 --db mariadb:11.4
```

#### Taal van het installatieprogramma

De installatieprogramma's zijn **meertalig**: banner, menu en vragen, stappen, waarschuwingen, fouten, hulp, samenvatting en `install-info.txt` verschijnen in een van de **10 talen** hieronder, **standaard in het Engels**. De gekozen taal wordt ook de **beginstaal van het paneel** (installatie en herinstallatie); een regel onder de banner toont de gekozen taal en de herkomst ervan.

| Taal | `--lang` | Snelkoppeling Linux | Windows |
|---|---|---|---|
| English *(standaard)* | `en` | `--en` | `-Lang en` / `-En` |
| Français | `fr` | `--fr` | `-Lang fr` / `-Fr` |
| Deutsch | `de` | `--de` | `-Lang de` / `-De` |
| Español | `es` | `--es` | `-Lang es` / `-Es` |
| Italiano | `it` | `--it` | `-Lang it` / `-It` |
| Português | `pt` | `--pt` | `-Lang pt` / `-Pt` |
| Nederlands | `nl` | `--nl` | `-Lang nl` / `-Nl` |
| Русский | `ru` | `--ru` | `-Lang ru` / `-Ru` |
| 中文 | `zh` | `--zh` | `-Lang zh` / `-Zh` |
| العربية | `ar` | `--ar` | `-Lang ar` / `-Ar` |

Volgorde van prioriteit, van sterkst naar zwakst:

| # | Bron | Linux | Windows |
|---|---|---|---|
| 1 | optie van de opdrachtregel | `--lang xx` of snelkoppeling (`--nl`…) | `-Lang xx` of snelkoppeling (`-Nl`…) |
| 2 | omgevingsvariabele | `TOUTPANEL_LANG=nl` | `$env:TOUTPANEL_LANG = "nl"` |
| 3 | in het script geschreven waarde | `INSTALLER_LANG="nl"` bovenaan `install.sh` | `$InstallerLang = "nl"` bovenaan `install.ps1` |
| 4 | **detectie** van de taal van het systeem, als die een van de 10 is | `LC_ALL`, `LC_MESSAGES`, `LANG` | `Get-Culture` |
| 5 | Engels | | |

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo env TOUTPANEL_LANG=de bash
```

Herkende omgevingsvariabelen: `TOUTPANEL_LANG` (taal van het installatieprogramma), `TOUTPANEL_HOME` (map), `TOUTPANEL_REPO` (Git-repository), `TOUTPANEL_BRANCH` (branch), `TOUTPANEL_CHANNEL` (`stable` of `dev`), `TOUTPANEL_VERSION` (specifieke versie), `TOUTPANEL_PASSWORD` (beheerderswachtwoord), `TOUTPANEL_FIREWALL` / `TOUTPANEL_FIREWALL_ENGINE`. De variabelen van de verouderde stackopties (`TOUTPANEL_PROFILE`, `TOUTPANEL_WEB`, `TOUTPANEL_PHP`, `TOUTPANEL_DB`, `TOUTPANEL_ACCEL`, `TOUTPANEL_FTP`, `TOUTPANEL_MAIL_ENGINE`, `TOUTPANEL_DNS`…) worden geaccepteerd maar genegeerd, net als de opties zelf.

<details>
<summary><b>Geïnstalleerde pakketten per distributie</b></summary>

- **Debian / Ubuntu**: `python3`, `python3-venv`, `python3-pip`, `git`, `curl`, `ca-certificates`, `unzip`, `tar`, `gnupg`, `lsb-release` (en `build-essential`, `python3-dev`, `libffi-dev`, `libssl-dev`, `pkg-config` buiten `x86_64` / `aarch64`).
- **AlmaLinux / Rocky / RHEL / Fedora**: `python3`, `python3-pip`, `git`, `curl`, `ca-certificates`, `unzip`, `tar`, `policycoreutils-python-utils`, `dnf-plugins-core` (en `gcc`, `make`, `python3-devel`, `libffi-devel`, `openssl-devel`, met EPEL + CRB, buiten `x86_64` / `aarch64`), `firewalld` (geïnstalleerd met `--firewall on`: cloud-images hebben noch `firewalld` noch `nft`); SELinux-contexten gedeclareerd (`httpd_sys_rw_content_t` op `/www/wwwroot`, `httpd_log_t`, `var_log_t`, `cert_t`, `httpd_config_t`, `mail_spool_t`) en booleans `httpd_can_network_connect`, `httpd_can_network_connect_db`, `httpd_can_sendmail`, `httpd_setrlimit` geactiveerd.
- **Geen stack**: Nginx / Apache, PHP, MariaDB / PostgreSQL, Redis, Certbot, Fail2ban, mail… worden niet door het installatieprogramma geïnstalleerd, maar **later** door de stack die u kiest (configuratieassistent of `toutpanel stack`; de repositories van derden, zoals Sury, PPA ondrej, Remi, EPEL of `rspamd.com`, worden daar toegevoegd). De exacte lijst voor uw server wordt getoond door `bash install.sh --dry-run` (sleutels `PK_DEPS` en `PK_BUILD`).
- **Optionele Python-modules** (standaard niet geïnstalleerd): `pymongo` (MongoDB), `wsgidav` + `a2wsgi` (WebDAV), `geoip2` (GeoIP), `python3-saml` (SAML) — `/var/toutpanel/venv/bin/pip install "pymongo>=4.6"` en daarna `systemctl restart toutpanel`.

</details>

### Windows

In PowerShell **als beheerder**:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

Het script controleert de Windows-versie en de rechten, installeert **Python 3.12** als er geen Python 3.9+ aanwezig is, maakt `C:\toutpanel\venv` aan en installeert daar het paneel, maakt het beheerdersaccount en de geheime URL aan, voegt de firewallregels toe (poort van het paneel, 80, 443, 21), maakt de geplande taak **ToutPanel** aan (automatische start als SYSTEM) en voegt `C:\toutpanel\bin` toe aan het PATH.

Om ook de webstack te installeren (**Nginx** in `C:\nginx`, **PHP 8.5** onder toezicht van het paneel, **MariaDB** als Windows-service):

```powershell
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 -OutFile install.ps1
.\install.ps1 -Stack
```

| Optie | Beschrijving |
|---|---|
| `-Port 8888` | **HTTP**-poort van het paneel |
| `-HttpsPort 8443` | **HTTPS**-poort van het paneel |
| `-Version X.Y.Z` / `-ListVersions` | een specifieke gepubliceerde versie installeren (variabele `TOUTPANEL_VERSION`) / de gepubliceerde versies tonen |
| `-Home C:\toutpanel` | map van het paneel |
| `-Stack` | installeert Nginx, PHP 8.5, MariaDB |
| `-Username`, `-Password`, `-Entrance /x` | gekozen beheerdersaccount en geheime URL (`-Password` is zichtbaar in de proceslijst: geef de voorkeur aan `$env:TOUTPANEL_PASSWORD`, `-PasswordFile BESTAND` of `-PasswordStdin`) |
| `-PythonVersion`, `-NginxVersion`, `-MariaDBVersion`, `-PhpVersion` | gedownloade versies |
| `-Source C:\pad` / `-Branch main` | lokale map (kopie van deze repository) / gedownloade branch |
| `-Update` / `-Reinstall` / `-Uninstall` | bijwerken / alles opnieuw installeren / verwijderen |
| `-Yes` | geen vragen (automatisering) |
| `-Lang xx` / `-En`, `-Fr`, `-De`, `-Es`, `-It`, `-Pt`, `-Nl`, `-Ru`, `-Zh`, `-Ar` | taal van het installatieprogramma en beginstaal van het paneel (standaard: taal van het systeem indien ondersteund, anders Engels; zie [Taal van het installatieprogramma](#taal-van-het-installatieprogramma)); met `iwr … \| iex`: `$env:TOUTPANEL_LANG = "nl"` vóór de opdracht |
| `-Help` | hulp van het script |

### Te openen poorten

| Poort | Gebruik | Door het installatieprogramma geopend |
|---|---|---|
| **8888** (configureerbaar) | interface van het paneel via **HTTP** | ja |
| **8443** (configureerbaar) | interface van het paneel via **HTTPS** (in het begin zelfondertekend certificaat) | ja (start het installatieprogramma opnieuw of open hem handmatig op een bestaande installatie) |
| **80 / 443** | websites | nee: geopend samen met de webserver, wanneer u die kiest (als ToutPanel een actieve firewall beheert) |
| 21 + 60000-60100 | FTP (ingebouwd, of de gekozen engine: passief bereik van de engine) | nee: 21 wordt geopend samen met FTP, wanneer u dat kiest; open het passieve bereik zelf |
| 25, 465, 587, 143, 993, 110, 995, 4190 | mail (SMTP, IMAP, POP3, ManageSieve) | nee: geopend samen met de mailserver, wanneer u die kiest (4190: te openen voor Sieve op afstand) |
| 53 (UDP en TCP) | DNS (BIND, PowerDNS of Knot) als u uw zones host | nee: Beveiliging › Firewall |
| 9443 / 7000 | consoles ToutWAF en SafeLine (9443), BunkerWeb (7000) | nee: met de WAF, die u daarna installeert (`toutpanel waf install`) |
| 3306 / 5432 | externe toegang tot de databases (optioneel) | nee: alleen als u dit activeert |

Vergeet de **firewall van uw hostingprovider** (beveiligingsgroep) niet: als die de poorten van het paneel (8888 en 8443) blokkeert, toont de browser niets. Met `--firewall off` (of de modus "Upstream" van Beveiliging › Firewall) raakt ToutPanel geen enkele systeemregel aan en **toont de te openen poorten** bij de provider (`toutpanel firewall ports`, kopiëren of CSV-download in de interface); met `--firewall on` opent het ze zelf en maakt een **vergrendelingsbeveiliging van 60 s** elke niet-bevestigde wijziging ongedaan die u de toegang zou ontnemen.

## Eerste start

Aan het einde van de installatie toont het script een samenvatting (hier zoals weergegeven met `--lang nl`):

```
╔══════════════════════════════════════════════════════════════════╗
║  ToutPanel is geïnstalleerd!                                     ║
╚══════════════════════════════════════════════════════════════════╝

  Paneel-URL (HTTP)         : http://203.0.113.10:8888/tp_dchwp7kmkf
  Paneel-URL (HTTPS)        : https://203.0.113.10:8443/tp_dchwp7kmkf   zelfondertekend certificaat: de browserwaarschuwing is normaal
  Gebruikersnaam            : admin_gbhjkv
  Wachtwoord                : D9nYzTSKHbX8FTqC
  Configuratieassistent     : https://203.0.113.10:8443/tp_dchwp7kmkf#/setup?token=npSj7xpVzJOI8weJl8R00AdQ18MHYn8YIJCbOYi43B8
  Met deze link (24 u, eenmalig) kunt u het adres van het paneel en de hierboven gegenereerde gebruikersnaam en het wachtwoord wijzigen.
  Nieuwe link: toutpanel setup-link
  Softwarestack             : niet geïnstalleerd: te kiezen in de configuratieassistent (#/setup) of met toutpanel stack plan | apply
  Volgende stap: de softwarestack kiezen (webserver, PHP, databases, mail, DNS…) in de configuratieassistent (link hierboven), of met: toutpanel stack plan | toutpanel stack apply

  Deze gegevens zijn opgeslagen in: /var/toutpanel/data/install-info.txt
  De URL bevat de beveiligde toegang: zonder deze antwoordt het paneel met 404.
```

1. **Noteer de volledige URL** (HTTP en HTTPS): die bevat de **beveiligde toegang** (`/tp_…`). Zonder die antwoordt het paneel `404 Not Found`, waardoor het onzichtbaar blijft voor scans. `toutpanel info` toont ze opnieuw. Het HTTPS-certificaat is in het begin **zelfondertekend**: de browserwaarschuwing is normaal; de configuratieassistent wordt via HTTPS geopend zodat zijn token niet onversleuteld over het netwerk gaat.
2. **Open de link "Configuratieassistent"** (`#/setup?token=…`, 24 u geldig, eenmalig te gebruiken): in **negen stappen** en zonder aan te melden vervangt u de gegenereerde waarden door de uwe (gebruikersnaam, wachtwoord, poort, beveiligde toegang, hostnaam, taal, modus, thema, hoofdkleur en dichtheid), en **kiest u daarna het profiel van uw server en stelt u de stack samen** (profiel, samenstelling met architectuurschema, samenvatting en hervatbare installatie) en **wie de firewall beheert** (ToutPanel, upstream of later). Link verlopen? `toutpanel setup-link` maakt een nieuwe aan. De assistent blijft bereikbaar na het aanmelden (startpagina › Snelkoppelingen).
3. **Beveilig het account**: tweestapsverificatie (TOTP) en, indien mogelijk, een WebAuthn-beveiligingssleutel; toegestane IP's als u een vast IP hebt; erkend HTTPS-certificaat (Instellingen › Toegang & interface, Let's Encrypt als een domein naar de server verwijst) en, als u wilt, doorverwijzing van HTTP naar HTTPS.
4. **Maak een eerste site aan**: Websites › Nieuwe site (of de knop **Assistent** voor site + database + certificaat + mailboxen), laat de DNS naar de server verwijzen, en kies daarna het slotje › Let's Encrypt en "HTTPS afdwingen".
5. **Activeer de beschermingen**: WAF › Toepassen (of WAF › Engine › ToutWAF installeren in de editie Professioneel), firewallregels (Beveiliging › Firewall), geplande dagelijkse back-up, waarschuwingen (Instellingen › Waarschuwingen).
6. **Controleer de server**: Systeem › Diagnose (844 controles, automatische reparaties met voorbeeldweergave) en, op elke pagina, de knop **Assistent** om stap voor stap een site, een database, een mailbox, een back-up of de firewall te configureren met een echte test aan het einde.
7. **Laat de stack op elk moment evolueren**: Instellingen › Softwarestack (werkelijke status, een component toevoegen, een PHP-versie, een engine), pagina Versnellers, tabbladen Engine van de pagina's FTP, DNS en Mailserver.

## Bijwerken

Alle methoden behouden accounts, instellingen, sites, databases en software.

- **Vanuit het paneel**: **Updates › Paneel** toont de geïnstalleerde versie, het gevolgde kanaal, de beschikbare versies en de release-notities. **Bijwerken** maakt eerst een back-up van `settings.json`, de database van het paneel en de huidige versie (`<home>/data/updates/<datum>/`), installeert de wheel van de nieuwe versie, migreert de database en herstart; het paneel controleert daarna zijn gezondheid en **keert zelf terug naar de vorige versie** bij een mislukking. **Terug naar de vorige versie** blijft op elk moment beschikbaar.
- **Via de opdrachtregel**:

  ```bash
  toutpanel update --check              # geïnstalleerde versie, beschikbare versie, release-notities
  toutpanel update                      # de versie van het gevolgde kanaal installeren
  toutpanel update --channel dev        # de ontwikkelbranch volgen
  toutpanel update --rollback           # terug naar de vorige versie (--restore-data: ook de gegevens)
  ```

- **Met het installatiescript**: opnieuw gestart op een reeds ingerichte server schakelt `install.sh` over op updatemodus (back-up van `data/` in `<home>/backup/panel-update-<datum>/`, nieuwe wheel, `toutpanel migrate`, herstart). De stack wordt nooit aangeraakt (de verouderde stackopties worden genegeerd): wijzig hem met `toutpanel stack`; de bestaande firewall wordt nooit gewijzigd. Onder Windows: `.\install.ps1 -Update`.

## Verwijderen

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --uninstall
```

Verwijdert de service, `/var/toutpanel` (of de gedetecteerde installatie, bijv. `/www/toutpanel`: paneel, Python-omgeving, logboeken, certificaten), `/usr/local/bin/toutpanel` en de door het paneel gegenereerde Nginx- / Apache-configuraties. De gegevens van het paneel worden eerst gearchiveerd in `/root/toutpanel-backup-<datum>.tar.gz`. **De sites (`/www/wwwroot`), de databases en de software van de stack blijven staan.** Voeg `--yes` toe om niet te hoeven bevestigen.

Onder Windows: `.\install.ps1 -Uninstall` (gegevens gearchiveerd in `C:\toutpanel-backup-<datum>.zip`, sites verplaatst naar `C:\toutpanel-wwwroot-<datum>`, Nginx, PHP en MariaDB behouden).

## Handmatige installatie vanuit een wheel

Voor bijzondere omgevingen, zonder het script. Kies de wheel die bij uw interpreter past (`cp311` voor Python 3.11, enz.):

```bash
git clone --depth 1 https://repo.qu3ntin.com/toutpanel/toutpanel.git /var/toutpanel/src
python3 -m venv /var/toutpanel/venv
. /var/toutpanel/venv/bin/activate          # Windows: venv\Scripts\activate
TAG=$(python -c 'import sys;print(f"cp{sys.version_info[0]}{sys.version_info[1]}")')
(cd /var/toutpanel/src/dist && sha256sum -c --ignore-missing SHA256SUMS)
pip install /var/toutpanel/src/dist/toutpanel-*-$TAG-none-any.whl
# of, voor Python 3.12: pip install dist/toutpanel-0.9.13-cp312-none-any.whl
export TOUTPANEL_HOME=/var/toutpanel         # Windows: $env:TOUTPANEL_HOME="C:\toutpanel"
toutpanel setup --username admin --password 'MijnWachtwoord' --entrance /mijn-toegang
toutpanel run
```

Door de kloon in `<home>/src` te bewaren, werkt daarna `toutpanel update` (kanalen en terugdraaien). `toutpanel service install` maakt de systemd-service (of de geplande taak van Windows) aan.

## Probleemoplossing

| Symptoom | Oplossing |
|---|---|
| `404 Not Found` bij het openen van het paneel | de URL bevat de beveiligde toegang niet: `toutpanel info` toont de volledige URL; `toutpanel entrance /nieuw-pad` wijzigt die |
| de browser toont niets op de poort van het paneel | firewall van de hostingprovider dicht, of poort gewijzigd: open de poort, controleer hem met `toutpanel info`; `toutpanel port N` om hem te wijzigen |
| wachtwoord kwijt of 2FA onbereikbaar | `toutpanel passwd` (nieuw wachtwoord gegenereerd) of `toutpanel passwd 'Nieuw' --disable-2fa` |
| het paneel start niet | `systemctl status toutpanel`, `journalctl -u toutpanel -n 50` en `<home>/logs/panel.log`; `toutpanel check` voor de diagnose van de machine |
| `Het paneel reageert na 30 s niet op poort …` | trage of mislukte start: dezelfde logboeken, daarna `systemctl restart toutpanel` |
| `[ToutPanel] Fout op regel N (code C): …` | een opdracht van het installatieprogramma is mislukt (repository, pakket, service): herstel de oorzaak en start opnieuw met `--update` |
| `Python 3.9+ vereist.` of geen wheel voor deze Python | installeer `python3.11` of `python3.12` (pakket van de distributie) en start opnieuw |
| site of PHP geweigerd onder Alma / Rocky / RHEL / Fedora | SELinux: `toutpanel selinux` declareert de contexten opnieuw (met name na een wijziging van map) |
| een service of site faalt zonder duidelijke melding onder SELinux | `ausearch -m avc,user_avc -ts recent` toont de weigeringen, waarna `audit2why` ze uitlegt (`ausearch -m avc,user_avc -ts recent \| audit2why`); het laboratorium `scripts/lab/alma_selinux.sh` van de ontwikkelrepository speelt het gevalideerde parcours opnieuw af |
| een service antwoordt niet, een site wordt niet weergegeven, e-mails komen niet aan | Systeem › Diagnose: profielen "Mijn site wordt niet weergegeven" en "Mijn e-mails komen niet aan", of `toutpanel diag run --profile …` |
| Windows: "Start PowerShell als administrator." | rechtsklik › Als administrator uitvoeren; `Set-ExecutionPolicy Bypass -Scope Process -Force` vóór het script |

### Handige opdrachten

```
toutpanel info                      volledige URL, gebruikersnaam, oorspronkelijk wachtwoord
toutpanel check                     diagnose: OS, Python, rechten, systemd, SELinux, firewall, webserver, PHP, MariaDB, poort
toutpanel setup-link                nieuwe link naar de configuratieassistent (24 u, eenmalig)
toutpanel passwd [WW] [--disable-2fa]
toutpanel username NAAM             de beheerder hernoemen
toutpanel port N                    de poort wijzigen (herstart nodig)
toutpanel entrance [/pad]           de beveiligde toegang instellen of uitschakelen
toutpanel ssl on|off                HTTPS van het paneel (zelfondertekend certificaat)
toutpanel start|stop|restart|status
toutpanel service install|uninstall
toutpanel selinux | apparmor        SELinux-contexten / AppArmor-profielen
toutpanel php install|remove VERSIE [--extensions a,b]
toutpanel waf status|install|remove|sync [toutwaf|bunkerweb|safeline]
toutpanel waf update|links|doctor toutwaf   update, links van de console, diagnose van ToutWAF
toutpanel waf connect|disconnect toutwaf    een externe ToutWAF koppelen / ontkoppelen (token via TOUTPANEL_WAF_TOKEN of standaardinvoer)
toutpanel stack profiles|plan|apply|status  stack-samensteller (--profile, --web, --php, --db… ; plan en --dry-run wijzigen niets)
toutpanel firewall status|mode|enable|ports firewall: modus paneel / upstream, bij de provider te openen poorten
toutpanel compat [--json]           ondersteunde distributies en niveau van deze server
toutpanel accel …                   versnellers (Varnish, Memcached, JIT, Zstandard, HTTP/3)
toutpanel ols|caddy|litespeed …     alternatieve webservers: status, install, switch, test, reload, unsupported
toutpanel runtimes list|install|remove   versies van Node.js, Python, Go, Java, Ruby, .NET
toutpanel isolation status|sync|restart  isolatie van accounts (PHP-FPM per account, isolatie)
toutpanel diag list|run|fix|report|runs  Diagnose (--category, --profile, --json)
toutpanel cron list|add|del|run|backend  geplande taken en planner (intern, systemd-timers, cron)
toutpanel backup list|run|restore|encryption|decrypt|extract|restore-server
toutpanel dns engine [NAAM] | mail engine [NAAM]   DNS- / mail-engine (met --dry-run en --rollback)
toutpanel update [--check] [--channel stable|dev] [--rollback]
toutpanel node enroll [--master URL] | status
toutpanel licence status|activate SLEUTEL|deactivate|refresh
toutpanel site|account|db|mail|dns|ftp|task …   bedrijfsopdrachten (--json)
```

Volledige referentie: [Opdrachtregel](https://toutpanel.com/docs/reference/cli/) · [REST-API](https://toutpanel.com/docs/reference/api/) · [Foutcodes](https://toutpanel.com/docs/reference/codes-erreur/).

## Kanalen

| Kanaal | Inhoud | Installatie | Daarna |
|---|---|---|---|
| **stable** (standaard) | laatst gepubliceerde versie, tag `vX.Y.Z` op de branch [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main) | `install.sh` | Updates › Paneel of `toutpanel update` |
| **dev** | branch [`dev`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/dev): nog niet gepubliceerde nieuwigheden, niet gegarandeerd | `install.sh --channel dev` | `toutpanel update --channel stable` om terug te keren |

## Bekende beperkingen

Om transparant te zijn over wat minder goed gedekt is. De details per functie staan in de [secties](#functies) en in de tabel [Wat echt getest, gesimuleerd of niet getest is](#wat-echt-getest-gesimuleerd-of-niet-getest-is).

**Platformen en distributies**

- De functietests zijn uitgevoerd onder **Ubuntu 24.04**. Het volledige installatieparcours (minimale installer, standaardstack Nginx + PHP + MariaDB, site, zelfondertekend SSL, systeemupdate, herstart, de-installatie) is met succes uitgevoerd in virtuele QEMU-machines onder **Ubuntu 22.04, Ubuntu 24.04, Debian 12 en Debian 13** (zonder hardwareversnelling, dus zonder prestatiemetingen; één enkele node; minimaal "cloud"-image). **AlmaLinux 9.8 en 10.2 met SELinux Enforcing** zijn gevalideerd in een ouder laboratorium (4 oktober 2026: 69/69 en 68/68 controles, 0 AVC-weigeringen, inclusief herstart), vóór de minimale installer: dat parcours moet opnieuw worden uitgevoerd. **AlmaLinux 8, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11 en Ubuntu 26.04 worden herkend maar zijn nog niet gevalideerd: hun tests lopen.** Het niveau "volledig" van de distributies is het **voorziene** niveau, geen garantie. Apache, OpenLiteSpeed, Caddy, Exim, ProFTPD, vsftpd, PostgreSQL, multi-server, ToutWAF, Docker en de PHP-FPM-isolatie per account met SELinux worden door deze laboratoria niet gedekt (verschillende zijn apart uitgeprobeerd onder Ubuntu 24.04: zie de tabel). De architectuur `aarch64` is niet gevalideerd. Een echte machine, een ander SELinux-beleid (MLS, aangepast) of modules van derden kunnen andere weigeringen veroorzaken (`ausearch -m avc,user_avc -ts recent` en daarna `audit2why`). Valideer op een testserver vóór productie. Arch, Alpine, openSUSE en Amazon Linux werken op **beperkt niveau** (PHP van het systeem, één enkele versie, zonder repositories van derden), **zonder te zijn getest**.
- **ARM64**: het gecompileerde paneel is portabel en zijn afhankelijkheden bestaan voor ARM64, maar er is geen enkele volledige installatie op deze architectuur gevalideerd. 32-bitsarchitecturen zijn op beperkt niveau.
- **Windows** is minder beproefd dan Linux: geen mailserver, geen `chmod` in het bestandsbeheer, PHP door het paneel uitgevoerd als `php-cgi`, geen isolatie per systeemgebruiker, geen PHP-FPM-service per account en geen isolatie, geen cgroup-limieten, taken van klanten geweigerd, IIS slechts basaal ondersteund (geef de voorkeur aan Nginx), vereenvoudigde terminal zonder de module `pywinpty`, stack-samensteller voorbehouden aan Linux, **geen LiteSpeed Enterprise** (`-AcceptLitespeedLicense` wordt geweigerd).

**Stabiel kanaal en ontwikkelaarskanaal** (de stabiele versie bevat geen enkele experimentele functie)

- **Voorbehouden aan het ontwikkelaarskanaal**: de ToutWAF-installatie door de stack (nooit met een echte ToutWAF geprobeerd) en de bèta- of gegenereerde Store-modules. In de stabiele versie zijn ze onzichtbaar en overal geweigerd: API (403, `error.code = experimental_unavailable`), opdrachtregel (afsluitcode 3), assistent en stackcomposer; het koppelen aan een bestaande ToutWAF blijft mogelijk. Apache + mod_php is **beschikbaar en stabiel** (echt getest op AlmaLinux 10, `toutpanel modphp enable`). **Echt getest en daarna stabiel gemaakt** op AlmaLinux 9 en Debian 12 (systemd-containers, rapporten in `scripts/lab/reports/`): Caddy, Varnish, MySQL (distributie en Oracle-repository), Percona Server, Gitea, LiteSpeed Enterprise (officiële proefperiode van 15 dagen) en de SOGo-webmail; het profiel „Klassieke LAMP” blijft op MariaDB. Sinds 0.6.1 niet meer experimenteel, na echte tests onder Ubuntu 24.04 (zonder systemd; Red Hat-familie en IPv6 niet uitgeprobeerd): OpenLiteSpeed, LSCache, HTTP/3, Zstandard (er is een Nginx-module nodig die in de standaardpakketten ontbreekt), injectie van de Matomo-tag (Nginx), Exim, Pure-FTPd, ProFTPD, vsftpd, alleen SFTP, SpamAssassin met amavis (Debian / Ubuntu), phpMyAdmin, Adminer en de .NET-runtime.
- **LiteSpeed Enterprise**: commercieel product. Echt getest met de officiële proefperiode van 15 dagen (sleutel zonder account gedownload) op AlmaLinux 9 en Debian 12: LiteSpeed 6.3.7 geïnstalleerd met het officiële installatieprogramma, proeflicentie bevestigd door LiteSpeed Technologies, vhost, LSPHP, `.htaccess`, soepel herladen, HTTPS, terug naar Nginx en verwijdering (36 controles op elk van de twee systemen, rapport `scripts/lab/reports/litespeed-2026-10-24.md`). Voorbehouden: vanuit de testsandbox was de licentieserver alleen bereikbaar via een transportrelay (`scripts/lab/license_shim.py`, die geen enkel antwoord verzint); de (gratis) Starter- of een betaalde licentie is niet geprobeerd; de ingebouwde WAF, ModSecurity, landfiltering en de verbindingslimiet worden niet ondersteund; `aarch64`, actieve SELinux en HTTP/3 niet uitgevoerd; het bijwerken van een bestaande LiteSpeed-installatie wordt geweigerd. Installatie: `toutpanel stack apply --web litespeed[:6.3] --accept-litespeed-license` (**verplichte** optie; `install.sh` installeert geen webserver meer en negeert haar); alleen Linux, **Windows beheert LiteSpeed niet**. Enterprise wordt nooit zonder licentie geïnstalleerd (serienummer, eventueel met `--license-file` uit een bestand gelezen, of een uitdrukkelijk aangevraagde officiële proefperiode); zonder licentie installeert `toutpanel litespeed install --edition free` (of `--web litespeed:free`) OpenLiteSpeed, de gratis editie van LiteSpeed.
- **Caddy**: echt getest met Caddy 2.11 op AlmaLinux 9 (COPR) en Debian 12 (officiële apt-repository): installatie, PHP-FPM, SSL (zelfondertekend certificaat), HTTP/3, herladen zonder onderbreking, update, terug naar Nginx en verwijdering (30 controles per systeem, rapport `scripts/lab/reports/caddy-2026-10-24.md`), en op Ubuntu (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, onderhoud); **niet uitgevoerd** op Fedora, Arch, Alpine en SUSE, noch met een echte ACME-uitgifte; de ingebouwde WAF, ModSecurity, landfiltering, verbindingslimiet, FastCGI-cache, Brotli, `.htaccess` en Nginx-/Apache-richtlijnen worden niet nagebootst (lijst getoond door `toutpanel caddy unsupported`). Minimale versie: Caddy 2.8 (de versies 2.6 en 2.7 worden geweigerd).
- **OpenLiteSpeed**: de ingebouwde WAF van het paneel, ModSecurity, landfiltering en de verbindingslimiet per site zijn niet van toepassing (gemeld door de interface); plaats een externe WAF ervoor. Distributies: Debian / Ubuntu en Red Hat-familie 8 tot 10.

**Beveiliging en isolatie**

- **De isolatie van accounts is een GEDEELTELIJK equivalent van CageFS**: systeemgebruiker per account, PHP-FPM-service per account (optie), systemd-hardening en isolatie van het bestandssysteem (bind mounts + bubblewrap); de kernel en het netwerk blijven gedeeld. De cgroup-limieten dekken PHP-verzoeken **alleen** met de PHP-FPM-service per account (optie, standaard uitgeschakeld); de limiet van gelijktijdige verbindingen geldt alleen met Nginx. **Niet getest**: SELinux enforcing met de isolatie, echte cgroups v2 met toegepaste limieten, een hele server onder echte systemd.
- **Ingebouwde WAF**: steunt op de native directives van Nginx / Apache en **analyseert de body van POST-verzoeken niet**; voor een volledige inspectie voegt u ToutWAF toe (aanbevolen), ModSecurity + OWASP CRS, BunkerWeb of SafeLine (editie Professioneel). ToutWAF (console, externe modus), BunkerWeb en SafeLine zijn niet met echte diensten getest.
- **Antimalware**: ImunifyAV / Imunify360 worden nooit door het paneel geïnstalleerd (producten van derden onder licentie) en hun integratie is getest met een gesimuleerde CLI; Linux Malware Detect wordt handmatig geïnstalleerd.
- **Firewall**: een upstream firewall is niet zichtbaar voor het paneel (Fail2ban-bans blijven lokaal); de vergrendelingsbeveiliging beschermt tegen verlies van netwerktoegang maar vervangt de noodconsole van uw hostingprovider niet.
- **Toegankelijkheid**: het paneel **streeft naar** WCAG 2.1 AA maar **er is geen volledige audit uitgevoerd**; de AA-conformiteit is niet aangetoond.

**E-mail, DNS, SSL**

- **Mail**: een betrouwbare mailserver veronderstelt een vast publiek IP, een correct reverse DNS en poorten 25 / 465 / 587 die niet door de provider worden geblokkeerd; Exim heeft geen berichttracering en geen mailinglijsten; de verzendlimiet van PHP-`mail()` dekt geen script dat rechtstreeks `sendmail` aanroept of een SMTP-verbinding opent; BIMI: keten van het VMC niet geverifieerd; DANE: DNSSEC-ondertekening niet geverifieerd; ontvangen DMARC-rapporten worden niet geanalyseerd.
- **DNS**: de API's van de providers (Cloudflare, OVH, Route 53, PowerDNS) en het cluster van secundaire servers zijn alleen met simulaties getest; de rotatie van de DNSSEC-sleutels van PowerDNS gebeurt buiten het paneel; de PTR bij de IP-provider is niet te automatiseren.
- **SSL**: er is geen enkele echte uitgifte bij Let's Encrypt, ZeroSSL of Buypass uitgevoerd (tests met Pebble); DNS-01 vereist dat de zone door het paneel wordt beheerd.

**Databases, bestanden, applicaties**

- **Databases**: PostgreSQL en de SQL-beheerlaag van MariaDB / MySQL zijn getest met een gesimuleerde uitvoerder; MySQL van Oracle en Percona zijn nooit via de pakketbeheerder geïnstalleerd (hun werking onder het paneel is uitgeprobeerd op privé-instanties); de root-inloggegevens van de engines worden onversleuteld opgeslagen in `settings.json` (rechten 0600); `mongodump` toont het wachtwoord als opdrachtargument; pgAdmin is niet geïntegreerd (Adminer bedient PostgreSQL).
- **Optionele modules**: MongoDB (`pymongo`), WebDAV (`wsgidav` + `a2wsgi`), GeoIP (`geoip2` + MaxMind-database) en SAML (`python3-saml`) vereisen de installatie van een extra Python-module (zie [Volledige installatie](#volledige-installatie)).
- **Runtimes**: Go en Java gesimuleerd (.NET 8 echt uitgeprobeerd), Ruby niet gecompileerd, systemd-units van applicaties niet echt gestart; **Matomo** (statistieken) alleen uitgeprobeerd met een echte instantie 5.14 (Nginx-injectie); CMS-installaties getest met gesimuleerde downloads, behalve WordPress (echte installatie); echte GitHub en GitLab nooit benaderd.
- **Geplande taken**: systemd-timers nooit echt afgegaan; met de interne planner wordt niets uitgevoerd wanneer het paneel is gestopt.

**Back-ups, migratie, hoge beschikbaarheid**

- **Back-ups**: restic, S3, Backblaze B2 en rclone zijn nooit uitgevoerd tegen echte diensten; rsync en Borg 1.2.8 getest lokaal en via een tijdelijke `sshd`, nooit naar een externe server; de naam van een versleuteld archief is onversleuteld; rsync "tree" is onversleuteld; de "volledige server" bevat noch het systeem, noch de pakketten, noch de bestandseigenaren.
- **Migratie**: de importers van cPanel, Plesk en DirectAdmin zijn alleen getest op nagemaakte archieven; de overdracht tussen servers is nooit op twee fysieke servers geprobeerd; Maildir via HTTPS-archief; live modus beperkt tot sites, databases en zones.
- **Multi-server en hoge beschikbaarheid**: getest met gesimuleerde nodes en services; **geen enkele VRRP-failover, geen enkele Dovecot- of databasereplicatie, geen enkel GlusterFS-volume en geen enkele NFS-mount is tussen twee echte machines geprobeerd**; het hoofdpaneel (master) en de frontend van een webgroep blijven enkelvoudig; de opschorting van een account op de master wordt niet doorgevoerd naar zijn spiegelaccounts; de externe WAF en de statistieken worden op elke node geconfigureerd.

**Commercieel, talen, documentatie**

- **Facturatie en gateways**: Stripe en PayPal nooit getest tegen de echte diensten; de 200 gateways van de Marketplace zijn "gegenereerd" (nooit uitgeprobeerd met de echte dienst); de WHMCS-module is alleen in een simulator uitgevoerd; Blesta en HostBill alleen via unittests met nepklassen; alleen FOSSBilling, WooCommerce, PrestaShop en Easy Digital Downloads zijn in het echte platform uitgevoerd.
- **Talen**: "10 talen" duidt de **interface**, de servermeldingen en de installatieprogramma's aan. De **documentatie** bestaat in elk van de 9 andere talen dan het Frans, Engels inbegrepen; op 14 november 2026 zijn de recente gidsen over mailengines nog niet vertaald en zijn ongeveer twintig pagina's (vooral de gegenereerde referenties) gemarkeerd als „vertaling mogelijk verouderd” (`scripts/docs_i18n.py status`). De gegenereerde referentiepagina's (servermeldingen…) laten nog niet vertaalde meldingen in het Frans. Enkele dynamisch samengestelde servermeldingen blijven in het Frans.
- **Compliance**: "gelokaliseerde gegevenshosting" is slechts een informatief veld, zonder technische beperking; de standaardretentie van logboeken (90 dagen) moet worden verhoogd als u een langere wettelijke verplichting hebt.
- **API en CLI**: de CLI dekt niet de hele API.

## Versies en downloads

**Version 0.6.1** (2026-10-11) — **stabiel kanaal zonder experimentele functies, gratis LiteSpeed en echte tests**: de stabiele versie bevat geen enkele experimentele functie meer (Caddy, LiteSpeed Enterprise, Varnish, MySQL van Oracle, Percona Server, SOGo, de installatie van ToutWAF door de stack en de bèta- of gegenereerde Store-modules zijn voorbehouden aan het ontwikkelaarskanaal: onzichtbaar, geweigerd door de API met code 403 `experimental_unavailable` en door de opdrachtregel met code 3); gratis LiteSpeed inbegrepen: `toutpanel litespeed install --edition free` (of `--web litespeed:free`) installeert OpenLiteSpeed, en LiteSpeed Enterprise wordt nooit meer zonder licentie geïnstalleerd; het volledige installatieparcours (minimale installer, paneel, standaardstack, PHP-site met database, zelfondertekend SSL, systeemupdate, herstart, de-installatie) is uitgevoerd in virtuele QEMU-machines onder **Ubuntu 22.04, Ubuntu 24.04, Debian 12 en Debian 13**, wat verschillende gebreken aan het licht bracht die zijn verholpen (apt-vergrendeling die bij de eerste start vastgehouden wordt, Fail2ban zonder syslog-journaal onder Debian, de-installatie, time-out van de systeemupdate); echte tests halen het label "experimenteel" weg bij OpenLiteSpeed, LSCache, HTTP/3, Zstandard, de injectie van de Matomo-tag, Pure-FTPd, ProFTPD, vsftpd, alleen SFTP, Exim + Dovecot, SpamAssassin (amavis), phpMyAdmin, Adminer en de .NET-runtime, met talrijke verholpen gebreken (Caddy zonder systemd, omschakelen naar OpenLiteSpeed, antispam van amavis, herstel onder MySQL 9, afgebroken downloads…); standaardfoutpagina's en de pagina "server zonder site" nu ook onder Caddy en OpenLiteSpeed; de instellingen van de vroegere standaardstack overgenomen door de samensteller. Echt bewezen onder Ubuntu 22.04 en 24.04 en Debian 12 en 13 (virtuele machines zonder hardwareversnelling, één enkele node, standaardstack); AlmaLinux, Rocky Linux, Fedora, openSUSE, Alpine, Arch, Debian 11, Ubuntu 26.04 en Windows worden **herkend maar zijn nog niet gevalideerd (tests lopen)**; een echte ToutWAF en een gevalideerde LiteSpeed Enterprise-licentie zijn nooit uitgeprobeerd; er wordt geen detectiepercentage op echte malware aangekondigd.

**Version 0.6.0** (2026-10-10) — **configuratieassistent, sitebeveiliging en uiterlijk vernieuwd**: keuze van de bescherming (ToutWAF, de WAF van het paneel of geen) helemaal aan het begin van de configuratieassistent; het paneel biedt nog uitsluitend aan wat echt op de distributie te installeren is (matrix gelezen uit de repositories van Debian, Ubuntu, AlmaLinux, Rocky, Fedora, Alpine…, met de reden en het alternatief); sterkere WAF (OWASP CRS 4.x, virtuele patches, IP-reputatie) en antimalware met zelftest; opnieuw ontworpen, aanpasbare standaardpagina's van sites; phpMyAdmin en Adminer zonder domeinnaam, met eenmalige aanmelding; logo en laadscherm van ToutPanel, gecentreerd ingeklapt menu; installatieprogramma teruggebracht tot het paneel alleen (de stack wordt daarna geïnstalleerd met de configuratieassistent of `toutpanel stack`); opmaakcorrecties (terminal in het Arabisch, mobiel) en vertaalcorrecties (≈ 600 catalogusteksten en 305 assistententeksten) uit een testrun van 947 weergaven en 1030 API-aanroepen. Echt aangetoond op Ubuntu 24.04; AlmaLinux, Rocky, Debian, Windows en een echte ToutWAF zijn met deze versie nooit geprobeerd; er wordt geen detectiepercentage op echte malware beweerd.

**Version 0.5.6** (2026-10-09) — **alle back-upbestemmingen die een groot paneel nodig heeft**: Azure Blob, Google Cloud Storage, OpenStack Swift, restic REST-server, WebDAV (Nextcloud, ownCloud, SharePoint), SMB, OneDrive, Dropbox, Box, pCloud en een vijftiental S3-aanbieders (Wasabi, Cloudflare R2, Scaleway, OVH, Hetzner…); startpagina: serverbronnen op twee regels zonder geflikker en een regel Analytics in de tellers; **Persoonlijke editie: 3 sites** (bestaande sites blijven actief); het initiële wachtwoord wordt niet meer in het systemd-journal geschreven; links "ToutWAF openen" bevatten nu het geheime pad van de console. Echt aangetoond (restic 0.16 en rclone 1.60): lokale map, REST-server, WebDAV, FTP, SFTP, S3 (moto-server) en SMB (Samba); Azure, Google Cloud Storage, Swift, OneDrive, Dropbox, Box, pCloud en de genoemde S3-aanbieders zijn nooit tegen de echte dienst geprobeerd.

**Version 0.5.5** (2026-10-09) — **systeemupdates gestart vanuit het paneel worden niet meer geblokkeerd** door de systemd-unit (`RestrictSUIDSGID`, `ProtectClock`, `ProtectKernelTunables` verwijderd): waargenomen geval, `dnf upgrade sudo` mislukte op AlmaLinux 10. Bestaande installaties worden hersteld zonder herinstallatie (door het paneel geschreven aanvullend bestand), pakketopdrachten lopen via `systemd-run` wanneer het paneel beperkt is, en de fout wordt uitgelegd. Aangetoond met een echte systemd en dpkg; echte rpm, dnf en AlmaLinux hier niet geprobeerd.

**Version 0.5.4** (2026-10-06) — **de HTTPS-poort van het paneel wordt automatisch geopend** in een reeds actieve firewall (waargenomen geval: AlmaLinux 10 met `firewalld`, installatie aangestuurd door ToutWAF, paneel onbereikbaar); nieuw commando `toutpanel firewall open-panel`, poortstatus in `firewall status` en `waf status`, blok `firewall` in `--result-json`. Een expliciet `--firewall off` of `--firewall later` blijft gerespecteerd, met een waarschuwing. Aangetoond met simulatie: geen echte AlmaLinux, Debian of Ubuntu geprobeerd.

**Version 0.5.3** (2026-10-06) — verzoeken van het ToutWAF-team na echte tests op AlmaLinux 10: toepassen van **één enkele DNS-zone** met het ToutWAF-token (`dns.zone_apply`, alleen zones die hetzelfde token heeft aangemaakt) en een **deterministische PHP-versie** bij de installatie (geen stille terugval naar 8.3 meer na een netwerkfout; `--php-fallback` staat dit toe; `stack.php` in `--result-json`). Er is niets geprobeerd tegen een echt ToutWAF of een echte Remi-repository: gedrag aangetoond met simulatie.

**Version 0.5.2** (2026-10-06) — **PHP 8.5** native ondersteund en standaard voorgesteld bij **nieuwe** installaties (valt terug op 8.4 en dan 8.3 als de repository van de distributie het niet publiceert; geen bestaande site of stack wordt gewijzigd), ingebouwde OPcache correct afgehandeld, extensiecatalogus en installatieprogramma's gecorrigeerd op basis van de repositories. Een echte PHP 8.5-installatie is hier niet geprobeerd: alleen repositorymetadata is gecontroleerd.

**Version 0.5.1** (2026-10-06) — verzoeken van het ToutWAF-team na echte installatietests: vingerafdruk van het paneelcertificaat in de heartbeat, `--waf-strict`, `toutpanel uninstall`, `toutpanel waf connect --json` en `--lang`, duidelijkere API-fouten (`Retry-After`, geweigerd adres), directe link naar het SSL-tabblad van een site, controle van de vertrouwde proxy, gepubliceerde installatieopties.

**Version 0.5.0** (2026-10-06) — sectie **Analytics** (bezoekers online, wereldkaart, DB-IP-geolocatie), **ToutWAF-integratie** (aanmaken van sites, SSL aangestuurd vanuit ToutWAF, sectie "Webserver", API-mogelijkheden, voortgang van taken), beveiligingsfixes (API-tokens, logboeken, TLS-privésleutel, Analytics), vertalingen in de 10 talen.

**Version 0.4.0** (2026-10-04) — gelijktijdig HTTP en HTTPS, installatie van een specifieke versie, `/var/toutpanel` standaard, door het paneel of upstream beheerde **firewall**, **stack-samensteller** en configuratieassistent in 9 stappen, **FTP-, DNS- en mail**-engines, webservers **OpenLiteSpeed, Caddy en LiteSpeed Enterprise** en **versnellers** (deels experimenteel), **externe ToutWAF**, **isolatie van accounts** (gedeeltelijk equivalent van CageFS), **runtimes per site**, **versleutelde en incrementele back-ups, rsync en Borg**, uitgebreid **berichtenverkeer** (DMARC, BIMI, DANE, beperkte PHP-`mail()`, SpamAssassin, SOGo), uitgebreide **migratie**, **hoge beschikbaarheid** (zwevend IP, gedeelde opslag, gerepliceerde mail), **Diagnose met 844 controles**, **16 begeleide assistenten**, vertaalde servermeldingen, **Marketplace met 800 modules**, uitgebreide compatibiliteit met distributies, meertalig installatieprogramma met stackopties. Vorige stabiele versie: 0.3.1 (CMS, ToutWAF, thema Horizon). Volledige notities in [CHANGELOG.md](CHANGELOG.md), ook getoond door het paneel vóór een update.

| Bestand | Inhoud |
|---|---|
| `install.sh`, `install.ps1` | installatieprogramma's voor Linux en Windows |
| `dist/toutpanel-0.9.13-cp3XY-none-any.whl` | het paneel, **één wheel per CPython-versie**: `cp39`, `cp310`, `cp311`, `cp312`, `cp313`, `cp314` (elk 20 tot 28 MB, alleen bytecode, portabel tussen Linux / Windows) |
| `dist/manifest.json` | versie, bouwdatum, ondersteunde Python-versies, grootte en SHA-256 van elke wheel |
| `dist/SHA256SUMS` | controlesommen van de wheels (automatisch geverifieerd door het installatieprogramma en door `toutpanel update`) |
| `version.json` | gepubliceerde versie en datum, minimale Python, beschikbare wheels: gelezen door de pagina Updates |
| `CHANGELOG.md`, `LICENSE` | release-notities, gebruikslicentie |
| `screenshots/` | schermafbeeldingen van deze README |

De wheels handmatig verifiëren:

```bash
cd dist && sha256sum -c SHA256SUMS
```

Stabiele versies krijgen de tag `vX.Y.Z` op `main`; pre-releases hebben geen tag en worden op `dev` gepubliceerd (vind ze terug met `install.sh --list-versions`); elke publicatie is één enkele commit.

## Licentie

ToutPanel is **eigen software** (propriëtair), verspreid onder de **[ToutPanel-licentie (EULA)](LICENSE)** (Frans, dat voorrang heeft, daarna Engels; SPDX-identificatie `LicenseRef-ToutPanel-EULA`). U mag het op uw eigen servers installeren en gebruiken binnen de grenzen van uw abonnement ([prijzen](https://toutpanel.com/tarifs)) en modules, plug-ins en thema's schrijven met de meegeleverde interfaces; doorverkopen, verder verspreiden en het omzeilen van de licentiecontrole zijn verboden. Onderdelen van derden blijven onder hun eigen licenties: zie [Licentie en dankwoord](https://toutpanel.com/docs/legal/licence/). Samenvatting in gewone taal: [toutpanel.com/licence.php](https://toutpanel.com/licence.php).

---

<div align="center">

**[toutpanel.com](https://toutpanel.com)** · **[Documentatie](https://toutpanel.com/docs/)** · **[Tarieven](https://toutpanel.com/tarifs)** · **[Engelse versie](README.en.md)**

</div>
