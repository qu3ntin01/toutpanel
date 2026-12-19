<div align="center">

# ToutPanel

**Il pannello di hosting web per Linux e Windows: siti, PHP, database, posta, DNS, SSL, sicurezza e backup da un'unica interfaccia web, in 10 lingue.**

Nginx · Apache · Caddy · OpenLiteSpeed · LiteSpeed Enterprise · IIS · PHP 5.6 → 8.5 · MariaDB · MySQL · PostgreSQL · MongoDB · Postfix / Dovecot · BIND / PowerDNS / Knot · Let's Encrypt · WAF / ToutWAF · firewall · Docker · multi-tenant · multi-server

![Versione](https://img.shields.io/badge/version-0.9.13-2b5fd9?style=flat-square)
![Canale](https://img.shields.io/badge/canal-d%C3%A9veloppeur-f59e0b?style=flat-square)
![Sistemi](https://img.shields.io/badge/syst%C3%A8mes-Linux%20%7C%20Windows-0f172a?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.9%20%E2%86%92%203.14-3776ab?style=flat-square)
![Lingue](https://img.shields.io/badge/langues-10-8b5cf6?style=flat-square)
![Edizione Personale](https://img.shields.io/badge/%C3%A9dition%20Personnelle-gratuite-10b981?style=flat-square)

[Français](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Italiano** · [Nederlands](README.nl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [中文](README.zh.md) · [العربية](README.ar.md)

[Installare](#installazione-completa) · [Novità della 0.5](#novità-della-05) · [Funzionalità](#funzionalità) · [Cosa è testato](#cosa-è-testato-davvero-simulato-o-non-testato) · [CMS](#cms) · [Schermate](#schermate) · [Temi](#temi) · [Edizioni](#edizioni) · [Architettura](#architettura) · [Primo avvio](#primo-avvio) · [Risoluzione dei problemi](#risoluzione-dei-problemi) · [Limiti noti](#limiti-noti)

**Version 0.9.13** · canale **stabile** · 2026-12-19

</div>

![Dashboard di ToutPanel, tema Horizon](screenshots/it/dashboard.webp)

---

## Cos'è ToutPanel?

ToutPanel trasforma un server appena installato in una **piattaforma di hosting web completa**, gestita dal browser. Un solo comando installa il pannello e il suo servizio; poi scegli lo stack (Nginx, Apache o un altro server web, PHP, MariaDB o PostgreSQL, Redis o Valkey, FTP, posta, DNS, acceleratori: profili e versioni) nella procedura guidata di configurazione o con `toutpanel stack`, e crei siti, database, caselle di posta, zone DNS e certificati in pochi clic, senza modificare un solo file di configurazione.

È pensato tanto per chi ospita **i propri siti** (edizione Personale gratuita, senza chiave né registrazione) quanto per **agenzie e provider di hosting** che rivendono hosting: account rivenditore e cliente, piani e quote, fatturazione, white label, multi-server e alta disponibilità (beta) (edizioni Professionale ed Enterprise).

I tuoi dati restano **sul tuo server**: nessun font né CDN esterno nell'interfaccia, nessuna chiamata al server delle licenze finché non viene attivata una licenza.

**Questo README è volutamente completo e onesto.** Ogni funzione è contrassegnata *(canale sviluppatore)* quando lo è, **Pro** quando richiede un'edizione a pagamento, e ogni sezione dice che cosa è stato **realmente eseguito** dai test e che cosa lo è stato solo con simulazioni o per niente. La tabella [Cosa è testato davvero, simulato o non testato](#cosa-è-testato-davvero-simulato-o-non-testato) le riunisce, e i [Limiti noti](#limiti-noti) elencano le riserve. Se una funzione è per te critica, convalidala su un server di prova prima della produzione.

> **Questo repository non contiene alcun codice sorgente.** Pubblica soltanto ciò che serve a installare il pannello: gli installer `install.sh` e `install.ps1`, il pannello compilato (`dist/`, wheel Python «solo bytecode»), le note di versione, la licenza e `version.json`.

## Installazione rapida

**Linux** (come `root`, di preferenza su un server appena installato). Il comando passa `--lang it`: l'installer parla italiano e l'italiano diventa anche la lingua iniziale del pannello.

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --lang it
```

**Windows** (PowerShell **come amministratore**). La prima riga, `$env:TOUTPANEL_LANG`, fa parlare italiano l'installer:

```powershell
$env:TOUTPANEL_LANG = "it"
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

Al termine lo script mostra l'URL del pannello (con il suo **ingresso segreto**), l'account amministratore e il link della **procedura guidata di configurazione**. Si sceglie anche con opzioni: firewall (`--firewall`), versione precisa (`--version`), lingua (`--lang`), cartella (`--home`, `/var/toutpanel` per impostazione predefinita) e password senza mostrarla nell'elenco dei processi (`TOUTPANEL_PASSWORD`, `--password-file`, `--password-stdin`). L'installer installa **solo il pannello**: lo stack (server web, PHP, database, posta, DNS…) si sceglie poi nella procedura guidata di configurazione o con `toutpanel stack plan` / `apply`. L'**[assistente di installazione](https://toutpanel.com/installation-assistant)** genera la riga di comando con dei menu. Dettagli, requisiti, porte e risoluzione dei problemi: [Installazione completa](#installazione-completa).

## Panoramica

| | |
|---|---|
| **Sistemi** | Linux: Debian 11+, Ubuntu 20.04+, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux 8+, Fedora, con altre famiglie in stack ridotto (openSUSE, Arch, Alpine, Amazon Linux…) e un **livello di supporto** visualizzato (`toutpanel compat`); Windows: 10, 11 e Server 2016-2025 sono annunciati; ciò che è stato davvero provato, per versione di Windows e per versione del pannello, è in «Sistemi testati» (pagina generata dai rapporti di prova) · **percorso completo eseguito in macchina virtuale su 26 versioni**: Ubuntu 22.04, 24.04 e 26.04, Debian 11, 12 e 13, AlmaLinux e Rocky Linux 8-10, CentOS Stream 9 e 10, Fedora 43 e 44, openSUSE Leap 15.6, Leap 16.0 e Tumbleweed, Alpine 3.20 a 3.24, Arch Linux, Amazon Linux 2023; RHEL (stessi pacchetti di AlmaLinux e Rocky) non è stato provato direttamente; il dettaglio è nella sezione «Stato delle prove» (vedi [Compatibilità delle distribuzioni](#compatibilità-delle-distribuzioni)) |
| **Server web** | Nginx, Apache, Nginx + Apache, **Caddy**, **OpenLiteSpeed** (LSPHP, LSCache), **LiteSpeed Enterprise** (prodotto commerciale, provato davvero con la prova ufficiale: vedi i [limiti](#limiti-noti); `toutpanel stack apply --web litespeed` richiede `--accept-litespeed-license`), IIS (di base); Apache + mod_php (provato su AlmaLinux 10; PHP-FPM resta la modalità più isolata) |
| **Stack software** | **compositore**: profili, versioni, schema, installazione riprendibile, stato reale; acceleratori (OPcache, JIT, Redis / Valkey, Memcached, Varnish, Brotli, Zstandard, HTTP/3) |
| **PHP** | da 5.6 a 8.5 affiancati, 138 estensioni a catalogo, una versione per sito, `php.ini` e pool FPM per sito |
| **Applicazioni** | runtime Node.js, Python (WSGI / ASGI), Ruby, Go, Java, .NET con versione per sito, systemd, PM2, Passenger; Docker e Compose; deploy Git atomico |
| **Database** | MariaDB, MySQL (della distribuzione, o 8.4 / 9.x Oracle), Percona Server, PostgreSQL, MongoDB, SQLite, Redis / Memcached per account |
| **FTP, DNS, posta** | FTP: integrato, Pure-FTPd, ProFTPD, vsftpd, solo SFTP · DNS: BIND, PowerDNS, Knot · posta: Postfix + Dovecot, Exim · un solo motore alla volta, passaggio con ripristino · webmail Roundcube, SnappyMail, SOGo |
| **Firewall e sicurezza** | firewall gestito (nftables, ufw, firewalld, CSF, iptables) **oppure a monte**, salvaguardia anti-blocco; Fail2ban; WAF integrato, ModSecurity, ToutWAF; antimalware; isolamento degli account (**equivalente parziale** di CageFS) |
| **CMS** | <!--c:pub-->1119<!--/c--> CMS e applicazioni a catalogo (<!--c:pub_verified-->1119<!--/c--> verificati: <!--c:pub_free-->1118<!--/c--> gratuiti, <!--c:pub_paid-->1<!--/c--> commerciali), versione a scelta, installazioni monitorate e aggiornamenti |
| **Interfaccia** | **interfaccia in 10 lingue**, 13 temi chiaro / scuro (**Horizon** per impostazione predefinita), colore di accento libero, **16 assistenti** guidati, **Diagnostica con 844 verifiche**, accessibilità che mira a WCAG 2.1 AA (**non sottoposta ad audit**) |
| **Documentazione** | scritta in francese; tradotta in inglese, tedesco, spagnolo, italiano, olandese, portoghese, russo, cinese e arabo: la documentazione esiste in ciascuna di queste 9 lingue; al 14 novembre 2026, le guide recenti sui motori di posta non erano ancora tradotte e una ventina di pagine (soprattutto i riferimenti generati) erano contrassegnate «traduzione forse obsoleta»; le pagine di riferimento generate lasciano in francese i messaggi non ancora tradotti |
| **Installer** | `install.sh` e `install.ps1` in 10 lingue (inglese per impostazione predefinita, `--lang` / `--fr`…, `TOUTPANEL_LANG`, lingua del sistema), opzioni di firewall (lo stack si sceglie poi con la procedura guidata o `toutpanel stack`), versione precisa (`--version`), [assistente di installazione](https://toutpanel.com/installation-assistant) che genera il comando |
| **Automazione** | API REST (1269 operazioni OpenAPI), CLI `toutpanel`, webhook firmati, script pre / post-azione, Ansible e Terraform, **Marketplace di 2391 moduli** di integrazione (maturità indicata) |


## Novità della 0.5

La **0.5.0** è stata la versione **stabile** (ramo [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main)) (prima dell'attuale stabile **0.9.11**); riprende le anteprime **0.5.0b1** (sezione **Analytics**) e **0.5.0b2** (**integrazione ToutWAF**, SSL gestito in ToutWAF), vi aggiunge la **sezione «Server web» di ToutWAF** e dei **correttivi di sicurezza** emersi da una revisione indipendente. Ogni riga dice che cosa è reale e che cosa non lo è: «nuovo in 0.5» significa reale e testato, ma meno collaudato delle funzioni della 0.4.

| Novità | Maturità e riserve |
|---|---|
| **Analytics** (Monitoraggio → Analytics): statistiche di frequentazione **self-hosted**, in stile Google Analytics — visitatori online, provenienza del traffico, pubblico, pagine, eventi, obiettivi e funnel, report tecnici, confronto tra periodi, filtri, export CSV / JSON, report via e-mail, avvisi, link di condivisione in sola lettura; **senza cookie per impostazione predefinita, indirizzo IP mai conservato** | **nuovo in 0.5**: motore e API testati (≈ 560 test); percorsi end-to-end in un **vero Chromium** contro un **vero pannello** (130 visitatori, 427 visualizzazioni di pagina, 54 verifiche uguali al dato reale di riferimento); tracker collaudato solo con Chromium (Safari e Firefox non testati); durata e tempo reale esatti richiedono il tracker, i soli log danno visualizzazioni di pagina; senza cookie, nessun visitatore di ritorno da un giorno all'altro |
| **Mappa del mondo**: 236 paesi, zoom, continenti, città raggruppate, arrivi animati in tempo reale, temi chiaro e scuro | **nuovo in 0.5**: fluidità misurata con rendering software, **non su una vera scheda grafica** |
| **Geolocalizzazione DB-IP** installata dal pannello (paesi, città, reti; CC BY 4.0, aggiornamento mensile) | **nuovo in 0.5**: lettore convalidato sul **vero** database Paesi; database **Città e Reti** convalidati solo su file sintetici; senza database, i paesi sono «sconosciuti» |
| **Variante Proxy**: il tracker è servito dal sito stesso (contro i blocchi pubblicitari) | Nginx e Apache convalidati con **veri server**; Caddy: solo rendering e sintassi; **OpenLiteSpeed, LiteSpeed Enterprise, IIS non supportati** (codice da incollare a mano) |
| **Integrazione ToutWAF**: creazione di siti da ToutWAF (token API limitato consegnato al collegamento, ripetizione senza duplicati tramite `Idempotency-Key`, schema pubblicato del modulo di creazione), **SSL gestito in ToutWAF** (ToutWAF termina l'HTTPS, la pagina SSL del pannello gestisce i certificati in ToutWAF), interruttori globale e per server del cluster, **sezione «Server web» di ToutWAF** (token predefinito a portata ridotta, `GET /api/capabilities`, `GET /api/sites/{id}`, avanzamento delle attività, `toutpanel waf connect --ssl toutwaf|panel`, `toutpanel waf status`) | **nuovo in 0.5**: testata contro un **falso ToutWAF** che segue il contratto descritto dai suoi sviluppatori (≈ 500 test); **nulla provato contro un vero ToutWAF** (né la sezione «Server web», né l'SSL gestito); percorsi di rinnovo, di opzioni HTTPS e di capacità dell'API dei certificati di ToutWAF da confermare; interfaccia SSL non verificata in un browser |
| **Correttivi di sicurezza** (revisione indipendente, due passaggi): escalation di ambito di un token API (presente dalla 0.4.0), token ToutWAF composto, log e chiave privata TLS di un sito, dati Analytics di un sito eliminato, lettura di `X-Forwarded-For`, idempotenza per token, limiti di ingestione Analytics | **reale**: un test di non regressione per correttivo; dettaglio e gravità nel [registro delle modifiche](CHANGELOG.md); revisione non esaustiva (convalida delle direttive di vhost, ReDoS degli analizzatori non esaminati) |
| **Traduzioni**: interfaccia e messaggi del server nelle 10 lingue, pagina Analytics della documentazione in 9 lingue | documentazione: le pagine di guida sono tradotte in ciascuna delle altre 9 lingue; al 14 novembre 2026, le guide recenti sui motori di posta non sono ancora tradotte e una ventina di pagine (soprattutto i riferimenti generati) sono contrassegnate come forse obsolete |

## Novità della 0.4

La **0.4.0** è la versione **stabile** precedente (le versioni 0.4.0b1 e 0.4.0b2 erano anteprime del canale `dev`). Ogni funzione riporta la sua maturità: **stabile**, **sperimentale** (reale e testata, ma meno collaudata o con limiti dichiarati) o **in arrivo** (visibile, in grigio, mai simulata). La colonna di destra dice che cosa è riservato o limitato; il dettaglio onesto di ogni punto si trova nella sezione corrispondente delle [Funzionalità](#funzionalità). **I livelli di maturità di questa tabella sono quelli della 0.4**; lo stato attuale (OpenLiteSpeed, Exim, i motori FTP, Zstandard, HTTP/3 e .NET non sono più sperimentali dalla 0.6.1) è nei [Limiti noti](#limiti-noti).

| Novità | Maturità e riserve |
|---|---|
| **Ascolto HTTP e HTTPS simultaneo** del pannello (8888 / 8443, certificato autofirmato all'inizio); certificato Let's Encrypt del pannello con autorità a scelta, DNS-01, wildcard e **ricaricamento a caldo** | stabile; testato con Pebble (server ACME di prova), non con il vero Let's Encrypt |
| **Installazione di una versione precisa**: `--version X.Y.Z`, `--list-versions`; **cartella `/var/toutpanel` per impostazione predefinita** | stabile |
| **Firewall gestito dal pannello o a monte**, pagina dedicata, porte da aprire, **salvaguardia anti-blocco di 60 s** | stabile; regole testate con veri nftables / iptables in un namespace di rete privato |
| **Compositore di stack**: profili, versioni, schema di architettura, stima di memoria / disco, **procedura guidata di prima configurazione in 9 passaggi**, pagina **Stack software** | stabile |
| **Motori DNS**: BIND, PowerDNS, Knot DNS (passaggio con migrazione delle zone e delle chiavi DNSSEC, ripristino) | stabile; testati con i veri demoni su Ubuntu 24.04 |
| **Motori di posta**: Postfix + Dovecot, relay esterno, **Exim + Dovecot**; **motori FTP**: integrato, **Pure-FTPd, ProFTPD, vsftpd, solo SFTP** | Postfix e FTP integrato: stabile; Exim e altri motori FTP: **sperimentale** |
| **Server web**: **OpenLiteSpeed** (LSPHP, LSCache), **Caddy**, **LiteSpeed Enterprise** (passaggio da / verso Nginx, Apache, «entrambi» con ripristino) | **sperimentale**; OpenLiteSpeed e Caddy testati davvero su Ubuntu 24.04; **LiteSpeed Enterprise non è mai riuscito ad avviarsi** (licenza di prova rifiutata), solo la sua installazione ufficiale e la convalida della sua configurazione sono state realmente eseguite |
| **Acceleratori**: OPcache, JIT, APCu, Redis / Valkey, Memcached, cache FastCGI, Brotli; **Varnish, Zstandard, HTTP/3** (compreso Nginx di nginx.org installabile con salvaguardie) | Varnish, Zstandard, HTTP/3: **sperimentale**; altri: stabile |
| **Database**: MariaDB 10.6 → 11.8, **MySQL 8.4 / 9.x** (repository Oracle), **Percona Server**, PostgreSQL 13 → 18; **password dei database cifrate a riposo** | MySQL Oracle e Percona: **sperimentale** (mai installati né avviati nei nostri test) |
| **Isolamento degli account**: servizio PHP-FPM per account nella sua slice cgroup, hardening systemd, **gabbia del file system** (bind mount + bubblewrap) | opzioni, **disattivate per impostazione predefinita**; **equivalente parziale di CageFS** (kernel e rete condivisi); non testati: SELinux enforcing con questo isolamento (SELinux Enforcing è convalidato senza di esso su AlmaLinux, vedi [Sicurezza](#section-12)), cgroup v2 con limiti realmente applicati, server intero sotto systemd |
| **Runtime per sito** (Node.js, Python, Go, Java, Ruby, .NET), **WSGI / ASGI**, **PM2**, **Passenger** | reale: Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; Go, Java, .NET simulati; Ruby non compilato |
| **Statistiche**: GoAccess, **AWStats**, Matomo; **preproduzione** (staging) con database e sincronizzazione in entrambe le direzioni | GoAccess, AWStats e preproduzione (MariaDB) testati davvero; Matomo **mai messo alla prova** con una vera istanza |
| **Backup**: cifratura AES-256-GCM, incrementali nativi, destinazioni **rsync** e **Borg**, profilo «server completo», backup parziale / modalità rigorosa, test di ripristino | rsync e Borg 1.2.8 testati davvero; restic, S3, B2 e rclone **simulati**; rsync / Borg e restic: **Pro** |
| **Posta**: limite di invio del `mail()` PHP, **DMARC per dominio**, **BIMI**, **DANE**, MTA-STS / TLS-RPT, **SpamAssassin**, **SOGo**, coda e CalDAV / CardDAV testati | SOGo **sperimentale** (`sogod` mai eseguito); catena VMC di BIMI e firma DNSSEC non verificate |
| **Migrazione**: import **ISPConfig** completo (SSH, archivio, dump SQL), trasferimento di sito o dominio tra clienti, **migrazione di account tra server estesa** (posta, FTP, cron, SSL, piano) | **Pro**; cPanel / Plesk / DirectAdmin testati su archivi **fabbricati**; mai testata su due server fisici |
| **Alta disponibilità**: IP flottante keepalived / VRRP, storage condiviso NFS / GlusterFS, replica Dovecot, storico per nodo, modello Zabbix, **riparazione automatica estesa** | **Pro** · **beta**; configurazioni convalidate dagli strumenti reali, **nessun failover testato tra due macchine** |
| **Autenticazione**: SSO SAML / OIDC / LDAP testati contro provider di prova, WebAuthn testato con un autenticatore virtuale, **TLS rinforzato**, **avvisi di accesso insolito** al titolare | SSO: **Pro**; nessun provider di identità di produzione né chiave fisica testati |
| **Diagnostica** (Sistema › Diagnostica): **844 verifiche**, **90 correzioni automatiche** con anteprima, **16 assistenti** di configurazione guidati con test reale | pianificazione della Diagnostica: **Pro**; una parte delle verifiche è testata con servizi simulati |
| **Messaggi del server tradotti** nelle 10 lingue; **ToutWAF remoto**; compatibilità estesa delle distribuzioni; **installer multilingue** con opzioni di stack | stabile; alcuni messaggi composti dinamicamente restano in francese |
| **Marketplace** di 2391 moduli di integrazione (fatturazione, gateway, monitoraggio, CI/CD, IaC, SSO, DNS / CDN, backup, temi, client API…) | **1770 «Stabile»**, ciascuno con il suo livello indicato: 63 reali, 96 ufficiali, 1611 di contratto (server finto generato dalla specifica ufficiale, **senza account reale**); 621 non promossi (beta o **generati**, mai provati con il vero servizio) |
| Apache + mod_php | stabile dalla 0.7 (provato su AlmaLinux 10; nessun pool per utente: PHP-FPM resta la modalità più isolata) |

Dettagli e limiti: [Limiti noti](#limiti-noti) · [CHANGELOG.md](CHANGELOG.md).

## Funzionalità

Il piano segue le **20 sezioni** di un riferimento di pannello di hosting completo (dal livello cPanel / Plesk / ISPConfig / DirectAdmin alle funzioni avanzate), poi l'ecosistema. In ogni sezione, la riga «**Reale / limiti**» dice onestamente che cosa è stato eseguito e che cosa no. Documentazione dettagliata di ogni pagina: **[toutpanel.com/docs](https://toutpanel.com/docs/)** (servita anche dal pannello sotto `/help/` quando viene costruita durante l'installazione, con una guida contestuale su ogni pagina).

<a id="section-1"></a>

### 1. Account, utenti e multi-tenant

- Gerarchia **amministratore → rivenditore (Pro) → cliente → sotto-utente**; un rivenditore vede e crea solo nel proprio perimetro.
- **RBAC granulare**: permessi per modulo e per azione, intersezione di ruolo, piano, profilo di accesso e genitore; profili integrati **Completo, Sviluppatore, Contabile, Webmaster, Sola lettura** e profili personalizzati.
- **Piani e quote**: disco, inode, traffico, siti, domini, database (e dimensione per database), domini e caselle di posta, attività pianificate, account FTP, zone DNS, backup, sotto-utenti; quote conteggiate e bloccanti alla creazione. Il traffico mensile non interrompe il sito: fa scattare un avviso, la fatturazione dell'eccedenza e la sospensione automatica se la attivi.
- **Limiti di risorse per account**: utente di sistema dedicato, slice systemd (CPU, memoria, I/O, processi) applicata alle attività pianificate, ai deploy Git, alle applicazioni, al terminale e alle istanze Redis / Memcached; **alle sole richieste PHP con l'isolamento «servizio PHP-FPM per account»** (opzione, disattivata per impostazione predefinita). Limite di connessioni simultanee per sito: **solo Nginx**.
- **Sospensione** e riattivazione, manuali o automatiche (insoluto, superamento della quota dopo il periodo di tolleranza).
- **Accesso «come»** (impersonificazione) tracciato nel registro di audit e limitato nel tempo.
- **Trasferimento** di un sito o di un dominio da un cliente a un altro: file, FTP, backup, database, zone DNS, domini di posta, attività pianificate, preproduzione, progetti Compose; proprietà dei file, vhost e pool PHP-FPM rigenerati, quote verificate, anteprima prima dell'esecuzione.
- **Creazione in blocco** (fino a 500 account), **import / export CSV** (1 000 righe, protezione contro l'injection di formule, UTF-8 / UTF-16 / Windows-1252), **note interne** e **etichette** (tag) filtrabili.

> **Reale / limiti**: la gerarchia, i permessi, le quote, la sospensione e il trasferimento sono coperti da test dell'API, e i profili sono verificati route per route. `setquota` (quote di disco e inode del file system) è stato verificato solo con un esecutore fittizio e presuppone un file system montato con `usrquota`. I cgroup v2 reali con limiti applicati non sono stati testati. La sospensione di un account sul master non viene propagata ai suoi account speculari sui nodi; i siti ospitati su un nodo non sono trasferibili tra clienti.

<a id="section-2"></a>

### 2. Autenticazione e accesso al pannello

- **2FA TOTP** con codici di emergenza, imponibile per ruolo o per piano; **chiavi di sicurezza WebAuthn / FIDO2 e passkey** (incluse nell'edizione Personale).
- **SSO aziendale (Pro)**: **OpenID Connect** (discovery, PKCE), **SAML** (metadati, anti-replay, gruppo → ruolo), **LDAP / Active Directory** (LDAPS / StartTLS con **verifica del certificato attiva per impostazione predefinita**); un accesso SSO non concede mai per impostazione predefinita il ruolo di amministratore.
- **Restrizione di accesso** al pannello tramite whitelist di indirizzi IP / CIDR e per paese (GeoIP, database MaxMind da fornire) con **rifiuto di salvare una regola che escluderebbe l'amministratore**.
- **Anti-forza bruta**: blocco persistente per IP e per account, tempo di risposta costante, **captcha ALTCHA** self-hosted dopo N tentativi falliti, jail Fail2ban del pannello, avviso di raffica di fallimenti.
- **Sessioni**: elenco, revoca (anche lato amministratore), scadenza assoluta e per inattività.
- **Policy delle password**: lunghezza, classi di caratteri, parole comuni, nome utente, **Have I Been Pwned** in k-anonimato (disattivabile), cronologia, scadenza; **reimpostazione** tramite link firmato monouso.
- **Registro degli accessi** e **avvisi di accesso insolito** (nuovo indirizzo IP, nuovo paese, nuovo dispositivo) inviati all'amministratore **e al titolare dell'account** (disattivabili per account, e-mail o SMS).
- **Pannello in HTTPS**: ascolto HTTP e HTTPS simultaneo, certificato autofirmato con SAN all'inizio (rigenerato se l'indirizzo cambia), poi **Let's Encrypt per il nome host del pannello** (ZeroSSL, Buypass o ACME personalizzato, DNS-01 e wildcard) con ricaricamento a caldo; **ingresso segreto** nell'URL (senza di esso, il pannello risponde 404).

> **Reale / limiti**: TOTP, blocco, sessioni, policy delle password: testati. **WebAuthn**: testato con un autenticatore virtuale di Chromium (registrazione e accesso reali), **non con una chiave fisica**. **OIDC**: testato contro un vero server OIDC locale (PKCE verificato, token falsificati rifiutati); **SAML**: testato con un provider di identità di prova (31 test: asserzione valida, scaduta, riprodotta, falsificata…); **LDAP**: testato contro un vero OpenLDAP (`slapd`); **nessun provider di identità reale** (Keycloak, Entra ID, Okta…) è stato provato. Il **nuovo paese** viene rilevato con un vero database MaxMind di prova. Let's Encrypt del pannello: testato con **Pebble** + certbot 5.8 + BIND, **non** con il vero servizio. La libreria SAML (`python3-saml` + `xmlsec1`) è facoltativa; il pannello si avvia senza.

<a id="section-3"></a>

### 3. Web e hosting di siti

- **Siti con un clic**: multi-dominio, alias, **domini parcheggiati**, domini **reindirizzati**, **wildcard** (`*.esempio.com`), PHP-FPM, statico, reverse proxy, applicazioni. Un sottodominio è un nome di dominio del sito o un sito distinto.
- **Server web**: vhost **Nginx, Apache, Nginx + Apache, Caddy, OpenLiteSpeed, LiteSpeed Enterprise o IIS** generati da template Jinja2 e **convalidati prima del ricaricamento** (`nginx -t`, `apachectl -t`, `caddy validate`…), con ritorno agli ultimi vhost validi in caso di errore; **passaggio** Nginx ↔ Apache ↔ «entrambi» ↔ Caddy ↔ OpenLiteSpeed ↔ LiteSpeed con ripristino; le funzioni che un server non riproduce (WAF integrato, ModSecurity, filtro per paese, `.htaccess`…) sono **segnalate**, mai ignorate in silenzio.
- **PHP multi-versione** 5.6 → 8.5 affiancate (Sury, PPA ondrej, Remi, windows.php.net), una versione e **un pool PHP-FPM per sito**, sotto l'utente dell'account; **`php.ini` per sito** (13 direttive consentite tra cui `disable_functions` e `open_basedir`, convalidate contro l'injection), **138 estensioni** a catalogo (gestite per versione di PHP, amministratore), ionCube, **parametri FPM** (`pm`, `max_children`, `start_servers`, timeout, `max_requests`…).
- **Runtime applicativi**: Node.js, Python (**WSGI / ASGI**: gunicorn, uvicorn, hypercorn, daphne, waitress), Ruby, Go, Java, .NET, con **versione del runtime per sito** (download ufficiali verificati con SHA-256, `uv` per Python, mai compilazione; nvm, pyenv, ecc. rilevati), unità **systemd**, **PM2**, **Phusion Passenger** (Nginx e Apache), proxy verso una porta o un socket Unix (WebSocket incluso), ricaricamento senza interruzioni, `toutpanel runtimes`.
- **Reverse proxy** verso una porta o un socket, **bilanciamento del carico** (round robin, `least_conn`, `ip_hash`).
- **Reindirizzamenti** 301 / 302 (con o senza query, espressioni regolari), forzatura HTTPS, host canonico `www`.
- **Header HTTP** personalizzati (CSP, X-Frame-Options…) e **HSTS** (durata regolabile, `includeSubDomains`, `preload` con conferma e controllo preliminare).
- **Direttive Nginx / Apache / Caddy personalizzate per vhost** (amministratore): scrittura, rigenerazione, test del server, **ripristino automatico** se il server le rifiuta.
- **Directory protette** da password (bcrypt) e regole di accesso per IP, **pagine di errore** personalizzate, **anti-hotlink**, **modalità manutenzione** (503 con `Retry-After`, IP autorizzati).
- **HTTP/2**, **HTTP/3 / QUIC** (nativo con Caddy e OpenLiteSpeed; con Nginx compilato con QUIC, o Nginx di nginx.org installabile dalla pagina Acceleratori con simulazione, backup e ripristino; impossibile con il solo Apache), compressione **Brotli** (se il modulo esiste), **Gzip**, **Zstandard**.
- **Cache**: FastCGI cache (Nginx), **OPcache**, **Redis / Valkey**, **Memcached**, **Varnish** (solo HTTP), LSCache (OpenLiteSpeed e LiteSpeed Enterprise), con **svuotamento dal pannello** (pulsante «Svuota la cache» per sito e per acceleratore).
- **Preproduzione (staging)**: clone di un sito (file + database), sostituzione degli URL **senza wp-cli** (compresi i valori PHP serializzati), tabelle escluse, sincronizzazione **verso la produzione, dalla produzione o in entrambe le direzioni** (file: vince il più recente; database unito riga per riga per chiave primaria, regola di conflitto a scelta, **eliminazioni mai propagate**), backup preventivo da entrambe le parti.
- **Root del sito** configurabile (`public/`, `web/`…), **log di accesso e di errore per sito** consultabili in diretta e scaricabili (rotazione logrotate).
- **Statistiche di traffico** con tre motori: **GoAccess**, **AWStats**, **Matomo** «per questo sito»; **monitoraggio della banda** per sito, mese per mese.

> **Reale / limiti**: Nginx: vhost serviti da un **vero Nginx** e interrogati con curl (reindirizzamenti, 401 / 403, anti-hotlink, manutenzione, wildcard, pagine di errore). Apache: vhost convalidato da `apache2 -t`, **mai servito davvero** nei nostri test; Nginx davanti ad Apache: mai avviati insieme; il passaggio Nginx / Apache è testato con un esecutore fittizio e la sintassi reale dei vhost. OpenLiteSpeed: vero OpenLiteSpeed avviato che serve PHP, statico, reindirizzamento, autenticazione, LSCache. **Caddy**: vero Caddy 2.11 (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, ricaricamento senza interruzioni) su Ubuntu 24.04; famiglia RHEL, ACME reale non eseguiti. **LiteSpeed Enterprise**: prova ufficiale eseguita davvero su AlmaLinux 9 e Debian 12 (vedi [limiti](#limiti-noti)). `disable_functions` / `open_basedir`: verificati con un vero PHP-FPM. Installazione delle versioni di PHP dai repository: non eseguita nei nostri test (Internet). **Runtime**: reale per Node 20, Python 3.12, gunicorn, uvicorn, PM2 e Nginx + Passenger; **Go e Java simulati** (.NET 8: vera applicazione ASP.NET Core), Ruby non compilato, unità systemd di un'applicazione non avviata. **HTTP/3**: vero binario Nginx 1.31 che serve HTTP/3 a un client QUIC; l'installazione del pacchetto nginx.org e il ritorno al Nginx della distribuzione sono stati eseguiti su Ubuntu 24.04. Brotli dipende dal modulo Nginx. Memcached e Varnish (VCL compilata da `varnishd` 7.1): eseguiti davvero, e Varnish davanti a Nginx (cache, svuotamento, aggiornamento, rimozione) è stato eseguito su AlmaLinux 9 e Debian 12. **GoAccess e AWStats**: eseguiti davvero; **Matomo**: provato con una vera istanza 5.14 (iniezione del tag da parte di Nginx), il resto della sua API è simulato. **Preproduzione**: testata su una vera istanza MariaDB, l'unione riga per riga vale solo per MySQL / MariaDB (PostgreSQL e SQLite vengono copiati senza sostituzione degli URL). L'HTTP/3 di Apache e la cache FastCGI di Apache non esistono.

<a id="section-4"></a>

### 4. SSL / TLS

- **Let's Encrypt**, **ZeroSSL** (EAB), **Buypass**, server ACME personalizzato; validazione **HTTP-01** e **DNS-01** (scrittura del TXT in BIND / PowerDNS o presso Cloudflare, OVH, Route53), certificati **wildcard**, certificati **SAN / multi-dominio** (tutti i nomi, alias e domini parcheggiati del sito).
- **Rinnovo automatico** quotidiano con ricaricamento dei servizi interessati (server web, posta, FTP, pannello) e **avviso in caso di errore**; **avvisi prima della scadenza** a 30 / 14 / 7 / 1 giorni (regolabili).
- **Import** di certificati commerciali (CRT, chiave, catena, **PFX**) e **generazione di CSR** (RSA / EC, SAN, chiave privata conservata sul server); certificati autofirmati; pagina **Certificati** con validità, emittente e scadenza di tutti i certificati.
- **SSL per i servizi**: posta (SNI Postfix / Dovecot), FTP / FTPS, pannello, nome host.
- **TLS rinforzato**: profili Mozilla (moderno = solo TLS 1.3, intermedio per impostazione predefinita, vecchio), suite personalizzate convalidate, **OCSP stapling** regolabile, curve e DH ffdhe2048, `ssl_session_tickets off`, HSTS per sito.

> **Reale / limiti**: testato con **Pebble** (server ACME di Let's Encrypt), il vero certbot 5.8 e un vero BIND: HTTP-01, DNS-01, wildcard, rinnovo, errore, EAB. **Nessuna emissione presso il vero Let's Encrypt, ZeroSSL o Buypass è stata eseguita.** DNS-01 richiede che la zona del dominio sia gestita dal pannello (o da un provider configurato). TLS: verificato con un vero Nginx, `openssl s_client` (protocolli e suite realmente offerti per profilo), un vero risponditore OCSP e `apache2 -t`; l'adattamento a OpenLiteSpeed e Caddy non è testato; nessuna crittografia post-quantistica. I certificati FTP non sono monitorati dagli avvisi di scadenza.

<a id="section-5"></a>

### 5. DNS

- Zone servite da **BIND, PowerDNS o Knot DNS** (un solo server locale alla volta; passaggio con migrazione delle zone e delle chiavi DNSSEC, ripristino) oppure inviate a un provider.
- **14 tipi di record**: A, AAAA, CNAME, MX, TXT, SRV, NS, CAA, PTR, TLSA, DS, SSHFP, HTTPS, SVCB, con validazione puntuale; **template di zona** applicati alla creazione (variabili `{domain}`, `{ip}`, `{mail}`…).
- **DNSSEC**: firma automatica (BIND `dnssec-policy`, Knot KASP, PowerDNS), DS e DNSKEY mostrati per il registrar, rotazione manuale (BIND, Knot; **PowerDNS: rotazione fuori dal pannello**).
- **Server secondari** tramite TSIG (AXFR + NOTIFY), automatici sui nodi del parco (**Pro**).
- **Provider esterni** via API: **Cloudflare, OVH, Route 53, PowerDNS** (invio e import di zone); zone esterne: elenco, export (BIND, CSV, JSON) e **verifica della propagazione con `dig`**.
- **Import / export BIND**, TTL per record e per zona, **numeri di serie automatici** (`AAAAMMGGnn`), **DNS inverso (PTR)** degli IP del server, **verifica della propagazione** (1.1.1.1, 8.8.8.8, 9.9.9.9 e server locale) e convalida della sintassi (`named-checkzone` prima del ricaricamento).
- **Record di posta automatici**: MX, SPF, DKIM, DMARC, SRV IMAP / SMTP / POP3, `autoconfig` / `autodiscover`, MTA-STS, TLS-RPT, CalDAV / CardDAV; IPv6, nomi internazionali (IDN), host di posta fuori dalla zona.

> **Reale / limiti**: BIND, PowerDNS e Knot reali (`named-checkzone`, `dig`, ciclo di passaggio BIND → PowerDNS → Knot che conserva lo stesso DS). Le **API Cloudflare, OVH, Route 53 e PowerDNS sono state testate con un trasporto simulato**, mai con i veri servizi. Il **cluster di server secondari** non ha mai girato con due veri server DNS. Il PTR è efficace solo se il blocco di indirizzi ti è delegato: il pannello non può chiederlo al tuo provider. La propagazione non controlla i tipi PTR, TLSA, DS, SSHFP, HTTPS e SVCB.

<a id="section-6"></a>

### 6. Posta

- **Postfix + Dovecot + OpenDKIM**, Rspamd o SpamAssassin, **Exim + Dovecot** a scelta (sottoinsieme di Postfix, limiti dichiarati), relay esterno; domini, **caselle con quote**, **alias**, **inoltri**, **indirizzo catch-all**, **liste di distribuzione** (mlmmj), **risponditore automatico con intervallo di date**, **filtri Sieve** (regole guidate o script, ManageSieve), IMAP / POP3 in TLS, invio 587 / 465.
- **Webmail** Roundcube, SnappyMail o **SOGo** installata con un clic, con **accesso diretto dal pannello**.
- **SPF, DKIM** (generazione, **rotazione con doppia pubblicazione**), **DMARC per dominio** (`none` / `quarantine` / `reject`, `pct`, `rua`, `ruf`, `sp`, `adkim`, `aspf`, `fo`, **aumento graduale guidato**), **MTA-STS** e **TLS-RPT**, **BIMI** (logo SVG ospitato dal pannello, pubblicato solo con un DMARC di applicazione al 100%), **DANE** (TLSA `3 1 1` per le porte di posta, **rotazione in due tempi**).
- **Antispam** Rspamd (impostazioni per dominio e per casella, apprendimento spam / ham) o **SpamAssassin** gestito (spamd, `spamass-milter`, `user_prefs` per casella; amavis su Debian / Ubuntu), **antivirus ClamAV**, **greylisting**, **RBL / DNSBL**, **whitelist e blacklist** globali, per dominio o per casella.
- **Limitazione della velocità di invio**: per casella, per piano e predefinita (utente SMTP autenticato, tramite Rspamd) **e limite del `mail()` PHP per sito e per account** (envelope `sendmail` del pannello: registro, tetti su 1 h e 24 h, avviso, protezione contro l'injection di header) perché un sito violato non faccia spam.
- **Relay in uscita / smarthost**, **coda** (flush, sospensione, eliminazione), **registro e tracciamento di un messaggio**, **autoconfigurazione** dei client (Outlook, Thunderbird), **fetchmail**, **CalDAV / CardDAV** (Radicale), **monitoraggio della reputazione dell'IP** (blacklist, su tutti gli indirizzi pubblici del server e gli IP di uscita dei nodi).

> **Reale / limiti**: la coda è testata con un **vero Postfix**; Dovecot: configurazione convalidata da `doveconf`; CalDAV / CardDAV: **vero Radicale 3.8**; SpamAssassin: `spamassassin --lint`, `spamd` e `spamc` reali; il `mail()` PHP: envelope eseguito davvero con il vero `mail()` di PHP. Exim 4.97 + Dovecot (ACL DATA contro un vero Rspamd 3.8) e SpamAssassin con amavisd-new e `spamass-milter` davanti a un vero Postfix: eseguiti davvero su Ubuntu 24.04. **Simulati**: Rspamd (tranne in quel test), ClamAV, mlmmj, fetchmail; **SOGo**: eseguito davvero su AlmaLinux 9 e Debian 12 (accesso, posta, agenda). BIMI: la **catena del certificato VMC non è verificata**; DANE: la firma DNSSEC non è verificata (DANE ha senso solo con DNSSEC). Il limite del `mail()` PHP **non vede** uno script che chiama direttamente `sendmail` o apre una connessione SMTP. Con Exim: nessun tracciamento dei messaggi né liste di distribuzione; con SpamAssassin: nessun limite di velocità per casella né greylisting. I report DMARC ricevuti non vengono analizzati. La pubblicazione DNS automatica presuppone che la zona sia gestita dal pannello. Un server di posta affidabile richiede un IP pubblico fisso, un DNS inverso corretto e le porte 25 / 465 / 587 aperte.

<a id="section-7"></a>

### 7. Database

- **MariaDB (10.6 → 11.8), MySQL, Percona Server, PostgreSQL (13 → 18), MongoDB, SQLite**: database, utenti e **privilegi** (completi, sola lettura, personalizzati), **accesso remoto autorizzato per IP** (regola del firewall, `bind-address`, `pg_hba.conf`; `0.0.0.0/0` rifiutato).
- **Adminer** (MySQL e PostgreSQL) e **phpMyAdmin** (MySQL) installabili in versioni a scelta con compatibilità PHP verificata, **accesso unico (SSO) dal pannello**; **pgAdmin non è integrato**.
- **Import / export** (gzip al volo), **dump pianificato** (attività pianificata), **manutenzione** (verifica, riparazione, ottimizzazione, analisi), **quote di dimensione** per database (privilegi revocati poi ripristinati, avviso).
- **Scelta della versione del DBMS** (repository ufficiali MariaDB e PostgreSQL, cambio di versione maggiore con **backup preventivo**, nessun downgrade); MySQL 8.4 / 9.x (repository Oracle) e Percona: un solo motore della famiglia MySQL alla volta.
- **Server aggiuntivi** (Docker), **Redis / Memcached per account** (istanza isolata, socket Unix, `maxmemory` del piano, slice cgroup dell'account).
- **Replica (Pro)**: MariaDB / MySQL (GTID) e PostgreSQL (streaming), assistente di comandi **e** replica eseguita dal pannello, promozione manuale o **failover automatico** con riscrittura dell'host dei database.
- **Password dei database cifrate a riposo** (Fernet, chiave del pannello inclusa nel backup), elenchi senza password, **rivelazione esplicita e registrata**.

> **Reale / limiti**: SQLite: reale. **MariaDB**: un'istanza reale serve ai test di preproduzione e della Diagnostica, ma il livello di amministrazione SQL (utenti, privilegi, quote) è testato soprattutto con un **esecutore SQL simulato**; **PostgreSQL: simulato**; MongoDB (modulo `pymongo` facoltativo): testato con un falso client e, quando l'immagine è presente, con un vero `mongod` 7 in Docker. MySQL Oracle e Percona: pacchetti e repository verificati, funzionamento sotto il pannello provato su istanze private (MySQL 8.4 / 9.7 / innovation, Percona 8.0 / 8.4), **installazione tramite il gestore di pacchetti mai eseguita**. La replica **non è mai stata montata tra due server reali**, e il failover automatico non è un consenso. Le **credenziali root dei motori sono salvate in chiaro in `settings.json`** (permessi 0600); `mongodump` espone la password come argomento di comando.

<a id="section-8"></a>

### 8. File e accesso

- **Gestore di file**: upload, **editor CodeMirror** con evidenziazione della sintassi, permessi (`chmod`) e proprietario (`chown`), archivi zip / tar, **ricerca** per nome e nel contenuto, **cestino**, **occupazione di disco e inode per cartella**, trascinamento, **correzione di permessi e proprietario con un clic**.
- **Server FTP / FTPS integrato** (account multipli, directory limitata, diritti, quote, IP autorizzati, registro) oppure **Pure-FTPd, ProFTPD, vsftpd, solo SFTP** (account del pannello sincronizzati, passaggio con ripristino).
- **SFTP / SSH in chroot per utente** (drop-in `sshd` convalidato da `sshd -t` con ripristino, bind mount), **shell limitata** tramite jailkit o `rbash`, **chiavi SSH** (ed25519, ECDSA, RSA ≥ 2048).
- **Terminale web** (bash su Linux, PowerShell su Windows; un client resta sotto l'utente del proprio account).
- **Quote di disco e inode** per account, **WebDAV** con gli account FTP.

> **Reale / limiti**: FTPS: **vero handshake** con certificato convalidato; terminale: vero bash in PTY; jailkit: veri `jk_init` / `jk_jailuser` e vera shell confinata quando jailkit è installato; WebDAV: vero `wsgidav` (moduli facoltativi `wsgidav` + `a2wsgi`). Motori FTP alternativi: eseguiti davvero su Ubuntu 24.04, **famiglia RHEL non collaudata**. `sshd` reale mai riavviato dai test; `setquota`: vedi la sezione 1. Il terminale Windows è semplificato senza il modulo `pywinpty`.

<a id="section-9"></a>

### 9. Applicazioni e deploy

- **Installer con un clic**: catalogo di **<!--c:pub-->1119<!--/c--> CMS e applicazioni** (vedi [CMS](#cms)), tra cui WordPress, Joomla, Drupal, PrestaShop, Nextcloud, Laravel, Symfony, Matomo, Dolibarr, Moodle, phpBB, MediaWiki, Ghost.
- **WP Toolkit**: wp-cli, aggiornamenti di core, plugin e temi, hardening, clonazione, **rilevamento delle installazioni vulnerabili** (feed Wordfence Intelligence), avviso critico.
- **Deploy Git**: clone e aggiornamento (HTTPS con token o SSH con chiave di deploy per sito), ramo, tag o commit, **webhook GitHub / GitLab firmati**, **script post-deploy**, aggiornamento pianificato, **deploy atomico** (`releases/`, `shared/`, link `current`, ripristino).
- **Composer, npm, pip** lanciati da un sito (whitelist `install` / `ci` / `update`, sotto l'utente dell'account).
- **Docker**: container, immagini, **reti, volumi**, spazio su disco e pulizia, `docker run` convalidato, progetti **Docker Compose** per account con sito proxy e rifiuto degli YAML pericolosi (privilegiato, socket, mount sensibili).
- **Assistenti** «sito web», «installazione di applicazione», «deploy Git», «PHP» (vedi [sezione 19](#section-19)).

> **Reale / limiti**: Git: vero `git` su un repository locale (clone, aggiornamento, webhook firmato, deploy atomico su un vero file system); **GitHub e GitLab reali mai contattati**. `npm` e `pip` reali sotto l'utente del sito; Composer: non eseguito (nessun phar nell'ambiente di test). Docker: container, immagini, reti e volumi testati con un esecutore fittizio e, quando un demone risponde, un vero ciclo Docker. **Installazioni di CMS: download simulati**, tranne WordPress (installazione reale con wp-cli, Nginx, PHP-FPM e MariaDB) e Matomo (assistente «applicazione»); le altre applicazioni del catalogo non sono state installate davvero.

<a id="section-10"></a>

### 10. Attività pianificate

- **Editor visuale** campo per campo e **sintassi cron grezza** sincronizzati, anteprima delle prossime 5 esecuzioni, scorciatoie (`@daily`…), tipi: visitare un indirizzo, lanciare un comando, fare il backup di un sito o di un database.
- **Esecuzione sotto l'utente dell'account o del sito, mai come root** per un cliente: il comando viene **rifiutato** piuttosto che lanciato come root; `root` è riservato all'amministratore, con conferma e traccia nel registro di audit; limiti cgroup dell'account applicati.
- **Scheduler** a scelta: interno (APScheduler, predefinito), **timer systemd** (`OnCalendar`, `Persistent=true`) o `/etc/cron.d`, con ritorno reversibile.
- **Notifica via e-mail** (mai / errore / sempre), **cronologia di esecuzione** (stato, durata, codice, inizio dell'output), **frequenza minima imposta dal piano**, esecuzione immediata, **assistente** con test a vuoto.

> **Reale / limiti**: il confronto con il vero `systemd-analyze calendar` (18 espressioni) e `systemd-analyze verify` sono reali; **un timer systemd non è mai stato fatto scattare davvero**. Con lo scheduler interno, **le attività non girano quando il pannello è fermo** (recupero di meno di 5 minuti al riavvio); non c'è import di una crontab esistente. Su Windows, le attività dei clienti sono rifiutate.

<a id="section-11"></a>

### 11. Backup e ripristino

- **Granularità**: sito, database, cartella o file, casella di posta, dominio di posta, account, **server intero**; backup su richiesta e **pianificazioni** con retention **GFS** (giornaliera, settimanale, mensile).
- **Motore nativo (zip), incluso in tutte le edizioni**: archivi con somma SHA-256 e controllo CRC, **cifratura AES-256-GCM** opzionale (passphrase, predefinita, per destinazione, per pianificazione o per backup), **backup incrementali** (uno completo poi incrementali, ripristino dello stato di ciascun backup, retention che preserva le catene). Destinazione: cartella locale.
- **Destinazioni remote (Pro)**: **rsync** (cartella o SSH, hard link `--link-dest` o archivi cifrabili), **Borg** (cifrato, deduplicato, locale o SSH), **restic** (cifrato, deduplicato: S3 e compatibili, SFTP, Backblaze B2, e tramite rclone FTP / Google Drive / OneDrive / Dropbox / WebDAV). Segreti cifrati nel database, mai restituiti dall'API.
- **Profilo «Server completo (configurazione inclusa)»**: vhost generati, pool PHP-FPM, certificati e chiavi, DKIM, posta, DNS, FTP, crontab, regole del firewall e dati del pannello; **archivio cifrato obbligatorio**, **ripristino guidato** su un server nuovo (simulazione, file sostituiti conservati come `.pre-restore-…`, servizi ricaricati). **Non include né il sistema, né i pacchetti, né i proprietari dei file**.
- **Ripristino granulare** (sfogliare l'archivio, scegliere i file, sul posto o in una cartella) e **in self-service da parte del cliente**, con perimetro controllato; **backup di sicurezza automatici** prima di un'operazione rischiosa (ripristino, eliminazione, installazione, aggiornamento di un DBMS).
- **Un dump di database fallito non viene ignorato**: backup «parziale» segnalato (badge, avviso) o rifiutato in **modalità rigorosa**; **verifica di integrità** (SHA-256, CRC, `restic check`), **test di ripristino** (dump reimportati in un database temporaneo, campione di file controllato con somma) e **report settimanale** (disattivati per impostazione predefinita), **avvisi di errore**.
- **Snapshot** Btrfs, ZFS o LVM facoltativi per congelare la lettura durante un backup.

> **Reale / limiti**: archivi nativi, cifratura, catene incrementali, profilo server completo: eseguiti davvero; **rsync** (cartella locale e SSH tramite un `sshd` effimero) e **Borg 1.2.8** (locale e SSH): reali, **mai verso un server remoto reale**; Borg 2.x non testato. **restic, S3, Backblaze B2 e rclone: comandi generati e verificati con un esecutore fittizio, mai eseguiti contro un vero repository o servizio.** Snapshot ZFS / LVM / Btrfs e test di ripristino MySQL / PostgreSQL: esecutore o DBMS simulato; `zfs send` non è implementato. Il **nome del file di archivio cifrato è in chiaro** (destinazione e data); rsync «tree» deposita file **in chiaro**; una passphrase persa rende gli archivi illeggibili. Il server completo non riapplica automaticamente il firewall. I backup remoti, restic, Borg e rsync richiedono l'edizione **Pro**; da non confondere con la sincronizzazione rsync / lsyncd dell'alta disponibilità, che non è una destinazione di backup.

<a id="section-12"></a>

### 12. Sicurezza del server e isolamento

- **Firewall** nftables, firewalld, UFW, CSF o iptables (rilevamento automatico) **gestito da ToutPanel o a monte** (security group del cloud, firewall del provider: il pannello allora non tocca alcuna regola ed elenca le **porte da aprire presso il provider**); regole, liste di IP, servizi predefiniti, porte in ascolto ed esposizione, **protezione anti-DDoS di base** (SYN per IP, limite di connessioni, rilevamento di scansioni), **salvaguardia di 60 s**: senza conferma, la modifica viene annullata dal server stesso.
- **Fail2ban**: jail SSH, Postfix, Dovecot, FTP, pannello e WordPress (`wp-login.php`, `xmlrpc.php`), ban elencati, aggiunti, rimossi, test dei filtri.
- **WAF integrato** (injection SQL, XSS, RCE, directory traversal, scanner, bot, frequenza, ban automatico; blocco per paese **Pro**) e **ModSecurity + OWASP CRS** per sito, regole disattivabili per sito (**Pro**); **ToutWAF**, il WAF / reverse proxy dell'editore, motore consigliato (**Pro**), locale o **remoto** su un altro server; **BunkerWeb** e **SafeLine** (Docker) restano proposti.
- **Antimalware**: ClamAV, Linux Malware Detect, YARA, e **ImunifyAV / Imunify360 se già installato** (il pannello non lo installa mai); quarantena, ripristino, scansione pianificata (Pro). **Rilevamento di rootkit** (rkhunter, chkrootkit), **integrità** dei file di sistema (debsums, `rpm -Va`, AIDE) e dei file del pannello.
- **Scansione delle vulnerabilità**: WordPress (feed Wordfence) e, **oltre WordPress**, database **OSV** (Joomla, Drupal, PrestaShop, OpenCart, Laravel, Symfony, TYPO3, Craft CMS, Pimcore, Silverstripe, Grav, Matomo, Django, Flask, Ghost, Strapi…) più `composer audit`, `npm audit` e `pip-audit` sotto l'utente dell'account.
- **Isolamento degli account**: un **utente di sistema per account**, pool PHP-FPM per sito, **servizio PHP-FPM per account nella sua slice cgroup** (opzione `per-account`, **disattivata per impostazione predefinita**), **hardening systemd** (`PrivateTmp`, `ProtectSystem`, `NoNewPrivileges`, filtro delle chiamate di sistema…), **gabbia del file system per account** (bind mount in sola lettura, `/etc` minimo, `/tmp`, `/proc` e `/run` privati, bubblewrap per la shell, il terminale, le attività e i deploy; opzione, disattivata per impostazione predefinita). **È un equivalente parziale di CageFS**: kernel e rete restano condivisi (vedi i limiti).
- **AppArmor** (profili locali Nginx, PHP-FPM, BIND) e **SELinux** (contesti e booleani dichiarati automaticamente sulla famiglia Red Hat; **convalidato in Enforcing su AlmaLinux 9.8 e 10.2**, vedi sotto); **blocco GeoIP** dei visitatori (Nginx, **Pro**); **aggiornamenti di sicurezza automatici** (`unattended-upgrades`, `dnf-automatic`) e avviso di aggiornamenti in sospeso.
- **Laboratorio AlmaLinux (SELinux Enforcing)**: AlmaLinux 9.8 e 10.2 con SELinux Enforcing convalidati in un vero laboratorio QEMU (4 ottobre 2026: 69/69 e 68/68 controlli, 0 rifiuti AVC, riavvio incluso; senza KVM, un solo nodo, percorso limitato a Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld); Rocky Linux, RHEL, Fedora non eseguiti; Apache, OpenLiteSpeed, Exim, ProFTPD, vsftpd, PostgreSQL, multi-server, ToutWAF, Docker e l'isolamento PHP-FPM per account con SELinux non coperti. Il laboratorio ha trovato, e fatto correggere, **13 difetti propri della famiglia RHEL**, tra cui: il contesto del file DH di Nginx (Nginx non si ricaricava più non appena veniva installato un certificato); `/var/vmail`, creata dopo la dichiarazione del contesto senza `restorecon` (Dovecot non poteva scrivere, posta in coda); i log del pannello illeggibili per fail2ban (il servizio non ripartiva più dopo un riavvio della macchina); `semanage` che rifiutava `/run/toutpanel-fpm` (equivalenza `/run` = `/var/run`); una dichiarazione dei contesti per pattern invece di **una sola transazione `semanage import`** (cinque minuti in emulazione); Dovecot e OpenDKIM non abilitati all'avvio; rspamd assente da AlmaLinux ed EPEL (repository `rspamd.com` aggiunto); Postfix senza Berkeley DB su AlmaLinux 10 (tabelle `lmdb` al posto di `hash`); `firewalld` assente dalle immagini cloud (installato con `--firewall on`). Dettaglio: sezione SELinux della pagina [Installazione su Linux](https://toutpanel.com/docs/installation/linux/#selinux-alma-rocky-rhel-fedora) della documentazione.
- **Registro di audit sigillato** (HMAC concatenato, ancore giornaliere, export firmato) di tutte le azioni: chi, che cosa, quando, da quale indirizzo IP; scheda «Raccomandazioni» nella pagina Sicurezza.

> **Reale / limiti**: regole e script anti-DDoS convalidati da `nft -c`, firewall testato con veri nftables e iptables in un **namespace di rete privato**; `apparmor_parser` reale; **gabbia** testata con veri processi sotto utenti di sistema creati per il test, un vero PHP-FPM e un'unità generata avviata da un **vero systemd** (in un namespace); `disable_functions` / `open_basedir` verificati con un vero PHP-FPM; WAF: test di configurazione reale (`nginx -t`, richiesta normale 200, quattro finti attacchi bloccati con 403). **Simulati**: Fail2ban, firewalld, CSF, ClamAV, rkhunter, aggiornamenti automatici, ImunifyAV (CLI simulata), comandi SELinux dei test unitari (esecutore fittizio; vengono eseguiti davvero solo nel laboratorio AlmaLinux qui sopra). **Non testati**: **SELinux in modalità enforcing con la gabbia e l'isolamento PHP-FPM per account**, Rocky Linux, RHEL e Fedora, **cgroup v2 reali con limiti applicati**, un server intero sotto un vero systemd, ToutWAF (console, remoto), BunkerWeb e SafeLine. **Limiti dell'isolamento**: kernel condiviso (una falla del kernel aggira tutto), rete non filtrata per account, `open_basedir` non vincola i comandi lanciati da PHP, database raggiungibili con le credenziali del sito; nessun servizio per account né gabbia su Windows e OpenLiteSpeed. Il **WAF integrato non analizza il corpo delle richieste POST**; il blocco GeoIP richiede il modulo `geoip2` e un database MaxMind, e agisce solo a livello HTTP. ModSecurity non è applicato su OpenLiteSpeed. Le scansioni OSV dipendono dall'accesso a `api.osv.dev` (disattivabile).

<a id="section-13"></a>

### 13. Monitoraggio e avvisi

- **Dashboard personalizzabile**: **23 widget** (CPU, RAM, dischi, I/O, carico, rete, servizi, quote, promemoria, backup, ticket…), disposizione salvata per utente; **monitoraggio storico** del server (campione ogni 60 s, 7 giorni) e **per account** (CPU, memoria, processi), **storico per nodo** del parco, processi che consumano raggruppati per account.
- **Stato dei servizi** con **riavvio automatico** in caso di crash (salvaguardia anti-loop, arresti volontari rispettati), avvio al boot.
- **Uptime**: sonde HTTP(S) con codice atteso e **parola chiave**, statistiche 24 h / 30 g, incidenti, avviso poi ripristino; 3 sonde nell'edizione Personale.
- **Avvisi**: disco pieno, quota raggiunta, servizio fermo, certificato in scadenza, **IP in blacklist**, backup fallito, deploy fallito, accesso insolito, failover di alta disponibilità, invii PHP bloccati…; **canali**: e-mail, **SMS** (Twilio, OVHcloud, Brevo), **Telegram** (Bot API ufficiale o self-hosted), webhook **Slack, Discord, Microsoft Teams** o JSON generico con filtro degli eventi; copia degli avvisi al titolare dell'account.
- **Analytics**: statistiche di frequentazione dei siti (visitatori online, provenienza, pubblico, mappa del mondo, pagine, eventi, obiettivi, funnel, report tecnici), senza cookie per impostazione predefinita e senza conservare indirizzi IP; fonti: log di accesso e tracker JavaScript; geolocalizzazione DB-IP; export, report via e-mail, avvisi, condivisione (**nuovo in 0.5**, vedi [Novità della 0.5](#novità-della-05)).
- **Visualizzatore di log** (pannello, siti, server web, MySQL, sistema, posta, Let's Encrypt, `journalctl -u`), seguito in diretta e ricerca.
- **Export Prometheus** `/metrics` (**Pro**), **dashboard Grafana** e **modello Zabbix** (6.0 e 7.0, YAML o JSON) scaricabili, file `UserParameter`.

> **Reale / limiti**: l'invio e-mail (SMTP, STARTTLS, autenticazione) è testato contro un **vero server SMTP locale**; Telegram, Slack, Discord, SMS: **endpoint HTTP simulato**, nessun messaggio reale inviato. Il **modello Zabbix non è stato importato in un vero Zabbix**; la dashboard Grafana non è stata importata in un vero Grafana. Gli avvisi partono solo se almeno un canale è configurato. Uptime: solo HTTP (nessuna sonda TCP né ping). L'elenco dei servizi monitorati è fisso.

<a id="section-14"></a>

### 14. Amministrazione del server

- **Servizi**: avviare, arrestare, riavviare, ricaricare, abilitare all'avvio; **aggiornamenti del sistema** (apt, dnf / yum, pacman, apk, zypper: sicurezza, automatici, riavvio richiesto, cronologia); **aggiornamento del pannello** per canale stabile / dev / personalizzato con backup preventivo, verifica dello stato di salute e **ripristino automatico**.
- **Indirizzi IP**: inventario IPv4 / IPv6, IP aggiuntivi persistenti (netplan, NetworkManager, ifupdown), IP dedicati per sito o per account, IP condivisi; **nome host, NTP, fuso orario, swap**.
- **Scelta e passaggio dei componenti**: server web (Nginx, Apache, entrambi, Caddy, OpenLiteSpeed, LiteSpeed Enterprise), versione di PHP, versione del DBMS, motori DNS, posta e FTP, acceleratori: tutti con ripristino.
- **Coda di attività** del pannello (priorità, concorrenza, annullamento, rilancio, pulizia), **riparazione automatica** (vhost e pool PHP-FPM non validi, socket mancanti, servizi fermi, certificati scaduti, root di proprietà di root; salvaguardia di 3 tentativi all'ora), **Diagnostica** (vedi [sezione 19](#section-19)).
- **Multi-server (Pro)**: un **pannello master** gestisce **nodi** web, posta, DNS e database separati (arruolamento tramite token, certificato fissato, account speculari, risorse instradate per ruolo, operazioni inoltrate).

> **Reale / limiti**: il passaggio Nginx / Apache / «entrambi» avvia e arresta realmente i servizi nell'ordine che libera le porte, ma è testato solo con un esecutore fittizio e la sintassi reale dei vhost; gli aggiornamenti del sistema e del pannello sono testati con `apt` in lettura, git / pip simulati, **nessun aggiornamento reale dal repository pubblico**; i comandi di rete (`ip addr add`) non sono stati eseguiti. Il multi-server è testato con **nodi simulati nello stesso processo**, **mai tra due macchine reali**. Il rilancio di un'attività esiste solo in memoria (perso al riavvio del pannello). La riparazione automatica non copre le configurazioni di posta, DNS e database.

<a id="section-15"></a>

### 15. Alta disponibilità e scalabilità *(Pro)*

> **Beta**: l'alta disponibilità e il multi-server sono collaudati solo in un simulatore (nodi, VRRP, NFS, GlusterFS e replica simulati); nessun failover è stato provato tra due macchine reali. Non costituisce una garanzia di disponibilità in produzione.

- **Bilanciamento del carico** tra nodi web: gruppi web (sito creato su ogni membro, frontale come sito proxy, pesi, riserva, verifica dello stato di salute e avviso).
- **IP flottante keepalived / VRRP**: istanze, priorità, `track_script`, indirizzo virtuale, monitoraggio del detentore e avviso di failover.
- **Storage condiviso**: export **NFS** creato dal pannello, assistente client NFS / **GlusterFS** (volume replicato, conferma obbligatoria), **CephFS** (solo montaggio); **sincronizzazione dei file** rsync periodica o lsyncd in tempo reale.
- **Replica dei database** MariaDB / PostgreSQL con failover automatico; **DNS secondari** e **MX secondario** automatici; **posta replicata** (replica Dovecot).
- **Migrazione di account a caldo** tra server (TTL abbassato, copia, manutenzione, risincronizzazione, passaggio DNS, relay del vecchio sito).

> **Reale / limiti**: solo `keepalived -t`, `exportfs`, `doveconf -n`, `nginx -t` e `apache2 -t` sono eseguiti davvero; **nodi, NFS, GlusterFS, VRRP, replica Dovecot, replica dei database: simulati, mai testati tra due macchine reali**. Il gruppo web ha un **frontale unico** (senza keepalived, punto di singolo guasto); il pannello master resta **unico**; il pannello gestisce il **montaggio** di Ceph ma non crea alcun cluster Ceph; il failover automatico dei database non è un consenso (preferisci Patroni o MaxScale per esigenze forti); la migrazione a caldo copia tramite archivi (nessun rsync differenziale) e riguarda solo siti, database e zone.

<a id="section-16"></a>

### 16. Migrazione *(import: Pro; export libero)*

- **Importer**: **cPanel**, **Plesk**, **DirectAdmin**, **ISPConfig** (dump SQL `dbispconfig`, archivio o **connessione SSH diretta**, anteprima con dimensioni, filtro per cliente), **hosting condiviso** (FTP / FTPS / SFTP e `mysqldump` remoto), **caselle IMAP** (imapsync o ripiego integrato); ispezione preventiva, report JSON e **CSV** con errori e incompatibilità, estrazione sicura degli archivi (anti zip-slip, bombe di decompressione).
- **Trasferimento di account tra server dello stesso pannello**: siti, database, zone DNS, **domini di posta** (caselle, chiavi DKIM, messaggi), account FTP, attività pianificate, certificati, impostazioni dei siti, piano e limiti; dimensione stimata, **simulazione a vuoto**, **ripresa** dopo un errore, **verifica di integrità SHA-256**, opzione di aggiornamento dei record DNS.

> **Reale / limiti**: ISPConfig: testato su un dump realistico e con un vero `sshd` locale; **cPanel, Plesk e DirectAdmin: testati su archivi fabbricati** con struttura completa, **non su veri backup**; hosting condiviso e IMAP: **simulati**; trasferimento tra server: **mai testato su due server fisici**. I messaggi passano tramite un archivio HTTPS (nessun rsync / SSH tra nodi), le password FTP importate vengono rigenerate e i cron importati disattivati, le estensioni PHP e le applicazioni «one-click» non vengono riprese, fetchmail non viene migrato, i database PostgreSQL in formato `pg_dump -Ft` di cPanel si riprendono a mano. I certificati Let's Encrypt vengono copiati come certificati manuali: riemettili dopo il passaggio del DNS.

<a id="section-17"></a>

### 17. API e automazione

- **API REST** che copre l'interfaccia (1269 operazioni OpenAPI misurate su questa versione): **tutta l'interfaccia poggia su di essa**; **token con ambiti** (scope) e **restrizione per indirizzo IP**; documentazione **OpenAPI / Swagger** (`/api/docs`, `/api/redoc`, riservata all'amministratore).
- **CLI di amministrazione** `toutpanel`: ciclo di vita del pannello (porta, ingresso, password, aggiornamento, licenza, nodo) e comandi di gestione scriptabili con `--json` (`site`, `account`, `db`, `mail`, `dns`, `backup`, `cron`, `ftp`, `task`, `stack`, `firewall`, `waf`, `runtimes`, `diag`, `isolation`, `caddy`, `litespeed`…). La CLI non copre tutto ciò che fa l'API.
- **Webhook in uscita firmati** (HMAC, nuovi tentativi, quote) ed **eventi** (creazione o eliminazione di account, sito, dominio, database, zona, fattura…); **script pre / post-azione** (uno script pre che fallisce blocca l'azione).
- **Ansible, Terraform, OpenTofu, Pulumi, Helm**: moduli di infrastruttura del **Marketplace** (*beta*: testati contro un vero pannello di dimostrazione, non contro un'infrastruttura di produzione); nessun provider Terraform dedicato (si usa il provider generico REST o `http`).

> **Reale / limiti**: alcune route non accettano in modifica i campi di creazione. Il riferimento dell'API è in francese.

<a id="section-18"></a>

### 18. Commerciale, fatturazione e rivendita *(Pro)*

> **Beta**: pagamenti Stripe e PayPal (mai provati contro i veri servizi, nessun pagamento reale) e moduli WHMCS, Blesta e HostBill (simulatore o false classi, mai nel vero software). La fatturazione nativa (fatture, IVA, solleciti) è testata.

- **Fatturazione nativa**: piani, fatture (IVA, pro rata, numerazione, solleciti, PDF), pagamenti **Stripe, PayPal, bonifico**, insoluti e **sospensione automatica**, **report di utilizzo** e fatturazione a consumo (CSV, righe di eccedenza in fattura).
- **Provisioning automatico all'ordine** (`POST /api/billing/provision` e webhook d'ordine firmato): account, sito, zona DNS, dominio di posta e database in una sola operazione; accesso diretto (SSO) dall'area clienti.
- **Integrazioni**: moduli WHMCS, Blesta, HostBill, FOSSBilling, WooCommerce, PrestaShop, Easy Digital Downloads… del **Marketplace** (vedi sotto).
- **White label** dei rivenditori: nome, logo (tramite indirizzo o lettera, **nessun caricamento di file**), colori, piè di pagina, supporto, **dominio personalizzato del pannello** con Let's Encrypt; **e-mail transazionali** personalizzabili (modelli globali dell'amministratore); **ticket di supporto** (allegati, note interne, SLA, perimetro rivenditore); **annunci** mirati per ruolo, piano o account.

> **Reale / limiti**: la fatturazione nativa è testata (pro rata, IVA, numerazione, solleciti, documenti). **Stripe e PayPal sono stati testati con trasporti simulati, mai contro i veri servizi**. **WHMCS: modulo testato contro un simulatore di WHMCS scritto sulla base della sua documentazione, mai in un vero WHMCS**; **Blesta e HostBill: moduli testati solo con false classi (beta), mai nei veri prodotti**; ClientExec: solo strutturale. **FOSSBilling, WooCommerce, PrestaShop 8.1.7 ed Easy Digital Downloads 3.7.1: moduli installati ed eseguiti nella vera piattaforma.** I **200 gateway di pagamento del Marketplace sono «generati»** a partire dalla documentazione pubblica di ciascun provider: **mai testati contro i veri servizi**. L'emissione del certificato di un dominio personalizzato non è esercitata dai test; i modelli di e-mail non sono personalizzabili per rivenditore.

<a id="section-19"></a>

### 19. Esperienza utente

- **Interfaccia responsive** utilizzabile da mobile (menu comprimibile, target touch); **modalità scura** (chiara, scura o di sistema); **13 temi** e colore di accento libero ([Temi](#temi)).
- **Multilingue**: **interfaccia in 10 lingue** (français, English, español, Deutsch, italiano, português, Nederlands, русский, 中文, العربية con scrittura da destra a sinistra; 8 039 testi dell'interfaccia); **messaggi restituiti dal server tradotti** nelle 10 lingue (5 649 modelli di messaggio, tradotti al 100% nelle altre 9 lingue secondo lo strumento di controllo) così come il **catalogo della Diagnostica**; installer in 10 lingue; **documentazione** tradotta al 78% delle pagine (75 su 96) in ciascuna delle 9 lingue diverse dal francese, inglese compreso.
- **Ricerca globale** `Ctrl+K` (siti, domini, zone, domini di posta, caselle, alias, database, FTP, account, attività, backup, applicazioni) filtrata dai tuoi diritti; **guida contestuale** su ogni pagina.
- **16 assistenti di configurazione** passo passo, per i non esperti: sito web (dominio + SSL + DNS + database + FTP + backup in un solo passaggio), database, account FTP, utente / cliente, posta, backup automatico, attività pianificata, deploy Git, installazione di applicazione, PHP, hardening della sicurezza, avvisi, protezione (WAF), HTTPS, zona DNS, firewall. Ciascuno spiega, convalida in diretta, mostra **«Ecco cosa verrà fatto»**, applica con **ripristino** in caso di errore, poi **testa davvero** (connessione, consegna di un messaggio, certificato, finti attacchi…) e propone una correzione automatica.
- **Diagnostica** (Sistema › Diagnostica): **844 verifiche** in **15 categorie** (rete, DNS, web, sistema, pannello, posta, backup, database, sicurezza, FTP / SFTP, Docker, attività pianificate, applicazioni, prestazioni, servizi di terze parti), **90 correzioni automatiche** con anteprima e conferma, **7 profili** («Il mio sito non si visualizza», «Le mie e-mail non arrivano», «Il server è lento»…), cronologia con confronto, export JSON / CSV / Markdown / HTML; **pianificazione con avviso: Pro**.
- **Strumenti**: verifica DNS, test HTTP e header, certificato SSL, ping, traceroute, test di porta, test SMTP, WHOIS.
- **Accessibilità**: tastiera completa, link di salto al contenuto, modali con focus trap, ruoli ARIA, annunci per screen reader, contrasto elevato, `prefers-reduced-motion`. L'interfaccia **mira** al livello AA delle WCAG 2.1.

> **Reale / limiti**: **la conformità WCAG AA non è dimostrata**: nessun audit completo (axe, Lighthouse, screen reader) è stato eseguito; i test verificano la presenza degli attributi nei sorgenti e il contrasto dei badge. Gli assistenti sono testati con veri servizi quando possibile (veri Postfix / Dovecot in stack privato, `named-checkzone` e `dig` reali, vero nftables in un namespace privato, vera richiesta normale e finti attacchi contro un WAF, vero `git` su repository locale); **simulati**: Fail2ban e firewall reali, aggiornamenti automatici, installazione di estensioni PHP tramite `apt`, GitHub, certificato Let's Encrypt (CA di prova locale); SFTP / S3 di un assistente di backup non testati end-to-end. Il pulsante «Assistente» non appare nell'intestazione della pagina Siti (che ha il proprio assistente di creazione) né in quella dello Store; gli assistenti di avvisi, sicurezza, WAF e firewall sono riservati all'amministratore; il test SMTP, ping e traceroute della Diagnostica sono poco esercitati dai test; alcuni messaggi composti dinamicamente restano in francese; una parte della Diagnostica è testata con fail2ban, firewall, `apt`, PostgreSQL, MongoDB e systemd simulati.

<a id="section-20"></a>

### 20. Conformità e governance

- **GDPR**: **export dei dati di un cliente** (scheda, siti, dump di database, Maildir, zone DNS) in archivio, **cancellazione completa** (eliminazione e anonimizzazione di fatture, registri di audit e accessi), richiesta di cancellazione da parte del cliente, **registro dei trattamenti** (JSON o Markdown).
- **Retention e rotazione dei log** configurabili (audit, accessi, attività, uptime, monitoraggio, antimalware, webhook, export, log dei siti, log del pannello).
- **Registro di audit sigillato** (HMAC concatenato) esportabile e verificabile, con **ancoraggio esterno** giornaliero (file append-only, syslog, webhook: **Pro**); **tracciabilità degli accessi del provider** ai dati dei clienti (letture sensibili registrate, e-mail al cliente).
- **Policy di password e 2FA imponibile**: regole di complessità, cronologia, scadenza; 2FA obbligatorio per ruolo o per piano.

> **Reale / limiti**: la retention predefinita è di **90 giorni** per l'audit e il registro degli accessi: alzala tu stesso se devi conservare 12 mesi; copre solo i log del pannello (non i log di sistema FTP / SSH / posta al di fuori di logrotate dei siti). **«Hosting dei dati localizzato»: nessuna funzione tecnica**: il campo «regione dei dati» è un testo informativo ripreso nel registro; il pannello è self-hosted, quindi i tuoi dati restano sul tuo server, ma nulla vincola per esempio la regione di una destinazione di backup remota. «**Infalsificabile**» è vero solo con un ancoraggio esterno: un amministratore di sistema locale potrebbe riscrivere la catena e le ancore locali. Non esiste un'impostazione «2FA obbligatorio per tutti» con un clic (spunta i ruoli interessati).

---

### Oltre le 20 sezioni

#### Stack software, installer e procedura guidata di configurazione

- **Compositore di stack**: profili di partenza (sito singolo, multi-sito, provider di hosting, alte prestazioni, applicazione, solo posta, solo DNS, nodo, LAMP…) adattati alla memoria rilevata, scelta di server web, PHP, database, FTP, posta, DNS, sicurezza, runtime e strumenti; **schema di architettura** aggiornato a ogni scelta (export SVG / PNG), memoria e disco stimati, regolazioni automatiche proporzionali alla RAM.
- **Stessi motori, tre ingressi**: la **procedura guidata di configurazione** (9 passaggi), la pagina **Impostazioni › Stack software** (stato reale, aggiunta, cambio di versione) e `toutpanel stack` (da riga di comando e per l'automazione). Installazione **riprendibile e idempotente**: un passaggio fallito non viene mai contato come riuscito; i componenti «in arrivo» sono visibili ma rifiutati, senza simulazione.
- **Acceleratori** (pagina dedicata): OPcache, JIT, APCu, Redis / Valkey, Memcached, cache FastCGI, Brotli; **Varnish**, **Zstandard**, **HTTP/3** con stato reale, memoria, impostazioni, «Svuota la cache» e limiti indicati.
- **Compatibilità delle distribuzioni** con livelli di supporto (`toutpanel compat`); **installer multilingue** `install.sh` / `install.ps1`.

#### CMS

- **Pagina CMS**: catalogo di **<!--c:pub-->1119<!--/c--> CMS e applicazioni web**, di cui **<!--c:pub_verified-->1119<!--/c--> verificati** (sorgente delle versioni interrogata, URL di download controllato): **<!--c:pub_free-->1118<!--/c--> gratuiti** e **<!--c:pub_paid-->1<!--/c--> commerciali**; ricerca, filtri per categoria, tipo (PHP, Node.js, Python, Go, Java, .NET, statico) e distribuzione, indicatore «pronto» o «prerequisiti mancanti».
- **Scelta della versione**: ultima stabile per impostazione predefinita, tutte le versioni pubblicate (anteprime su richiesta); scheda con prerequisiti verificati, sito esistente o nuovo, sottocartella, database creato automaticamente, account amministratore e lingua, monitoraggio in diretta.
- **Installazioni centralizzate**: rilevamento su tutti i siti (anche al di fuori del pannello), versione installata e ultima versione, banner degli aggiornamenti; **backup**, **aggiornamento** con backup preventivo e ripristino, **Aggiorna tutto**, **clonazione**, reinstallazione, eliminazione, registro, aggiornamenti minori automatici per installazione.
- **Software commerciali**: scheda con editore, prezzo indicativo e link di acquisto; installazione a partire dal **pacchetto fornito dall'editore** (upload, percorso o URL privato) e dalla sua chiave di licenza.
- **Ricerca locale delle versioni**: il pannello interroga da sé le fonti ufficiali (wordpress.org, GitHub, Packagist, npm, PyPI, siti degli editori), cache di 6 h, **due volte al giorno** (05:23 e 17:23, regolabili); avviso tramite i canali di notifica.

#### WAF, Store, Marketplace e personalizzazione

- **WAF**: vedi [sezione 12](#section-12). Motore **ToutWAF** installabile dal pannello tramite l'installer ufficiale (canale stabile o dev, console su `:9443`, sincronizzazione dei siti, aggiornamento con ripristino) o con `toutpanel waf install toutwaf`; **ToutWAF remoto**: il pannello si collega a un ToutWAF di un altro server (siti dichiarati tramite l'API REST, certificato della console fissato per impronta, token cifrato, 80 / 443 limitati al solo ToutWAF).
- **Store** collegato al catalogo toutpanel.com: applicazioni, software server (apt, dnf, pacman, apk, zypper, winget), **moduli** (manifesto convalidato, SHA-256 obbligatorio, caricamento a caldo), temi; invio di uno zip locale, modalità offline.
- **Marketplace di integrazioni**: **2391 moduli** (800 moduli originali e 1591 connettori API generati da specifiche ufficiali) suddivisi in famiglie (gateway di pagamento, CI/CD, monitoraggio, modelli Docker Compose, temi, notifiche, backup, infrastructure as code, SSO, automazione, DNS / CDN, estensioni di CMS, fatturazione / provisioning, registrar, client API…). **Maturità e livello di validazione indicati su ogni scheda**: **1770 «Stabile»**, di cui **63 «reale»** (temi eseguiti in un vero pannello ToutPanel), **96 «ufficiale»** (eseguiti contro il software, l'immagine o l'emulatore ufficiale del fornitore, per esempio Grafana, Keycloak, WordPress o `stripe-mock`) e **1611 «contratto»** (eseguiti contro un server finto generato dalla specifica OpenAPI ufficiale del fornitore, **senza account reale**); **621** non sono promossi (beta, o generati dalla documentazione pubblica del fornitore e **mai provati con il vero servizio**). Cifre del 1° novembre 2026 (`scripts/lab/reports/stabilite-marketplace-2026-11-01.md`).
- **Personalizzazione**: 13 temi, colore di accento libero, densità, logo, CSS, link del menu, template Jinja dei vhost e delle e-mail, tema esportabile.

## Stato delle prove al 14 novembre 2026

Questa sezione riassume, in base ai rapporti riproducibili di `scripts/lab/reports/` e ai test di `tests/`, ciò che è stato **realmente eseguito** e ciò che non lo è stato. **Prevale** sulle tabelle più vecchie più sotto («Cosa è testato davvero, simulato o non testato», «Limiti noti»), alcune righe delle quali risalgono a ottobre e non sono tutte aggiornate. «Provato» significa: eseguito con il vero software o con il server di prova ufficiale del servizio; «emulatore»: servizio compatibile scritto da terzi; «non provato»: mai eseguito. Il pannello mostra «Convalida in corso» per ciò che non è stato ripetuto end-to-end.

| Ambito | Provato davvero | Limiti, non provato |
|---|---|---|
| **Linux: installazione** | Percorso completo (installer minimo, pannello, stack Nginx + PHP + MariaDB, sito con database, SSL autofirmato, aggiornamento del sistema, riavvio, disinstallazione) in una macchina virtuale QEMU su **26 versioni**: Ubuntu 22.04, 24.04, 26.04; Debian 11, 12, 13; AlmaLinux e Rocky Linux 8, 9, 10; CentOS Stream 9, 10; Fedora 43, 44; openSUSE Leap 15.6, 16.0, Tumbleweed; Alpine 3.20 a 3.24; Arch Linux; Amazon Linux 2023 (ToutPanel 0.7.5, dal 25 ottobre al 1° novembre 2026) | RHEL non provato direttamente (stessi pacchetti di AlmaLinux e Rocky); non ripetuto con la 0.7.11; `aarch64` mai provato; QEMU senza accelerazione hardware: nessuna misura di prestazioni |
| **Windows** | Windows (prove in macchina virtuale, versioni esatte in «Sistemi testati»): installazione con `-Stack` (Nginx, PHP 8.5, MariaDB), sito PHP con database, SSL autofirmato, backup e ripristino, riavvio, disinstallazione, reinstallazione e aggiornamento tra versioni | ogni sistema non indicato come «validato» in «Sistemi testati» non è stato provato; opzioni `-Waf*` non provate; un arresto di Nginx dopo un riavvio, visto una volta su Windows Server 2022, non è stato riprodotto |
| **Server web** | Nginx, Apache 2.4 (PHP-FPM, TLS, reindirizzamenti), OpenLiteSpeed, Caddy 2.11, LiteSpeed Enterprise 6.3.7 (prova ufficiale di 15 giorni, con WordPress), Varnish e HTTP/3 con veri server su Ubuntu 24.04, Debian 12 e AlmaLinux 9; OpenLiteSpeed 1.9.4: modulo ModSecurity nativo (OWASP CRS 4.30.0) e Adminer / phpMyAdmin tramite l'ascoltatore locale dedicato; HTTP/3: nginx.org 1.31.8 e Caddy 2.11 con un vero client QUIC (aioquic), e rilevazione delle opzioni di compilazione del Nginx di sei distribuzioni | Licenze LiteSpeed gratuita (Starter) e a pagamento non provate; Caddy senza emissione ACME reale; Apache + mod_php provato solo su AlmaLinux 10; HTTP/3 di OpenLiteSpeed e LiteSpeed non provato con un client QUIC; Apache non ha alcun modulo HTTP/3 stabile |
| **VPN** | WireGuard, OpenVPN, IPsec / IKEv2, L2TP / IPsec e SSTP (SoftEther) in una macchina virtuale Debian 12 con kernel completo, con client Linux: tunnel, traffico, peer revocato rifiutato; kill-switch verificato con WireGuard, OpenVPN e IPsec / IKEv2; AlmaLinux 9 (container): WireGuard, OpenVPN e strongSwan installati dal pannello, OpenVPN con tunnel, traffico, revoca e kill-switch, strongSwan IKEv2 attivo; SSTP: `sstp-client` compilato dalla sorgente ufficiale (difetto trovato e corretto) | Nessun dispositivo reale (iOS, Android, Windows, macOS); altre distribuzioni non provate; kill-switch non verificato con L2TP e SSTP; tunnel WireGuard, IPsec, L2TP e SSTP impossibili sul kernel dell'host di prova AlmaLinux 9 (né WireGuard, né XFRM, né PPP) |
| **WAF integrato** | Suite ufficiale OWASP CRS 4.30.0 su un vero nginx (e Apache + mod_security2), metà «di controllo» di 1 822 attacchi mai guardata per scrivere le regole: livello 1, 79,7 % bloccati (nginx) e 80,6 % (Apache) con 1,7 % di rifiuti errati su 515 richieste legittime; livello 2, 86,1 % e 86,3 % con 4,3 % di rifiuti errati | Rilevamento SQL (67 % al livello 1) ben al di sotto di ModSecurity + CRS; senza il connettore ModSecurity il corpo delle richieste non viene analizzato (18,7 % della suite); richieste legittime scritte da noi, mai misurate su un vero hoster; OpenLiteSpeed e LiteSpeed non misurati |
| **ToutWAF, BunkerWeb, SafeLine** | ToutWAF 0.3.1 e 0.4.3-dev (installer pubblico): applicazione creata, policy pubblicata, attacco bloccato, sito eliminato; BunkerWeb 1.6.5 e SafeLine 9.4.3 (immagini ufficiali con Docker): sito sincronizzato, attacchi bloccati, richiesta sana servita. Blocco misurato sulla suite OWASP CRS: ToutWAF 23 %, BunkerWeb 73 % (un quarto della suite), SafeLine 11 % (livello bilanciato) | Questi tassi non sono garanzie (SafeLine non funziona per firme); installazione di ToutWAF dal pannello su Debian 12: prova in una macchina virtuale con una licenza Pro simulata, non ripetuta da allora |
| **Licenza comune ToutPanel + ToutWAF** | Codice del sito delle licenze su un database usa e getta e un vero ToutWAF 0.4.3-dev: chiave gratuita Free+ attivata, piano riconosciuto dai due prodotti, un solo account di attivazione | Server di licenze di produzione, chiave reale, pacchetti a pagamento: non provati |
| **Certificati** | Pebble (HTTP-01, DNS-01 con BIND, EAB, rinnovo, revoca); Let's Encrypt (staging) reale fino alla validazione (account, ordine, sfida rifiutata perché il nome non è nostro); ZeroSSL reale: credenziali EAB ottenute senza account, account ACME creato e ordine aperto presso ZeroSSL | Nessuna emissione completa presso un'autorità pubblica (serve un nome pubblico raggiungibile); ZeroSSL lascia la sfida in sospeso all'infinito per un nome irraggiungibile: il pannello limita ora l'attesa a 15 minuti e lo spiega; Buypass rimosso, il servizio è chiuso |
| **DNS** | BIND, PowerDNS e Knot reali; API PowerDNS contro un vero PowerDNS; cluster da 2 a 4 server (TSIG, DNSSEC) con veri demoni in namespace di rete, poi su una macchina virtuale Debian 12 | Route 53: emulatore (moto); Cloudflare e OVH: schemi ufficiali delle loro API, nessun account reale; mai su macchine fisiche distinte |
| **Posta** | Postfix + Dovecot + OpenDKIM, Exim + Dovecot, Rspamd, ClamAV (file EICAR), Roundcube, SOGo e Stalwart con veri invii e letture IMAP; webmail: aggiornamento di un Roundcube 1.6 con i suoi dati (nessuna riga persa) con Apache, Ubuntu 24.04 e AlmaLinux 9 (37 controlli ciascuno); Mox, Mailu, Modoboa e iRedMail installati e attivati dal pannello con veri demoni (da 52 a 76 controlli superati ciascuno) | Stalwart ripetuto solo su Debian 12; un server di posta affidabile richiede IP pubblico, DNS inverso e porte aperte (non verificabile qui); mailcow: prova non completata (limiti di disco e di kernel della macchina di prova), resta «in corso di validazione»; ogni motore di posta è stato provato su un solo sistema (Debian 12 o Ubuntu 24.04), senza server remoto reale |
| **Database** | MariaDB, MySQL, Percona Server e PostgreSQL reali; replica di MariaDB e PostgreSQL e cluster Galera tra istanze reali in namespace di rete | Mai tra due macchine fisiche; replica di MySQL di Oracle e Percona non supportata |
| **Backup** | restic verso cartella, REST, SFTP, WebDAV, SMB e S3 (MinIO ufficiale), rclone (S3, SFTP, WebDAV), Borg 1.2.8 e rsync tramite un vero `sshd`, ToutPanel Backup (macchina virtuale Debian 12); ToutPanel Backup: installazione via SSH (Debian 12 e AlmaLinux 10: 71 controlli su 71 ciascuno, container systemd) e ripristino dal pannello (sito, database, elementi scelti, pannello nuovo) con il vero server, rest-server, restic e MariaDB; posta sul posto con un vero Dovecot e un vero Postfix, PostgreSQL e SQLite reali | Nessun account reale Amazon S3 o Backblaze B2 (B2: API S3 contro un emulatore); rsync e Borg mai verso un server remoto reale; Borg 2.x non provato; ToutPanel Backup su un'altra macchina reale, applicazione della configurazione del server, SELinux enforcing, aarch64 e snapshot oltre 2 GiB non provati |
| **Applicazioni (CMS)** | <!--c:panel_total-->1291<!--/c--> applicazioni del catalogo installate dal vero servizio del pannello e verificate via HTTP: <!--c:val_valide-->944<!--/c--> installate e funzionanti, <!--c:val_assistant-->175<!--/c--> con procedura guidata di installazione servita, <!--c:val_echec-->70<!--/c--> errori, <!--c:val_nt-->101<!--/c--> non testabili qui | Le altre <!--c:val_other-->347<!--/c--> non hanno il badge «Convalidata» nel pannello («Convalida in corso») |
| **Marketplace** | 2391 moduli, 1770 dei quali «Stabile»: 63 reali (temi in un vero pannello), 96 ufficiali (software, immagine o emulatore ufficiale del fornitore), 1611 di contratto (server finto generato dalla specifica ufficiale) | «Stabile · contratto» = nessun account reale; 621 moduli non promossi (beta o generati dalla documentazione, mai provati con il vero servizio) |
| **Pagamento, SSO, 2FA** | Stripe contro lo `stripe-mock` ufficiale; PayPal contro lo schema OpenAPI ufficiale; SSO contro OpenLDAP, SimpleSAMLphp e Authelia; WebAuthn con un autenticatore virtuale di Chromium | Nessun account reale Stripe o PayPal, nessun provider di identità di produzione, nessuna chiave di sicurezza fisica |
| **Alta disponibilità** | Cluster DNS e cluster di database (righe precedenti); sincronizzazione dei gruppi web con un vero sshd, rsync, rrsync e lsyncd 2.2.3 (chiave a comando forzato, protezioni contro una sorgente vuota); promozione di una replica MariaDB con due vere istanze 10.11; gruppi di nodi (lotti 1 e 2) in spazi di rete Linux: 13 guasti sotto carico, nessuna scrittura confermata persa | IP mobile VRRP, GlusterFS, NFS e replica di Dovecot: mai provati tra due macchine reali; gruppi di nodi: in corso di validazione (una sola macchina, né macchine distinte né DNS reale) |
| **Lingue e documentazione** | Interfaccia e messaggi del server in 10 lingue; la documentazione esiste nelle altre 9 lingue (strumento `scripts/docs_i18n.py`, pagine riviste poi timbrate): una pagina la cui sorgente francese è cambiata dopo la traduzione (soprattutto le pagine di riferimento generate e alcune guide su posta e repository Linux) mostra il banner «traduzione forse obsoleta», e le guide recenti sui motori di posta possono esistere solo in francese con il banner «pagina non tradotta» | Alcuni messaggi composti dinamicamente lato server restano in francese; nessuna pagina viene timbrata senza essere stata tradotta e riletta |

## Cosa è testato davvero, simulato o non testato

«Testato» significa qui eseguito dalla suite di test automatici del progetto (8 716 test raccolti per questa versione) o da una verifica manuale descritta nel registro delle modifiche. I test delle funzioni sono stati fatti su **Ubuntu 24.04**; il percorso completo di installazione è stato eseguito inoltre in macchine virtuali su **Ubuntu 22.04, Ubuntu 24.04, Debian 12 e Debian 13**, dopo un vecchio laboratorio SELinux su **AlmaLinux 9.8 e 10.2** (vedi l'ultima riga). Questa tabella riassume le sezioni qui sopra.

| Ambito | Testato davvero | Simulato (esecutore fittizio, falso servizio, trasporto simulato) | Non testato |
|---|---|---|---|
| **Server web** | vero Nginx che serve siti (curl); `nginx -t`, `apache2 -t`; vero OpenLiteSpeed 1.7 / 1.8 / 1.9 (passaggio da e verso Nginx, LSPHP, LSCache, HTTPS, HTTP/3); vero Caddy da 2.8 a 2.11 (passaggio, HTTP/3, ACME contro Pebble); vero Nginx 1.31 di nginx.org in HTTP/3, installato poi rimosso; modulo Zstandard compilato; pagine di errore predefinite con Caddy e OpenLiteSpeed | passaggio Nginx / Apache / «entrambi» (esecutore fittizio); Nginx davanti ad Apache | Apache servito davvero; Caddy / OpenLiteSpeed su Red Hat, Fedora, Arch, Alpine, SUSE; avvio tramite systemd (Varnish compreso); repository ufficiale apt di Caddy; Caddy con un vero Let's Encrypt |
| **PHP e applicazioni** | vero php-fpm (`-t`, `disable_functions`, `open_basedir`); Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; `npm`, `pip`; .NET 8 (applicazione ASP.NET Core); WordPress con wp-cli reale; Docker (demone privato) | Go, Java; installazione delle versioni PHP dai repository; installazioni di CMS (download; solo WordPress è reale) | Ruby (non compilato); unità systemd di un'applicazione avviata |
| **SSL / TLS** | Pebble + certbot 5.8 + BIND; OCSP reale; `openssl s_client` | — | **vero Let's Encrypt, ZeroSSL, Buypass**; OpenLiteSpeed / Caddy con TLS rinforzato |
| **DNS** | BIND, PowerDNS, Knot reali; `named-checkzone`, `dig`; ciclo di passaggio con DNSSEC | API Cloudflare, OVH, Route 53, PowerDNS; cluster di server secondari | **due veri server DNS**; vere API dei provider |
| **Posta** | vero Postfix (coda, stack privato dell'assistente); `doveconf`; Radicale 3.8; SpamAssassin / spamd / spamc; `mail()` PHP; Exim 4.97 + Dovecot 2.3 (ACL DATA contro un vero Rspamd 3.8); SpamAssassin con amavisd-new e spamass-milter davanti a un vero Postfix | Rspamd (tranne con Exim), ClamAV, mlmmj, fetchmail | `sogod` (SOGo); catena VMC di BIMI; firma DNSSEC per DANE |
| **Database** | SQLite; istanze MariaDB reali (preproduzione, Diagnostica); `mongod` 7 sotto Docker (se presente); Adminer 6.1.2 / phpMyAdmin 5.2.3 con vero PHP (relay del pannello sotto Nginx e Apache); MySQL 8.4 / 9.7 / innovation e Percona 8.0 / 8.4 (istanze private) | utenti e privilegi MariaDB / MySQL (SQL simulato); **PostgreSQL**; replica | **installazione di MySQL Oracle e di Percona tramite il gestore di pacchetti**; replica tra due server reali |
| **File e FTP** | handshake FTPS reale; vero bash in PTY; jailkit; `wsgidav`; Pure-FTPd, ProFTPD, vsftpd e solo SFTP (demoni reali) | `setquota`; ricaricamento reale di `sshd` | famiglia Red Hat per i motori FTP; terminale Windows completo |
| **Backup** | zip cifrato, incrementale, server completo; **rsync** (SSH locale); **Borg 1.2.8** | **restic, S3, Backblaze B2, rclone**; Btrfs / ZFS / LVM; test di ripristino MySQL / PostgreSQL | **vero repository restic o S3**; Borg 2.x; rsync verso un server remoto |
| **Sicurezza e isolamento** | `nft -c`; nftables / iptables in un namespace privato; `apparmor_parser`; **gabbia** (veri processi, PHP-FPM, systemd 255 in un namespace); WAF (richiesta normale + 4 finti attacchi); **SELinux Enforcing su AlmaLinux 9.8 e 10.2** (laboratorio QEMU, con fail2ban e firewalld reali) | Fail2ban, firewalld, CSF, ClamAV, rkhunter, aggiornamenti automatici; ImunifyAV (CLI simulata); comandi SELinux (test unitari) | **SELinux enforcing con la gabbia e l'isolamento PHP-FPM per account**; **cgroup v2 reali con limiti applicati**; server intero sotto systemd; ToutWAF, BunkerWeb, SafeLine |
| **Autenticazione** | OIDC (server locale); SAML (IdP di prova, 31 test); LDAP (vero `slapd`); WebAuthn (autenticatore virtuale Chromium); TOTP, blocco, sessioni | — | **chiave di sicurezza fisica**; provider di identità reali |
| **Analytics** *(nuovo in 0.5)* | motore e API (≈ 560 test); vero Chromium contro un vero pannello (54 verifiche); tracker su una vera pagina; Proxy con vero Nginx e vero Apache; lettore MMDB sul vero database DB-IP Paesi | database DB-IP Città e Reti (file sintetici); Caddy (solo rendering e sintassi) | Safari e Firefox; vera scheda grafica (fluidità della mappa); OpenLiteSpeed, LiteSpeed Enterprise, IIS (Proxy non supportato) |
| **Monitoraggio** | SMTP locale (STARTTLS); `/metrics` | Telegram, Slack, Discord, SMS (HTTP simulato) | import del modello Zabbix; import della dashboard Grafana |
| **Alta disponibilità e multi-server** | `keepalived -t`, `exportfs`, `doveconf -n` | nodi, NFS, GlusterFS, VRRP, dsync, replica dei database | **due macchine reali** |
| **Migrazione** | ISPConfig (dump + vero `sshd` locale); rsync | cPanel / Plesk / DirectAdmin (archivi fabbricati); hosting condiviso; IMAP | veri backup cPanel / Plesk / DirectAdmin; due server fisici |
| **Fatturazione e Marketplace** | FOSSBilling, WooCommerce, PrestaShop 8.1.7, Easy Digital Downloads 3.7.1; moduli IaC contro un vero pannello | Stripe, PayPal; simulatore WHMCS; Blesta / HostBill (false classi) | **vero WHMCS, Blesta, HostBill, ClientExec**; **veri gateway di pagamento**; Matomo reale |
| **Interfaccia e accessibilità** | browser Chromium (WebAuthn, SAML, OIDC); test node dei componenti | — | **audit WCAG completo** (axe, Lighthouse, screen reader) |
| **Distribuzioni e architetture** | Ubuntu 24.04 (test delle funzioni); **percorso completo di installazione** (installer minimo, pannello, stack standard, sito PHP + database, SSL autofirmato, aggiornamento del sistema, riavvio, disinstallazione) in macchine virtuali QEMU senza accelerazione hardware, un solo nodo: **Ubuntu 22.04, Ubuntu 24.04, Debian 12 e Debian 13** (10 e 11 ottobre 2026, 68 controlli su 68 ciascuna); vecchio laboratorio **AlmaLinux 9.8 e 10.2 con SELinux Enforcing** (4 ottobre 2026: 69/69 e 68/68 controlli, 0 rifiuti AVC, riavvio incluso; percorso limitato a Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld) | — | **AlmaLinux, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11, Ubuntu 26.04**: riconosciuti dall'installer, **test in corso** (non convalidati); **Apache, OpenLiteSpeed, Caddy, Exim, PostgreSQL, multi-server, ToutWAF e l'isolamento PHP-FPM per account** non coperti dal percorso in macchina virtuale; `aarch64`, Windows (meno collaudato di Linux) |

La suite conta 8 716 test raccolti al momento della stesura; alcuni dipendono dall'ordine di esecuzione (stato condiviso). I marcatori «simulato» non significano che la funzione sia inutilizzabile: la logica e i comandi generati sono verificati, ma **non la loro esecuzione sul servizio reale**.

## Schermate

Le 13 schermate chiave disponibili in italiano (`screenshots/it/`) sono mostrate nella lingua dell'interfaccia italiana; **tutte le altre schermate sono in francese** (`screenshots/`). Il [README inglese](README.en.md) usa quelle di `screenshots/en/` per le schermate disponibili in quella lingua.

| | |
|---|---|
| ![Home](screenshots/it/dashboard.webp)<br>**Home**: indicatori, contatori, punti di attenzione, licenza | ![Siti web](screenshots/it/sites.webp)<br>**Siti web**: domini, tipo, root, traffico, SSL e azioni |
| ![PHP](screenshots/php.webp)<br>**PHP**: versioni 5.6 → 8.5 affiancate, stato del supporto, pool FPM | ![Deploy Git](screenshots/git.webp)<br>**Impostazioni del sito**: deploy Git, SSL, reindirizzamenti, sicurezza |
| ![DNS](screenshots/dns.webp)<br>**DNS**: zone BIND o provider, template, DNSSEC, cluster | ![Certificati SSL](screenshots/certs.webp)<br>**Certificati**: validità, emittente, rinnovo, certificato del pannello |
| ![Server di posta](screenshots/it/mail.webp)<br>**Server di posta**: Postfix, Dovecot, OpenDKIM, porte e schede | ![Webmail](screenshots/webmail.webp)<br>**Webmail**: Roundcube o SnappyMail installato con un clic |
| ![Database](screenshots/it/databases.webp)<br>**Database**: MariaDB, PostgreSQL, MongoDB, SQLite, Redis | ![File](screenshots/files.webp)<br>**File**: editor, archivi, cestino, permessi, occupazione |
| ![CMS](screenshots/cms.webp)<br>**CMS › Installa**: <!--c:pub_verified-->1119<!--/c--> CMS e applicazioni verificati, ricerca, filtri, indicatore «pronto» | ![Scheda di installazione](screenshots/cms-app.webp)<br>**Scheda di un CMS**: prerequisiti verificati, scelta della versione, sito di destinazione, database |
| ![Installazioni CMS](screenshots/cms-installed.webp)<br>**CMS › Installazioni**: versioni, aggiornamenti disponibili, backup, clonazione | ![WAF › Motore](screenshots/waf-engine.webp)<br>**WAF › Motore**: ToutWAF consigliato, WAF integrato, BunkerWeb, SafeLine |
| ![Terminale](screenshots/terminal.webp)<br>**Terminale**: shell interattiva bash / PowerShell nel browser | ![Applicazioni](screenshots/apps.webp)<br>**Applicazioni**: WordPress, Joomla, Drupal, PrestaShop, Nextcloud… |
| ![Store](screenshots/software.webp)<br>**Store**: software server, moduli e temi con un clic | ![Sicurezza](screenshots/it/security.webp)<br>**Sicurezza**: raccomandazioni, firewall, anti-DDoS, Fail2ban |
| ![WAF](screenshots/it/waf.webp)<br>**WAF**: protezioni, soglie, motori, GeoIP, registro degli attacchi | ![Monitoraggio](screenshots/monitor.webp)<br>**Monitoraggio**: CPU, memoria, rete, carico e disco da 1 h a 7 g |
| ![Account](screenshots/accounts.webp)<br>**Account**: rivenditori, clienti, piani, profili di accesso | ![Server](screenshots/nodes.webp)<br>**Server**: pannello master, nodi, instradamento, migrazione |
| ![Aggiornamenti](screenshots/updates.webp)<br>**Aggiornamenti**: pacchetti del sistema (sicurezza) e del pannello | ![Impostazioni](screenshots/settings.webp)<br>**Impostazioni**: accesso, porta, ingresso segreto, HTTPS, interfaccia |
| ![Procedura guidata di configurazione](screenshots/it/setup.webp)<br>**Procedura guidata di configurazione**: tema, colore principale, densità, anteprima immediata | ![Horizon](screenshots/horizon.webp)<br>**Horizon**, tema predefinito |

**Novità della 0.4** — schermate di un server di dimostrazione (indirizzi di documentazione):

| | |
|---|---|
| ![Procedura guidata: profilo del server](screenshots/setup-profil.webp)<br>**Procedura guidata di configurazione, passaggio Profilo**: profili di partenza, memoria rilevata, profilo consigliato | ![Procedura guidata: composizione dello stack](screenshots/it/setup-pile.webp)<br>**Composizione dello stack**: scelta per categoria, schema di architettura, convalida e risorse stimate |
| ![Installazione dello stack](screenshots/pile-progression.webp)<br>**Installazione dello stack**: avanzamento, passaggi, ripresa dopo un errore | ![Procedura guidata: firewall](screenshots/setup-pare-feu.webp)<br>**Procedura guidata, passaggio Firewall**: gestito da ToutPanel o a monte, porte che verranno aperte |
| ![Stack software](screenshots/pile-etat.webp)<br>**Impostazioni › Stack software**: stato reale, versioni installate, schema di questo server | |
| ![Acceleratori](screenshots/accelerators.webp)<br>**Acceleratori**: OPcache, JIT, APCu, Redis, Memcached, FastCGI, Varnish… con stato, memoria e limiti | ![OpenLiteSpeed](screenshots/openlitespeed.webp)<br>**OpenLiteSpeed**: installazione, LSPHP, passaggio del server web, WebAdmin |
| ![Firewall](screenshots/it/firewall.webp)<br>**Sicurezza › Firewall**: motore, modalità di gestione, salvaguardia, regole | ![Porte esposte](screenshots/firewall-ports.webp)<br>**Porte in ascolto ed esposizione**: esposta, limitata, protetta |
| ![Firewall a monte](screenshots/firewall-amont.webp)<br>**Firewall a monte**: porte da aprire presso il provider, da copiare o scaricare | |
| ![Motori DNS](screenshots/dns-engines.webp)<br>**DNS › Motore**: BIND, PowerDNS, Knot DNS, provider esterno | ![Motori di posta](screenshots/mail-engines.webp)<br>**Server di posta › Motore**: Postfix, Exim, relay esterno |
| ![Motori FTP](screenshots/ftp-engines.webp)<br>**FTP › Motore**: integrato, Pure-FTPd, ProFTPD, vsftpd, SFTP | ![ToutWAF remoto](screenshots/waf-remote.webp)<br>**ToutWAF remoto**: pannello collegato a un ToutWAF di un altro server |
| ![Banner della distribuzione](screenshots/compat.webp)<br>**Home**: banner «distribuzione in stack ridotto» in base al livello di supporto | |

**Pagine aggiunte per la 0.4.0** — stesse convenzioni (server di dimostrazione, indirizzi di documentazione):

| | |
|---|---|
| ![Diagnostica](screenshots/it/diagnostic.webp)<br>**Sistema › Diagnostica**: 844 verifiche, percorsi guidati, categorie, ricerca istantanea | ![Diagnostica: risultato con correzione](screenshots/diagnostic-run.webp)<br>**Risultato di una diagnostica**: cause probabili, prova tecnica con segreti mascherati, **correzione automatica** |
| ![Anteprima di una correzione automatica](screenshots/diagnostic-fix.webp)<br>**Correzione automatica**: anteprima esatta di ciò che verrà modificato, impatto, annullamento possibile | ![Home: assistenti](screenshots/assistants.webp)<br>**Home › «Cosa vuoi fare?»**: assistenti guidati passo passo |
| ![Finestra di un assistente](screenshots/it/assistant.webp)<br>**Assistente guidato** (qui: utente): passaggi, guida contestuale, modalità Semplice o Avanzata | ![Schermata di test di un assistente](screenshots/assistant-test.webp)<br>**Test reale dopo l'applicazione**: risultato per verifica, causa probabile, correzione con un clic |
| ![Alta disponibilità](screenshots/ha.webp)<br>**Alta disponibilità** *(Pro)*: IP flottante keepalived, server e priorità, detentore dell'indirizzo | ![Parco server](screenshots/fleet.webp)<br>**Monitoraggio › Parco server** *(Pro)*: disponibilità, CPU, memoria, disco e carico per server |
| ![Server](screenshots/nodes.webp)<br>**Server** *(Pro)*: pannello master, nodi web / posta / DNS, stato, impronta TLS fissata | ![Isolamento degli account](screenshots/isolation.webp)<br>**Account › Impostazioni › Isolamento degli account** *(opzione, disattivata per impostazione predefinita)*: PHP-FPM per account, hardening systemd, gabbia |
| ![Caddy](screenshots/caddy.webp)<br>**Impostazioni › Server web: Caddy**: passaggio con ripristino, HTTPS, funzioni non supportate | ![LiteSpeed Enterprise](screenshots/litespeed.webp)<br>**LiteSpeed Enterprise**: licenza, installazione ufficiale, LSPHP |
| ![Marketplace](screenshots/marketplace.webp)<br>**Store › Moduli**: Marketplace di integrazioni (fatturazione, monitoraggio, SSO, CI/CD, DNS / CDN…) | ![Backup cifrati](screenshots/it/backups.webp)<br>**Backup**: archivi cifrati (AES-256-GCM), completi o incrementali |
| ![Cifratura dei backup](screenshots/backups-encryption.webp)<br>**Cifratura dei backup**: passphrase conservata cifrata, avviso di perdita, cifratura predefinita o obbligatoria | ![Pianificazioni di backup](screenshots/backups-plans.webp)<br>**Pianificazioni**: perimetro, retention, destinazione, incrementali |
| ![Accessi insoliti e SSO](screenshots/login-alerts.webp)<br>**Impostazioni › Sicurezza**: avvisi di accesso insolito, SSO OIDC / SAML | ![SSO](screenshots/sso.webp)<br>**SSO** *(Pro)*: LDAP / Active Directory, OpenID Connect, SAML 2.0 |

**Da mobile**, l'interfaccia si adatta (menu comprimibile, tabelle scorrevoli):

<table>
<tr>
<td align="center"><img src="screenshots/dashboard-mobile.webp" width="240" alt="Home su mobile"><br><b>Home</b></td>
<td align="center"><img src="screenshots/sites-mobile.webp" width="240" alt="Siti su mobile"><br><b>Siti web</b></td>
</tr>
</table>

> Schermate realizzate su un server di dimostrazione (Ubuntu 24.04, indirizzo di documentazione 192.0.2.2, domini di esempio). Su questo server di dimostrazione alcuni stati sono **simulati** (nessun servizio reale vi gira): isolamento degli account (systemd, cgroup), Caddy, parco server e IP flottante, database, posta, WAF e catalogo del Marketplace; le diagnostiche e gli assistenti, invece, vengono realmente eseguiti. Schermate in altre lingue si trovano in `screenshots/<lingua>/` (en, de, es, it, nl, pt, ru, zh, ar).

## Temi

### 13 temi, il tuo colore

Una nuova installazione usa **Horizon**: cielo sfumato blu-ciano, menu e barra superiore flottanti traslucidi, pillola attiva con sfumatura blu-viola che segue il colore scelto, titoli blu molto in grassetto. **Personalizzazione › Aspetto**: scegli un altro design, poi **un colore di accento qualsiasi** (12 preset, contagocce o codice `#RRGGBB`). Il pannello ne ricava pulsanti, link, menu attivo, badge, sfumature e grafici, mantenendo un contrasto di almeno 4,5:1. Ogni tema esiste in **chiaro e scuro**, rispetta l'alto contrasto e le lingue da destra a sinistra; l'anteprima è immediata, nulla viene salvato prima di «Salva il design». Densità, angoli, font, larghezza, posizione del menu, icone e animazioni si regolano anch'esse, per utente o come predefinito per tutti; il tema si esporta e si importa.

![Scelta del tema e del colore](screenshots/custom.webp)

| | | |
|---|---|---|
| ![Horizon](screenshots/theme-horizon.webp)<br>**Horizon** *(predefinito)* · `#2b5fd9` | ![Classique](screenshots/theme-classique.webp)<br>**Classique** · `#2563eb` | ![Aurora](screenshots/theme-aurora.webp)<br>**Aurora** · `#2563eb` |
| ![Nuage](screenshots/theme-nuage.webp)<br>**Nuage** · `#5b5bd6` | ![Minimal](screenshots/theme-minimal.webp)<br>**Minimal** · `#18181b` | ![Nuit](screenshots/theme-nuit.webp)<br>**Nuit** · `#0369a1` |
| ![Terminal](screenshots/theme-terminal.webp)<br>**Terminal** · `#15803d` | ![Gloss](screenshots/theme-gloss.webp)<br>**Gloss** · `#7c3aed` | ![Nébuleuse](screenshots/theme-nebuleuse.webp)<br>**Nébuleuse** · `#8b5cf6` |
| ![Obsidian](screenshots/theme-obsidian.webp)<br>**Obsidian** · `#22c55e` | ![Nordic](screenshots/theme-nordic.webp)<br>**Nordic** · `#14b8a6` | ![Ember](screenshots/theme-ember.webp)<br>**Ember** · `#f97316` |
| ![Executive](screenshots/theme-executive.webp)<br>**Executive** · `#10b981` | | |

<sub>Colore indicato: accento predefinito del tema in modalità chiara, liberamente modificabile.</sub>

Il tema, la modalità, il **colore principale** e la **densità** si scelgono anche fin dalla **procedura guidata di configurazione** (passaggio Preferenze), con anteprima immediata; sono i valori predefiniti di tutti gli account, ciascuno potendo poi scegliere i propri.

## Edizioni

Il programma è lo stesso per tutte le edizioni: una **chiave di licenza** attiva le funzioni avanzate su un dato server. Un'installazione nuova funziona nell'edizione Personale, senza registrazione né connessione a Internet.

| Offerta (dal 1° novembre 2026) | Prezzo | Chiave | Capacità |
|---|---|---|---|
| **Free** | gratuita, senza limiti di durata | nessuna | 3 siti, 1 server; uso professionale consentito |
| **Free+** | gratuita | account + chiave gratuita | 5 siti, 1 server |
| **Essentiel / Pro / Agency** | a pagamento (prezzi IVA esclusa su [toutpanel.com/tarifs](https://toutpanel.com/tarifs)) | obbligatoria | 20 siti / illimitati / illimitati e 5 server; **stesse funzioni premium** |
| **Enterprise** | su preventivo | obbligatoria | limiti e supporto secondo contratto |

Prezzi, quote e condizioni di ogni offerta sono quelli pubblicati su [toutpanel.com/tarifs](https://toutpanel.com/tarifs); in caso di differenza, fa fede il sito. Le edizioni precedenti (Personale, Professionale, Enterprise) restano valide con i loro limiti.

L'edizione Personale è **completa**: siti, PHP multi-versione, database, posta, DNS, SSL, WAF integrato, backup locali (**cifratura AES-256-GCM e incrementali inclusi**), monitoraggio, Diagnostica manuale, assistenti guidati (i passaggi che toccano una funzione Pro restano riservati), account clienti e sotto-utenti, WebAuthn, strumenti GDPR, API e CLI. Sono riservati alle edizioni a pagamento:

<details>
<summary><b>Elenco esatto delle funzioni Professionale / Enterprise</b></summary>

| Funzione | Personale | Professionale |
|---|---|---|
| Siti | 3 (Free) / 5 (Free+) | illimitati (o secondo la licenza) |
| Sonde di uptime | 3 | illimitate |
| Webhook in uscita | 2 | illimitati |
| Scelta del motore WAF (ToutWAF, BunkerWeb, SafeLine) | WAF integrato | ✓ |
| ModSecurity + OWASP CRS | — | ✓ |
| Multi-server: nodi, alta disponibilità, migrazione a caldo | — | ✓ (beta) |
| Gruppi web e cluster DNS | — | ✓ |
| Replica dei database | — | ✓ |
| Fatturazione, gateway, WHMCS, provisioning | — | ✓ (WHMCS, gateway: beta) |
| White label dei rivenditori | — | ✓ |
| Dominio personalizzato del pannello | — | ✓ |
| Supporto (ticket) | — | ✓ |
| Annunci | — | ✓ |
| Account rivenditore | — (clienti e sotto-utenti: ✓) | ✓ |
| SSO LDAP / OpenID Connect / SAML | — (WebAuthn: ✓) | ✓ |
| Blocco per paese (GeoIP) | — | ✓ |
| Antimalware pianificato | scansione manuale | ✓ |
| Backup remoti (S3, SFTP, B2, rsync SSH, rclone) | archiviazione locale (archivi cifrati e incrementali inclusi) | ✓ |
| Motori restic, Borg e rsync | — | ✓ |
| Export Prometheus `/metrics` | — | ✓ |
| Import da cPanel, Plesk, DirectAdmin, ISPConfig, hosting condiviso, IMAP | — (export: ✓) | ✓ |
| Moduli premium dello store | — | ✓ |
| Ancoraggio esterno del registro di audit | — (export ed eliminazione GDPR: ✓) | ✓ |
| Diagnostiche pianificate con avviso | diagnostica manuale | ✓ |

</details>

- Le voci interessate riportano un badge **Pro**; le pagine restano consultabili, sono riservate solo la creazione e la modifica.
- Attivazione: **Impostazioni › Licenza › Attiva una chiave** (`TP-XXXXX-XXXXX-XXXXX-XXXXX`) oppure `toutpanel licence activate <chiave>`. Il token firmato viene verificato localmente: la licenza funziona offline (riconvalida giornaliera, periodo di tolleranza di 15 giorni).
- Se la licenza scade o non è più valida, il pannello **torna all'edizione Personale senza eliminare nulla**.

Prezzi e acquisto: **[toutpanel.com/tarifs](https://toutpanel.com/tarifs)** · dettagli: [Edizioni e licenza](https://toutpanel.com/docs/guide/editions/).

## Architettura

```mermaid
flowchart TB
    U["Browser<br/>admin · rivenditore · cliente"] -->|"HTTP :8888 / HTTPS :8443 + ingresso segreto"| P
    V["Visitatori"] -->|"HTTP / HTTPS 80 · 443"| W
    subgraph S["Il tuo server"]
        P["<b>Pannello ToutPanel</b><br/>FastAPI + Uvicorn · SQLite<br/>scheduler · FTP integrato · API REST"]
        subgraph PILE["Servizi gestiti dal pannello"]
            W["Nginx / Apache / Caddy* / OpenLiteSpeed / LiteSpeed* / IIS"]
            F["PHP-FPM 5.6 → 8.5"]
            D[("MariaDB · MySQL · PostgreSQL<br/>MongoDB · Redis")]
            M["Postfix / Exim · Dovecot · OpenDKIM"]
            B["BIND / PowerDNS / Knot (DNS)"]
            X["systemd · firewall (o a monte)<br/>Fail2ban · Docker"]
        end
        R[("/www/wwwroot<br/>root dei siti")]
        P ==>|"configurazioni generate e testate"| PILE
        W --> R
        F --> R
    end
    P -. "API con token" .-> N["Altri server ToutPanel<br/>(nodi, multi-server)"]
```

| Componente | Ruolo |
|---|---|
| **Pannello** | Applicazione FastAPI servita da Uvicorn (servizio systemd `toutpanel` su Linux, attività pianificata `ToutPanel` su Windows). Interfaccia web senza dipendenze esterne, API REST, scheduler di attività, server FTP integrato. |
| **Stack web** | Nginx e/o Apache (OpenLiteSpeed con LSPHP; Caddy e LiteSpeed Enterprise; IIS su Windows) con PHP-FPM; il pannello scrive i vhost a partire dai suoi template, li testa, poi ricarica il servizio. Il **compositore di stack** sceglie e fa evolvere i software. |
| **Servizi** | MariaDB / MySQL / PostgreSQL / MongoDB, Postfix (o Exim) / Dovecot / OpenDKIM, BIND (o PowerDNS, Knot), FTP (integrato o Pure-FTPd, ProFTPD, vsftpd), Fail2ban, firewall, Docker: gestiti dal pannello tramite i loro strumenti nativi. |
| **CLI `toutpanel`** | Amministrazione del pannello (porta, ingresso, password, aggiornamento, licenza…) e comandi di gestione scriptabili (`--json`). |


```
<home>  (/var/toutpanel o C:\toutpanel)
├── data/      database SQLite del pannello, settings.json, chiavi, install-info.txt
├── logs/      panel.log e log dei siti
├── vhost/     vhost generati (se la cartella nativa del server web è assente)
├── ssl/       certificati dei siti e del pannello
├── backup/    backup locali
├── src/       clone di questo repository (canali, tag, toutpanel update)
└── venv/      ambiente Python del pannello
/www/wwwroot   root dei siti (C:\toutpanel\wwwroot su Windows)
```

## Installazione completa

### Requisiti

| | Linux | Windows |
|---|---|---|
| **Sistemi** | livello **completo**: Debian 11 e successive, Ubuntu 20.04 e successive, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux / CloudLinux 8 e successive, Fedora · livello **ridotto** (il pannello funziona, alcune funzioni mancano): Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux, openSUSE / SLES, Arch, Alpine, Devuan · vedi [Compatibilità delle distribuzioni](#compatibilità-delle-distribuzioni) | Windows 10, 11 · Windows Server 2016, 2019, 2022, 2025 (build 14393 minima) |
| **Diritti** | `root` (o `sudo`) e `bash` | PowerShell 5.1+ **come amministratore** (winget non necessario) |
| **Python** | da 3.9 a 3.14 (installato dallo script se la distribuzione lo fornisce) | installato dallo script (3.12, python.org) se assente |
| **Memoria** | 1 GB minimo (solo pannello), 2 GB consigliati con MariaDB e PHP | idem |
| **Disco** | 2 GB liberi + i tuoi siti | idem |
| **Rete** | accesso HTTPS in uscita (GitHub, PyPI, repository della distribuzione, Let's Encrypt); IP pubblico fisso e DNS inverso per la posta | idem (python.org, nginx.org, windows.php.net, MariaDB) |

Architetture: `x86_64` e `aarch64` (altre: livello ridotto). Installa di preferenza su un server **appena installato**. Su un server in cui Nginx, Apache o MariaDB sono già configurati, l'installer non li tocca: li rileva in sola lettura (`toutpanel stack status --json`) e li indica nel riepilogo, e il pannello scrive i suoi vhost nella loro cartella nativa senza toccare il resto.

### Compatibilità delle distribuzioni

L'installer e il pannello rilevano la distribuzione (`/etc/os-release`, architettura) e mostrano un **livello di supporto**: `toutpanel compat` elenca le distribuzioni note, `toutpanel check` indica quello del tuo server, e un banner della home avvisa quando il livello non è «completo». Non esiste **mai un tetto di versione**: una versione più recente di una famiglia nota viene trattata come l'ultima nota.

| Livello | Significato | Esempi |
|---|---|---|
| **Completo** | è previsto lo stack completo (server web, PHP multi-versione, database con versioni a scelta, posta, firewall, aggiornamenti automatici) | Debian 11+, Ubuntu 20.04+ (LTS e intermedie), AlmaLinux / Rocky / RHEL / CentOS Stream / Oracle Linux 8+, CloudLinux 8 e 9, Fedora, Raspberry Pi OS 64 bit |
| **Ridotto** | il pannello funziona, ma alcune funzioni mancano o richiedono un intervento (sistema a fine vita, init senza systemd, repository di terze parti assenti, architettura a 32 bit); avviso non bloccante | Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux 2 e 2023 (un solo PHP alla volta), openSUSE / SLES, Arch e derivate, Alpine, Devuan, Kali |
| **Non supportato** | sistema sconosciuto, troppo vecchio o immutabile: l'installer lo dice e si ferma | Fedora CoreOS / Silverblue, MicroOS, Flatcar, Gentoo, NixOS, Void |

«Completo» descrive il livello **previsto** dal pannello, non una garanzia: la tabella qui sotto dice che cosa è stato **davvero testato end-to-end** (rapporti del laboratorio del 10 e 11 ottobre 2026); le singole funzioni sono state provate su Ubuntu 24.04 (vedi [Limiti noti](#limiti-noti)). Python 3.9+ viene fornito se il sistema è troppo vecchio (pacchetto recente della distribuzione o Python standalone verificato con SHA-256, con il tuo consenso).

**Sistemi testati end-to-end**: percorso standard in una macchina virtuale QEMU (immagine ufficiale verificata con checksum, installer minimo, pannello, stack standard Nginx + PHP + MariaDB, sito PHP con database, SSL autofirmato, aggiornamento del sistema, riavvio, disinstallazione); senza accelerazione hardware (emulazione: nessuna misura delle prestazioni), un solo nodo, immagine «cloud» minima.

| Sistema | Stato |
|---|---|
| Ubuntu 22.04 LTS | **testato end-to-end** (10 ottobre 2026) |
| Ubuntu 24.04 LTS | **testato end-to-end** (10 ottobre 2026) |
| Debian 12 (bookworm) | **testato end-to-end** (11 ottobre 2026) |
| Debian 13 (trixie) | **testato end-to-end** (10 ottobre 2026) |
| AlmaLinux 9 e 10 | riconosciuti, **test in corso**; è stato eseguito solo un vecchio laboratorio SELinux (4 ottobre 2026, prima dell'installer minimo), da rieseguire |
| AlmaLinux 8, Rocky Linux da 8 a 10, CentOS Stream 9 e 10, Fedora 43 e 44, openSUSE Leap 15.6 e 16.0, openSUSE Tumbleweed, Amazon Linux 2023, Alpine da 3.20 a 3.24, Arch Linux, Debian 11, Ubuntu 26.04 LTS | riconosciuti, **test in corso** (non convalidati) |
| Windows 10 / 11, Windows Server | fuori da questo laboratorio; meno collaudato di Linux |

### Linux

Il comando passa `--lang it`: l'installer parla italiano (banner, domande, avvisi, riepilogo) e l'italiano diventa la lingua iniziale del pannello.

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --lang it
```

Per leggere lo script prima di eseguirlo:

```bash
curl -sSLO https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh
less install.sh
sudo bash install.sh --lang it
```

L'installazione dura da 3 a 6 minuti a seconda della connessione.

**Assistente di installazione.** Tutte le opzioni (account, porte, cartella, firewall, WAF, versione, lingua…) si scelgono con dei menu su **[toutpanel.com/installation-assistant](https://toutpanel.com/installation-assistant)**, che genera la riga di comando e la verifica in diretta (i segreti non vi compaiono mai in chiaro).

**Installare una versione precisa.** Il comando standard installa l'ultima versione stabile; `--version` ne sceglie un'altra (elenco: `--list-versions`). Le anteprime sono pubblicate sul canale `dev` e si installano con `--channel dev`:

```bash
# l'ultima versione stabile
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash
# una versione precisa (elenco: --list-versions)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --list-versions
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --version 0.4.0
# l'ultima anteprima (canale dev)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/dev/install.sh | sudo bash -s -- --channel dev
```

**Menu interattivo.** Lanciato in un terminale senza opzione di modalità, lo script presenta ToutPanel, rileva un'installazione esistente e propone: **installare** (solo il pannello: lo stack si sceglie poi nella procedura guidata), eventualmente in **modalità nodo**; oppure, se il pannello è già presente, **aggiornare**, **reinstallare completamente** o **disinstallare**. Pone anche la domanda sul **firewall** (ToutPanel / a monte / più tardi); non pone più domande sullo stack (profilo, PostgreSQL): si sceglie nella procedura guidata di configurazione. Senza terminale (automazione, `--yes`), non pone domande: installa, o aggiorna se il pannello è presente (firewall «più tardi», nessuno stack).

**Che cosa fa lo script:**

1. installa Python 3.9+ se necessario e crea l'ambiente virtuale `<home>/venv`;
2. **non installa alcuno stack**: server web, PHP, database, posta, DNS… si scelgono poi nella procedura guidata di configurazione (`#/setup`, link mostrato alla fine) o con `toutpanel stack`;
3. clona questo repository in `<home>/src`, **verifica la somma SHA-256** della wheel corrispondente al Python del sistema e la installa;
4. crea un **account amministratore** e un **URL di accesso segreto** casuali;
5. registra il **servizio systemd** `toutpanel`;
6. configura il **firewall** secondo `--firewall`: `on` (ToutPanel lo gestisce e apre le porte necessarie), `off` (firewall a monte: nessuna regola di sistema, elenco delle porte da aprire presso il provider), domanda in un terminale, altrimenti «più tardi» (non viene toccato nulla);
7. configura **SELinux** (Alma, Rocky, RHEL, Fedora) o **AppArmor** (Debian, Ubuntu, SUSE);
8. mostra un riepilogo, salvato in `<home>/data/install-info.txt` (leggibile solo da root).

#### Opzioni di `install.sh`

| Opzione | Descrizione | Predefinito |
|---|---|---|
| `--stack`, `--profile`, `--web`, `--php`, `--php-default`, `--php-ext`, `--php-fallback`, `--db`, `--redis`, `--accel`, `--ftp`, `--mail`, `--postgres`, `--dns`, `--security`, `--runtime`, `--tools`, `--install-mode`, `--roles`, `--stack-file`, `--no-tuning`, `--accept-litespeed-license`, `--waf bunkerweb`, `--waf safeline`, `--waf toutwaf` (senza `--waf-console`) | **obsolete, accettate ma ignorate** (avviso con il comando equivalente): l'installer installa solo il pannello; lo stack si sceglie nella procedura guidata di configurazione o con `toutpanel stack plan \| apply`, che accettano le stesse opzioni (valori nella tabella qui sotto), il WAF locale con `toutpanel waf install` | senza effetto |
| `--firewall on\|off\|ask` | chi gestisce il firewall: ToutPanel (`on`), un firewall a monte senza regola di sistema (`off`), domanda (`ask`); senza terminale né valore: «più tardi»; mai modificato da un aggiornamento | domanda in un terminale |
| `--firewall-engine nft\|ufw\|firewalld\|csf\|iptables` | motore del firewall gestito da ToutPanel | rilevato |
| `--dry-run` | mostra la distribuzione rilevata, la directory e i comandi previsti, senza modificare nulla (senza root) | no |
| `--waf toutwaf --waf-console URL` | **ToutWAF remoto**: collega il pannello a un ToutWAF installato su un altro server (nessuna installazione locale), con `--waf-origin-ip`, `--waf-origin-addr`, `--waf-cert-mode import\|acme`, `--waf-server-id`, `--waf-fingerprint` o `--waf-trust-first-use`, `--waf-restrict` (80 / 443 limitati a ToutWAF); il token si passa con `--waf-token-file FILE` o `--waf-token-stdin` (mai come argomento) | no |
| `--node` | modalità **nodo** multi-server: pannello solo in HTTPS, token di arruolamento, URL dell'API e impronta TLS mostrati (da inserire sul master: Sistema › Server › Aggiungi) | no |
| `--master URL` | con `--node`: URL del pannello master | — |
| `--port N` | porta **HTTP** del pannello | `8888` |
| `--https-port N` | porta **HTTPS** del pannello (il pannello ascolta in HTTP **e** in HTTPS; certificato autofirmato all'inizio) | `8443` |
| `--version X.Y.Z` | installa questa versione pubblicata (anche `vX.Y.Z`, `0.4.0b1` o `0.4.0-beta.1`; variabile `TOUTPANEL_VERSION`); un'anteprima implica il canale `dev`; versione non trovata o senza wheel per il tuo Python: arresto prima di qualsiasi modifica con l'elenco delle versioni; un downgrade chiede conferma (salvo `--yes`) | ultima del canale |
| `--list-versions` | elenca le versioni pubblicate (la più recente per prima) poi esce, senza installare nulla | |
| `--random-port` | porta casuale tra 20000 e 39999 | |
| `--username NOME` | nome dell'account amministratore | `admin_xxxxxx` casuale |
| `--password PWD` | password dell'amministratore (visibile in `ps` e nella cronologia della shell: preferisci le tre opzioni seguenti) | 16 caratteri casuali |
| `TOUTPANEL_PASSWORD` | variabile d'ambiente che fornisce la password (conservata da `sudo -E`); un'opzione prevale sulla variabile | — |
| `--password-file FILE` | legge la password dalla prima riga di un file (su Linux, riservato al suo proprietario: `chmod 600`) | — |
| `--password-stdin` | legge la password dallo standard input (prima riga; inutilizzabile con `curl \| bash`) | — |
| `--entrance /percorso` | ingresso sicuro dell'URL | `/tp_xxxxxxxxxx` casuale |
| `--home DIR` | directory del pannello (un'installazione esistente nel vecchio valore predefinito `/www/toutpanel` viene rilevata e conservata) | `/var/toutpanel` |
| `--source DIR` | installare da una cartella locale (copia di questo repository con `dist/`) | clone del ramo |
| `--branch NOME` | ramo Git da scaricare | `main` |
| `--channel stable\|dev` | canale di aggiornamento, salvato nel pannello | `stable` |
| `--update` | aggiorna un'installazione esistente (rilevato automaticamente): backup dei dati, nuovo codice, migrazione del database, riavvio | auto |
| `--reinstall` | forza un'installazione completa anche se il pannello è presente | no |
| `--uninstall` | disinstalla il pannello (siti e database conservati, dati del pannello archiviati) | no |
| `--yes`, `-y` | nessuna domanda (menu e conferme) | no |
| `--lang xx` | lingua dell'installer e lingua iniziale del pannello: `en`, `fr`, `de`, `es`, `it`, `pt`, `nl`, `ru`, `zh`, `ar` | lingua del sistema, altrimenti `en` |
| `--en`, `--fr`, `--de`, `--es`, `--it`, `--pt`, `--nl`, `--ru`, `--zh`, `--ar` | scorciatoie di `--lang` | |
| `-h`, `--help` | mostra la guida dello script | |

Una sola fonte di password alla volta (due opzioni vengono rifiutate prima di qualsiasi modifica). In assenza di qualsiasi opzione, un terminale interattivo propone «genera automaticamente (consigliato)» oppure «inserisci» (senza eco, con conferma); senza terminale o con `--yes`, una password viene generata e mostrata alla fine. Una password fornita non viene né mostrata né scritta nel riepilogo o in `install-info.txt`, e un aggiornamento non la modifica mai.

**Valori delle opzioni di stack** (per `toutpanel stack plan | apply`: l'installer accetta ancora queste opzioni ma non le usa né le controlla più):

| Opzione | Valori |
|---|---|
| `--web` | `nginx`, `apache`, `nginx-apache`, `caddy`, `openlitespeed` (`:1.9`, `:1.8`, `:1.7`), `litespeed` (`:6.3`, `:6.2`, `:6.1`, `:6.0`; LiteSpeed Enterprise, commerciale, richiede `--accept-litespeed-license`), `none`; `toutpanel stack apply` accetta gli stessi valori |
| `--php` / `--php-default` / `--php-ext` | versioni separate da virgole (`8.3,8.4`, da 5.6 a 8.5) / versione predefinita / `minimal`, `standard`, `full` |
| `--db` | `mariadb` (`:10.6`, `:10.11`, `:11.4`, `:11.8`), `mysql` (`:8.4`, `:9.7`), `percona` (`:8.0`, `:8.4`), `postgresql` (da `:13` a `:18`), `none` |
| `--accel` | `opcache`, `jit`, `apcu`, `redis`, `memcached`, `fastcgi-cache`, `varnish`, `brotli`, `zstd`, `http3`, `ioncube` |
| `--ftp` | `builtin`, `pureftpd`, `proftpd`, `vsftpd`, `sftp`, `none` |
| `--mail` | `postfix`, `postfix-clamav`, `postfix-light`, `exim`, `stalwart`, `modoboa`, `mailcow`, `relay`, `none` |
| `--dns` | `bind`, `powerdns`, `knot`, `external`, `none` |
| `--security` | `firewall`, `fail2ban`, `modsecurity`, `clamav`, `toutwaf` |
| `--runtime` / `--tools` | `nodejs`, `python`, `go`, `ruby`, `java`, `docker` / `certbot`, `git`, `composer`, `phpmyadmin`, `adminer`, `restic`, `goaccess` |
| `--install-mode` / `--roles` | `single-server`, `single-site`, `multi-site`, `multi-server` / `web`, `db`, `mail`, `dns` |

Un componente non disponibile nell'edizione o nel canale scelti viene rifiutato in modo pulito da `toutpanel stack`, senza installare nulla.

Esempi:

```bash
sudo bash install.sh                                   # installazione minimale: solo il pannello
sudo bash install.sh --port 7443 --https-port 7444
sudo bash install.sh --firewall on --yes
sudo bash install.sh --firewall off --username moi --password-file /root/mot-de-passe.txt --entrance /mon-acces
sudo bash install.sh --dry-run                         # simulazione
sudo bash install.sh --node --master https://maitre.exemple.com:8888   # server gestito da un master
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --yes --random-port
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --channel dev
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --it   # installer in italiano

# poi, la posa dello stack (server web, PHP, database…), con le stesse opzioni di una volta
toutpanel stack plan --profile lamp
toutpanel stack apply --yes --profile lamp --php 8.3,8.4 --db mariadb:11.4
```

#### Lingua dell'installer

Gli installer sono **multilingue**: banner, menu e domande, passaggi, avvisi, errori, guida, riepilogo e `install-info.txt` vengono mostrati in una delle **10 lingue** qui sotto, in **inglese per impostazione predefinita**. La lingua scelta diventa anche la **lingua iniziale del pannello** (installazione e reinstallazione); una riga sotto il banner indica la lingua scelta e la sua origine.

| Lingua | `--lang` | Scorciatoia Linux | Windows |
|---|---|---|---|
| English *(predefinita)* | `en` | `--en` | `-Lang en` / `-En` |
| Français | `fr` | `--fr` | `-Lang fr` / `-Fr` |
| Deutsch | `de` | `--de` | `-Lang de` / `-De` |
| Español | `es` | `--es` | `-Lang es` / `-Es` |
| Italiano | `it` | `--it` | `-Lang it` / `-It` |
| Português | `pt` | `--pt` | `-Lang pt` / `-Pt` |
| Nederlands | `nl` | `--nl` | `-Lang nl` / `-Nl` |
| Русский | `ru` | `--ru` | `-Lang ru` / `-Ru` |
| 中文 | `zh` | `--zh` | `-Lang zh` / `-Zh` |
| العربية | `ar` | `--ar` | `-Lang ar` / `-Ar` |

Ordine di priorità, dal più forte al più debole:

| # | Fonte | Linux | Windows |
|---|---|---|---|
| 1 | opzione della riga di comando | `--lang xx` o scorciatoia (`--fr`…) | `-Lang xx` o scorciatoia (`-Fr`…) |
| 2 | variabile d'ambiente | `TOUTPANEL_LANG=fr` | `$env:TOUTPANEL_LANG = "fr"` |
| 3 | valore scritto nello script | `INSTALLER_LANG="fr"` in testa a `install.sh` | `$InstallerLang = "fr"` in testa a `install.ps1` |
| 4 | **rilevamento** della lingua del sistema, se è tra le 10 | `LC_ALL`, `LC_MESSAGES`, `LANG` | `Get-Culture` |
| 5 | inglese | | |

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo env TOUTPANEL_LANG=de bash
```

Variabili d'ambiente riconosciute: `TOUTPANEL_LANG` (lingua dell'installer), `TOUTPANEL_HOME` (directory), `TOUTPANEL_REPO` (repository Git), `TOUTPANEL_BRANCH` (ramo), `TOUTPANEL_CHANNEL` (`stable` o `dev`), `TOUTPANEL_VERSION` (versione precisa), `TOUTPANEL_PASSWORD` (password dell'amministratore), `TOUTPANEL_FIREWALL` / `TOUTPANEL_FIREWALL_ENGINE`. Le variabili delle vecchie opzioni di stack (`TOUTPANEL_PROFILE`, `TOUTPANEL_WEB`, `TOUTPANEL_PHP`, `TOUTPANEL_DB`, `TOUTPANEL_ACCEL`, `TOUTPANEL_FTP`, `TOUTPANEL_MAIL_ENGINE`, `TOUTPANEL_DNS`…) sono accettate ma ignorate, con lo stesso avviso dell'opzione.

<details>
<summary><b>Pacchetti installati in base alla distribuzione</b></summary>

- **Debian / Ubuntu**: `python3-venv`, `git`, `curl`, `unzip`, `tar`, i certificati. Lo stack (`nginx`, `php8.x-fpm` + cli, mysql, curl, mbstring, xml, zip, gd, intl, bcmath, opcache, `certbot`, `composer`, `mariadb-server`, `redis-server`, `fail2ban`) viene installato **dopo**, dallo stack che scegli; PHP multi-versione tramite packages.sury.org (Debian) o il PPA ondrej (Ubuntu).
- **AlmaLinux / Rocky / RHEL / Fedora**: `git`, `curl`, `unzip`, `tar`, i certificati, `policycoreutils-python-utils` (strumenti SELinux), `firewalld` (installato con `--firewall on`: le immagini cloud non hanno né `firewalld` né `nft`); i repository `epel-release` (+ CRB) e `remi-release` e i pacchetti dello stack (`nginx`, `php83-php-fpm` e le sue estensioni, `certbot`, `mariadb-server`, `redis` o `valkey` (Valkey su AlmaLinux 10), `fail2ban`, `rspamd` dal repository ufficiale `rspamd.com`: assente da AlmaLinux ed EPEL) vengono aggiunti **dopo**, dallo stack che scegli; contesti SELinux dichiarati (`httpd_sys_rw_content_t` su `/www/wwwroot`, `httpd_log_t`, `var_log_t`, `cert_t`, `httpd_config_t`, `mail_spool_t`) e booleani `httpd_can_network_connect`, `httpd_can_network_connect_db`, `httpd_can_sendmail`, `httpd_setrlimit` attivati.
- **Moduli Python facoltativi** (non installati per impostazione predefinita): `pymongo` (MongoDB), `wsgidav` + `a2wsgi` (WebDAV), `geoip2` (GeoIP), `python3-saml` (SAML) — `/var/toutpanel/venv/bin/pip install "pymongo>=4.6"` poi `systemctl restart toutpanel`.

</details>

### Windows

In PowerShell **come amministratore** (la prima riga fa parlare italiano l'installer; vedi [Lingua dell'installer](#lingua-dellinstaller)):

```powershell
$env:TOUTPANEL_LANG = "it"
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

Lo script verifica la versione di Windows e i diritti, installa **Python 3.12** se non è presente alcun Python 3.9+, crea `C:\toutpanel\venv` e vi installa il pannello, crea l'account admin e l'URL segreto, aggiunge le regole del firewall (porta del pannello, 80, 443, 21), crea l'attività pianificata **ToutPanel** (avvio automatico come SYSTEM) e aggiunge `C:\toutpanel\bin` al PATH.

Per installare anche lo stack web (**Nginx** in `C:\nginx`, **PHP 8.5** supervisionato dal pannello, **MariaDB** come servizio Windows):

```powershell
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 -OutFile install.ps1
.\install.ps1 -Stack
```

| Opzione | Descrizione |
|---|---|
| `-Port 8888` | porta **HTTP** del pannello |
| `-HttpsPort 8443` | porta **HTTPS** del pannello |
| `-Version X.Y.Z` / `-ListVersions` | installare una versione pubblicata precisa (variabile `TOUTPANEL_VERSION`) / elencare le versioni pubblicate |
| `-Home C:\toutpanel` | directory del pannello |
| `-Stack` | installa Nginx, PHP 8.5, MariaDB |
| `-Username`, `-Password`, `-Entrance /x` | account admin e URL segreto scelti (`-Password` è visibile nell'elenco dei processi: preferisci `$env:TOUTPANEL_PASSWORD`, `-PasswordFile FILE` o `-PasswordStdin`) |
| `-PythonVersion`, `-NginxVersion`, `-MariaDBVersion`, `-PhpVersion` | versioni scaricate |
| `-Source C:\percorso` / `-Branch main` | cartella locale (copia di questo repository) / ramo scaricato |
| `-Update` / `-Reinstall` / `-Uninstall` | aggiornare / reinstallare tutto / disinstallare |
| `-Yes` | nessuna domanda (automazione) |
| `-Lang xx` / `-En`, `-Fr`, `-De`, `-Es`, `-It`, `-Pt`, `-Nl`, `-Ru`, `-Zh`, `-Ar` | lingua dell'installer e lingua iniziale del pannello (predefinita: lingua del sistema se supportata, altrimenti inglese; vedi [Lingua dell'installer](#lingua-dellinstaller)); con `iwr … \| iex`: `$env:TOUTPANEL_LANG = "fr"` prima del comando |
| `-Help` | guida dello script |

### Porte da aprire

| Porta | Uso | Aperta dall'installer |
|---|---|---|
| **8888** (configurabile) | interfaccia del pannello in **HTTP** | sì |
| **8443** (configurabile) | interfaccia del pannello in **HTTPS** (certificato autofirmato all'inizio) | sì (rilancia l'installer o aprila a mano su un'installazione esistente) |
| **80 / 443** | siti web | no: aperte quando installi il server web (`toutpanel stack`) |
| 21 + 60000-60100 | FTP (integrato, o il motore scelto: intervallo passivo del motore) | no: aperte quando scegli il motore FTP (`toutpanel stack`); apri l'intervallo passivo se attivi l'FTP |
| 25, 465, 587, 143, 993, 110, 995, 4190 | posta (SMTP, IMAP, POP3, ManageSieve) | no: aperte quando installi la posta (`toutpanel stack`; 4190: da aprire per Sieve da remoto) |
| 53 (UDP e TCP) | DNS (BIND, PowerDNS o Knot) se ospiti le tue zone | no: Sicurezza › Firewall |
| 9443 / 7000 | console ToutWAF e SafeLine (9443), BunkerWeb (7000) | no: aperte quando installi il WAF (`toutpanel waf install`) |
| 3306 / 5432 | accesso remoto ai database (facoltativo) | no: solo se lo attivi |

Non dimenticare il **firewall del tuo provider** (security group): se blocca le porte del pannello (8888 e 8443), il browser non mostra nulla. Con `--firewall off` (o la modalità «A monte» di Sicurezza › Firewall), ToutPanel non tocca alcuna regola di sistema ed **elenca le porte da aprire** presso il provider (`toutpanel firewall ports`, copia o download CSV nell'interfaccia); con `--firewall on`, le apre da sé e una **salvaguardia di 60 s** annulla qualsiasi modifica non confermata che ti taglierebbe fuori.

## Primo avvio

Al termine dell'installazione, lo script mostra un riepilogo (qui con l'installer in italiano):

```
╔══════════════════════════════════════════════════════════════════╗
║  ToutPanel è installato!                                         ║
╚══════════════════════════════════════════════════════════════════╝

  URL del pannello (HTTP)   : http://203.0.113.10:8888/tp_dchwp7kmkf
  URL del pannello (HTTPS)  : https://203.0.113.10:8443/tp_dchwp7kmkf   certificato autofirmato: l'avviso del browser è normale
  Nome utente               : admin_gbhjkv
  Password                  : D9nYzTSKHbX8FTqC
  Procedura guidata di configurazione : https://203.0.113.10:8443/tp_dchwp7kmkf#/setup?token=npSj7xpVzJOI8weJl8R00AdQ18MHYn8YIJCbOYi43B8
  Questo link (24 h, uso singolo) consente di modificare l'indirizzo del pannello, il nome utente e la password generati sopra.
  Nuovo link: toutpanel setup-link
  Firewall                  : gestito da ToutPanel (motore: ufw)
  Stack software            : non installato: da scegliere nella procedura guidata di configurazione (#/setup) o con toutpanel stack plan | apply
  Compatibilità             : completo
  Passo successivo: scegliere lo stack software (server web, PHP, database, posta, DNS…) nella procedura guidata di configurazione (link qui sopra), oppure con: toutpanel stack plan | toutpanel stack apply

  Queste informazioni sono salvate in: /var/toutpanel/data/install-info.txt
  L'URL contiene l'ingresso sicuro: senza di esso, il pannello risponde 404.
```

1. **Annota l'URL completo** (HTTP e HTTPS): contiene l'**ingresso sicuro** (`/tp_…`). Senza di esso, il pannello risponde `404 Not Found`, il che lo rende invisibile alle scansioni. `toutpanel info` lo mostra di nuovo. Il certificato HTTPS è **autofirmato** all'inizio: l'avviso del browser è normale; la procedura guidata di configurazione viene aperta in HTTPS perché il suo token non circoli in chiaro.
2. **Apri il link «Procedura guidata di configurazione»** (`#/setup?token=…`, valido 24 h, uso singolo): in **nove passaggi** e senza accedere, sostituisci i valori generati con i tuoi (nome utente, password, porta, ingresso sicuro, nome host, lingua, modalità, tema, colore principale e densità), poi **scegli il profilo del tuo server e componi il suo stack** (profilo, composizione con schema di architettura, riepilogo e installazione riprendibile) e **chi gestisce il firewall** (ToutPanel, a monte o più tardi). Link scaduto? `toutpanel setup-link` ne genera uno nuovo. La procedura guidata resta accessibile una volta effettuato l'accesso (Home › Scorciatoie rapide).
3. **Metti in sicurezza l'account**: autenticazione a due fattori (TOTP) e, se possibile, una chiave di sicurezza WebAuthn; IP autorizzati se hai un IP fisso; certificato HTTPS riconosciuto (Impostazioni › Accesso e interfaccia, Let's Encrypt se un dominio punta al server) e, se lo desideri, reindirizzamento da HTTP a HTTPS.
4. **Crea un primo sito**: Siti web › Nuovo sito (o il pulsante **Assistente** per sito + database + certificato + caselle di posta), punta il DNS verso il server, poi lucchetto › Let's Encrypt e «Forza HTTPS».
5. **Attiva le protezioni**: WAF › Applica (o WAF › Motore › Installa ToutWAF nell'edizione Professionale), regole del firewall (Sicurezza › Firewall), backup giornaliero pianificato, avvisi (Impostazioni › Avvisi).
6. **Verifica il server**: Sistema › Diagnostica (844 verifiche, correzioni automatiche con anteprima) e, in ogni pagina, il pulsante **Assistente** per configurare passo passo un sito, un database, una casella di posta, un backup o il firewall con un test reale alla fine.
7. **Fai evolvere lo stack** in qualsiasi momento: Impostazioni › Stack software (stato reale, aggiunta di un componente, di una versione di PHP, di un motore), pagina Acceleratori, schede Motore delle pagine FTP, DNS e Server di posta.

## Aggiornamento

Tutti i metodi conservano account, impostazioni, siti, database e software.

- **Dal pannello**: **Aggiornamenti › Pannello** mostra la versione installata, il canale seguito, le versioni disponibili e le note di versione. **Aggiorna** esegue prima il backup di `settings.json`, del database del pannello e della versione corrente (`<home>/data/updates/<data>/`), installa la wheel della nuova versione, migra il database e riavvia; il pannello verifica poi il proprio stato di salute e **torna da solo alla versione precedente** in caso di errore. **Torna alla versione precedente** resta disponibile in qualsiasi momento.
- **Da riga di comando**:

  ```bash
  toutpanel update --check              # versione installata, versione disponibile, note di versione
  toutpanel update                      # installare la versione del canale seguito
  toutpanel update --channel dev        # seguire il ramo di sviluppo
  toutpanel update --rollback           # tornare alla versione precedente (--restore-data: anche i dati)
  ```

- **Con lo script di installazione**: rilanciato su un server già attrezzato, `install.sh` passa in modalità aggiornamento (backup di `data/` in `<home>/backup/panel-update-<data>/`, nuova wheel, `toutpanel migrate`, riavvio). Lo stack non viene mai toccato (per aggiungere o cambiare un componente: Impostazioni › Stack software o `toutpanel stack plan | apply`); il firewall esistente non viene mai modificato. Su Windows: `.\install.ps1 -Update`.

## Disinstallazione

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --uninstall
```

Rimuove il servizio, `/var/toutpanel` (o l'installazione rilevata, ad es. `/www/toutpanel`: pannello, ambiente Python, log, certificati), `/usr/local/bin/toutpanel` e le configurazioni Nginx / Apache generate dal pannello. I dati del pannello vengono prima archiviati in `/root/toutpanel-backup-<data>.tar.gz`. **I siti (`/www/wwwroot`), i database e i software dello stack restano al loro posto.** Aggiungi `--yes` per non confermare.

Su Windows: `.\install.ps1 -Uninstall` (dati archiviati in `C:\toutpanel-backup-<data>.zip`, siti spostati in `C:\toutpanel-wwwroot-<data>`, Nginx, PHP e MariaDB conservati).

## Installazione manuale da una wheel

Per ambienti particolari, senza lo script. Scegli la wheel che corrisponde al tuo interprete (`cp311` per Python 3.11, ecc.):

```bash
git clone --depth 1 https://repo.qu3ntin.com/toutpanel/toutpanel.git /var/toutpanel/src
python3 -m venv /var/toutpanel/venv
. /var/toutpanel/venv/bin/activate          # Windows: venv\Scripts\activate
TAG=$(python -c 'import sys;print(f"cp{sys.version_info[0]}{sys.version_info[1]}")')
(cd /var/toutpanel/src/dist && sha256sum -c --ignore-missing SHA256SUMS)
pip install /var/toutpanel/src/dist/toutpanel-*-$TAG-none-any.whl
# oppure, per Python 3.12: pip install dist/toutpanel-0.9.13-cp312-none-any.whl
export TOUTPANEL_HOME=/var/toutpanel         # Windows: $env:TOUTPANEL_HOME="C:\toutpanel"
toutpanel setup --username admin --password 'MonMotDePasse' --entrance /mon-acces
toutpanel run
```

Conservare il clone in `<home>/src` permette poi `toutpanel update` (canali e ripristino). `toutpanel service install` crea il servizio systemd (o l'attività pianificata di Windows).

## Risoluzione dei problemi

| Sintomo | Soluzione |
|---|---|
| `404 Not Found` all'apertura del pannello | l'URL non contiene l'ingresso sicuro: `toutpanel info` mostra l'URL completo; `toutpanel entrance /nuovo-percorso` lo cambia |
| il browser non mostra nulla sulla porta del pannello | firewall del provider chiuso, o porta modificata: apri la porta, verificala con `toutpanel info`; `toutpanel port N` per cambiarla |
| password persa o 2FA inaccessibile | `toutpanel passwd` (nuova password generata) oppure `toutpanel passwd 'Nuova' --disable-2fa` |
| il pannello non si avvia | `systemctl status toutpanel`, `journalctl -u toutpanel -n 50` e `<home>/logs/panel.log`; `toutpanel check` per la diagnostica della macchina |
| `Il pannello non risponde sulla porta … dopo 30 s.` | avvio lento o fallito: stessi log, poi `systemctl restart toutpanel` |
| `[ToutPanel] Errore alla riga N (codice C): …` | un comando dell'installer è fallito (repository, pacchetto, servizio): correggi la causa e rilancia con `--update` |
| `È richiesto Python 3.9+.` o nessuna wheel per questo Python | installa `python3.11` o `python3.12` (pacchetto della distribuzione), poi rilancia |
| sito o PHP rifiutato su Alma / Rocky / RHEL / Fedora | SELinux: `toutpanel selinux` dichiara di nuovo i contesti (in particolare dopo un cambio di directory) |
| un servizio o un sito fallisce senza un messaggio chiaro con SELinux | `ausearch -m avc,user_avc -ts recent` elenca i rifiuti, poi `audit2why` li spiega (`ausearch -m avc,user_avc -ts recent \| audit2why`); il laboratorio `scripts/lab/alma_selinux.sh` del repository di sviluppo rigioca il percorso convalidato |
| un servizio non risponde, un sito non si visualizza, le e-mail non arrivano | Sistema › Diagnostica: profili «Il mio sito non si visualizza» e «Le mie e-mail non arrivano», oppure `toutpanel diag run --profile …` |
| Windows: «Avviare PowerShell come amministratore.» | clic destro › Esegui come amministratore; `Set-ExecutionPolicy Bypass -Scope Process -Force` prima dello script |

### Comandi utili

```
toutpanel info                      URL completo, utente, password iniziale
toutpanel check                     diagnostica: OS, Python, diritti, systemd, SELinux, firewall, server web, PHP, MariaDB, porta
toutpanel setup-link                nuovo link alla procedura guidata di configurazione (24 h, uso singolo)
toutpanel passwd [PWD] [--disable-2fa]
toutpanel username NOME             rinominare l'amministratore
toutpanel port N                    cambiare la porta (riavvio necessario)
toutpanel entrance [/percorso]      definire o disattivare l'ingresso sicuro
toutpanel ssl on|off                HTTPS del pannello (certificato autofirmato)
toutpanel start|stop|restart|status
toutpanel service install|uninstall
toutpanel selinux | apparmor        contesti SELinux / profili AppArmor
toutpanel php install|remove VERSIONE [--extensions a,b]
toutpanel waf status|install|remove|sync [toutwaf|bunkerweb|safeline]
toutpanel waf update|links|doctor toutwaf   aggiornamento, link della console, diagnostica di ToutWAF
toutpanel waf connect|disconnect toutwaf    collegare / scollegare un ToutWAF remoto (token tramite TOUTPANEL_WAF_TOKEN o standard input)
toutpanel stack profiles|plan|apply|status  compositore di stack (--profile, --web, --php, --db… ; plan e --dry-run non modificano nulla)
toutpanel firewall status|mode|enable|ports firewall: modalità pannello / a monte, porte da aprire presso il provider
toutpanel compat [--json]           distribuzioni supportate e livello di questo server
toutpanel accel …                   acceleratori (Varnish, Memcached, JIT, Zstandard, HTTP/3)
toutpanel ols|caddy|litespeed …     server web alternativi: status, install, switch, test, reload, unsupported
toutpanel runtimes list|install|remove   versioni di Node.js, Python, Go, Java, Ruby, .NET
toutpanel isolation status|sync|restart  isolamento degli account (PHP-FPM per account, gabbie)
toutpanel diag list|run|fix|report|runs  Diagnostica (--category, --profile, --json)
toutpanel cron list|add|del|run|backend  attività pianificate e scheduler (interno, timer systemd, cron)
toutpanel backup list|run|restore|encryption|decrypt|extract|restore-server
toutpanel dns engine [NOME] | mail engine [NOME]   motore DNS / di posta (con --dry-run e --rollback)
toutpanel update [--check] [--channel stable|dev] [--rollback]
toutpanel node enroll [--master URL] | status
toutpanel licence status|activate CHIAVE|deactivate|refresh
toutpanel site|account|db|mail|dns|ftp|task …   comandi di gestione (--json)
```

Riferimento completo: [Riga di comando](https://toutpanel.com/docs/reference/cli/) · [API REST](https://toutpanel.com/docs/reference/api/) · [Codici di errore](https://toutpanel.com/docs/reference/codes-erreur/).

## Canali

| Canale | Contenuto | Installazione | Poi |
|---|---|---|---|
| **stable** (predefinito) | ultima versione pubblicata, tag `vX.Y.Z` sul ramo [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main) | `install.sh` | Aggiornamenti › Pannello o `toutpanel update` |
| **dev** | ramo [`dev`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/dev): novità non ancora pubblicate, non garantite | `install.sh --channel dev` | `toutpanel update --channel stable` per tornare indietro |

## Limiti noti

Per essere trasparenti su ciò che è meno coperto. I dettagli per funzione si trovano nelle [sezioni](#funzionalità) e nella tabella [Cosa è testato davvero, simulato o non testato](#cosa-è-testato-davvero-simulato-o-non-testato).

**Piattaforme e distribuzioni**

- I test delle funzioni sono stati fatti su **Ubuntu 24.04**. Il percorso completo di installazione (installer minimo, stack standard Nginx + PHP + MariaDB, sito, SSL autofirmato, aggiornamento del sistema, riavvio, disinstallazione) è stato eseguito con successo in macchine virtuali QEMU su **Ubuntu 22.04, Ubuntu 24.04, Debian 12 e Debian 13** (senza accelerazione hardware, quindi senza misure delle prestazioni; un solo nodo; immagine «cloud» minima). **AlmaLinux 9.8 e 10.2 con SELinux Enforcing** sono stati convalidati in un vecchio laboratorio (4 ottobre 2026: 69/69 e 68/68 controlli, 0 rifiuti AVC, riavvio incluso), prima dell'installer minimo: quel percorso va rieseguito. **AlmaLinux 8, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11 e Ubuntu 26.04 sono riconosciuti ma non ancora convalidati: i loro test sono in corso.** Il livello «completo» delle distribuzioni è il livello **previsto**, non una garanzia. Apache, OpenLiteSpeed, Caddy, Exim, ProFTPD, vsftpd, PostgreSQL, multi-server, ToutWAF, Docker e l'isolamento PHP-FPM per account con SELinux non sono coperti da questi laboratori (diversi sono stati provati separatamente su Ubuntu 24.04: vedi la tabella). L'architettura `aarch64` non è stata convalidata. Una macchina reale, un'altra policy SELinux (MLS, personalizzata) o moduli di terze parti possono produrre altri rifiuti (`ausearch -m avc,user_avc -ts recent` poi `audit2why`). Convalida su un server di prova prima della produzione. Arch, Alpine, openSUSE e Amazon Linux funzionano a **livello ridotto** (PHP del sistema, una sola versione, senza repository di terze parti), **senza essere stati testati**.
- **ARM64**: il pannello compilato è portabile e le sue dipendenze esistono per ARM64, ma nessuna installazione completa è stata convalidata su questa architettura. Le architetture a 32 bit sono a livello ridotto.
- **Windows** è meno collaudato di Linux: nessun server di posta, nessun `chmod` nel gestore di file, PHP eseguito come `php-cgi` dal pannello, nessun isolamento per utente di sistema, servizio PHP-FPM per account né gabbia, nessun limite cgroup, attività pianificate dei clienti rifiutate, IIS supportato in modo basilare (preferisci Nginx), terminale semplificato senza il modulo `pywinpty`, compositore di stack riservato a Linux, **nessun LiteSpeed Enterprise** (`-AcceptLitespeedLicense` viene rifiutata).

**Canale stabile e canale sviluppatore** (la versione stabile non include alcuna funzione sperimentale)

- **Riservato al canale sviluppatore**: l'installazione di ToutWAF da parte dello stack (mai provata con un vero ToutWAF) e i moduli dello Store beta o generati. Nella versione stabile sono nascosti e rifiutati ovunque: API (403, `error.code = experimental_unavailable`), riga di comando (codice di uscita 3), procedura guidata e compositore di stack; il collegamento a un ToutWAF esistente resta possibile. Apache + mod_php è **disponibile e stabile** (provato davvero su AlmaLinux 10, `toutpanel modphp enable`). **Provati davvero e poi passati a stabile** su AlmaLinux 9 e Debian 12 (container systemd, rapporti in `scripts/lab/reports/`): Caddy, Varnish, MySQL (distribuzione e repository Oracle), Percona Server, Gitea, LiteSpeed Enterprise (prova ufficiale di 15 giorni) e il webmail SOGo; il profilo «LAMP classico» resta su MariaDB. Non più sperimentali dalla 0.6.1, dopo test reali su Ubuntu 24.04 (senza systemd; famiglia Red Hat e IPv6 non provate): OpenLiteSpeed, LSCache, HTTP/3, Zstandard (serve un modulo Nginx assente dai pacchetti standard), l'iniezione del tag Matomo (Nginx), Exim, Pure-FTPd, ProFTPD, vsftpd, solo SFTP, SpamAssassin con amavis (Debian / Ubuntu), phpMyAdmin, Adminer e il runtime .NET.
- **LiteSpeed Enterprise**: prodotto commerciale. Provato davvero con la prova ufficiale di 15 giorni (chiave scaricata senza account) su AlmaLinux 9 e Debian 12: LiteSpeed 6.3.7 installato con l'installatore ufficiale, licenza di prova convalidata da LiteSpeed Technologies, vhost, LSPHP, `.htaccess`, ricarica graduale, HTTPS, ritorno a Nginx e disinstallazione (36 controlli su ciascuno dei due sistemi, rapporto `scripts/lab/reports/litespeed-2026-10-24.md`). Riserve: dall'ambiente isolato di prova il server delle licenze era raggiungibile solo tramite un relay di trasporto (`scripts/lab/license_shim.py`, che non fabbrica alcuna risposta); la licenza Starter (gratuita) o a pagamento non è stata provata; WAF integrato, ModSecurity, filtro per paese e limite di connessioni non sono supportati; `aarch64`, SELinux attivo e HTTP/3 non eseguiti; l'aggiornamento di un'installazione LiteSpeed esistente viene rifiutato. Installazione: `toutpanel stack apply --web litespeed[:6.3] --accept-litespeed-license` (opzione **obbligatoria**; `install.sh` non installa più un server web e la ignora); solo Linux, **Windows non gestisce LiteSpeed**. Enterprise non viene mai installato senza licenza (numero di serie, eventualmente letto da un file con `--license-file`, o prova ufficiale richiesta esplicitamente); senza licenza, `toutpanel litespeed install --edition free` (o `--web litespeed:free`) installa OpenLiteSpeed, l'edizione gratuita di LiteSpeed.
- **Caddy**: provato davvero con Caddy 2.11 su AlmaLinux 9 (COPR) e Debian 12 (repository apt ufficiale): installazione, PHP-FPM, SSL (certificato autofirmato), HTTP/3, ricarica senza interruzioni, aggiornamento, ritorno a Nginx e disinstallazione (30 controlli su ciascun sistema, rapporto `scripts/lab/reports/caddy-2026-10-24.md`), e su Ubuntu (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, manutenzione); **non eseguito** su Fedora, Arch, Alpine e SUSE, né con una vera emissione ACME; WAF integrato, ModSecurity, filtro per paese, limite di connessioni, cache FastCGI, Brotli, `.htaccess` e direttive Nginx / Apache non sono riprodotti (elenco mostrato da `toutpanel caddy unsupported`). Versione minima: Caddy 2.8 (le versioni 2.6 e 2.7 vengono rifiutate).
- **OpenLiteSpeed**: il WAF integrato del pannello, ModSecurity, il filtro per paese e il limite di connessioni per sito non si applicano (segnalato dall'interfaccia); metti un WAF esterno davanti. Distribuzioni: Debian / Ubuntu e famiglia Red Hat da 8 a 10.

**Sicurezza e isolamento**

- **L'isolamento degli account è un equivalente PARZIALE di CageFS**: utente di sistema per account, servizio PHP-FPM per account (opzione), hardening systemd e gabbia del file system (bind mount + bubblewrap); kernel e rete restano condivisi. I limiti cgroup coprono le richieste PHP **solo** con il servizio PHP-FPM per account (opzione, disattivata per impostazione predefinita); il limite di connessioni simultanee si applica solo con Nginx. **Non testati**: SELinux enforcing con la gabbia, cgroup v2 reali con limiti applicati, un server intero sotto un vero systemd.
- **WAF integrato**: si appoggia alle direttive native di Nginx / Apache e **non analizza il corpo delle richieste POST**; per un'ispezione completa, aggiungi ToutWAF (consigliato), ModSecurity + OWASP CRS, BunkerWeb o SafeLine (edizione Professionale). ToutWAF (console, modalità remota), BunkerWeb e SafeLine non sono stati testati con veri servizi.
- **Antimalware**: ImunifyAV / Imunify360 non vengono mai installati dal pannello (prodotti di terze parti con licenza) e la loro integrazione è stata testata con una CLI simulata; Linux Malware Detect si installa a mano.
- **Firewall**: un firewall a monte non è visibile dal pannello (i ban Fail2ban restano locali); la salvaguardia protegge dalla perdita di accesso di rete ma non sostituisce la console di emergenza del tuo provider.
- **Accessibilità**: il pannello **mira** alle WCAG 2.1 AA ma **nessun audit completo è stato eseguito**; la conformità AA non è dimostrata.

**Posta, DNS, SSL**

- **Posta**: un server di posta affidabile richiede un IP pubblico fisso, un DNS inverso corretto e porte 25 / 465 / 587 non bloccate dal provider; Exim non ha né tracciamento dei messaggi né liste di distribuzione; il limite di invio del `mail()` PHP non copre uno script che chiama direttamente `sendmail` o apre una connessione SMTP; BIMI: catena del VMC non verificata; DANE: firma DNSSEC non verificata; i report DMARC ricevuti non vengono analizzati.
- **DNS**: le API dei provider (Cloudflare, OVH, Route 53, PowerDNS) e il cluster di server secondari sono stati testati solo con simulazioni; la rotazione delle chiavi DNSSEC di PowerDNS avviene fuori dal pannello; il PTR presso il provider di IP non si automatizza.
- **SSL**: nessuna emissione reale presso Let's Encrypt, ZeroSSL o Buypass è stata eseguita (test con Pebble); DNS-01 richiede che la zona sia gestita dal pannello.

**Database, file, applicazioni**

- **Database**: PostgreSQL e il livello di amministrazione SQL di MariaDB / MySQL sono testati con un esecutore simulato; MySQL Oracle e Percona non sono mai stati installati tramite il gestore di pacchetti (il loro funzionamento sotto il pannello è stato provato su istanze private); le credenziali root dei motori sono salvate in chiaro in `settings.json` (permessi 0600); `mongodump` espone la password come argomento di comando; pgAdmin non è integrato (Adminer serve PostgreSQL).
- **Moduli facoltativi**: MongoDB (`pymongo`), WebDAV (`wsgidav` + `a2wsgi`), GeoIP (`geoip2` + database MaxMind) e SAML (`python3-saml`) richiedono l'installazione di un modulo Python aggiuntivo (vedi [Installazione completa](#installazione-completa)).
- **Runtime**: Go e Java simulati (.NET 8 provato davvero), Ruby non compilato, unità systemd di applicazioni non avviate davvero; **Matomo** (statistiche) provato solo con una vera istanza 5.14 (iniezione Nginx); installazioni di CMS testate con download simulati, tranne WordPress (installazione reale); GitHub e GitLab reali mai contattati.
- **Attività pianificate**: timer systemd mai fatti scattare davvero; con lo scheduler interno, nulla viene eseguito quando il pannello è fermo.

**Backup, migrazione, alta disponibilità**

- **Backup**: restic, S3, Backblaze B2 e rclone non sono mai stati eseguiti contro veri servizi; rsync e Borg 1.2.8 testati in locale e tramite un `sshd` effimero, mai verso un server remoto; il nome di un archivio cifrato è in chiaro; rsync «tree» è in chiaro; il «server completo» non include né il sistema, né i pacchetti, né i proprietari dei file.
- **Migrazione**: gli importer cPanel, Plesk e DirectAdmin sono stati testati solo su archivi fabbricati; il trasferimento tra server non è mai stato provato su due server fisici; Maildir tramite archivio HTTPS; modalità a caldo limitata a siti, database e zone.
- **Multi-server e alta disponibilità**: testati con nodi e servizi simulati; **nessun failover VRRP, nessuna replica Dovecot o di database, nessun volume GlusterFS né montaggio NFS è stato provato tra due macchine reali**; il pannello master e il frontale di un gruppo web restano unici; la sospensione di un account sul master non viene propagata ai suoi account speculari; il WAF esterno e le statistiche si configurano su ogni nodo.

**Commerciale, lingue, documentazione**

- **Fatturazione e gateway**: Stripe e PayPal mai testati contro i veri servizi; i 200 gateway del Marketplace sono «generati» (mai provati con il vero servizio); il modulo WHMCS è stato eseguito solo in un simulatore; Blesta e HostBill solo tramite test unitari con false classi; solo FOSSBilling, WooCommerce, PrestaShop ed Easy Digital Downloads sono stati eseguiti nella vera piattaforma.
- **Lingue**: «10 lingue» indica l'**interfaccia**, i messaggi del server e gli installer. La **documentazione** esiste in ciascuna delle 9 lingue diverse dal francese, inglese compreso; al 14 novembre 2026, le guide recenti sui motori di posta non sono ancora tradotte e una ventina di pagine (soprattutto i riferimenti generati) sono contrassegnate «traduzione forse obsoleta» (`scripts/docs_i18n.py status`). Le pagine di riferimento generate (messaggi del server…) lasciano in francese i messaggi non ancora tradotti. Alcuni messaggi del server composti dinamicamente restano in francese.
- **Conformità**: «hosting dei dati localizzato» è un semplice campo informativo, senza vincolo tecnico; la retention predefinita dei log (90 giorni) va alzata se hai un obbligo di legge più lungo.
- **API e CLI**: la CLI non copre tutta l'API.

## Versioni e download

**Version 0.6.1** (2026-10-11) — **canale stabile senza funzioni sperimentali, LiteSpeed gratuito e test reali**: la versione stabile non include più alcuna funzione sperimentale (Caddy, LiteSpeed Enterprise, Varnish, MySQL Oracle, Percona Server, SOGo, l'installazione di ToutWAF da parte dello stack e i moduli beta o generati dello Store sono riservati al canale sviluppatore: invisibili, rifiutati dall'API con il codice 403 `experimental_unavailable` e dalla riga di comando con il codice 3); LiteSpeed gratuito incluso: `toutpanel litespeed install --edition free` (o `--web litespeed:free`) installa OpenLiteSpeed, e LiteSpeed Enterprise non viene più installato senza licenza; il percorso completo di installazione (installer minimo, pannello, stack standard, sito PHP con database, SSL autofirmato, aggiornamento del sistema, riavvio, disinstallazione) è stato eseguito in macchine virtuali QEMU su **Ubuntu 22.04, Ubuntu 24.04, Debian 12 e Debian 13**, il che ha fatto emergere e correggere diversi difetti (blocco di apt mantenuto al primo avvio, Fail2ban senza log syslog su Debian, disinstallazione, timeout dell'aggiornamento del sistema); test reali tolgono l'etichetta «sperimentale» a OpenLiteSpeed, LSCache, HTTP/3, Zstandard, all'iniezione del tag Matomo, a Pure-FTPd, ProFTPD, vsftpd, solo SFTP, Exim + Dovecot, SpamAssassin (amavis), phpMyAdmin, Adminer e al runtime .NET, con numerosi difetti corretti (Caddy senza systemd, passaggio a OpenLiteSpeed, antispam di amavis, ripristino su MySQL 9, download interrotti…); pagine di errore predefinite e pagina «server senza sito» ora anche con Caddy e OpenLiteSpeed; le impostazioni del vecchio stack predefinito riprese dal compositore. Dimostrato davvero su Ubuntu 22.04 e 24.04 e Debian 12 e 13 (macchine virtuali senza accelerazione hardware, un solo nodo, stack standard); AlmaLinux, Rocky Linux, Fedora, openSUSE, Alpine, Arch, Debian 11, Ubuntu 26.04 e Windows sono **riconosciuti ma non ancora convalidati (test in corso)**; un vero ToutWAF e una licenza LiteSpeed Enterprise convalidata non sono mai stati provati; non viene annunciato alcun tasso di rilevamento su veri malware.

**Version 0.6.0** (2026-10-10) — **procedura guidata, sicurezza dei siti e aspetto rivisti**: scelta della protezione (ToutWAF, WAF del pannello o nessuna) fin dall'inizio della procedura guidata; il pannello propone ormai solo ciò che si installa davvero sulla distribuzione (matrice letta nei repository di Debian, Ubuntu, AlmaLinux, Rocky, Fedora, Alpine…, con il motivo e l'alternativa); WAF rafforzato (OWASP CRS 4.x, patch virtuali, reputazione IP) e antimalware con autotest; pagine predefinite dei siti ridisegnate e personalizzabili; phpMyAdmin e Adminer senza nome di dominio, con accesso unico; logo e schermata di caricamento di ToutPanel, menu ridotto centrato; installer ridotto al solo pannello (lo stack si installa poi con la procedura guidata o `toutpanel stack`); correzioni di impaginazione (terminale in arabo, mobile) e di traduzione (≈ 600 testi di catalogo e 305 testi delle procedure guidate) emerse da un banco di prova di 947 viste e 1030 chiamate API. Dimostrato davvero su Ubuntu 24.04; AlmaLinux, Rocky, Debian, Windows e un vero ToutWAF non sono mai stati provati con questa versione; non viene annunciato alcun tasso di rilevamento su malware reali.

**Version 0.5.6** (2026-10-09) — **tutte le destinazioni di backup di cui ha bisogno un grande pannello**: Azure Blob, Google Cloud Storage, OpenStack Swift, server REST di restic, WebDAV (Nextcloud, ownCloud, SharePoint), SMB, OneDrive, Dropbox, Box, pCloud e una quindicina di provider S3 (Wasabi, Cloudflare R2, Scaleway, OVH, Hetzner…); home: risorse del server su due righe senza sfarfallio e una riga Analytics nei contatori; **edizione Personale: 3 siti** (i siti esistenti restano attivi); la password iniziale non viene più scritta nel giornale di systemd; i link «Apri ToutWAF» includono ora il percorso segreto della console. Dimostrato davvero (restic 0.16 e rclone 1.60): cartella locale, server REST, WebDAV, FTP, SFTP, S3 (server moto) e SMB (Samba); Azure, Google Cloud Storage, Swift, OneDrive, Dropbox, Box, pCloud e i provider S3 citati non sono mai stati provati contro il servizio reale.

**Version 0.5.5** (2026-10-09) — **gli aggiornamenti di sistema avviati dal pannello non sono più bloccati** dall'unità systemd (`RestrictSUIDSGID`, `ProtectClock`, `ProtectKernelTunables` rimosse): caso osservato, `dnf upgrade sudo` falliva su AlmaLinux 10. Le installazioni esistenti vengono riparate senza reinstallare (file complementare scritto dal pannello), i comandi dei pacchetti passano da `systemd-run` quando il pannello è limitato e l'errore viene spiegato. Dimostrato con un vero systemd e dpkg; rpm, dnf e AlmaLinux reali non provati qui.

**Version 0.5.4** (2026-10-06) — **la porta HTTPS del pannello viene aperta automaticamente** in un firewall già attivo (caso osservato: AlmaLinux 10 con `firewalld`, installazione guidata da ToutWAF, pannello irraggiungibile); nuovo comando `toutpanel firewall open-panel`, stato della porta in `firewall status` e `waf status`, blocco `firewall` in `--result-json`. Un `--firewall off` o `--firewall later` esplicito resta rispettato, con un avviso. Dimostrato per simulazione: nessun vero AlmaLinux, Debian o Ubuntu provato.

**Version 0.5.3** (2026-10-06) — richieste del team ToutWAF dopo prove reali su AlmaLinux 10: applicazione di **una sola zona DNS** con il token ToutWAF (`dns.zone_apply`, solo le zone create dallo stesso token) e **versione di PHP deterministica** all'installazione (niente più ripiego silenzioso su 8.3 dopo un errore di rete; `--php-fallback` lo consente; `stack.php` in `--result-json`). Nulla è stato provato con un vero ToutWAF o un vero repository Remi: comportamento dimostrato per simulazione.

**Version 0.5.2** (2026-10-06) — **PHP 8.5** supportato nativamente e proposto di default nelle **nuove** installazioni (ripiega su 8.4 poi 8.3 se il repository della distribuzione non lo pubblica; nessun sito né stack esistente viene modificato), OPcache integrato gestito correttamente, catalogo delle estensioni e installer corretti in base ai repository. Un'installazione reale di PHP 8.5 non è stata provata: sono stati verificati solo i metadati dei repository.

**Version 0.5.1** (2026-10-06) — richieste del team ToutWAF dopo prove reali di installazione: impronta del certificato del pannello nell'heartbeat, `--waf-strict`, `toutpanel uninstall`, `toutpanel waf connect --json` e `--lang`, errori dell'API più chiari (`Retry-After`, indirizzo rifiutato), link diretto alla scheda SSL di un sito, verifica del proxy attendibile, opzioni dell'installer pubblicate.

**Version 0.5.0** (2026-10-06) — sezione **Analytics** (visitatori online, mappa del mondo, geolocalizzazione DB-IP), **integrazione ToutWAF** (creazione di siti, SSL gestito in ToutWAF, sezione «Server web», capacità dell'API, avanzamento delle attività), correttivi di sicurezza (token API, log, chiave privata TLS, Analytics), traduzioni nelle 10 lingue.

**Version 0.4.0** (2026-10-04) — ascolto HTTP e HTTPS simultaneo, installazione di una versione precisa, `/var/toutpanel` per impostazione predefinita, **firewall** gestito dal pannello o a monte, **compositore di stack** e procedura guidata di configurazione in 9 passaggi, motori **FTP, DNS e posta**, server web **OpenLiteSpeed, Caddy e LiteSpeed Enterprise** e **acceleratori** (in parte sperimentali), **ToutWAF remoto**, **isolamento degli account** (equivalente parziale di CageFS), **runtime per sito**, **backup cifrati, incrementali, rsync e Borg**, **posta** estesa (DMARC, BIMI, DANE, `mail()` PHP limitato, SpamAssassin, SOGo), **migrazione** estesa, **alta disponibilità** (IP flottante, storage condiviso, posta replicata), **Diagnostica con 844 verifiche**, **16 assistenti guidati**, messaggi del server tradotti, **Marketplace di 800 moduli**, compatibilità estesa delle distribuzioni, installer multilingue con opzioni di stack. Versione stabile precedente: 0.3.1 (CMS, ToutWAF, tema Horizon). Note complete in [CHANGELOG.md](CHANGELOG.md), mostrate anche dal pannello prima di un aggiornamento.

| File | Contenuto |
|---|---|
| `install.sh`, `install.ps1` | installer Linux e Windows |
| `dist/toutpanel-0.9.13-cp3XY-none-any.whl` | il pannello, **una wheel per versione di CPython**: `cp39`, `cp310`, `cp311`, `cp312`, `cp313`, `cp314` (da 20 a 28 MB ciascuna, solo bytecode, portabili Linux / Windows) |
| `dist/manifest.json` | versione, data di build, versioni di Python supportate, dimensione e SHA-256 di ogni wheel |
| `dist/SHA256SUMS` | checksum delle wheel (verificati automaticamente dall'installer e da `toutpanel update`) |
| `version.json` | versione pubblicata e data, Python minimo, wheel disponibili: letto dalla pagina Aggiornamenti |
| `CHANGELOG.md`, `LICENSE` | note di versione, licenza d'uso |
| `screenshots/` | schermate di questo README |

Verificare le wheel a mano:

```bash
cd dist && sha256sum -c SHA256SUMS
```

Le versioni stabili sono taggate `vX.Y.Z` su `main`; le anteprime non hanno tag e sono pubblicate su `dev` (ritrovale con `install.sh --list-versions`); ogni pubblicazione è un commit unico.

## Licenza

ToutPanel è un **software proprietario**, distribuito con la **[Licenza ToutPanel (CLUF)](LICENSE)** (francese, che prevale, poi inglese; identificatore SPDX `LicenseRef-ToutPanel-EULA`). Puoi installarlo e usarlo sui tuoi server nei limiti del tuo piano ([prezzi](https://toutpanel.com/tarifs)) e scrivere moduli, plugin e temi con le interfacce fornite; sono vietati la rivendita, la ridistribuzione e l'elusione della verifica della licenza. I componenti di terze parti restano sotto le proprie licenze: vedi [Licenza e ringraziamenti](https://toutpanel.com/docs/legal/licence/). Riepilogo in parole semplici: [toutpanel.com/licence.php](https://toutpanel.com/licence.php).

---

<div align="center">

**[toutpanel.com](https://toutpanel.com)** · **[Documentazione](https://toutpanel.com/docs/)** · **[Prezzi](https://toutpanel.com/tarifs)** · **[Versione inglese](README.en.md)** · **[Versione francese](README.md)**

</div>
