<div align="center">

# ToutPanel

**El panel de alojamiento web para Linux y Windows: sitios, PHP, bases de datos, correo, DNS, SSL, seguridad y copias de seguridad desde una única interfaz web, en 10 idiomas.**

Nginx · Apache · Caddy · OpenLiteSpeed · LiteSpeed Enterprise · IIS · PHP 5.6 → 8.5 · MariaDB · MySQL · PostgreSQL · MongoDB · Postfix / Dovecot · BIND / PowerDNS / Knot · Let's Encrypt · WAF / ToutWAF · cortafuegos · Docker · multi-tenant · multiservidor

![Versión](https://img.shields.io/badge/version-0.9.13-2b5fd9?style=flat-square)
![Canal](https://img.shields.io/badge/canal-d%C3%A9veloppeur-f59e0b?style=flat-square)
![Sistemas](https://img.shields.io/badge/syst%C3%A8mes-Linux%20%7C%20Windows-0f172a?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.9%20%E2%86%92%203.14-3776ab?style=flat-square)
![Idiomas](https://img.shields.io/badge/langues-10-8b5cf6?style=flat-square)
![Edición Personal](https://img.shields.io/badge/%C3%A9dition%20Personnelle-gratuite-10b981?style=flat-square)

[Français](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · **Español** · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [中文](README.zh.md) · [العربية](README.ar.md)

[Instalar](#instalación-completa) · [Novedades de la 0.5](#novedades-de-la-05) · [Funcionalidades](#funcionalidades) · [Qué está probado](#qué-se-ha-probado-de-verdad-simulado-o-sin-probar) · [CMS](#cms) · [Capturas de pantalla](#capturas-de-pantalla) · [Temas](#temas) · [Ediciones](#ediciones) · [Arquitectura](#arquitectura) · [Primer arranque](#primer-arranque) · [Solución de problemas](#solución-de-problemas) · [Limitaciones conocidas](#limitaciones-conocidas)

**Version 0.9.13** · canal **estable** · 2026-12-19

</div>

![Panel de control de ToutPanel, tema Horizon](screenshots/es/dashboard.webp)

---

## ¿Qué es ToutPanel?

ToutPanel convierte un servidor recién instalado en una **plataforma de alojamiento web completa**, gestionada desde el navegador. Un solo comando instala el panel y su servicio (y nada más); usted compone después la pila (perfiles, versiones, servidor web, PHP, bases de datos, FTP, correo, DNS, aceleradores) en el asistente de configuración o con `toutpanel stack`, y luego crea sus sitios, bases de datos, buzones de correo, zonas DNS y certificados en unos pocos clics, sin editar un solo archivo de configuración.

Está pensado tanto para quien aloja **sus propios sitios** (edición Personal gratuita, sin clave ni registro) como para las **agencias y proveedores de alojamiento** que revenden hosting: cuentas de revendedor y de cliente, planes y cuotas, facturación, marca blanca, multiservidor y alta disponibilidad (beta) (ediciones Profesional y Empresa).

Sus datos permanecen **en su servidor**: ninguna fuente tipográfica ni CDN externos en la interfaz, ninguna llamada al servidor de licencias mientras no se active ninguna licencia.

**Este README es deliberadamente completo y honesto.** Cada función está marcada como *(canal de desarrollo)* cuando lo es, como **Pro** cuando requiere una edición de pago, y cada sección indica qué ha sido **realmente ejecutado** por las pruebas y qué solo se ha comprobado con simulaciones o no se ha comprobado en absoluto. La tabla [Qué se ha probado de verdad, simulado o sin probar](#qué-se-ha-probado-de-verdad-simulado-o-sin-probar) las reúne, y las [Limitaciones conocidas](#limitaciones-conocidas) enumeran las reservas. Si una función es crítica para usted, valídela en un servidor de pruebas antes de pasar a producción.

> **Este repositorio no contiene ningún código fuente.** Publica únicamente lo necesario para instalar el panel: los instaladores `install.sh` e `install.ps1`, el panel compilado (`dist/`, paquetes wheel de Python «solo bytecode»), las notas de versión, la licencia y `version.json`.

## Instalación rápida

**Linux** (como `root`, preferiblemente en un servidor recién instalado):

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --lang es
```

La opción `--lang es` hace que el instalador (y el idioma inicial del panel) hable español.

**Windows** (PowerShell **como administrador**):

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

Al final, el script muestra la URL del panel (con su **entrada secreta**), la cuenta de administrador y el enlace al **asistente de configuración**. El instalador solo instala el panel; la pila (servidor web, PHP, bases de datos, correo, DNS…) se elige después en el asistente o con `toutpanel stack plan` / `apply`. Mediante opciones puede elegir el puerto (`--port`), el cortafuegos (`--firewall`), versión concreta (`--version`), idioma (`--lang`), carpeta (`--home`, `/var/toutpanel` por defecto) y contraseña sin mostrarla en la lista de procesos (`TOUTPANEL_PASSWORD`, `--password-file`, `--password-stdin`). El **[asistente de instalación](https://toutpanel.com/installation-assistant)** genera la línea de comandos con menús. Detalles, requisitos previos, puertos y solución de problemas: [Instalación completa](#instalación-completa).

## Vista general

| | |
|---|---|
| **Sistemas** | Linux: Debian 11+, Ubuntu 20.04+, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux 8+, Fedora, con otras familias en pila reducida (openSUSE, Arch, Alpine, Amazon Linux…) y un **nivel de soporte** visible (`toutpanel compat`); Windows: 10, 11 y Server 2016 a 2025 están anunciados; lo que realmente se ha probado, por versión de Windows y por versión del panel, está en «Sistemas probados» (página generada a partir de los informes de prueba) · **recorrido completo superado en máquina virtual con 26 versiones**: Ubuntu 22.04, 24.04 y 26.04, Debian 11, 12 y 13, AlmaLinux y Rocky Linux 8 a 10, CentOS Stream 9 y 10, Fedora 43 y 44, openSUSE Leap 15.6, Leap 16.0 y Tumbleweed, Alpine 3.20 a 3.24, Arch Linux, Amazon Linux 2023; RHEL (mismos paquetes que AlmaLinux y Rocky) no se ha probado directamente; el detalle está en la sección «Estado de las pruebas» (véase [Compatibilidad de las distribuciones](#compatibilidad-de-las-distribuciones)) |
| **Servidores web** | Nginx, Apache, Nginx + Apache, **Caddy**, **OpenLiteSpeed** (LSPHP, LSCache), **LiteSpeed Enterprise** (producto comercial, probado de verdad con la prueba oficial: véanse las [limitaciones](#limitaciones-conocidas); `toutpanel stack apply --web litespeed` exige `--accept-litespeed-license`), IIS (básico); Apache + mod_php (probado en AlmaLinux 10; PHP-FPM sigue siendo el modo más aislado) |
| **Pila de software** | **compositor**: perfiles, versiones, esquema, instalación reanudable, estado real; aceleradores (OPcache, JIT, Redis / Valkey, Memcached, Varnish, Brotli, Zstandard, HTTP/3) |
| **PHP** | de 5.6 a 8.5 en paralelo, 138 extensiones en el catálogo, una versión por sitio, `php.ini` y pool FPM por sitio |
| **Aplicaciones** | runtimes Node.js, Python (WSGI / ASGI), Ruby, Go, Java, .NET con versión por sitio, systemd, PM2, Passenger; Docker y Compose; despliegue Git atómico |
| **Bases de datos** | MariaDB, MySQL (de la distribución, o 8.4 / 9.x de Oracle), Percona Server, PostgreSQL, MongoDB, SQLite, Redis / Memcached por cuenta |
| **FTP, DNS, correo** | FTP: integrado, Pure-FTPd, ProFTPD, vsftpd, solo SFTP · DNS: BIND, PowerDNS, Knot · correo: Postfix + Dovecot, Exim · un solo motor a la vez, cambio con vuelta atrás · webmail Roundcube, SnappyMail, SOGo |
| **Cortafuegos y seguridad** | cortafuegos gestionado (nftables, ufw, firewalld, CSF, iptables) **o externo**, salvaguarda contra bloqueos; Fail2ban; WAF integrado, ModSecurity, ToutWAF; antimalware; aislamiento de cuentas (**equivalente parcial** de CageFS) |
| **CMS** | <!--c:pub-->1119<!--/c--> CMS y aplicaciones en el catálogo (<!--c:pub_verified-->1119<!--/c--> verificados: <!--c:pub_free-->1118<!--/c--> gratuitos, <!--c:pub_paid-->1<!--/c--> comerciales), versión a elegir, instalaciones con seguimiento y actualizaciones |
| **Interfaz** | **interfaz en 10 idiomas**, 13 temas claro / oscuro (**Horizon** por defecto), color de acento libre, **16 asistentes** guiados, **Diagnóstico de 844 comprobaciones**, accesibilidad orientada a WCAG 2.1 AA (**sin auditar**) |
| **Documentación** | redactada en francés; traducida al inglés, alemán, español, italiano, neerlandés, portugués, ruso, chino y árabe: la documentación existe en cada uno de estos 9 idiomas; a 14 de noviembre de 2026, las guías recientes de motores de correo aún no estaban traducidas y unas veinte páginas (sobre todo las referencias generadas) estaban marcadas «traducción posiblemente obsoleta»; las páginas de referencia generadas dejan en francés los mensajes aún no traducidos |
| **Instaladores** | `install.sh` e `install.ps1` en 10 idiomas (inglés por defecto, `--lang` / `--fr`…, `TOUTPANEL_LANG`, idioma del sistema), instalación del panel solo (la pila se compone después con `toutpanel stack`), opciones de cortafuegos, versión concreta (`--version`), [asistente de instalación](https://toutpanel.com/installation-assistant) que genera el comando |
| **Automatización** | API REST (1269 operaciones OpenAPI), CLI `toutpanel`, webhooks firmados, scripts previos / posteriores a la acción, Ansible y Terraform, **Marketplace de 2391 módulos** de integración (madurez visible) |


## Novedades de la 0.5

La **0.5.0** fue la versión **estable** (rama [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main)) (antes de la actual estable **0.9.11**); recoge las versiones preliminares **0.5.0b1** (sección **Analytics**) y **0.5.0b2** (**integración con ToutWAF**, SSL gestionado desde ToutWAF), y añade la **sección «Servidor web» de ToutWAF** y **correcciones de seguridad** derivadas de una revisión independiente. Cada fila indica lo que es real y lo que no: «nuevo en 0.5» significa real y probado, pero menos contrastado que las funciones de la 0.4.

| Novedad | Madurez y reservas |
|---|---|
| **Analytics** (Monitorización → Analytics): estadísticas de visitas **autoalojadas**, al estilo de Google Analytics — visitantes en línea, origen del tráfico, audiencia, páginas, eventos, objetivos y embudos, informes técnicos, comparación de periodos, filtros, exportaciones CSV / JSON, informes por correo electrónico, alertas, enlace para compartir en solo lectura; **sin cookies por defecto, dirección IP nunca conservada** | **nuevo en 0.5**: motor y API probados (≈ 560 pruebas); recorridos de extremo a extremo en un **Chromium real** contra un **panel real** (130 visitantes, 427 páginas vistas, 54 verificaciones iguales a la verdad de referencia); rastreador contrastado solo con Chromium (Safari y Firefox sin probar); la duración y el tiempo real exactos requieren el rastreador, los registros por sí solos dan páginas vistas; sin cookies, no hay visitantes recurrentes de un día a otro |
| **Mapa mundial**: 236 países, zoom, continentes, ciudades agrupadas, llegadas animadas en tiempo real, temas claro y oscuro | **nuevo en 0.5**: fluidez medida con renderizado por software, **no en una tarjeta gráfica real** |
| **Geolocalización DB-IP** instalada por el panel (países, ciudades, redes; CC BY 4.0, actualización mensual) | **nuevo en 0.5**: lector validado con la base de Países **real**; bases de **Ciudades y Redes** validadas solo con archivos sintéticos; sin base, los países son «desconocidos» |
| **Variante Proxy**: el rastreador lo sirve el propio sitio (contra los bloqueadores de publicidad) | Nginx y Apache validados con **servidores reales**; Caddy: solo renderizado y sintaxis; **OpenLiteSpeed, LiteSpeed Enterprise e IIS no admitidos** (código que se pega a mano) |
| **Integración con ToutWAF**: creación de sitios desde ToutWAF (token de API limitado entregado al enlazar, reenvío sin duplicados mediante `Idempotency-Key`, esquema publicado del formulario de creación), **SSL gestionado desde ToutWAF** (ToutWAF termina el HTTPS, la página SSL del panel gestiona los certificados en ToutWAF), interruptores global y por servidor del clúster, **sección «Servidor web» de ToutWAF** (token predefinido de alcance reducido, `GET /api/capabilities`, `GET /api/sites/{id}`, progreso de las tareas, `toutpanel waf connect --ssl toutwaf|panel`, `toutpanel waf status`) | **nuevo en 0.5**: probada contra un **ToutWAF simulado** que sigue el contrato descrito por sus desarrolladores (≈ 500 pruebas); **nada probado contra un ToutWAF real** (ni la sección «Servidor web», ni el SSL gestionado); rutas de renovación, de opciones HTTPS y de capacidades de la API de certificados de ToutWAF pendientes de confirmar; interfaz SSL no verificada en un navegador |
| **Correcciones de seguridad** (revisión independiente, dos pasadas): elevación de alcance de un token de API (presente desde la 0.4.0), token ToutWAF compuesto, registros y clave privada TLS de un sitio, datos de Analytics de un sitio eliminado, lectura de `X-Forwarded-For`, idempotencia por token, límites de ingesta de Analytics | **real**: una prueba de no regresión por corrección; detalle y gravedad en el [registro de cambios](CHANGELOG.md); revisión no exhaustiva (validación de las directivas de vhost y ReDoS de los analizadores sin examinar) |
| **Traducciones**: interfaz y mensajes del servidor en los 10 idiomas, página Analytics de la documentación en 9 idiomas | documentación: las páginas de guía están traducidas a cada uno de los otros 9 idiomas; a 14 de noviembre de 2026, las guías recientes de motores de correo aún no están traducidas y unas veinte páginas (sobre todo las referencias generadas) están marcadas como posiblemente obsoletas |

## Novedades de la 0.4

La **0.4.0** es la versión **estable** anterior (las versiones 0.4.0b1 y 0.4.0b2 eran versiones preliminares del canal `dev`). Cada función indica su madurez: **estable**, **experimental** (real y probada, pero menos contrastada o con limitaciones declaradas) o **próximamente** (visible, atenuada, nunca simulada). La columna de la derecha indica lo que está reservado o limitado; el detalle honesto de cada punto está en la sección correspondiente de las [Funcionalidades](#funcionalidades). **Los niveles de madurez de esta tabla son los de la 0.4**; el estado actual (OpenLiteSpeed, Exim, los motores FTP, Zstandard, HTTP/3 y .NET ya no son experimentales desde la 0.6.1) figura en las [Limitaciones conocidas](#limitaciones-conocidas).

| Novedad | Madurez y reservas |
|---|---|
| **Escucha HTTP y HTTPS simultánea** del panel (8888 / 8443, certificado autofirmado al principio); certificado Let's Encrypt del panel con la autoridad que elija, DNS-01, wildcard y **recarga en caliente** | estable; probado con Pebble (servidor ACME de pruebas), no con el Let's Encrypt real |
| **Instalación de una versión concreta**: `--version X.Y.Z`, `--list-versions`; **carpeta `/var/toutpanel` por defecto** | estable |
| **Cortafuegos gestionado por el panel o externo**, página dedicada, puertos que abrir, **salvaguarda contra bloqueos de 60 s** | estable; reglas probadas con nftables / iptables reales en un espacio de nombres de red privado |
| **Compositor de pila**: perfiles, versiones, esquema de arquitectura, estimación de memoria / disco, **asistente de primera configuración en 9 pasos**, página **Pila de software** | estable |
| **Motores DNS**: BIND, PowerDNS, Knot DNS (cambio con migración de las zonas y de las claves DNSSEC, vuelta atrás) | estable; probados con los demonios reales en Ubuntu 24.04 |
| **Motores de correo**: Postfix + Dovecot, relé externo, **Exim + Dovecot**; **motores FTP**: integrado, **Pure-FTPd, ProFTPD, vsftpd, solo SFTP** | Postfix y FTP integrado: estable; Exim y los demás motores FTP: **experimental** |
| **Servidores web**: **OpenLiteSpeed** (LSPHP, LSCache), **Caddy**, **LiteSpeed Enterprise** (cambio desde / hacia Nginx, Apache, «ambos» con vuelta atrás) | **experimental**; OpenLiteSpeed y Caddy probados de verdad en Ubuntu 24.04; **LiteSpeed Enterprise nunca llegó a arrancar** (licencia de prueba rechazada), solo su instalación oficial y la validación de su configuración se ejecutaron realmente |
| **Aceleradores**: OPcache, JIT, APCu, Redis / Valkey, Memcached, caché FastCGI, Brotli; **Varnish, Zstandard, HTTP/3** (incluido el Nginx de nginx.org instalable con salvaguardas) | Varnish, Zstandard, HTTP/3: **experimental**; los demás: estable |
| **Bases de datos**: MariaDB 10.6 → 11.8, **MySQL 8.4 / 9.x** (repositorio de Oracle), **Percona Server**, PostgreSQL 13 → 18; **contraseñas de bases de datos cifradas en reposo** | MySQL de Oracle y Percona: **experimental** (nunca instalados ni arrancados en nuestras pruebas) |
| **Aislamiento de cuentas**: servicio PHP-FPM por cuenta en su propia rebanada cgroup, endurecimiento systemd, **jaula del sistema de archivos** (bind mounts + bubblewrap) | opciones, **desactivadas por defecto**; **equivalente parcial de CageFS** (kernel y red compartidos); sin probar: SELinux enforcing con este aislamiento (SELinux Enforcing está validado sin él en AlmaLinux, véase [Seguridad](#section-12)), cgroup v2 con límites realmente aplicados, servidor completo bajo systemd |
| **Runtimes por sitio** (Node.js, Python, Go, Java, Ruby, .NET), **WSGI / ASGI**, **PM2**, **Passenger** | real: Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; Go, Java, .NET simulados; Ruby sin compilar |
| **Estadísticas**: GoAccess, **AWStats**, Matomo; **preproducción** con base de datos y sincronización en ambos sentidos | GoAccess, AWStats y preproducción (MariaDB) probados de verdad; Matomo **nunca contrastado** con una instancia real |
| **Copias de seguridad**: cifrado AES-256-GCM, incrementales nativas, destinos **rsync** y **Borg**, perfil «servidor completo», copia parcial / modo estricto, prueba de restauración | rsync y Borg 1.2.8 probados de verdad; restic, S3, B2 y rclone **simulados**; rsync / Borg y restic: **Pro** |
| **Mensajería**: límite de envío del `mail()` de PHP, **DMARC por dominio**, **BIMI**, **DANE**, MTA-STS / TLS-RPT, **SpamAssassin**, **SOGo**, cola de correo y CalDAV / CardDAV probados | SOGo **experimental** (`sogod` nunca ejecutado); cadena VMC de BIMI y firma DNSSEC sin verificar |
| **Migración**: importación **ISPConfig** completa (SSH, archivo, volcado SQL), transferencia de un sitio o dominio entre clientes, **migración de cuentas entre servidores ampliada** (correo, FTP, cron, SSL, plan) | **Pro**; cPanel / Plesk / DirectAdmin probados con archivos **fabricados**; nunca probado en dos servidores físicos |
| **Alta disponibilidad**: IP flotante keepalived / VRRP, almacenamiento compartido NFS / GlusterFS, replicación Dovecot, historial por nodo, plantilla Zabbix, **autorreparación ampliada** | **Pro** · **beta**; configuraciones validadas con las herramientas reales, **ninguna conmutación probada entre dos máquinas** |
| **Autenticación**: SSO SAML / OIDC / LDAP probados con proveedores de prueba, WebAuthn probado con un autenticador virtual, **TLS reforzado**, **alertas de inicio de sesión inusual** al titular | SSO: **Pro**; ningún proveedor de identidad de producción ni llave física probados |
| **Diagnóstico** (Sistema › Diagnóstico): **844 comprobaciones**, **90 correcciones automáticas** con vista previa, **16 asistentes** de configuración guiados con prueba real | programación del Diagnóstico: **Pro**; una parte de las comprobaciones se prueba con servicios simulados |
| **Mensajes del servidor traducidos** a los 10 idiomas; **ToutWAF remoto**; compatibilidad ampliada de distribuciones; **instalador multilingüe** con opciones de pila | estable; algunos mensajes compuestos dinámicamente siguen en francés |
| **Marketplace** de 2391 módulos de integración (facturación, pasarelas, supervisión, CI/CD, IaC, SSO, DNS / CDN, copias de seguridad, temas, clientes de API…) | **1770 «Estable»**, cada uno con su nivel visible: 63 reales, 96 oficiales, 1611 de contrato (servidor falso generado desde la especificación oficial, **sin cuenta real**); 621 no promovidos (beta o **generados**, nunca probados con el servicio real) |
| Apache + mod_php | estable desde la 0.7 (probado en AlmaLinux 10; sin pool por usuario: PHP-FPM sigue siendo el modo más aislado) |

Detalle y limitaciones: [Limitaciones conocidas](#limitaciones-conocidas) · [CHANGELOG.md](CHANGELOG.md).

## Funcionalidades

El esquema sigue las **20 secciones** de un referencial de panel de alojamiento completo (desde el nivel de cPanel / Plesk / ISPConfig / DirectAdmin hasta las funciones avanzadas), y después el ecosistema. En cada sección, la línea «**Real / límites**» indica con honestidad qué se ha ejecutado y qué no. Documentación detallada de cada página: **[toutpanel.com/docs](https://toutpanel.com/docs/)** (también servida por el panel bajo `/help/` cuando se construye durante la instalación, con ayuda contextual en cada página).

<a id="section-1"></a>

### 1. Cuentas, usuarios y multi-tenant

- Jerarquía **administrador → revendedor (Pro) → cliente → subusuario**; un revendedor solo ve y crea dentro de su ámbito.
- **RBAC detallado**: permisos por módulo y por acción, intersección del rol, del plan, del perfil de acceso y del padre; perfiles integrados **Completo, Desarrollador, Contable, Webmaster, Solo lectura** y perfiles personalizados.
- **Planes y cuotas**: disco, inodos, tráfico, sitios, dominios, bases de datos (y tamaño por base), dominios y buzones de correo, tareas programadas, cuentas FTP, zonas DNS, copias de seguridad, subusuarios; cuotas contabilizadas y bloqueantes en la creación. El tráfico mensual no corta el sitio: dispara una alerta, la facturación del exceso y la suspensión automática si usted la activa.
- **Límites de recursos por cuenta**: usuario del sistema dedicado, rebanada systemd (CPU, memoria, E/S, procesos) aplicada a las tareas programadas, despliegues Git, aplicaciones, terminal e instancias Redis / Memcached; **a las peticiones PHP solo con el aislamiento «servicio PHP-FPM por cuenta»** (opción, desactivada por defecto). Límite de conexiones simultáneas por sitio: **solo Nginx**.
- **Suspensión** y reactivación, manuales o automáticas (impago, exceso de cuota tras un plazo de gracia).
- **Inicio de sesión «como»** (suplantación) registrado en el registro de auditoría y limitado en el tiempo.
- **Transferencia** de un sitio o de un dominio de un cliente a otro: archivos, FTP, copias de seguridad, bases de datos, zonas DNS, dominios de correo, tareas programadas, preproducción, proyectos Compose; propiedad de los archivos, vhost y pool PHP-FPM regenerados, cuotas verificadas, vista previa antes de ejecutar.
- **Creación masiva** (hasta 500 cuentas), **importación / exportación CSV** (1 000 filas, protección contra la inyección de fórmulas, UTF-8 / UTF-16 / Windows-1252), **notas internas** y **etiquetas** (tags) filtrables.

> **Real / límites**: la jerarquía, los permisos, las cuotas, la suspensión y la transferencia están cubiertos por pruebas de API, y los perfiles se verifican ruta por ruta. `setquota` (cuotas de disco e inodos del sistema de archivos) solo se ha verificado con un ejecutor simulado y presupone un sistema de archivos montado con `usrquota`. Los cgroups v2 reales con límites aplicados no se han probado. La suspensión de una cuenta en el maestro no se propaga a sus cuentas espejo en los nodos; los sitios alojados en un nodo no se pueden transferir entre clientes.

<a id="section-2"></a>

### 2. Autenticación y acceso al panel

- **2FA TOTP** con códigos de recuperación, imponible por rol o por plan; **llaves de seguridad WebAuthn / FIDO2 y passkeys** (incluidas en la edición Personal).
- **SSO empresarial (Pro)**: **OpenID Connect** (descubrimiento, PKCE), **SAML** (metadatos, antirreproducción, grupo → rol), **LDAP / Active Directory** (LDAPS / StartTLS con **verificación del certificado por defecto**); un inicio de sesión SSO nunca concede por defecto el rol de administrador.
- **Restricción de acceso** al panel mediante lista blanca de direcciones IP / CIDR y por país (GeoIP, base de datos MaxMind que debe aportar usted) con **rechazo a guardar una regla que excluiría al administrador**.
- **Protección contra fuerza bruta**: bloqueo persistente por IP y por cuenta, tiempo de respuesta constante, **captcha ALTCHA** autoalojado tras N fallos, jail Fail2ban del panel, alerta de ráfaga de fallos.
- **Sesiones**: lista, revocación (también desde el lado del administrador), caducidad absoluta y por inactividad.
- **Política de contraseñas**: longitud, clases de caracteres, palabras comunes, nombre de usuario, **Have I Been Pwned** con k-anonimato (desactivable), historial, caducidad; **restablecimiento** mediante enlace firmado de un solo uso.
- **Registro de inicios de sesión** y **alertas de inicio de sesión inusual** (nueva dirección IP, nuevo país, nuevo dispositivo) enviadas al administrador **y al titular de la cuenta** (desactivable por cuenta, correo electrónico o SMS).
- **Panel en HTTPS**: escucha HTTP y HTTPS simultánea, certificado autofirmado con SAN al principio (regenerado si cambia la dirección), después **Let's Encrypt para el nombre de host del panel** (ZeroSSL, Buypass o ACME personalizado, DNS-01 y wildcard) con recarga en caliente; **entrada secreta** en la URL (sin ella, el panel responde 404).

> **Real / límites**: TOTP, bloqueo, sesiones, política de contraseñas: probados. **WebAuthn**: probado con un autenticador virtual de Chromium (registro e inicio de sesión reales), **no con una llave física**. **OIDC**: probado contra un servidor OIDC local real (PKCE verificado, tokens falsificados rechazados); **SAML**: probado con un proveedor de identidad de prueba (31 pruebas: aserción válida, caducada, reproducida, falsificada…); **LDAP**: probado contra un OpenLDAP real (`slapd`); **ningún proveedor de identidad real** (Keycloak, Entra ID, Okta…) se ha probado. El **nuevo país** se detecta con una base MaxMind de prueba real. Let's Encrypt del panel: probado con **Pebble** + certbot 5.8 + BIND, **no** con el servicio real. La biblioteca SAML (`python3-saml` + `xmlsec1`) es opcional; el panel arranca sin ella.

<a id="section-3"></a>

### 3. Web y alojamiento de sitios

- **Sitios en un clic**: multidominio, alias, **dominios aparcados**, dominios **redirigidos**, **wildcard** (`*.ejemplo.com`), PHP-FPM, estático, reverse proxy, aplicaciones. Un subdominio es un nombre de dominio del sitio o un sitio independiente.
- **Servidores web**: vhosts **Nginx, Apache, Nginx + Apache, Caddy, OpenLiteSpeed, LiteSpeed Enterprise o IIS** generados a partir de plantillas Jinja2 y **validados antes de recargar** (`nginx -t`, `apachectl -t`, `caddy validate`…), con vuelta a los últimos vhosts válidos en caso de fallo; **cambio** Nginx ↔ Apache ↔ «ambos» ↔ Caddy ↔ OpenLiteSpeed ↔ LiteSpeed con vuelta atrás; las funciones que un servidor no reproduce (WAF integrado, ModSecurity, filtrado por país, `.htaccess`…) se **señalan**, nunca se ignoran en silencio.
- **PHP multiversión** 5.6 → 8.5 en paralelo (Sury, PPA ondrej, Remi, windows.php.net), una versión y **un pool PHP-FPM por sitio**, bajo el usuario de la cuenta; **`php.ini` por sitio** (13 directivas permitidas, entre ellas `disable_functions` y `open_basedir`, validadas contra la inyección), **138 extensiones** en el catálogo (gestionadas por versión de PHP, administrador), ionCube, **parámetros FPM** (`pm`, `max_children`, `start_servers`, timeouts, `max_requests`…).
- **Runtimes de aplicaciones**: Node.js, Python (**WSGI / ASGI**: gunicorn, uvicorn, hypercorn, daphne, waitress), Ruby, Go, Java, .NET, con **versión de runtime por sitio** (descargas oficiales verificadas por SHA-256, `uv` para Python, nunca compilación; nvm, pyenv, etc. detectados), unidad **systemd**, **PM2**, **Phusion Passenger** (Nginx y Apache), proxy hacia un puerto o un socket Unix (WebSocket incluido), recarga sin corte, `toutpanel runtimes`.
- **Reverse proxy** hacia un puerto o un socket, **reparto de carga** (round robin, `least_conn`, `ip_hash`).
- **Redirecciones** 301 / 302 (con o sin query string, expresiones regulares), forzado de HTTPS, host canónico `www`.
- **Cabeceras HTTP** personalizadas (CSP, X-Frame-Options…) y **HSTS** (duración ajustable, `includeSubDomains`, `preload` con confirmación y comprobación previa).
- **Directivas Nginx / Apache / Caddy personalizadas por vhost** (administrador): escritura, regeneración, prueba del servidor, **restauración automática** si el servidor las rechaza.
- **Directorios protegidos** con contraseña (bcrypt) y reglas de acceso por IP, **páginas de error** personalizadas, **anti-hotlink**, **modo mantenimiento** (503 con `Retry-After`, IP autorizadas).
- **HTTP/2**, **HTTP/3 / QUIC** (nativo con Caddy y OpenLiteSpeed; con Nginx compilado con QUIC, o con el Nginx de nginx.org instalable desde la página Aceleradores con simulación, copia de seguridad y vuelta atrás; imposible solo con Apache), compresión **Brotli** (si el módulo existe), **Gzip**, **Zstandard**.
- **Caché**: caché FastCGI (Nginx), **OPcache**, **Redis / Valkey**, **Memcached**, **Varnish** (solo HTTP), LSCache (OpenLiteSpeed y LiteSpeed Enterprise), con **purga desde el panel** (botón «Vaciar la caché» por sitio y por acelerador).
- **Preproducción (staging)**: clonación de un sitio (archivos + base de datos), sustitución de URL **sin wp-cli** (valores PHP serializados incluidos), tablas excluidas, sincronización **hacia producción, desde producción o en ambos sentidos** (archivos: prevalece el más reciente; base de datos fusionada fila a fila por clave primaria, regla de conflicto a elegir, **eliminaciones nunca propagadas**), copia de seguridad previa de ambos lados.
- **Raíz del sitio** configurable (`public/`, `web/`…), **registros de acceso y de errores por sitio** consultables en directo y descargables (rotación con logrotate).
- **Estadísticas de tráfico** con tres motores: **GoAccess**, **AWStats**, **Matomo** «para este sitio»; **seguimiento del ancho de banda** por sitio, mes a mes.

> **Real / límites**: Nginx: vhosts servidos por un **Nginx real** y consultados con curl (redirecciones, 401 / 403, anti-hotlink, mantenimiento, wildcard, páginas de error). Apache: vhost validado con `apache2 -t`, **nunca servido de verdad** en nuestras pruebas; Nginx delante de Apache: nunca lanzados juntos; el cambio Nginx / Apache se prueba con un ejecutor simulado y la sintaxis real de los vhosts. OpenLiteSpeed: OpenLiteSpeed real arrancado que sirve PHP, estático, redirección, autenticación, LSCache. **Caddy**: Caddy 2.11 real (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, recarga sin corte) en Ubuntu 24.04; familia RHEL, ACME real sin ejecutar. **LiteSpeed Enterprise**: prueba oficial ejecutada de verdad en AlmaLinux 9 y Debian 12 (véanse las [limitaciones](#limitaciones-conocidas)). `disable_functions` / `open_basedir`: verificados con un PHP-FPM real. Instalación de las versiones de PHP desde los repositorios: no ejecutada en nuestras pruebas (Internet). **Runtimes**: real para Node 20, Python 3.12, gunicorn, uvicorn, PM2 y Nginx + Passenger; **Go y Java simulados** (.NET 8: aplicación ASP.NET Core real), Ruby sin compilar, unidad systemd de una aplicación no arrancada. **HTTP/3**: binario Nginx 1.31 real sirviendo HTTP/3 a un cliente QUIC; la instalación del paquete nginx.org y la vuelta atrás al Nginx de la distribución se ejecutaron en Ubuntu 24.04. Brotli depende del módulo de Nginx. Memcached y Varnish (VCL compilada por `varnishd` 7.1): ejecutados de verdad, y Varnish delante de Nginx (caché, purga, actualización, retirada) se ejecutó en AlmaLinux 9 y Debian 12. **GoAccess y AWStats**: ejecutados de verdad; **Matomo**: probado con una instancia 5.14 real (inyección de la etiqueta por Nginx), el resto de su API está simulado. **Preproducción**: probada en una instancia MariaDB real; la fusión fila a fila solo vale para MySQL / MariaDB (PostgreSQL y SQLite se copian sin sustitución de URL). El HTTP/3 de Apache y la caché FastCGI de Apache no existen.

<a id="section-4"></a>

### 4. SSL / TLS

- **Let's Encrypt**, **ZeroSSL** (EAB), **Buypass**, servidor ACME personalizado; validación **HTTP-01** y **DNS-01** (escritura del TXT en BIND / PowerDNS o en Cloudflare, OVH, Route53), certificados **wildcard**, certificados **SAN / multidominio** (todos los nombres, alias y dominios aparcados del sitio).
- **Renovación automática** diaria con recarga de los servicios afectados (servidor web, correo, FTP, panel) y **alerta en caso de fallo**; **alertas antes de la caducidad** a 30 / 14 / 7 / 1 días (ajustables).
- **Importación** de certificados comerciales (CRT, clave, cadena, **PFX**) y **generación de CSR** (RSA / EC, SAN, clave privada conservada en el servidor); certificados autofirmados; página **Certificados** con validez, emisor y caducidad de todos los certificados.
- **SSL para los servicios**: correo (SNI Postfix / Dovecot), FTP / FTPS, panel, nombre de host.
- **TLS reforzado**: perfiles Mozilla (moderno = solo TLS 1.3, intermedio por defecto, antiguo), suites personalizadas validadas, **grapado OCSP** ajustable, curvas y DH ffdhe2048, `ssl_session_tickets off`, HSTS por sitio.

> **Real / límites**: probado con **Pebble** (servidor ACME de Let's Encrypt), el certbot 5.8 real y un BIND real: HTTP-01, DNS-01, wildcard, renovación, fallo, EAB. **No se ha ejecutado ninguna emisión ante el Let's Encrypt, ZeroSSL ni Buypass reales.** DNS-01 exige que la zona del dominio esté gestionada por el panel (o por un proveedor configurado). TLS: verificado con un Nginx real, `openssl s_client` (protocolos y suites realmente ofrecidos por perfil), un respondedor OCSP real y `apache2 -t`; la adaptación a OpenLiteSpeed y Caddy no está probada; sin criptografía poscuántica. Los certificados FTP no están vigilados por las alertas de caducidad.

<a id="section-5"></a>

### 5. DNS

- Zonas servidas por **BIND, PowerDNS o Knot DNS** (un solo servidor local a la vez; cambio con migración de las zonas y de las claves DNSSEC, vuelta atrás) o enviadas a un proveedor.
- **14 tipos de registros**: A, AAAA, CNAME, MX, TXT, SRV, NS, CAA, PTR, TLSA, DS, SSHFP, HTTPS, SVCB, con validación detallada; **plantillas de zona** aplicadas en la creación (variables `{domain}`, `{ip}`, `{mail}`…).
- **DNSSEC**: firma automática (BIND `dnssec-policy`, Knot KASP, PowerDNS), DS y DNSKEY mostrados para el registrador, rotación manual (BIND, Knot; **PowerDNS: rotación fuera del panel**).
- **Servidores secundarios** mediante TSIG (AXFR + NOTIFY), automáticos en los nodos del parque (**Pro**).
- **Proveedores externos** mediante API: **Cloudflare, OVH, Route 53, PowerDNS** (envío e importación de zonas); zonas externas: lista, exportación (BIND, CSV, JSON) y **verificación de propagación con `dig`**.
- **Importación / exportación BIND**, TTL por registro y por zona, **números de serie automáticos** (`AAAAMMDDnn`), **DNS inverso (PTR)** de las IP del servidor, **verificación de propagación** (1.1.1.1, 8.8.8.8, 9.9.9.9 y servidor local) y validación de la sintaxis (`named-checkzone` antes de recargar).
- **Registros de correo automáticos**: MX, SPF, DKIM, DMARC, SRV IMAP / SMTP / POP3, `autoconfig` / `autodiscover`, MTA-STS, TLS-RPT, CalDAV / CardDAV; IPv6, nombres internacionales (IDN), host de correo fuera de la zona.

> **Real / límites**: BIND, PowerDNS y Knot reales (`named-checkzone`, `dig`, ciclo de cambio BIND → PowerDNS → Knot que conserva el mismo DS). Las **API de Cloudflare, OVH, Route 53 y PowerDNS se han probado con un transporte simulado**, nunca con los servicios reales. El **clúster de servidores secundarios** nunca ha funcionado con dos servidores DNS reales. El PTR solo es efectivo si el bloque de direcciones le ha sido delegado: el panel no puede solicitarlo a su proveedor. La propagación no controla los tipos PTR, TLSA, DS, SSHFP, HTTPS y SVCB.

<a id="section-6"></a>

### 6. Mensajería

- **Postfix + Dovecot + OpenDKIM**, Rspamd o SpamAssassin, **Exim + Dovecot** a elegir (subconjunto de Postfix, limitaciones declaradas), relé externo; dominios, **buzones con cuotas**, **alias**, **redirecciones**, **dirección comodín (catch-all)**, **listas de distribución** (mlmmj), **respuesta automática con rango de fechas**, **filtros Sieve** (reglas guiadas o script, ManageSieve), IMAP / POP3 sobre TLS, envío 587 / 465.
- **Webmail** Roundcube, SnappyMail o **SOGo** instalado en un clic, con **inicio de sesión directo desde el panel**.
- **SPF, DKIM** (generación, **rotación con doble publicación**), **DMARC por dominio** (`none` / `quarantine` / `reject`, `pct`, `rua`, `ruf`, `sp`, `adkim`, `aspf`, `fo`, **aplicación progresiva guiada**), **MTA-STS** y **TLS-RPT**, **BIMI** (logotipo SVG alojado por el panel, publicado solo con un DMARC de aplicación al 100 %), **DANE** (TLSA `3 1 1` para los puertos de correo, **rotación en dos tiempos**).
- **Antispam** Rspamd (ajustes por dominio y por buzón, aprendizaje spam / ham) o **SpamAssassin** gestionado (spamd, `spamass-milter`, `user_prefs` por buzón; amavis en Debian / Ubuntu), **antivirus ClamAV**, **greylisting**, **RBL / DNSBL**, **listas blancas y negras** globales, por dominio o por buzón.
- **Limitación de la tasa de envío**: por buzón, por plan y por defecto (usuario SMTP autenticado, mediante Rspamd) **y límite del `mail()` de PHP por sitio y por cuenta** (envoltorio `sendmail` del panel: registro, topes a 1 h y 24 h, alerta, protección contra la inyección de cabeceras) para que un sitio pirateado no envíe spam.
- **Relé saliente / smarthost**, **cola de correo** (flush, suspensión, eliminación), **registro y seguimiento de un mensaje**, **autoconfiguración** de los clientes (Outlook, Thunderbird), **fetchmail**, **CalDAV / CardDAV** (Radicale), **vigilancia de la reputación de la IP** (listas negras, en todas las direcciones públicas del servidor y las IP de salida de los nodos).

> **Real / límites**: la cola de correo se prueba con un **Postfix real**; Dovecot: configuración validada con `doveconf`; CalDAV / CardDAV: **Radicale 3.8 real**; SpamAssassin: `spamassassin --lint`, `spamd` y `spamc` reales; el `mail()` de PHP: envoltorio ejecutado de verdad con el `mail()` real de PHP. Exim 4.97 + Dovecot (ACL DATA contra un Rspamd 3.8 real) y SpamAssassin con amavisd-new y `spamass-milter` delante de un Postfix real: ejecutados de verdad en Ubuntu 24.04. **Simulados**: Rspamd (salvo en esa prueba), ClamAV, mlmmj, fetchmail; **SOGo**: ejecutado de verdad en AlmaLinux 9 y Debian 12 (inicio de sesión, correo, agenda). BIMI: la **cadena del certificado VMC no se verifica**; DANE: la firma DNSSEC no se verifica (DANE solo tiene sentido con DNSSEC). El límite del `mail()` de PHP **no ve** un script que llame directamente a `sendmail` o abra una conexión SMTP. Con Exim: sin seguimiento de mensajes ni listas de distribución; con SpamAssassin: sin límite de tasa por buzón ni greylisting. Los informes DMARC recibidos no se analizan. La publicación DNS automática presupone que la zona está gestionada por el panel. Un servidor de correo fiable requiere una IP pública fija, un DNS inverso correcto y los puertos 25 / 465 / 587 abiertos.

<a id="section-7"></a>

### 7. Bases de datos

- **MariaDB (10.6 → 11.8), MySQL, Percona Server, PostgreSQL (13 → 18), MongoDB, SQLite**: bases de datos, usuarios y **privilegios** (completos, solo lectura, personalizados), **acceso remoto autorizado por IP** (regla de cortafuegos, `bind-address`, `pg_hba.conf`; `0.0.0.0/0` rechazado).
- **Adminer** (MySQL y PostgreSQL) y **phpMyAdmin** (MySQL) instalables en las versiones que elija, con compatibilidad PHP verificada, **inicio de sesión único (SSO) desde el panel**; **pgAdmin no está integrado**.
- **Importación / exportación** (gzip al vuelo), **volcado programado** (tarea programada), **mantenimiento** (verificación, reparación, optimización, análisis), **cuotas de tamaño** por base (privilegios retirados y luego restablecidos, alerta).
- **Elección de la versión del SGBD** (repositorios oficiales de MariaDB y PostgreSQL, cambio de versión mayor con **copia de seguridad previa**, sin posibilidad de volver a una versión anterior); MySQL 8.4 / 9.x (repositorio de Oracle) y Percona: un solo motor de la familia MySQL a la vez.
- **Servidores adicionales** (Docker), **Redis / Memcached por cuenta** (instancia aislada, socket Unix, `maxmemory` del plan, rebanada cgroup de la cuenta).
- **Replicación (Pro)**: MariaDB / MySQL (GTID) y PostgreSQL (streaming), asistente de comandos **y** replicación ejecutada por el panel, promoción manual o **conmutación automática** con reescritura del host de las bases de datos.
- **Contraseñas de las bases de datos cifradas en reposo** (Fernet, clave del panel respaldada), listas sin contraseña, **revelación explícita y registrada**.

> **Real / límites**: SQLite: real. **MariaDB**: una instancia real sirve para las pruebas de preproducción y del Diagnóstico, pero la capa de administración SQL (usuarios, privilegios, cuotas) se prueba sobre todo con un **ejecutor SQL simulado**; **PostgreSQL: simulado**; MongoDB (módulo `pymongo` opcional): probado con un cliente falso y, cuando la imagen está presente, un `mongod` 7 real en Docker. MySQL de Oracle y Percona: paquetes y repositorios verificados, funcionamiento bajo el panel probado en instancias privadas (MySQL 8.4 / 9.7 / innovation, Percona 8.0 / 8.4), **instalación con el gestor de paquetes nunca ejecutada**. La replicación **nunca se ha montado entre dos servidores reales**, y la conmutación automática no es un consenso. Las **credenciales root de los motores se guardan en claro en `settings.json`** (permisos 0600); `mongodump` expone la contraseña como argumento de comando.

<a id="section-8"></a>

### 8. Archivos y acceso

- **Gestor de archivos**: subida, **editor CodeMirror** con resaltado de sintaxis, permisos (`chmod`) y propietario (`chown`), archivos zip / tar, **búsqueda** por nombre y en el contenido, **papelera**, **ocupación del disco y de los inodos por carpeta**, arrastrar y soltar, **corrección de los permisos y del propietario en un clic**.
- **Servidor FTP / FTPS integrado** (varias cuentas, directorio restringido, permisos, cuotas, IP autorizadas, registro) o **Pure-FTPd, ProFTPD, vsftpd, solo SFTP** (cuentas del panel sincronizadas, cambio con vuelta atrás).
- **SFTP / SSH enjaulado por usuario** (drop-in de `sshd` validado con `sshd -t` con vuelta atrás, montajes bind), **shell restringido** con jailkit o `rbash`, **claves SSH** (ed25519, ECDSA, RSA ≥ 2048).
- **Terminal web** (bash en Linux, PowerShell en Windows; un cliente permanece bajo el usuario de su cuenta).
- **Cuotas de disco e inodos** por cuenta, **WebDAV** con las cuentas FTP.

> **Real / límites**: FTPS: **handshake real** con certificado validado; terminal: bash real en PTY; jailkit: `jk_init` / `jk_jailuser` reales y shell enjaulado real cuando jailkit está instalado; WebDAV: `wsgidav` real (módulos opcionales `wsgidav` + `a2wsgi`). Motores FTP alternativos: ejecutados de verdad en Ubuntu 24.04, **familia RHEL sin contrastar**. El `sshd` real nunca se reinicia durante las pruebas; `setquota`: véase la sección 1. El terminal de Windows es simplificado sin el módulo `pywinpty`.

<a id="section-9"></a>

### 9. Aplicaciones y despliegue

- **Instalador en un clic**: catálogo de **<!--c:pub-->1119<!--/c--> CMS y aplicaciones** (véase [CMS](#cms)), entre ellos WordPress, Joomla, Drupal, PrestaShop, Nextcloud, Laravel, Symfony, Matomo, Dolibarr, Moodle, phpBB, MediaWiki, Ghost.
- **WP Toolkit**: wp-cli, actualizaciones del núcleo, de los plugins y de los temas, endurecimiento, clonación, **detección de instalaciones vulnerables** (feed de Wordfence Intelligence), alerta crítica.
- **Despliegue Git**: clonación y actualización (HTTPS con token o SSH con clave de despliegue por sitio), rama, etiqueta o commit, **webhooks GitHub / GitLab firmados**, **scripts posteriores al despliegue**, actualización programada, **despliegue atómico** (`releases/`, `shared/`, enlace `current`, vuelta atrás).
- **Composer, npm, pip** lanzados desde un sitio (lista blanca `install` / `ci` / `update`, bajo el usuario de la cuenta).
- **Docker**: contenedores, imágenes, **redes, volúmenes**, espacio en disco y limpieza, `docker run` validado, proyectos **Docker Compose** por cuenta con sitio proxy y rechazo de los YAML peligrosos (privilegiado, socket, montajes sensibles).
- **Asistentes** «sitio web», «instalación de aplicación», «despliegue Git», «PHP» (véase la [sección 19](#section-19)).

> **Real / límites**: Git: `git` real sobre un repositorio local (clonación, actualización, webhook firmado, despliegue atómico en un sistema de archivos real); **GitHub y GitLab reales nunca contactados**. `npm` y `pip` reales bajo el usuario del sitio; Composer: no ejecutado (sin phar en el entorno de pruebas). Docker: contenedores, imágenes, redes y volúmenes probados con un ejecutor simulado y, cuando un demonio responde, un ciclo Docker real. **Instalaciones de CMS: descargas simuladas**, salvo WordPress (instalación real con wp-cli, Nginx, PHP-FPM y MariaDB) y Matomo (asistente «aplicación»); las demás aplicaciones del catálogo no se han instalado de verdad.

<a id="section-10"></a>

### 10. Tareas programadas

- **Editor visual** campo por campo y **sintaxis cron en bruto** sincronizados, vista previa de las 5 próximas ejecuciones, atajos (`@daily`…), tipos: visitar una dirección, ejecutar un comando, hacer copia de seguridad de un sitio o de una base de datos.
- **Ejecución bajo el usuario de la cuenta o del sitio, nunca como root** para un cliente: el comando se **rechaza** en lugar de ejecutarse como root; `root` está reservado al administrador, con confirmación y rastro en el registro de auditoría; límites cgroup de la cuenta aplicados.
- **Planificador** a elegir: interno (APScheduler, por defecto), **temporizadores systemd** (`OnCalendar`, `Persistent=true`) o `/etc/cron.d`, con vuelta atrás reversible.
- **Notificación por correo electrónico** (nunca / error / siempre), **historial de ejecución** (estado, duración, código, inicio de la salida), **frecuencia mínima impuesta por el plan**, ejecución inmediata, **asistente** con prueba en seco.

> **Real / límites**: la comparación con el `systemd-analyze calendar` real (18 expresiones) y `systemd-analyze verify` son reales; **un temporizador systemd nunca se ha disparado de verdad**. Con el planificador interno, **las tareas no se ejecutan cuando el panel está detenido** (recuperación de menos de 5 minutos al reiniciar); no hay importación de un crontab existente. En Windows, las tareas de los clientes se rechazan.

<a id="section-11"></a>

### 11. Copias de seguridad y restauración

- **Granularidad**: sitio, base de datos, carpeta o archivo, buzón de correo, dominio de correo, cuenta, **servidor completo**; copia a demanda y **programaciones** con retención **GFS** (diaria, semanal, mensual).
- **Motor nativo (zip), incluido en todas las ediciones**: archivos con suma SHA-256 y control CRC, **cifrado AES-256-GCM** opcional (frase de contraseña, por defecto, por destino, por programación o por copia), **copias incrementales** (una completa y después incrementales, restauración del estado de cada copia, retención que preserva las cadenas). Destino: carpeta local.
- **Destinos remotos (Pro)**: **rsync** (carpeta o SSH, enlaces duros `--link-dest` o archivos cifrables), **Borg** (cifrado, deduplicado, local o SSH), **restic** (cifrado, deduplicado: S3 y compatibles, SFTP, Backblaze B2, y mediante rclone FTP / Google Drive / OneDrive / Dropbox / WebDAV). Secretos cifrados en la base de datos, nunca devueltos por la API.
- **Perfil «Servidor completo (configuración incluida)»**: vhosts generados, pools PHP-FPM, certificados y claves, DKIM, correo, DNS, FTP, crontabs, reglas de cortafuegos y datos del panel; **archivo cifrado obligatorio**, **restauración guiada** en un servidor nuevo (simulación, archivos sustituidos conservados como `.pre-restore-…`, servicios recargados). **No** incluye **ni el sistema, ni los paquetes, ni los propietarios de los archivos**.
- **Restauración granular** (explorar el archivo, elegir archivos, en su sitio o en una carpeta) y **en autoservicio por el cliente**, con ámbito controlado; **copias de seguridad de seguridad automáticas** antes de una operación de riesgo (restauración, eliminación, instalación, actualización de un SGBD).
- **Un volcado de base de datos fallido no se ignora**: copia «parcial» señalada (insignia, alerta) o rechazada en **modo estricto**; **verificación de integridad** (SHA-256, CRC, `restic check`), **prueba de restauración** (volcados reimportados en una base de datos temporal, muestra de archivos controlada por suma) e **informe semanal** (desactivados por defecto), **alertas de fallo**.
- **Instantáneas** Btrfs, ZFS o LVM opcionales para congelar la lectura durante una copia.

> **Real / límites**: archivos nativos, cifrado, cadenas incrementales, perfil de servidor completo: ejecutados de verdad; **rsync** (carpeta local y SSH mediante un `sshd` efímero) y **Borg 1.2.8** (local y SSH): reales, **nunca hacia un servidor remoto real**; Borg 2.x sin probar. **restic, S3, Backblaze B2 y rclone: comandos generados y verificados con un ejecutor simulado, nunca ejecutados contra un repositorio o servicio real.** Snapshots ZFS / LVM / Btrfs y prueba de restauración MySQL / PostgreSQL: ejecutor o SGBD simulado; `zfs send` no está implementado. El **nombre del archivo cifrado está en claro** (destino y fecha); rsync «tree» deposita archivos **en claro**; una frase de contraseña perdida deja los archivos ilegibles. El servidor completo no vuelve a aplicar automáticamente el cortafuegos. Las copias remotas, restic, Borg y rsync requieren la edición **Pro**; no confundir con la sincronización rsync / lsyncd de la alta disponibilidad, que no es un destino de copia de seguridad.

<a id="section-12"></a>

### 12. Seguridad del servidor y aislamiento

- **Cortafuegos** nftables, firewalld, UFW, CSF o iptables (detección automática) **gestionado por ToutPanel o externo** (grupo de seguridad de la nube, cortafuegos del proveedor: el panel no toca entonces ninguna regla y enumera los **puertos que hay que abrir en el proveedor**); reglas, listas de IP, servicios predefinidos, puertos en escucha y exposición, **protección básica anti-DDoS** (SYN por IP, límite de conexiones, detección de escaneos), **salvaguarda de 60 s**: sin confirmación, el propio servidor anula el cambio.
- **Fail2ban**: jails SSH, Postfix, Dovecot, FTP, panel y WordPress (`wp-login.php`, `xmlrpc.php`), bloqueos listados, añadidos, retirados, prueba de filtro.
- **WAF integrado** (inyecciones SQL, XSS, RCE, salto de directorios, escáneres, bots, tasa de peticiones, bloqueo automático; bloqueo por país **Pro**) y **ModSecurity + OWASP CRS** por sitio, reglas desactivables por sitio (**Pro**); **ToutWAF**, el WAF / reverse proxy del editor, motor recomendado (**Pro**), local o **remoto** en otro servidor; **BunkerWeb** y **SafeLine** (Docker) siguen disponibles.
- **Antimalware**: ClamAV, Linux Malware Detect, YARA, y **ImunifyAV / Imunify360 si ya está instalado** (el panel nunca lo instala); cuarentena, restauración, análisis programado (Pro). **Detección de rootkits** (rkhunter, chkrootkit), **integridad** de los archivos del sistema (debsums, `rpm -Va`, AIDE) y de los archivos del panel.
- **Análisis de vulnerabilidades**: WordPress (feed de Wordfence) y, **más allá de WordPress**, base de datos **OSV** (Joomla, Drupal, PrestaShop, OpenCart, Laravel, Symfony, TYPO3, Craft CMS, Pimcore, Silverstripe, Grav, Matomo, Django, Flask, Ghost, Strapi…) más `composer audit`, `npm audit` y `pip-audit` bajo el usuario de la cuenta.
- **Aislamiento de cuentas**: un **usuario del sistema por cuenta**, pool PHP-FPM por sitio, **servicio PHP-FPM por cuenta en su rebanada cgroup** (opción `per-account`, **desactivada por defecto**), **endurecimiento systemd** (`PrivateTmp`, `ProtectSystem`, `NoNewPrivileges`, filtro de llamadas al sistema…), **jaula del sistema de archivos por cuenta** (bind mounts de solo lectura, `/etc` mínimo, `/tmp`, `/proc` y `/run` privados, bubblewrap para el shell, el terminal, las tareas y los despliegues; opción, desactivada por defecto). **Es un equivalente parcial de CageFS**: el kernel y la red siguen compartidos (véanse las limitaciones).
- **AppArmor** (perfiles locales Nginx, PHP-FPM, BIND) y **SELinux** (contextos y booleanos declarados automáticamente en la familia Red Hat; **validado en Enforcing en AlmaLinux 9.8 y 10.2**, véase más abajo); **bloqueo GeoIP** de los visitantes (Nginx, **Pro**); **actualizaciones de seguridad automáticas** (`unattended-upgrades`, `dnf-automatic`) y alerta de actualizaciones pendientes.
- **Laboratorio AlmaLinux (SELinux Enforcing)**: AlmaLinux 9.8 y 10.2 con SELinux Enforcing validados en un laboratorio QEMU real (4 de octubre de 2026: 69/69 y 68/68 comprobaciones, 0 denegaciones AVC, reinicio incluido; sin KVM, un solo nodo, recorrido limitado a Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld); Rocky Linux, RHEL, Fedora sin ejecutar; Apache, OpenLiteSpeed, Exim, ProFTPD, vsftpd, PostgreSQL, multiservidor, ToutWAF, Docker y el aislamiento PHP-FPM por cuenta con SELinux no cubiertos. El laboratorio encontró, y se hicieron corregir, **13 defectos propios de la familia RHEL**, entre ellos: el contexto del archivo DH de Nginx (Nginx dejaba de recargarse en cuanto se instalaba un certificado); `/var/vmail`, creado tras la declaración del contexto sin `restorecon` (Dovecot no podía escribir, correo en cola); los registros del panel ilegibles para fail2ban (el servicio dejaba de arrancar tras un reinicio de la máquina); `semanage` que rechazaba `/run/toutpanel-fpm` (equivalencia `/run` = `/var/run`); una declaración de los contextos por patrón en lugar de **una única transacción `semanage import`** (cinco minutos en emulación); Dovecot y OpenDKIM no activados al arrancar; rspamd ausente de AlmaLinux y de EPEL (repositorio `rspamd.com` añadido); Postfix sin Berkeley DB en AlmaLinux 10 (tablas `lmdb` en lugar de `hash`); `firewalld` ausente de las imágenes cloud (instalado con `--firewall on`). Detalle: sección SELinux de la página [Instalación en Linux](https://toutpanel.com/docs/installation/linux/#selinux-alma-rocky-rhel-fedora) de la documentación.
- **Registro de auditoría sellado** (HMAC encadenado, anclajes diarios, exportación firmada) de todas las acciones: quién, qué, cuándo, desde qué dirección IP; tarjeta «Recomendaciones» en la página Seguridad.

> **Real / límites**: reglas y script anti-DDoS validados con `nft -c`, cortafuegos probado con nftables e iptables reales en un **espacio de nombres de red privado**; `apparmor_parser` real; **jaula** probada con procesos reales bajo usuarios del sistema creados para la prueba, un PHP-FPM real y una unidad generada arrancada por un **systemd real** (en un espacio de nombres); `disable_functions` / `open_basedir` verificados con un PHP-FPM real; WAF: prueba de configuración real (`nginx -t`, petición normal 200, cuatro ataques falsos bloqueados con 403). **Simulados**: Fail2ban, firewalld, CSF, ClamAV, rkhunter, actualizaciones automáticas, ImunifyAV (CLI simulada), comandos SELinux de las pruebas unitarias (ejecutor simulado; solo se ejecutan de verdad en el laboratorio AlmaLinux descrito arriba). **Sin probar**: **SELinux en modo enforcing con la jaula y el aislamiento PHP-FPM por cuenta**, Rocky Linux, RHEL y Fedora, **cgroups v2 reales con límites aplicados**, un servidor completo bajo un systemd real, ToutWAF (consola, remoto), BunkerWeb y SafeLine. **Límites del aislamiento**: kernel compartido (un fallo del kernel lo salta todo), red no filtrada por cuenta, `open_basedir` no restringe los comandos lanzados por PHP, bases de datos accesibles con las credenciales del sitio; sin servicio por cuenta ni jaula en Windows y OpenLiteSpeed. El **WAF integrado no analiza el cuerpo de las peticiones POST**; el bloqueo GeoIP exige el módulo `geoip2` y una base de datos MaxMind, y solo actúa a nivel HTTP. ModSecurity no se aplica en OpenLiteSpeed. Los análisis OSV dependen del acceso a `api.osv.dev` (desactivable).

<a id="section-13"></a>

### 13. Monitorización y alertas

- **Panel de control personalizable**: **23 widgets** (CPU, RAM, discos, E/S, carga, red, servicios, cuotas, nota, copias de seguridad, tickets…), disposición guardada por usuario; **monitorización histórica** del servidor (muestra cada 60 s, 7 días) y **por cuenta** (CPU, memoria, procesos), **historial por nodo** del parque, procesos consumidores agrupados por cuenta.
- **Estado de los servicios** con **reinicio automático** en caso de caída (salvaguarda antibucle, paradas voluntarias respetadas), arranque al iniciar el sistema.
- **Uptime**: sondas HTTP(S) con código esperado y **palabra clave**, estadísticas 24 h / 30 d, incidentes, alerta y luego restablecimiento; 3 sondas en la edición Personal.
- **Alertas**: disco lleno, cuota alcanzada, servicio detenido, certificado a punto de caducar, **IP en lista negra**, copia de seguridad fallida, despliegue fallido, inicio de sesión inusual, conmutación de alta disponibilidad, envíos PHP bloqueados…; **canales**: correo electrónico, **SMS** (Twilio, OVHcloud, Brevo), **Telegram** (Bot API oficial o autoalojada), webhooks **Slack, Discord, Microsoft Teams** o JSON genérico con filtro de eventos; copia de las alertas al titular de la cuenta.
- **Analytics**: estadísticas de visitas de los sitios (visitantes en línea, origen, audiencia, mapa mundial, páginas, eventos, objetivos, embudos, informes técnicos), sin cookies por defecto y sin conservar la dirección IP; fuentes: registros de acceso y rastreador JavaScript; geolocalización DB-IP; exportaciones, informes por correo electrónico, alertas, uso compartido (**nuevo en 0.5**, véase [Novedades de la 0.5](#novedades-de-la-05)).
- **Visor de registros** (panel, sitios, servidores web, MySQL, sistema, correo, Let's Encrypt, `journalctl -u`), seguimiento en directo y búsqueda.
- **Exportación Prometheus** `/metrics` (**Pro**), **panel de Grafana** y **plantilla de Zabbix** (6.0 y 7.0, YAML o JSON) descargables, archivo `UserParameter`.

> **Real / límites**: el envío de correo electrónico (SMTP, STARTTLS, autenticación) se prueba contra un **servidor SMTP local real**; Telegram, Slack, Discord, SMS: **endpoint HTTP simulado**, ningún mensaje real enviado. La **plantilla de Zabbix no se ha importado en un Zabbix real**; el panel de Grafana no se ha importado en un Grafana real. Las alertas solo salen si hay al menos un canal configurado. Uptime: solo HTTP (sin sonda TCP ni ping). La lista de servicios vigilados es fija.

<a id="section-14"></a>

### 14. Administración del servidor

- **Servicios**: iniciar, detener, reiniciar, recargar, activar al arrancar; **actualizaciones del sistema** (apt, dnf / yum, pacman, apk, zypper: seguridad, automáticas, reinicio requerido, historial); **actualización del panel** por canal estable / dev / personalizado con copia de seguridad previa, comprobación de salud y **vuelta atrás automática**.
- **Direcciones IP**: inventario IPv4 / IPv6, IP adicionales persistentes (netplan, NetworkManager, ifupdown), IP dedicadas por sitio o por cuenta, IP compartidas; **nombre de host, NTP, zona horaria, swap**.
- **Elección y cambio de componentes**: servidor web (Nginx, Apache, ambos, Caddy, OpenLiteSpeed, LiteSpeed Enterprise), versión de PHP, versión del SGBD, motores DNS, de correo y FTP, aceleradores: todos con vuelta atrás.
- **Cola de tareas** del panel (prioridad, concurrencia, cancelación, reintento, purga), **autorreparación** (vhosts y pools PHP-FPM no válidos, sockets ausentes, servicios detenidos, certificados caducados, raíces propiedad de root; salvaguarda de 3 intentos por hora), **Diagnóstico** (véase la [sección 19](#section-19)).
- **Multiservidor (Pro)**: un **panel maestro** gestiona **nodos** web, de correo, DNS y de bases de datos independientes (alta mediante token, certificado fijado, cuentas espejo, recursos enrutados por rol, operaciones retransmitidas).

> **Real / límites**: el cambio Nginx / Apache / «ambos» arranca y detiene realmente los servicios en el orden que libera los puertos, pero solo se prueba con un ejecutor simulado y la sintaxis real de los vhosts; las actualizaciones del sistema y del panel se prueban con `apt` en lectura, git / pip simulados, **ninguna actualización real desde el repositorio público**; los comandos de red (`ip addr add`) no se han ejecutado. El multiservidor se prueba con **nodos simulados en el mismo proceso**, **nunca entre dos máquinas reales**. El reintento de una tarea solo existe en memoria (se pierde al reiniciar el panel). La autorreparación no cubre las configuraciones de correo, DNS ni bases de datos.

<a id="section-15"></a>

### 15. Alta disponibilidad y escalabilidad *(Pro)*

> **Beta**: la alta disponibilidad y el multiservidor solo se han probado en un simulador (nodos, VRRP, NFS, GlusterFS y replicación simulados); no se ha probado ninguna conmutación entre dos máquinas reales. No constituye una garantía de disponibilidad en producción.

- **Reparto de carga** entre nodos web: grupos web (sitio creado en cada miembro, frontal como sitio proxy, pesos, reserva, comprobación de salud y alerta).
- **IP flotante keepalived / VRRP**: instancias, prioridades, `track_script`, dirección virtual, seguimiento del portador y alerta de conmutación.
- **Almacenamiento compartido**: exportación **NFS** creada por el panel, asistente de cliente NFS / **GlusterFS** (volumen replicado, confirmación obligatoria), **CephFS** (solo montaje); **sincronización de archivos** rsync periódica o lsyncd en tiempo real.
- **Replicación de bases de datos** MariaDB / PostgreSQL con conmutación automática; **DNS secundarios** y **MX secundario** automáticos; **correo replicado** (replicación Dovecot).
- **Migración de cuentas en caliente** entre servidores (TTL reducido, copia, mantenimiento, resincronización, cambio de DNS, relé del sitio antiguo).

> **Real / límites**: solo `keepalived -t`, `exportfs`, `doveconf -n`, `nginx -t` y `apache2 -t` se ejecutan de verdad; **nodos, NFS, GlusterFS, VRRP, replicación Dovecot, replicación de bases de datos: simulados, nunca probados entre dos máquinas reales**. El grupo web tiene un **único frontal** (sin keepalived, punto único de fallo); el panel maestro sigue siendo **único**; el panel gestiona el **montaje** de Ceph pero no crea ningún clúster Ceph; la conmutación automática de las bases de datos no es un consenso (prefiera Patroni o MaxScale para requisitos exigentes); la migración en caliente copia mediante archivos (sin rsync diferencial) y solo abarca sitios, bases de datos y zonas.

<a id="section-16"></a>

### 16. Migración *(importación: Pro; exportación libre)*

- **Importadores**: **cPanel**, **Plesk**, **DirectAdmin**, **ISPConfig** (volcado SQL `dbispconfig`, archivo o **conexión SSH directa**, vista previa con tamaños, filtro por cliente), **alojamiento compartido** (FTP / FTPS / SFTP y `mysqldump` remoto), **buzones IMAP** (imapsync o alternativa integrada); inspección previa, informe JSON y **CSV** con errores e incompatibilidades, extracción segura de los archivos (anti zip-slip, bombas de descompresión).
- **Transferencia de cuenta entre servidores del mismo panel**: sitios, bases de datos, zonas DNS, **dominios de correo** (buzones, claves DKIM, mensajes), cuentas FTP, tareas programadas, certificados, ajustes de los sitios, plan y límites; tamaño estimado, **simulación en seco**, **reanudación** tras un fallo, **verificación de integridad SHA-256**, opción de actualización de los registros DNS.

> **Real / límites**: ISPConfig: probado con un volcado realista y con un `sshd` local real; **cPanel, Plesk y DirectAdmin: probados con archivos fabricados** de estructura completa, **no con copias de seguridad reales**; alojamiento compartido e IMAP: **simulados**; transferencia entre servidores: **nunca probada en dos servidores físicos**. Los mensajes pasan por un archivo HTTPS (sin rsync / SSH entre nodos), las contraseñas FTP importadas se regeneran y los cron importados se desactivan, las extensiones PHP y las aplicaciones «one-click» no se recuperan, fetchmail no se migra, las bases de datos PostgreSQL en formato `pg_dump -Ft` de cPanel se recuperan a mano. Los certificados Let's Encrypt se copian como certificados manuales: vuelva a emitirlos tras el cambio de DNS.

<a id="section-17"></a>

### 17. API y automatización

- **API REST** que cubre la interfaz (1269 operaciones OpenAPI medidas en esta versión): **toda la interfaz se apoya en ella**; **tokens con alcance** (scopes) y **restricción por dirección IP**; documentación **OpenAPI / Swagger** (`/api/docs`, `/api/redoc`, reservada al administrador).
- **CLI de administración** `toutpanel`: ciclo de vida del panel (puerto, entrada, contraseña, actualización, licencia, nodo) y comandos de negocio automatizables con `--json` (`site`, `account`, `db`, `mail`, `dns`, `backup`, `cron`, `ftp`, `task`, `stack`, `firewall`, `waf`, `runtimes`, `diag`, `isolation`, `caddy`, `litespeed`…). La CLI no cubre todo lo que hace la API.
- **Webhooks salientes firmados** (HMAC, reintentos, cuotas) y **eventos** (creación o eliminación de cuenta, de sitio, de dominio, de base de datos, de zona, factura…); **scripts previos / posteriores a la acción** (un script previo que falla bloquea la acción).
- **Ansible, Terraform, OpenTofu, Pulumi, Helm**: módulos de infraestructura del **Marketplace** (*beta*: probados contra un panel de demostración real, no contra una infraestructura de producción); sin proveedor Terraform dedicado (se usa el proveedor genérico REST o `http`).

> **Real / límites**: algunas rutas no aceptan en la modificación los campos de creación. La referencia de la API está en francés.

<a id="section-18"></a>

### 18. Comercial, facturación y reventa *(Pro)*

> **Beta**: pagos Stripe y PayPal (nunca probados contra los servicios reales, ningún pago real) y módulos WHMCS, Blesta y HostBill (simulador o clases falsas, nunca en el software real). La facturación nativa (facturas, IVA, recordatorios) está probada.

- **Facturación nativa**: planes, facturas (IVA, prorrata, numeración, recordatorios, PDF), pagos **Stripe, PayPal, transferencia**, impagos y **suspensión automática**, **informes de uso** y facturación por consumo (CSV, líneas de exceso en la factura).
- **Aprovisionamiento automático al realizar el pedido** (`POST /api/billing/provision` y webhook de pedido firmado): cuenta, sitio, zona DNS, dominio de correo y base de datos en una sola operación; inicio de sesión directo (SSO) desde el área de cliente.
- **Integraciones**: módulos WHMCS, Blesta, HostBill, FOSSBilling, WooCommerce, PrestaShop, Easy Digital Downloads… del **Marketplace** (véase más abajo).
- **Marca blanca** de los revendedores: nombre, logotipo (por dirección o letra, **sin subida de archivos**), colores, pie de página, soporte, **dominio personalizado del panel** con Let's Encrypt; **correos transaccionales** personalizables (plantillas globales del administrador); **tickets de soporte** (archivos adjuntos, notas internas, SLA, ámbito de revendedor); **anuncios** dirigidos por rol, plan o cuenta.

> **Real / límites**: la facturación nativa está probada (prorrata, IVA, numeración, recordatorios, documentos). **Stripe y PayPal se han probado con transportes simulados, nunca contra los servicios reales**. **WHMCS: módulo probado contra un simulador de WHMCS escrito a partir de su documentación, nunca en un WHMCS real**; **Blesta y HostBill: módulos probados solo con clases falsas (beta), nunca en los productos reales**; ClientExec: solo estructural. **FOSSBilling, WooCommerce, PrestaShop 8.1.7 y Easy Digital Downloads 3.7.1: módulos instalados y ejecutados en la plataforma real.** Las **200 pasarelas de pago del Marketplace están «generadas»** a partir de la documentación pública de cada proveedor: **nunca probadas contra los servicios reales**. La emisión del certificado de un dominio personalizado no se ejercita en las pruebas; las plantillas de correo no son personalizables por revendedor.

<a id="section-19"></a>

### 19. Experiencia de usuario

- **Interfaz responsive** utilizable en móvil (menú plegable, objetivos táctiles); **modo oscuro** (claro, oscuro o del sistema); **13 temas** y color de acento libre ([Temas](#temas)).
- **Multilingüe**: **interfaz en 10 idiomas** (français, English, español, Deutsch, italiano, português, Nederlands, русский, 中文, العربية con escritura de derecha a izquierda; 8 039 textos de interfaz); **mensajes devueltos por el servidor traducidos** a los 10 idiomas (5 649 plantillas de mensajes, traducidas al 100 % en los otros 9 idiomas según la herramienta de control) así como el **catálogo del Diagnóstico**; instaladores en 10 idiomas; **documentación** traducida al 78 % de las páginas (75 de 96) en cada uno de los 9 idiomas distintos del francés, inglés incluido.
- **Búsqueda global** `Ctrl+K` (sitios, dominios, zonas, dominios de correo, buzones, alias, bases de datos, FTP, cuentas, tareas, copias de seguridad, aplicaciones) filtrada por sus permisos; **ayuda contextual** en cada página.
- **16 asistentes de configuración** paso a paso, para no expertos: sitio web (dominio + SSL + DNS + base de datos + FTP + copia de seguridad en un solo paso), base de datos, cuenta FTP, usuario / cliente, mensajería, copia de seguridad automática, tarea programada, despliegue Git, instalación de aplicación, PHP, endurecimiento de la seguridad, alertas, protección (WAF), HTTPS, zona DNS, cortafuegos. Cada uno explica, valida en directo, muestra **«Esto es lo que se va a hacer»**, aplica con **vuelta atrás** en caso de fallo, después **prueba de verdad** (conexión, entrega de un mensaje, certificado, ataques falsos…) y propone una corrección automática.
- **Diagnóstico** (Sistema › Diagnóstico): **844 comprobaciones** en **15 categorías** (red, DNS, web, sistema, panel, correo, copias de seguridad, bases de datos, seguridad, FTP / SFTP, Docker, tareas programadas, aplicaciones, rendimiento, servicios de terceros), **90 correcciones automáticas** con vista previa y confirmación, **7 perfiles** («Mi sitio no se muestra», «Mis correos no llegan», «El servidor va lento»…), historial con comparación, exportaciones JSON / CSV / Markdown / HTML; **programación con alerta: Pro**.
- **Herramientas**: verificación DNS, prueba HTTP y cabeceras, certificado SSL, ping, traceroute, prueba de puerto, prueba SMTP, WHOIS.
- **Accesibilidad**: teclado completo, enlace de salto al contenido, modales con trampa de foco, roles ARIA, anuncios para lectores de pantalla, alto contraste, `prefers-reduced-motion`. La interfaz **aspira** al nivel AA de las WCAG 2.1.

> **Real / límites**: **la conformidad WCAG AA no está demostrada**: no se ha realizado ninguna auditoría completa (axe, Lighthouse, lector de pantalla); las pruebas verifican la presencia de los atributos en el código fuente y el contraste de las insignias. Los asistentes se prueban con servicios reales cuando es posible (Postfix / Dovecot reales en pila privada, `named-checkzone` y `dig` reales, nftables real en un espacio de nombres privado, petición normal real y ataques falsos contra un WAF, `git` real sobre repositorio local); **simulados**: Fail2ban y cortafuegos reales, actualizaciones automáticas, instalación de extensiones PHP mediante `apt`, GitHub, certificado Let's Encrypt (CA de prueba local); SFTP / S3 de un asistente de copia de seguridad no probados de principio a fin. El botón «Asistente» no aparece en la cabecera de la página Sitios (que tiene su propio asistente de creación) ni en la de la Store; los asistentes de alertas, de seguridad, de WAF y de cortafuegos están reservados al administrador; la prueba SMTP, el ping y el traceroute del Diagnóstico se ejercitan poco en las pruebas; algunos mensajes compuestos dinámicamente siguen en francés; una parte del Diagnóstico se prueba con fail2ban, cortafuegos, `apt`, PostgreSQL, MongoDB y systemd simulados.

<a id="section-20"></a>

### 20. Cumplimiento y gobernanza

- **RGPD**: **exportación de los datos de un cliente** (ficha, sitios, volcados de bases de datos, Maildir, zonas DNS) en un archivo, **eliminación completa** (purga y anonimización de las facturas, registros de auditoría y de inicios de sesión), solicitud de eliminación por parte del cliente, **registro de actividades de tratamiento** (JSON o Markdown).
- **Retención y rotación de los registros** configurables (auditoría, inicios de sesión, tareas, uptime, monitorización, antimalware, webhooks, exportaciones, registros de los sitios, registro del panel).
- **Registro de auditoría sellado** (HMAC encadenado) exportable y verificable, con **anclaje externo** diario (archivo append-only, syslog, webhook: **Pro**); **trazabilidad de los accesos del proveedor de alojamiento** a los datos de los clientes (lecturas sensibles registradas, correo electrónico al cliente).
- **Política de contraseñas y de 2FA imponible**: reglas de complejidad, historial, caducidad; 2FA obligatorio por rol o por plan.

> **Real / límites**: la retención por defecto es de **90 días** para la auditoría y el registro de inicios de sesión: auméntela usted mismo si debe conservar 12 meses; solo cubre los registros del panel (no los registros del sistema FTP / SSH / correo fuera del logrotate de los sitios). **«Alojamiento de datos localizado»: ninguna función técnica**: el campo «región de los datos» es un texto informativo que se recoge en el registro; el panel es autoalojado, por lo que sus datos permanecen en su servidor, pero nada restringe, por ejemplo, la región de un destino de copia de seguridad remoto. «**A prueba de manipulación**» solo es cierto con un anclaje externo: un administrador de sistema local podría reescribir la cadena y los anclajes locales. No existe un ajuste «2FA obligatorio para todos» en un clic (marque los roles afectados).

---

### Más allá de las 20 secciones

#### Pila de software, instalador y asistente de configuración

- **Compositor de pila**: perfiles de partida (un solo sitio, varios sitios, proveedor de alojamiento, alto rendimiento, aplicación, solo correo, solo DNS, nodo, LAMP…) adaptados a la memoria detectada, elección del servidor web, de PHP, de las bases de datos, del FTP, del correo, del DNS, de la seguridad, de los runtimes y de las herramientas; **esquema de arquitectura** actualizado con cada elección (exportación SVG / PNG), memoria y disco estimados, ajustes automáticos proporcionales a la RAM.
- **Los mismos motores, tres puertas de entrada**: el **asistente de configuración** (9 pasos), la página **Ajustes › Pila de software** (estado real, adición, cambio de versión) y `toutpanel stack` (el instalador ya no instala ninguna pila). Instalación **reanudable e idempotente**: un paso fallido nunca se cuenta como correcto; los componentes «próximamente» son visibles pero se rechazan, sin simulación.
- **Aceleradores** (página dedicada): OPcache, JIT, APCu, Redis / Valkey, Memcached, caché FastCGI, Brotli; **Varnish**, **Zstandard**, **HTTP/3** con estado real, memoria, ajustes, «Vaciar la caché» y límites visibles.
- **Compatibilidad de las distribuciones** con niveles de soporte (`toutpanel compat`); **instalador multilingüe** `install.sh` / `install.ps1`.

#### CMS

- **Página CMS**: catálogo de **<!--c:pub-->1119<!--/c--> CMS y aplicaciones web**, de los cuales **<!--c:pub_verified-->1119<!--/c--> verificados** (fuente de las versiones consultada, URL de descarga comprobada): **<!--c:pub_free-->1118<!--/c--> gratuitos** y **<!--c:pub_paid-->1<!--/c--> comerciales**; búsqueda, filtros por categoría, tipo (PHP, Node.js, Python, Go, Java, .NET, estático) y distribución, insignia «listo» o «faltan requisitos previos».
- **Elección de la versión**: última estable por defecto, todas las versiones publicadas (versiones preliminares opcionales); ficha con requisitos previos verificados, sitio existente o nuevo, subcarpeta, base de datos creada automáticamente, cuenta de administrador e idioma, seguimiento en directo.
- **Instalaciones centralizadas**: detección en todos los sitios (incluso fuera del panel), versión instalada y última versión, banner de actualizaciones; **copia de seguridad**, **actualización** con copia previa y vuelta atrás, **Actualizar todo**, **clonación**, reinstalación, eliminación, registro, actualizaciones menores automáticas por instalación.
- **Software comercial**: ficha con editor, precio orientativo y enlace de compra; instalación a partir del **paquete suministrado por el editor** (subida, ruta o URL privada) y de su clave de licencia.
- **Búsqueda local de versiones**: el propio panel consulta las fuentes oficiales (wordpress.org, GitHub, Packagist, npm, PyPI, sitios de los editores), caché de 6 h, **dos veces al día** (05:23 y 17:23, ajustables); alerta mediante los canales de notificación.

#### WAF, Store, Marketplace y personalización

- **WAF**: véase la [sección 12](#section-12). Motor **ToutWAF** instalable desde el panel mediante el instalador oficial (canal estable o dev, consola en `:9443`, sincronización de los sitios, actualización con vuelta atrás) (`toutpanel waf install toutwaf` o el asistente de configuración; el instalador ya no lo instala en el servidor); **ToutWAF remoto**: el panel se conecta a un ToutWAF de otro servidor (sitios declarados mediante la API REST, certificado de la consola fijado por huella, token cifrado, 80 / 443 restringidos únicamente a ToutWAF).
- **Store** conectada al catálogo de toutpanel.com: aplicaciones, software de servidor (apt, dnf, pacman, apk, zypper, winget), **módulos** (manifiesto validado, SHA-256 obligatorio, carga en caliente), temas; subida de un zip local, modo sin conexión.
- **Marketplace de integraciones**: **2391 módulos** (800 módulos originales y 1591 conectores de API generados a partir de especificaciones oficiales) repartidos en familias (pasarelas de pago, CI/CD, supervisión, plantillas Docker Compose, temas, notificaciones, copia de seguridad, infraestructura como código, SSO, automatización, DNS / CDN, extensiones de CMS, facturación / aprovisionamiento, registradores, clientes de API…). **Madurez y nivel de validación visibles en cada ficha**: **1770 «Estable»**, de ellos **63 «real»** (temas ejecutados en un panel ToutPanel real), **96 «oficial»** (ejecutados contra el software, la imagen o el emulador oficial del proveedor, por ejemplo Grafana, Keycloak, WordPress o `stripe-mock`) y **1611 «contrato»** (ejecutados contra un servidor falso generado desde la especificación OpenAPI oficial del proveedor, **sin cuenta real**); **621** no están promovidos (beta, o generados a partir de la documentación pública del proveedor y **nunca probados con el servicio real**). Cifras del 1 de noviembre de 2026 (`scripts/lab/reports/stabilite-marketplace-2026-11-01.md`).
- **Personalización**: 13 temas, color de acento libre, densidad, logotipo, CSS, enlaces del menú, plantillas Jinja de los vhosts y de los correos, tema exportable.

## Estado de las pruebas a 14 de noviembre de 2026

Esta sección resume, a partir de los informes reproducibles de `scripts/lab/reports/` y de las pruebas de `tests/`, lo que se **ejecutó de verdad** y lo que no. **Prevalece** sobre las tablas más antiguas que figuran más abajo («Qué se ha probado de verdad, simulado o sin probar», «Límites conocidos»), varias de cuyas líneas datan de octubre y no todas están al día. «Probado» significa: ejecutado con el software real o con el servidor de pruebas oficial del servicio; «emulador»: servicio compatible escrito por un tercero; «no probado»: nunca ejecutado. El panel muestra «Validación en curso» para lo que no se ha repetido de extremo a extremo.

| Ámbito | Probado de verdad | Límites, sin probar |
|---|---|---|
| **Linux: instalación** | Recorrido completo (instalador mínimo, panel, stack Nginx + PHP + MariaDB, sitio con base de datos, SSL autofirmado, actualización del sistema, reinicio, desinstalación) en una máquina virtual QEMU con **26 versiones**: Ubuntu 22.04, 24.04, 26.04; Debian 11, 12, 13; AlmaLinux y Rocky Linux 8, 9, 10; CentOS Stream 9, 10; Fedora 43, 44; openSUSE Leap 15.6, 16.0, Tumbleweed; Alpine 3.20 a 3.24; Arch Linux; Amazon Linux 2023 (ToutPanel 0.7.5, del 25 de octubre al 1 de noviembre de 2026) | RHEL no probado directamente (mismos paquetes que AlmaLinux y Rocky); no repetido con la 0.7.11; `aarch64` nunca probado; QEMU sin aceleración por hardware: ninguna medición de rendimiento |
| **Windows** | Windows (pruebas en máquina virtual, versiones exactas en «Sistemas probados»): instalación con `-Stack` (Nginx, PHP 8.5, MariaDB), sitio PHP con base de datos, SSL autofirmado, copia de seguridad y restauración, reinicio, desinstalación, reinstalación y actualización entre versiones | todo sistema que no figure como «validado» en «Sistemas probados» no se ha probado; opciones `-Waf*` sin probar; una parada de Nginx tras un reinicio, vista una vez en Windows Server 2022, no se reprodujo |
| **Servidores web** | Nginx, Apache 2.4 (PHP-FPM, TLS, redirecciones), OpenLiteSpeed, Caddy 2.11, LiteSpeed Enterprise 6.3.7 (prueba oficial de 15 días, con WordPress), Varnish y HTTP/3 con servidores reales en Ubuntu 24.04, Debian 12 y AlmaLinux 9; OpenLiteSpeed 1.9.4: módulo ModSecurity nativo (OWASP CRS 4.30.0) y Adminer / phpMyAdmin por el escuchador local dedicado; HTTP/3: nginx.org 1.31.8 y Caddy 2.11 con un cliente QUIC real (aioquic), y relevamiento de las opciones de compilación del Nginx de seis distribuciones | Licencias LiteSpeed gratuita (Starter) y de pago sin probar; Caddy sin emisión ACME real; Apache + mod_php probado solo en AlmaLinux 10; HTTP/3 de OpenLiteSpeed y LiteSpeed no probado con un cliente QUIC; Apache no tiene ningún módulo HTTP/3 estable |
| **VPN** | WireGuard, OpenVPN, IPsec / IKEv2, L2TP / IPsec y SSTP (SoftEther) en una máquina virtual Debian 12 con núcleo completo, con clientes Linux: túnel, tráfico, par revocado rechazado; kill-switch verificado con WireGuard, OpenVPN e IPsec / IKEv2; AlmaLinux 9 (contenedor): WireGuard, OpenVPN y strongSwan instalados por el panel, OpenVPN con túnel, tráfico, revocación y kill-switch, strongSwan IKEv2 activo; SSTP: `sstp-client` compilado desde la fuente oficial (defecto encontrado y corregido) | Ningún dispositivo real (iOS, Android, Windows, macOS); otras distribuciones sin probar; kill-switch no verificado con L2TP y SSTP; túneles WireGuard, IPsec, L2TP y SSTP imposibles en el núcleo del host de prueba AlmaLinux 9 (ni WireGuard, ni XFRM, ni PPP) |
| **WAF integrado** | Suite oficial OWASP CRS 4.30.0 en un nginx real (y Apache + mod_security2), mitad «de control» de 1 822 ataques que nunca se miró al escribir las reglas: nivel 1, 79,7 % bloqueado (nginx) y 80,6 % (Apache) con 1,7 % de rechazos erróneos sobre 515 peticiones legítimas; nivel 2, 86,1 % y 86,3 % con 4,3 % de rechazos erróneos | Detección SQL (67 % en el nivel 1) muy por debajo de ModSecurity + CRS; sin el conector ModSecurity no se analiza el cuerpo de las peticiones (18,7 % de la suite); peticiones legítimas escritas por nosotros, nunca medidas en un alojador real; OpenLiteSpeed y LiteSpeed sin medir |
| **ToutWAF, BunkerWeb, SafeLine** | ToutWAF 0.3.1 y 0.4.3-dev (instalador público): aplicación creada, política publicada, ataque bloqueado, sitio eliminado; BunkerWeb 1.6.5 y SafeLine 9.4.3 (imágenes oficiales con Docker): sitio sincronizado, ataques bloqueados, petición sana servida. Bloqueo medido en la suite OWASP CRS: ToutWAF 23 %, BunkerWeb 73 % (un cuarto de la suite), SafeLine 11 % (nivel equilibrado) | Estas tasas no son garantías (SafeLine no funciona por firmas); instalación de ToutWAF por el panel en Debian 12: prueba en una máquina virtual con una licencia Pro simulada, no repetida desde entonces |
| **Licencia común ToutPanel + ToutWAF** | Código del sitio de licencias sobre una base desechable y un ToutWAF 0.4.3-dev real: clave gratuita Free+ activada, plan reconocido por los dos productos, una única cuenta de activación | Servidor de licencias de producción, clave real, paquetes de pago: sin probar |
| **Certificados** | Pebble (HTTP-01, DNS-01 con BIND, EAB, renovación, revocación); Let's Encrypt (staging) real hasta la validación (cuenta, pedido, desafío rechazado porque el nombre no es nuestro); ZeroSSL real: credenciales EAB obtenidas sin cuenta, cuenta ACME creada y pedido abierto en ZeroSSL | Ninguna emisión completa ante una autoridad pública (hace falta un nombre público alcanzable); ZeroSSL deja el desafío pendiente sin fin con un nombre inalcanzable: el panel limita ahora la espera a 15 minutos y lo explica; Buypass retirado, el servicio está detenido |
| **DNS** | BIND, PowerDNS y Knot reales; API de PowerDNS contra un PowerDNS real; clúster de 2 a 4 servidores (TSIG, DNSSEC) con demonios reales en espacios de nombres de red, luego en una máquina virtual Debian 12 | Route 53: emulador (moto); Cloudflare y OVH: esquemas oficiales de sus API, ninguna cuenta real; nunca en máquinas físicas distintas |
| **Correo** | Postfix + Dovecot + OpenDKIM, Exim + Dovecot, Rspamd, ClamAV (archivo EICAR), Roundcube, SOGo y Stalwart con envíos reales y lectura IMAP; webmail: actualización de un Roundcube 1.6 con sus datos (ninguna fila perdida) bajo Apache, Ubuntu 24.04 y AlmaLinux 9 (37 comprobaciones cada uno); Mox, Mailu, Modoboa e iRedMail instalados y activados por el panel con demonios reales (de 52 a 76 comprobaciones superadas cada uno) | Stalwart repetido solo en Debian 12; un servidor de correo fiable exige IP pública, DNS inverso y puertos abiertos (no verificable aquí); mailcow: prueba no concluida (límites de disco y de núcleo de la máquina de pruebas), sigue «en curso de validación»; cada motor de correo solo se probó en un único sistema (Debian 12 o Ubuntu 24.04), sin servidor remoto real |
| **Bases de datos** | MariaDB, MySQL, Percona Server y PostgreSQL reales; replicación de MariaDB y PostgreSQL y clúster Galera entre instancias reales en espacios de nombres de red | Nunca entre dos máquinas físicas; replicación de MySQL de Oracle y Percona no admitida |
| **Copias de seguridad** | restic hacia carpeta, REST, SFTP, WebDAV, SMB y S3 (MinIO oficial), rclone (S3, SFTP, WebDAV), Borg 1.2.8 y rsync mediante un `sshd` real, ToutPanel Backup (máquina virtual Debian 12); ToutPanel Backup: instalación por SSH (Debian 12 y AlmaLinux 10: 71 comprobaciones de 71 cada uno, contenedor systemd) y restauración desde el panel (sitio, base de datos, elementos elegidos, panel nuevo) con el servidor real, rest-server, restic y MariaDB; correo in situ con un Dovecot y un Postfix reales, PostgreSQL y SQLite reales | Ninguna cuenta real de Amazon S3 ni de Backblaze B2 (B2: API S3 contra un emulador); rsync y Borg nunca hacia un servidor remoto real; Borg 2.x sin probar; ToutPanel Backup en otra máquina real, aplicación de la configuración del servidor, SELinux enforcing, aarch64 e instantáneas de más de 2 GiB sin probar |
| **Aplicaciones (CMS)** | <!--c:panel_total-->1291<!--/c--> aplicaciones del catálogo instaladas por el servicio real del panel y comprobadas por HTTP: <!--c:val_valide-->944<!--/c--> instaladas y respondiendo, <!--c:val_assistant-->175<!--/c--> con asistente de instalación servido, <!--c:val_echec-->70<!--/c--> fallos, <!--c:val_nt-->101<!--/c--> no probables aquí | Las otras <!--c:val_other-->347<!--/c--> no llevan la insignia «Validada» en el panel («Validación en curso») |
| **Marketplace** | 2391 módulos, 1770 de ellos «Estable»: 63 reales (temas en un panel real), 96 oficiales (software, imagen o emulador oficial del proveedor), 1611 de contrato (servidor falso generado desde la especificación oficial) | «Estable · contrato» = ninguna cuenta real; 621 módulos no promovidos (beta o generados a partir de la documentación, nunca probados con el servicio real) |
| **Pago, SSO, 2FA** | Stripe contra el `stripe-mock` oficial; PayPal contra el esquema OpenAPI oficial; SSO contra OpenLDAP, SimpleSAMLphp y Authelia; WebAuthn con un autenticador virtual de Chromium | Ninguna cuenta real de Stripe o PayPal, ningún proveedor de identidad de producción, ninguna llave de seguridad física |
| **Alta disponibilidad** | Clúster DNS y clúster de bases de datos (filas anteriores); sincronización de los grupos web con un sshd, rsync, rrsync y lsyncd 2.2.3 reales (clave de comando forzado, salvaguardas contra una fuente vacía); promoción de una réplica MariaDB con dos instancias 10.11 reales; grupos de nodos (lotes 1 y 2) en espacios de red Linux: 13 averías bajo carga, ninguna escritura confirmada perdida | IP flotante VRRP, GlusterFS, NFS y replicación de Dovecot: nunca probados entre dos máquinas reales; grupos de nodos: en curso de validación (una sola máquina, ni máquinas distintas ni DNS real) |
| **Idiomas y documentación** | Interfaz y mensajes del servidor en 10 idiomas; la documentación existe en los otros 9 idiomas (herramienta `scripts/docs_i18n.py`, páginas revisadas y luego selladas): una página cuya fuente francesa ha cambiado desde su traducción (sobre todo las páginas de referencia generadas y algunas guías de correo y del repositorio Linux) muestra el aviso «traducción posiblemente obsoleta», y las guías recientes de motores de correo pueden existir solo en francés con el aviso «página no traducida» | Algunos mensajes compuestos dinámicamente en el servidor siguen en francés; ninguna página se sella sin haber sido traducida y revisada |

## Qué se ha probado de verdad, simulado o sin probar

«Probado» significa aquí ejecutado por la suite de pruebas automáticas del proyecto (8 716 pruebas recopiladas para esta versión) o por una verificación manual descrita en el registro de cambios. Las pruebas de funciones se hicieron en **Ubuntu 24.04**; el recorrido completo de instalación se ejecutó además en máquinas virtuales con **Ubuntu 22.04, Ubuntu 24.04, Debian 12 y Debian 13**, tras un laboratorio SELinux anterior en **AlmaLinux 9.8 y 10.2** (véase la última fila). Esta tabla resume las secciones anteriores.

| Ámbito | Probado de verdad | Simulado (ejecutor simulado, servicio falso, transporte simulado) | Sin probar |
|---|---|---|---|
| **Servidores web** | Nginx real sirviendo sitios (curl); `nginx -t`, `apache2 -t`; OpenLiteSpeed real 1.7 / 1.8 / 1.9 (cambio desde y hacia Nginx, LSPHP, LSCache, HTTPS, HTTP/3); Caddy real 2.8 a 2.11 (cambio, HTTP/3, ACME contra Pebble); Nginx 1.31 real de nginx.org con HTTP/3, instalado y luego revertido; módulo Zstandard compilado; páginas de error predeterminadas con Caddy y OpenLiteSpeed | cambio Nginx / Apache / «ambos» (ejecutor simulado); Nginx delante de Apache | Apache servido de verdad; Caddy / OpenLiteSpeed en Red Hat, Fedora, Arch, Alpine, SUSE; arranque por systemd (Varnish incluido); repositorio oficial apt de Caddy; Caddy con un Let's Encrypt real |
| **PHP y aplicaciones** | php-fpm real (`-t`, `disable_functions`, `open_basedir`); Node 20, Python 3.12, gunicorn, uvicorn, PM2, Nginx + Passenger; `npm`, `pip`; .NET 8 (aplicación ASP.NET Core); WordPress con wp-cli real; Docker (demonio privado) | Go, Java; instalación de las versiones de PHP desde los repositorios; instalaciones de CMS (descargas; solo WordPress es real) | Ruby (sin compilar); unidad systemd de una aplicación arrancada |
| **SSL / TLS** | Pebble + certbot 5.8 + BIND; OCSP real; `openssl s_client` | — | **Let's Encrypt, ZeroSSL, Buypass reales**; OpenLiteSpeed / Caddy con TLS reforzado |
| **DNS** | BIND, PowerDNS, Knot reales; `named-checkzone`, `dig`; ciclo de cambio con DNSSEC | API de Cloudflare, OVH, Route 53, PowerDNS; clúster de servidores secundarios | **dos servidores DNS reales**; API reales de los proveedores |
| **Correo** | Postfix real (cola de correo, pila privada del asistente); `doveconf`; Radicale 3.8; SpamAssassin / spamd / spamc; `mail()` de PHP; Exim 4.97 + Dovecot 2.3 (ACL DATA contra un Rspamd 3.8 real); SpamAssassin con amavisd-new y spamass-milter delante de un Postfix real | Rspamd (salvo con Exim), ClamAV, mlmmj, fetchmail | `sogod` (SOGo); cadena VMC de BIMI; firma DNSSEC para DANE |
| **Bases de datos** | SQLite; instancias MariaDB reales (preproducción, Diagnóstico); `mongod` 7 bajo Docker (si está presente); Adminer 6.1.2 / phpMyAdmin 5.2.3 con PHP real (relé del panel bajo Nginx y Apache); MySQL 8.4 / 9.7 / innovation y Percona 8.0 / 8.4 (instancias privadas) | usuarios y privilegios MariaDB / MySQL (SQL simulado); **PostgreSQL**; replicación | **instalación de MySQL de Oracle y de Percona con el gestor de paquetes**; replicación entre dos servidores reales |
| **Archivos y FTP** | handshake FTPS real; bash real en PTY; jailkit; `wsgidav`; Pure-FTPd, ProFTPD, vsftpd y solo SFTP (demonios reales) | `setquota`; recarga real de `sshd` | familia Red Hat para los motores FTP; terminal completo de Windows |
| **Copias de seguridad** | zip cifrado, incremental, servidor completo; **rsync** (SSH local); **Borg 1.2.8** | **restic, S3, Backblaze B2, rclone**; Btrfs / ZFS / LVM; prueba de restauración MySQL / PostgreSQL | **repositorio restic o S3 real**; Borg 2.x; rsync hacia un servidor remoto |
| **Seguridad y aislamiento** | `nft -c`; nftables / iptables en un espacio de nombres privado; `apparmor_parser`; **jaula** (procesos reales, PHP-FPM, systemd 255 en un espacio de nombres); WAF (petición normal + 4 ataques falsos); **SELinux Enforcing en AlmaLinux 9.8 y 10.2** (laboratorio QEMU, con fail2ban y firewalld reales) | Fail2ban, firewalld, CSF, ClamAV, rkhunter, actualizaciones automáticas; ImunifyAV (CLI simulada); comandos SELinux (pruebas unitarias) | **SELinux enforcing con la jaula y el aislamiento PHP-FPM por cuenta**; **cgroups v2 reales con límites aplicados**; servidor completo bajo systemd; ToutWAF, BunkerWeb, SafeLine |
| **Autenticación** | OIDC (servidor local); SAML (IdP de prueba, 31 pruebas); LDAP (`slapd` real); WebAuthn (autenticador virtual de Chromium); TOTP, bloqueo, sesiones | — | **llave de seguridad física**; proveedores de identidad reales |
| **Analytics** *(nuevo en 0.5)* | motor y API (≈ 560 pruebas); Chromium real contra un panel real (54 verificaciones); rastreador en una página real; Proxy con Nginx real y Apache real; lector MMDB con la base real DB-IP Países | bases DB-IP Ciudades y Redes (archivos sintéticos); Caddy (solo renderizado y sintaxis) | Safari y Firefox; tarjeta gráfica real (fluidez del mapa); OpenLiteSpeed, LiteSpeed Enterprise, IIS (Proxy no admitido) |
| **Monitorización** | SMTP local (STARTTLS); `/metrics` | Telegram, Slack, Discord, SMS (HTTP simulado) | importación de la plantilla de Zabbix; importación del panel de Grafana |
| **Alta disponibilidad y multiservidor** | `keepalived -t`, `exportfs`, `doveconf -n` | nodos, NFS, GlusterFS, VRRP, dsync, replicación de bases de datos | **dos máquinas reales** |
| **Migración** | ISPConfig (volcado + `sshd` local real); rsync | cPanel / Plesk / DirectAdmin (archivos fabricados); alojamiento compartido; IMAP | copias de seguridad reales de cPanel / Plesk / DirectAdmin; dos servidores físicos |
| **Facturación y Marketplace** | FOSSBilling, WooCommerce, PrestaShop 8.1.7, Easy Digital Downloads 3.7.1; módulos IaC contra un panel real | Stripe, PayPal; simulador de WHMCS; Blesta / HostBill (clases falsas) | **WHMCS, Blesta, HostBill, ClientExec reales**; **pasarelas de pago reales**; Matomo real |
| **Interfaz y accesibilidad** | navegador Chromium (WebAuthn, SAML, OIDC); pruebas node de los componentes | — | **auditoría WCAG completa** (axe, Lighthouse, lector de pantalla) |
| **Distribuciones y arquitecturas** | Ubuntu 24.04 (pruebas de funciones); **recorrido completo de instalación** (instalador mínimo, panel, pila estándar, sitio PHP + base de datos, SSL autofirmado, actualización del sistema, reinicio, desinstalación) en máquinas virtuales QEMU sin aceleración por hardware, un solo nodo: **Ubuntu 22.04, Ubuntu 24.04, Debian 12 y Debian 13** (10 y 11 de octubre de 2026, 68 comprobaciones de 68 cada una); laboratorio anterior **AlmaLinux 9.8 y 10.2 con SELinux Enforcing** (4 de octubre de 2026: 69/69 y 68/68 comprobaciones, 0 denegaciones AVC, reinicio incluido; recorrido limitado a Nginx + PHP-FPM + MariaDB + Pure-FTPd + Postfix / Dovecot / rspamd + fail2ban + firewalld) | — | **AlmaLinux, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11, Ubuntu 26.04**: reconocidos por el instalador, **pruebas en curso** (no validados); **Apache, OpenLiteSpeed, Caddy, Exim, PostgreSQL, multiservidor, ToutWAF y el aislamiento PHP-FPM por cuenta** no cubiertos por el recorrido en máquina virtual; `aarch64`, Windows (menos probado que Linux) |

La suite cuenta con 8 716 pruebas recopiladas en el momento de la redacción; algunas dependen del orden de ejecución (estado compartido). Los marcadores «simulado» no significan que la función sea inutilizable: la lógica y los comandos generados están verificados, pero **no su ejecución en el servicio real**.

## Capturas de pantalla

Las 14 capturas de las pantallas clave están en español (`screenshots/es/`); **todas las demás capturas están en francés**. El [README en inglés](README.en.md) utiliza las de `screenshots/en/` para las pantallas disponibles en ese idioma (13); los README traducidos (`README.<idioma>.md`, cuando están publicados) utilizan las capturas de su idioma (`screenshots/<código>/`).

| | |
|---|---|
| ![Inicio](screenshots/es/dashboard.webp)<br>**Inicio**: indicadores, contadores, puntos de atención, licencia | ![Sitios web](screenshots/es/sites.webp)<br>**Sitios web**: dominios, tipo, raíz, tráfico, SSL y acciones |
| ![PHP](screenshots/php.webp)<br>**PHP**: versiones 5.6 → 8.5 en paralelo, estado del soporte, pools FPM | ![Despliegue Git](screenshots/git.webp)<br>**Ajustes del sitio**: despliegue Git, SSL, redirecciones, seguridad |
| ![DNS](screenshots/dns.webp)<br>**DNS**: zonas BIND o proveedores, plantillas, DNSSEC, clúster | ![Certificados SSL](screenshots/certs.webp)<br>**Certificados**: validez, emisor, renovación, certificado del panel |
| ![Servidor de correo](screenshots/es/mail.webp)<br>**Servidor de correo**: Postfix, Dovecot, OpenDKIM, puertos y pestañas | ![Webmail](screenshots/webmail.webp)<br>**Webmail**: Roundcube o SnappyMail instalado en un clic |
| ![Bases de datos](screenshots/es/databases.webp)<br>**Bases de datos**: MariaDB, PostgreSQL, MongoDB, SQLite, Redis | ![Archivos](screenshots/files.webp)<br>**Archivos**: editor, archivos comprimidos, papelera, permisos, ocupación |
| ![CMS](screenshots/cms.webp)<br>**CMS › Instalar**: <!--c:pub_verified-->1119<!--/c--> CMS y aplicaciones verificados, búsqueda, filtros, insignia «listo» | ![Ficha de instalación](screenshots/cms-app.webp)<br>**Ficha de un CMS**: requisitos previos verificados, elección de la versión, sitio de destino, base de datos |
| ![Instalaciones CMS](screenshots/cms-installed.webp)<br>**CMS › Instalaciones**: versiones, actualizaciones disponibles, copia de seguridad, clonación | ![WAF › Motor](screenshots/waf-engine.webp)<br>**WAF › Motor**: ToutWAF recomendado, WAF integrado, BunkerWeb, SafeLine |
| ![Terminal](screenshots/terminal.webp)<br>**Terminal**: shell interactivo bash / PowerShell en el navegador | ![Aplicaciones](screenshots/apps.webp)<br>**Aplicaciones**: WordPress, Joomla, Drupal, PrestaShop, Nextcloud… |
| ![Store](screenshots/software.webp)<br>**Store**: software de servidor, módulos y temas en un clic | ![Seguridad](screenshots/es/security.webp)<br>**Seguridad**: recomendaciones, cortafuegos, anti-DDoS, Fail2ban |
| ![WAF](screenshots/es/waf.webp)<br>**WAF**: protecciones, umbrales, motores, GeoIP, registro de ataques | ![Monitorización](screenshots/monitor.webp)<br>**Monitorización**: CPU, memoria, red, carga y disco de 1 h → 7 d |
| ![Cuentas](screenshots/accounts.webp)<br>**Cuentas**: revendedores, clientes, planes, perfiles de acceso | ![Servidores](screenshots/nodes.webp)<br>**Servidores**: panel maestro, nodos, enrutamiento, migración |
| ![Actualizaciones](screenshots/updates.webp)<br>**Actualizaciones**: paquetes del sistema (seguridad) y del panel | ![Ajustes](screenshots/settings.webp)<br>**Ajustes**: acceso, puerto, entrada secreta, HTTPS, interfaz |
| ![Asistente de configuración](screenshots/es/setup.webp)<br>**Asistente de configuración**: tema, color principal, densidad, vista previa inmediata | ![Horizon](screenshots/horizon.webp)<br>**Horizon**, tema por defecto |

**Novedades de la 0.4**: capturas de un servidor de demostración (direcciones de documentación):

| | |
|---|---|
| ![Asistente: perfil del servidor](screenshots/setup-profil.webp)<br>**Asistente de configuración, paso Perfil**: perfiles de partida, memoria detectada, perfil recomendado | ![Asistente: composición de la pila](screenshots/es/setup-pile.webp)<br>**Composición de la pila**: elección por categoría, esquema de arquitectura, validación y recursos estimados |
| ![Instalación de la pila](screenshots/pile-progression.webp)<br>**Instalación de la pila**: progreso, pasos, reanudación tras un error | ![Asistente: cortafuegos](screenshots/setup-pare-feu.webp)<br>**Asistente, paso Cortafuegos**: gestionado por ToutPanel o externo, puertos que se abrirán |
| ![Pila de software](screenshots/pile-etat.webp)<br>**Ajustes › Pila de software**: estado real, versiones instaladas, esquema de este servidor | |
| ![Aceleradores](screenshots/accelerators.webp)<br>**Aceleradores**: OPcache, JIT, APCu, Redis, Memcached, FastCGI, Varnish… con estado, memoria y límites | ![OpenLiteSpeed](screenshots/openlitespeed.webp)<br>**OpenLiteSpeed**: instalación, LSPHP, cambio del servidor web, WebAdmin |
| ![Cortafuegos](screenshots/es/firewall.webp)<br>**Seguridad › Cortafuegos**: motor, modo de gestión, salvaguarda, reglas | ![Puertos expuestos](screenshots/firewall-ports.webp)<br>**Puertos en escucha y exposición**: expuesto, restringido, protegido |
| ![Cortafuegos externo](screenshots/firewall-amont.webp)<br>**Cortafuegos externo**: puertos que abrir en el proveedor, para copiar o descargar | |
| ![Motores DNS](screenshots/dns-engines.webp)<br>**DNS › Motor**: BIND, PowerDNS, Knot DNS, proveedor externo | ![Motores de correo](screenshots/mail-engines.webp)<br>**Servidor de correo › Motor**: Postfix, Exim, relé externo |
| ![Motores FTP](screenshots/ftp-engines.webp)<br>**FTP › Motor**: integrado, Pure-FTPd, ProFTPD, vsftpd, SFTP | ![ToutWAF remoto](screenshots/waf-remote.webp)<br>**ToutWAF remoto**: panel conectado a un ToutWAF de otro servidor |
| ![Banner de distribución](screenshots/compat.webp)<br>**Inicio**: banner «distribución en pila reducida» según el nivel de soporte | |

**Páginas añadidas en la 0.4.0**, con las mismas convenciones (servidor de demostración, direcciones de documentación):

| | |
|---|---|
| ![Diagnóstico](screenshots/es/diagnostic.webp)<br>**Sistema › Diagnóstico**: 844 comprobaciones, recorridos guiados, categorías, búsqueda instantánea | ![Diagnóstico: resultado con corrección](screenshots/diagnostic-run.webp)<br>**Resultado de un diagnóstico**: causas probables, prueba técnica con los secretos ocultos, **corrección automática** |
| ![Vista previa de una corrección automática](screenshots/diagnostic-fix.webp)<br>**Corrección automática**: vista previa exacta de lo que se modificará, impacto, posibilidad de deshacer | ![Inicio: asistentes](screenshots/assistants.webp)<br>**Inicio › «¿Qué desea hacer?»**: asistentes guiados paso a paso |
| ![Ventana de un asistente](screenshots/es/assistant.webp)<br>**Asistente guiado** (aquí: usuario): pasos, ayuda contextual, modo Simple o Avanzado | ![Pantalla de prueba de un asistente](screenshots/assistant-test.webp)<br>**Prueba real tras aplicar**: resultado por comprobación, causa probable, corrección en un clic |
| ![Alta disponibilidad](screenshots/ha.webp)<br>**Alta disponibilidad** *(Pro)*: IP flotante keepalived, servidores y prioridades, portador de la dirección | ![Parque de servidores](screenshots/fleet.webp)<br>**Monitorización › Parque de servidores** *(Pro)*: disponibilidad, CPU, memoria, disco y carga por servidor |
| ![Servidores](screenshots/nodes.webp)<br>**Servidores** *(Pro)*: panel maestro, nodos web / correo / DNS, estado, huella TLS fijada | ![Aislamiento de cuentas](screenshots/isolation.webp)<br>**Cuentas › Ajustes › Aislamiento de cuentas** *(opción, desactivada por defecto)*: PHP-FPM por cuenta, endurecimiento systemd, jaula |
| ![Caddy](screenshots/caddy.webp)<br>**Ajustes › Servidor web: Caddy**: cambio con vuelta atrás, HTTPS, funciones no admitidas | ![LiteSpeed Enterprise](screenshots/litespeed.webp)<br>**LiteSpeed Enterprise**: licencia, instalación oficial, LSPHP |
| ![Marketplace](screenshots/marketplace.webp)<br>**Store › Módulos**: Marketplace de integraciones (facturación, supervisión, SSO, CI/CD, DNS / CDN…) | ![Copias de seguridad cifradas](screenshots/es/backups.webp)<br>**Copias de seguridad**: archivos cifrados (AES-256-GCM), completos o incrementales |
| ![Cifrado de las copias de seguridad](screenshots/backups-encryption.webp)<br>**Cifrado de las copias de seguridad**: frase de contraseña conservada cifrada, aviso de pérdida, cifrado por defecto u obligatorio | ![Programaciones de copia de seguridad](screenshots/backups-plans.webp)<br>**Programaciones**: ámbito, retención, destino, incrementales |
| ![Inicios de sesión inusuales y SSO](screenshots/login-alerts.webp)<br>**Ajustes › Seguridad**: alertas de inicio de sesión inusual, SSO OIDC / SAML | ![SSO](screenshots/sso.webp)<br>**SSO** *(Pro)*: LDAP / Active Directory, OpenID Connect, SAML 2.0 |

**En móvil**, la interfaz se adapta (menú plegable, tablas desplazables):

<table>
<tr>
<td align="center"><img src="screenshots/dashboard-mobile.webp" width="240" alt="Inicio en móvil"><br><b>Inicio</b></td>
<td align="center"><img src="screenshots/sites-mobile.webp" width="240" alt="Sitios en móvil"><br><b>Sitios web</b></td>
</tr>
</table>

> Capturas realizadas en un servidor de demostración (Ubuntu 24.04, dirección de documentación 192.0.2.2, dominios de ejemplo). En este servidor de demostración, algunos estados están **simulados** (no se ejecuta ningún servicio real): aislamiento de cuentas (systemd, cgroups), Caddy, parque de servidores e IP flotante, bases de datos, correo, WAF y catálogo del Marketplace; los diagnósticos y los asistentes, en cambio, se ejecutan realmente. Hay capturas en otros idiomas en `screenshots/<idioma>/` (en, de, es, it, nl, pt, ru, zh, ar).

## Temas

### 13 temas, su color

Una instalación nueva usa **Horizon**: cielo degradado azul-cian, menú y barra superior flotantes translúcidos, píldora activa con degradado azul-violeta que sigue el color elegido, títulos azules muy en negrita. **Personalización › Apariencia**: elija otro diseño y después **cualquier color de acento** (12 preajustes, cuentagotas o código `#RRGGBB`). El panel deriva de él botones, enlaces, menú activo, insignias, degradados y gráficos, manteniendo un contraste de al menos 4,5:1. Cada tema existe en **claro y oscuro**, respeta el alto contraste y los idiomas de derecha a izquierda; la vista previa es inmediata, no se guarda nada antes de «Guardar el diseño». La densidad, las esquinas, la fuente, el ancho, la posición del menú, los iconos y las animaciones también se ajustan, por usuario o por defecto para todos; el tema se exporta y se importa.

![Elección del tema y del color](screenshots/custom.webp)

| | | |
|---|---|---|
| ![Horizon](screenshots/theme-horizon.webp)<br>**Horizon** *(por defecto)* · `#2b5fd9` | ![Clásico](screenshots/theme-classique.webp)<br>**Clásico** · `#2563eb` | ![Aurora](screenshots/theme-aurora.webp)<br>**Aurora** · `#2563eb` |
| ![Nube](screenshots/theme-nuage.webp)<br>**Nube** · `#5b5bd6` | ![Minimal](screenshots/theme-minimal.webp)<br>**Minimal** · `#18181b` | ![Noche](screenshots/theme-nuit.webp)<br>**Noche** · `#0369a1` |
| ![Terminal](screenshots/theme-terminal.webp)<br>**Terminal** · `#15803d` | ![Gloss](screenshots/theme-gloss.webp)<br>**Gloss** · `#7c3aed` | ![Nebulosa](screenshots/theme-nebuleuse.webp)<br>**Nebulosa** · `#8b5cf6` |
| ![Obsidian](screenshots/theme-obsidian.webp)<br>**Obsidian** · `#22c55e` | ![Nordic](screenshots/theme-nordic.webp)<br>**Nordic** · `#14b8a6` | ![Ember](screenshots/theme-ember.webp)<br>**Ember** · `#f97316` |
| ![Executive](screenshots/theme-executive.webp)<br>**Executive** · `#10b981` | | |

<sub>Color indicado: acento por defecto del tema en modo claro, modificable libremente.</sub>

El tema, el modo, el **color principal** y la **densidad** también se eligen desde el **asistente de configuración** (paso Preferencias), con vista previa inmediata; son los valores por defecto de todas las cuentas, y cada una puede después elegir los suyos.

## Ediciones

El programa es el mismo para todas las ediciones: una **clave de licencia** activa las funciones avanzadas en un servidor determinado. Una instalación nueva funciona en la edición Personal, sin registro ni conexión a Internet.

| Oferta (desde el 1 de noviembre de 2026) | Precio | Clave | Capacidad |
|---|---|---|---|
| **Free** | gratuita, sin límite de duración | ninguna | 3 sitios, 1 servidor; uso profesional permitido |
| **Free+** | gratuita | cuenta + clave gratuita | 5 sitios, 1 servidor |
| **Essentiel / Pro / Agency** | de pago (precios sin IVA en [toutpanel.com/tarifs](https://toutpanel.com/tarifs)) | obligatoria | 20 sitios / ilimitados / ilimitados y 5 servidores; **mismas funciones premium** |
| **Enterprise** | bajo presupuesto | obligatoria | límites y soporte según contrato |

Los precios, cuotas y condiciones de cada oferta son los publicados en [toutpanel.com/tarifs](https://toutpanel.com/tarifs); en caso de diferencia, prevalece el sitio web. Las ediciones anteriores (Personal, Profesional, Empresa) se siguen respetando con sus límites.

La edición Personal es **completa**: sitios, PHP multiversión, bases de datos, correo, DNS, SSL, WAF integrado, copias de seguridad locales (**cifrado AES-256-GCM e incrementales incluidos**), monitorización, Diagnóstico manual, asistentes guiados (los pasos que afectan a una función Pro siguen reservados), cuentas de cliente y subusuarios, WebAuthn, herramientas RGPD, API y CLI. Están reservados a las ediciones de pago:

<details>
<summary><b>Lista exacta de las funciones Profesional / Empresa</b></summary>

| Función | Personal | Profesional |
|---|---|---|
| Sitios | 3 (Free) / 5 (Free+) | ilimitados (o según la licencia) |
| Sondas de uptime | 3 | ilimitadas |
| Webhooks salientes | 2 | ilimitados |
| Elección del motor WAF (ToutWAF, BunkerWeb, SafeLine) | WAF integrado | ✓ |
| ModSecurity + OWASP CRS | — | ✓ |
| Multiservidor: nodos, alta disponibilidad, migración en caliente | — | ✓ (beta) |
| Grupos web y clúster DNS | — | ✓ |
| Replicación de bases de datos | — | ✓ |
| Facturación, pasarelas, WHMCS, aprovisionamiento | — | ✓ (WHMCS, pasarelas: beta) |
| Marca blanca de los revendedores | — | ✓ |
| Dominio personalizado del panel | — | ✓ |
| Soporte (tickets) | — | ✓ |
| Anuncios | — | ✓ |
| Cuentas de revendedor | — (clientes y subusuarios: ✓) | ✓ |
| SSO LDAP / OpenID Connect / SAML | — (WebAuthn: ✓) | ✓ |
| Bloqueo por país (GeoIP) | — | ✓ |
| Antimalware programado | análisis manual | ✓ |
| Copias de seguridad remotas (S3, SFTP, B2, rsync SSH, rclone) | almacenamiento local (archivos cifrados e incrementales incluidos) | ✓ |
| Motores restic, Borg y rsync | — | ✓ |
| Exportación Prometheus `/metrics` | — | ✓ |
| Importación desde cPanel, Plesk, DirectAdmin, ISPConfig, alojamiento compartido, IMAP | — (exportación: ✓) | ✓ |
| Módulos premium de la store | — | ✓ |
| Anclaje externo del registro de auditoría | — (exportación y purga RGPD: ✓) | ✓ |
| Diagnósticos programados con alerta | diagnóstico manual | ✓ |

</details>

- Las entradas afectadas llevan una insignia **Pro**; las páginas siguen siendo consultables, solo se reservan la creación y la modificación.
- Activación: **Ajustes › Licencia › Activar una clave** (`TP-XXXXX-XXXXX-XXXXX-XXXXX`) o `toutpanel licence activate <clave>`. El token firmado se verifica localmente: la licencia funciona sin conexión (revalidación diaria, periodo de gracia de 15 días).
- Si la licencia caduca o deja de ser válida, el panel **vuelve a la edición Personal sin eliminar nada**.

Precios y compra: **[toutpanel.com/tarifs](https://toutpanel.com/tarifs)** · detalles: [Ediciones y licencia](https://toutpanel.com/docs/guide/editions/).

## Arquitectura

```mermaid
flowchart TB
    U["Navegador<br/>admin · revendedor · cliente"] -->|"HTTP :8888 / HTTPS :8443 + entrada secreta"| P
    V["Visitantes"] -->|"HTTP / HTTPS 80 · 443"| W
    subgraph S["Su servidor"]
        P["<b>Panel ToutPanel</b><br/>FastAPI + Uvicorn · SQLite<br/>planificador · FTP integrado · API REST"]
        subgraph PILE["Servicios gestionados por el panel"]
            W["Nginx / Apache / Caddy* / OpenLiteSpeed / LiteSpeed* / IIS"]
            F["PHP-FPM 5.6 → 8.5"]
            D[("MariaDB · MySQL · PostgreSQL<br/>MongoDB · Redis")]
            M["Postfix / Exim · Dovecot · OpenDKIM"]
            B["BIND / PowerDNS / Knot (DNS)"]
            X["systemd · cortafuegos (o externo)<br/>Fail2ban · Docker"]
        end
        R[("/www/wwwroot<br/>raíz de los sitios")]
        P ==>|"configuraciones generadas y probadas"| PILE
        W --> R
        F --> R
    end
    P -. "API con token" .-> N["Otros servidores ToutPanel<br/>(nodos, multiservidor)"]
```

| Componente | Función |
|---|---|
| **Panel** | Aplicación FastAPI servida por Uvicorn (servicio systemd `toutpanel` en Linux, tarea programada `ToutPanel` en Windows). Interfaz web sin dependencias externas, API REST, planificador de tareas, servidor FTP integrado. |
| **Pila web** | Nginx y/o Apache (OpenLiteSpeed con LSPHP; Caddy y LiteSpeed Enterprise; IIS en Windows) con PHP-FPM; el panel escribe los vhosts a partir de sus plantillas, los prueba y después recarga el servicio. El **compositor de pila** elige y hace evolucionar el software. |
| **Servicios** | MariaDB / MySQL / PostgreSQL / MongoDB, Postfix (o Exim) / Dovecot / OpenDKIM, BIND (o PowerDNS, Knot), FTP (integrado o Pure-FTPd, ProFTPD, vsftpd), Fail2ban, cortafuegos, Docker: gestionados por el panel mediante sus herramientas nativas. |
| **CLI `toutpanel`** | Administración del panel (puerto, entrada, contraseña, actualización, licencia…) y comandos de negocio automatizables (`--json`). |


```
<home>  (/var/toutpanel o C:\toutpanel)
├── data/      base de datos SQLite del panel, settings.json, claves, install-info.txt
├── logs/      panel.log y registros de los sitios
├── vhost/     vhosts generados (si falta la carpeta nativa del servidor web)
├── ssl/       certificados de los sitios y del panel
├── backup/    copias de seguridad locales
├── src/       clon de este repositorio (canales, etiquetas, toutpanel update)
└── venv/      entorno Python del panel
/www/wwwroot   raíz de los sitios (C:\toutpanel\wwwroot en Windows)
```

## Instalación completa

### Requisitos previos

| | Linux | Windows |
|---|---|---|
| **Sistemas** | nivel **completo**: Debian 11 y posteriores, Ubuntu 20.04 y posteriores, AlmaLinux / Rocky Linux / RHEL / CentOS Stream / Oracle Linux / CloudLinux 8 y posteriores, Fedora · nivel **reducido** (el panel funciona, faltan algunas funciones): Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux, openSUSE / SLES, Arch, Alpine, Devuan · véase [Compatibilidad de las distribuciones](#compatibilidad-de-las-distribuciones) | Windows 10, 11 · Windows Server 2016, 2019, 2022, 2025 (build 14393 como mínimo) |
| **Permisos** | `root` (o `sudo`) y `bash` | PowerShell 5.1+ **como administrador** (winget no es necesario) |
| **Python** | 3.9 a 3.14 (instalado por el script si la distribución lo proporciona) | instalado por el script (3.12, python.org) si falta |
| **Memoria** | 1 GB como mínimo (solo el panel), 2 GB recomendados con MariaDB y PHP | ídem |
| **Disco** | 2 GB libres + sus sitios | ídem |
| **Red** | acceso saliente HTTPS (GitHub, PyPI, repositorios de la distribución, Let's Encrypt); IP pública fija y DNS inverso para el correo | ídem (python.org, nginx.org, windows.php.net, MariaDB) |

Arquitecturas: `x86_64` y `aarch64` (otras: nivel reducido). Instale preferiblemente en un servidor **recién instalado**. En un servidor donde Nginx, Apache o MariaDB ya estén configurados, el instalador no los toca: los detecta en solo lectura (clave `stack.detected` de `--result-json`) y el panel escribe sus vhosts en su carpeta nativa sin tocar el resto.

### Compatibilidad de las distribuciones

El instalador y el panel detectan la distribución (`/etc/os-release`, arquitectura) y muestran un **nivel de soporte**: `toutpanel compat` enumera las distribuciones conocidas, `toutpanel check` da el de su servidor, y un banner de la página de inicio avisa cuando el nivel no es «completo». **Nunca hay un tope de versión**: una versión más reciente de una familia conocida se trata como la última conocida.

| Nivel | Significado | Ejemplos |
|---|---|---|
| **Completo** | está prevista la pila completa (servidor web, PHP multiversión, bases de datos en las versiones que elija, correo, cortafuegos, actualizaciones automáticas) | Debian 11+, Ubuntu 20.04+ (LTS e intermedias), AlmaLinux / Rocky / RHEL / CentOS Stream / Oracle Linux 8+, CloudLinux 8 y 9, Fedora, Raspberry Pi OS de 64 bits |
| **Reducido** | el panel funciona, pero faltan algunas funciones o requieren intervención (sistema al final de su vida útil, init sin systemd, repositorios de terceros ausentes, arquitectura de 32 bits); advertencia no bloqueante | Debian 10, Ubuntu 18.04, CentOS / RHEL 7, Amazon Linux 2 y 2023 (un solo PHP a la vez), openSUSE / SLES, Arch y derivadas, Alpine, Devuan, Kali |
| **No admitido** | sistema desconocido, demasiado antiguo o inmutable: el instalador lo indica y se detiene | Fedora CoreOS / Silverblue, MicroOS, Flatcar, Gentoo, NixOS, Void |

«Completo» describe el nivel **previsto** por el panel, no una garantía: la tabla siguiente dice lo que se ha **probado realmente de extremo a extremo** (informes del laboratorio del 10 y 11 de octubre de 2026); las funciones, una a una, se probaron en Ubuntu 24.04 (véanse las [Limitaciones conocidas](#limitaciones-conocidas)). Python 3.9+ se suministra si el sistema es demasiado antiguo (paquete reciente de la distribución o Python autónomo verificado por SHA-256, con su consentimiento).

**Sistemas probados de extremo a extremo**: recorrido estándar en una máquina virtual QEMU (imagen oficial verificada por suma de comprobación, instalador mínimo, panel, pila estándar Nginx + PHP + MariaDB, sitio PHP con base de datos, SSL autofirmado, actualización del sistema, reinicio, desinstalación); sin aceleración por hardware (emulación: ninguna medida de rendimiento), un solo nodo, imagen «cloud» mínima.

| Sistema | Estado |
|---|---|
| Ubuntu 22.04 LTS | **probado de extremo a extremo** (10 de octubre de 2026) |
| Ubuntu 24.04 LTS | **probado de extremo a extremo** (10 de octubre de 2026) |
| Debian 12 (bookworm) | **probado de extremo a extremo** (11 de octubre de 2026) |
| Debian 13 (trixie) | **probado de extremo a extremo** (10 de octubre de 2026) |
| AlmaLinux 9 y 10 | reconocidos, **pruebas en curso**; solo se ejecutó un laboratorio SELinux anterior (4 de octubre de 2026, antes del instalador mínimo), que debe repetirse |
| AlmaLinux 8, Rocky Linux 8 a 10, CentOS Stream 9 y 10, Fedora 43 y 44, openSUSE Leap 15.6 y 16.0, openSUSE Tumbleweed, Amazon Linux 2023, Alpine 3.20 a 3.24, Arch Linux, Debian 11, Ubuntu 26.04 LTS | reconocidos, **pruebas en curso** (no validados) |
| Windows 10 / 11, Windows Server | fuera de este laboratorio; menos probado que Linux |

### Linux

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash
```

Para leer el script antes de ejecutarlo:

```bash
curl -sSLO https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh
less install.sh
sudo bash install.sh
```

La instalación dura de 3 a 6 minutos según la conexión.

**Asistente de instalación.** Todas las opciones (cuenta, puertos, carpeta, pila, cortafuegos, WAF, versión, idioma…) se eligen con menús en **[toutpanel.com/installation-assistant](https://toutpanel.com/installation-assistant)**, que genera la línea de comandos y la verifica en directo (los secretos nunca aparecen en claro).

**Instalar una versión concreta.** El comando estándar instala la última versión estable; `--version` elige otra (lista: `--list-versions`). Las versiones preliminares se publican en el canal `dev` y se instalan con `--channel dev`:

```bash
# la última versión estable
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash
# una versión concreta (lista: --list-versions)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --list-versions
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --version 0.4.0
# la última versión preliminar (canal dev)
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/dev/install.sh | sudo bash -s -- --channel dev
```

**Menú interactivo.** Lanzado en un terminal sin opción de modo, el script presenta ToutPanel, detecta una instalación existente y propone: **instalar** (solo el panel; la pila se elige después en el asistente de configuración), opcionalmente en **modo nodo**; o, si el panel ya está presente, **actualizar**, **reinstalar por completo** o **desinstalar**. También pregunta por el **cortafuegos** (ToutPanel / externo / más tarde); ya no pregunta nada sobre la pila. Sin terminal (automatización, `--yes`), no pregunta: instala, o actualiza si el panel está presente (cortafuegos «más tarde»).

**Lo que hace el script:**

1. instala Python 3.9+ si es necesario y crea el entorno virtual `<home>/venv`;
2. **no instala ninguna pila** (ni servidor web, ni PHP, ni base de datos): elíjala después en el asistente de configuración o con `toutpanel stack`;
3. clona este repositorio en `<home>/src`, **verifica la suma SHA-256** del paquete wheel correspondiente al Python del sistema y lo instala;
4. crea una **cuenta de administrador** y una **URL de acceso secreta** aleatorias;
5. registra el **servicio systemd** `toutpanel`;
6. configura el **cortafuegos** según `--firewall`: `on` (ToutPanel lo gestiona y abre los puertos necesarios), `off` (cortafuegos externo: ninguna regla del sistema, lista de los puertos que abrir en el proveedor), pregunta en un terminal, y si no «más tarde» (no se toca nada);
7. configura **SELinux** (Alma, Rocky, RHEL, Fedora) o **AppArmor** (Debian, Ubuntu, SUSE);
8. muestra un resumen, guardado en `<home>/data/install-info.txt` (legible solo por root).

#### Opciones de `install.sh`

| Opción | Descripción | Por defecto |
|---|---|---|
| `--stack`, `--profile`, `--web`, `--php`, `--php-default`, `--php-ext`, `--php-fallback`, `--db`, `--redis`, `--accel`, `--ftp`, `--mail`, `--postgres`, `--dns`, `--security`, `--runtime`, `--tools`, `--install-mode`, `--roles`, `--stack-file`, `--no-tuning`, `--accept-litespeed-license`, `--waf bunkerweb` / `--waf safeline` / `--waf toutwaf` (sin `--waf-console`) | **opciones de pila: aceptadas pero ignoradas** (con una advertencia que indica el comando `toutpanel stack …` equivalente): el instalador solo instala el panel; la pila (servidor web, PHP, bases de datos, correo, DNS, WAF local…) se elige después en el asistente de configuración o con `toutpanel stack plan \| apply`, que toman las mismas opciones | sin efecto |
| `--firewall on\|off\|ask` | quién gestiona el cortafuegos: ToutPanel (`on`), un cortafuegos externo sin regla del sistema (`off`), pregunta (`ask`); sin terminal ni valor: «más tarde»; nunca modificado por una actualización | pregunta en un terminal |
| `--firewall-engine nft\|ufw\|firewalld\|csf\|iptables` | motor del cortafuegos gestionado por ToutPanel | detectado |
| `--dry-run` | muestra la distribución detectada, el directorio y los comandos previstos, sin modificar nada (sin root) | no |
| `--waf toutwaf --waf-console URL` | **ToutWAF remoto**: conecta el panel a un ToutWAF instalado en otro servidor (ninguna instalación local), con `--waf-origin-ip`, `--waf-origin-addr`, `--waf-cert-mode import\|acme`, `--waf-server-id`, `--waf-fingerprint` o `--waf-trust-first-use`, `--waf-restrict` (80 / 443 limitados a ToutWAF); el token se da mediante `--waf-token-file ARCHIVO` o `--waf-token-stdin` (nunca como argumento) | no |
| `--node` | modo **nodo** multiservidor: panel solo en HTTPS, token de alta, URL de la API y huella TLS mostrados (para introducir en el maestro: Sistema › Servidores › Añadir) | no |
| `--master URL` | con `--node`: URL del panel maestro | — |
| `--port N` | puerto **HTTP** del panel | `8888` |
| `--https-port N` | puerto **HTTPS** del panel (el panel escucha en HTTP **y** en HTTPS; certificado autofirmado al principio) | `8443` |
| `--version X.Y.Z` | instala esta versión publicada (también `vX.Y.Z`, `0.4.0b1` o `0.4.0-beta.1`; variable `TOUTPANEL_VERSION`); una versión preliminar implica el canal `dev`; versión no encontrada o sin wheel para su Python: parada antes de cualquier modificación con la lista de versiones; un descenso de versión pide confirmación (salvo `--yes`) | última del canal |
| `--list-versions` | enumera las versiones publicadas (la más reciente primero) y sale, sin instalar nada | |
| `--random-port` | puerto aleatorio entre 20000 y 39999 | |
| `--username NOMBRE` | nombre de la cuenta de administrador | `admin_xxxxxx` aleatorio |
| `--password CONTRASEÑA` | contraseña de administrador (visible en `ps` y en el historial del shell: prefiera las tres opciones siguientes) | 16 caracteres aleatorios |
| `TOUTPANEL_PASSWORD` | variable de entorno que da la contraseña (conservada por `sudo -E`); una opción prevalece sobre la variable | — |
| `--password-file ARCHIVO` | lee la contraseña en la primera línea de un archivo (en Linux, reservado a su propietario: `chmod 600`) | — |
| `--password-stdin` | lee la contraseña en la entrada estándar (primera línea; inutilizable con `curl \| bash`) | — |
| `--entrance /ruta` | entrada segura de la URL | `/tp_xxxxxxxxxx` aleatorio |
| `--home DIR` | directorio del panel (una instalación existente en el antiguo valor por defecto `/www/toutpanel` se detecta y se conserva) | `/var/toutpanel` |
| `--source DIR` | instalar desde una carpeta local (copia de este repositorio con `dist/`) | clon de la rama |
| `--branch NOMBRE` | rama Git que descargar | `main` |
| `--channel stable\|dev` | canal de actualización, guardado en el panel | `stable` |
| `--update` | actualiza una instalación existente (detectado automáticamente): copia de los datos, código nuevo, migración de la base de datos, reinicio | auto |
| `--reinstall` | fuerza una instalación completa aunque el panel esté presente | no |
| `--uninstall` | desinstala el panel (sitios y bases de datos conservados, datos del panel archivados) | no |
| `--yes`, `-y` | ninguna pregunta (menú y confirmaciones) | no |
| `--lang xx` | idioma del instalador e idioma inicial del panel: `en`, `fr`, `de`, `es`, `it`, `pt`, `nl`, `ru`, `zh`, `ar` | idioma del sistema, si no `en` |
| `--en`, `--fr`, `--de`, `--es`, `--it`, `--pt`, `--nl`, `--ru`, `--zh`, `--ar` | atajos de `--lang` | |
| `-h`, `--help` | muestra la ayuda del script | |

Solo se admite una fuente de contraseña a la vez (dos opciones se rechazan antes de cualquier modificación). Sin ninguna, un terminal interactivo propone «generar automáticamente (recomendado)» o «introducir» (sin eco, con confirmación); sin terminal o con `--yes`, se genera una contraseña y se muestra al final. Una contraseña suministrada no se muestra ni se escribe en el resumen ni en `install-info.txt`, y una actualización nunca la modifica.

**Valores de las opciones de `toutpanel stack`** (`install.sh` ya no las usa; `toutpanel stack plan` / `apply` las comprueban antes de cualquier modificación):

| Opción | Valores |
|---|---|
| `--web` | `nginx`, `apache`, `nginx-apache`, `caddy`, `openlitespeed` (`:1.9`, `:1.8`, `:1.7`), `litespeed` (`:6.3`, `:6.2`, `:6.1`, `:6.0`; LiteSpeed Enterprise, comercial, exige `--accept-litespeed-license`), `none`; `toutpanel stack apply` acepta los mismos valores |
| `--php` / `--php-default` / `--php-ext` | versiones separadas por comas (`8.3,8.4`, de 5.6 a 8.5) / versión por defecto / `minimal`, `standard`, `full` |
| `--db` | `mariadb` (`:10.6`, `:10.11`, `:11.4`, `:11.8`), `mysql` (`:8.4`, `:9.7`), `percona` (`:8.0`, `:8.4`), `postgresql` (`:13` a `:18`), `none` |
| `--accel` | `opcache`, `jit`, `apcu`, `redis`, `memcached`, `fastcgi-cache`, `varnish`, `brotli`, `zstd`, `http3`, `ioncube` |
| `--ftp` | `builtin`, `pureftpd`, `proftpd`, `vsftpd`, `sftp`, `none` |
| `--mail` | `postfix`, `postfix-clamav`, `postfix-light`, `exim`, `stalwart`, `modoboa`, `mailcow`, `relay`, `none` |
| `--dns` | `bind`, `powerdns`, `knot`, `external`, `none` |
| `--security` | `firewall`, `fail2ban`, `modsecurity`, `clamav`, `toutwaf` |
| `--runtime` / `--tools` | `nodejs`, `python`, `go`, `ruby`, `java`, `docker` / `certbot`, `git`, `composer`, `phpmyadmin`, `adminer`, `restic`, `goaccess` |
| `--install-mode` / `--roles` | `single-server`, `single-site`, `multi-site`, `multi-server` / `web`, `db`, `mail`, `dns` |

Un componente que no está disponible en la edición o el canal elegidos es rechazado limpiamente por `toutpanel stack`, sin instalar nada.

Ejemplos:

```bash
sudo bash install.sh                                   # instalación mínima: solo el panel
sudo bash install.sh --port 7443 --yes
sudo bash install.sh --firewall on --yes
sudo bash install.sh --username yo --password-file /root/contrasena.txt --entrance /mi-acceso
sudo bash install.sh --dry-run                          # simulación
sudo bash install.sh --node --master https://maitre.exemple.com:8888   # servidor gestionado por un maestro
# después de la instalación, componer e instalar la pila:
toutpanel stack plan --profile lamp
toutpanel stack apply --yes --profile lamp --php 8.3,8.4 --db mariadb:11.4
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --yes --random-port
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --channel dev
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --es   # instalador en español
```

#### Idioma del instalador

Los instaladores son **multilingües**: banner, menú y preguntas, pasos, advertencias, errores, ayuda, resumen e `install-info.txt` se muestran en uno de los **10 idiomas** siguientes, en **inglés por defecto**. El idioma elegido pasa a ser también el **idioma inicial del panel** (instalación y reinstalación); una línea bajo el banner indica el idioma elegido y su origen.

| Idioma | `--lang` | Atajo Linux | Windows |
|---|---|---|---|
| English *(por defecto)* | `en` | `--en` | `-Lang en` / `-En` |
| Français | `fr` | `--fr` | `-Lang fr` / `-Fr` |
| Deutsch | `de` | `--de` | `-Lang de` / `-De` |
| Español | `es` | `--es` | `-Lang es` / `-Es` |
| Italiano | `it` | `--it` | `-Lang it` / `-It` |
| Português | `pt` | `--pt` | `-Lang pt` / `-Pt` |
| Nederlands | `nl` | `--nl` | `-Lang nl` / `-Nl` |
| Русский | `ru` | `--ru` | `-Lang ru` / `-Ru` |
| 中文 | `zh` | `--zh` | `-Lang zh` / `-Zh` |
| العربية | `ar` | `--ar` | `-Lang ar` / `-Ar` |

Orden de prioridad, de mayor a menor:

| # | Fuente | Linux | Windows |
|---|---|---|---|
| 1 | opción de la línea de comandos | `--lang xx` o atajo (`--fr`…) | `-Lang xx` o atajo (`-Fr`…) |
| 2 | variable de entorno | `TOUTPANEL_LANG=fr` | `$env:TOUTPANEL_LANG = "fr"` |
| 3 | valor escrito en el script | `INSTALLER_LANG="fr"` al principio de `install.sh` | `$InstallerLang = "fr"` al principio de `install.ps1` |
| 4 | **detección** del idioma del sistema, si es uno de los 10 | `LC_ALL`, `LC_MESSAGES`, `LANG` | `Get-Culture` |
| 5 | inglés | | |

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo env TOUTPANEL_LANG=de bash
```

Variables de entorno reconocidas: `TOUTPANEL_LANG` (idioma del instalador), `TOUTPANEL_HOME` (directorio), `TOUTPANEL_REPO` (repositorio Git), `TOUTPANEL_BRANCH` (rama), `TOUTPANEL_CHANNEL` (`stable` o `dev`), `TOUTPANEL_VERSION` (versión concreta), `TOUTPANEL_PASSWORD` (contraseña de administrador), `TOUTPANEL_FIREWALL` / `TOUTPANEL_FIREWALL_ENGINE`, y una variable por opción de pila (`TOUTPANEL_PROFILE`, `TOUTPANEL_WEB`, `TOUTPANEL_PHP`, `TOUTPANEL_DB`, `TOUTPANEL_ACCEL`, `TOUTPANEL_FTP`, `TOUTPANEL_MAIL_ENGINE`, `TOUTPANEL_DNS`…).

<details>
<summary><b>Paquetes instalados según la distribución</b></summary>

- **Debian / Ubuntu**: `python3-venv`, `git`, `curl`, `unzip`, `tar`, `ca-certificates`. Los paquetes de la pila (`nginx`, `php8.x-fpm`, `certbot`, `composer`, `mariadb-server`, `redis-server`, `fail2ban`…; PHP multiversión mediante packages.sury.org en Debian o el PPA ondrej en Ubuntu) no los instala el script, sino `toutpanel stack apply`, cuando usted los elige.
- **AlmaLinux / Rocky / RHEL / Fedora**: `policycoreutils-python-utils`, `firewalld` (instalado con `--firewall on`: las imágenes cloud no tienen ni `firewalld` ni `nft`), y `epel-release` (+ CRB) solo si el panel debe compilarse; contextos SELinux declarados (`httpd_sys_rw_content_t` en `/www/wwwroot`, `httpd_log_t`, `var_log_t`, `cert_t`, `httpd_config_t`, `mail_spool_t`) y booleanos `httpd_can_network_connect`, `httpd_can_network_connect_db`, `httpd_can_sendmail`, `httpd_setrlimit` activados. Los paquetes de la pila (`nginx`, `php83-php-fpm`, `certbot`, `mariadb-server`, `redis` o `valkey` —Valkey en AlmaLinux 10—, `fail2ban`, `rspamd`…, con `remi-release` y el repositorio oficial `rspamd.com`) los añade después `toutpanel stack apply`.
- **Módulos Python opcionales** (no instalados por defecto): `pymongo` (MongoDB), `wsgidav` + `a2wsgi` (WebDAV), `geoip2` (GeoIP), `python3-saml` (SAML) — `/var/toutpanel/venv/bin/pip install "pymongo>=4.6"` y después `systemctl restart toutpanel`.

</details>

### Windows

En PowerShell **como administrador**:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 | iex
```

El script comprueba la versión de Windows y los permisos, instala **Python 3.12** si no hay ningún Python 3.9+, crea `C:\toutpanel\venv` e instala en él el panel, crea la cuenta de administrador y la URL secreta, añade las reglas de cortafuegos (puerto del panel, 80, 443, 21), crea la tarea programada **ToutPanel** (inicio automático como SYSTEM) y añade `C:\toutpanel\bin` al PATH.

Para instalar también la pila web (**Nginx** en `C:\nginx`, **PHP 8.5** supervisado por el panel, **MariaDB** como servicio de Windows):

```powershell
iwr -useb https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.ps1 -OutFile install.ps1
.\install.ps1 -Stack
```

| Opción | Descripción |
|---|---|
| `-Port 8888` | puerto **HTTP** del panel |
| `-HttpsPort 8443` | puerto **HTTPS** del panel |
| `-Version X.Y.Z` / `-ListVersions` | instalar una versión publicada concreta (variable `TOUTPANEL_VERSION`) / enumerar las versiones publicadas |
| `-Home C:\toutpanel` | directorio del panel |
| `-Stack` | instala Nginx, PHP 8.5, MariaDB |
| `-Username`, `-Password`, `-Entrance /x` | cuenta de administrador y URL secreta elegidas (`-Password` es visible en la lista de procesos: prefiera `$env:TOUTPANEL_PASSWORD`, `-PasswordFile ARCHIVO` o `-PasswordStdin`) |
| `-PythonVersion`, `-NginxVersion`, `-MariaDBVersion`, `-PhpVersion` | versiones descargadas |
| `-Source C:\ruta` / `-Branch main` | carpeta local (copia de este repositorio) / rama descargada |
| `-Update` / `-Reinstall` / `-Uninstall` | actualizar / reinstalarlo todo / desinstalar |
| `-Yes` | ninguna pregunta (automatización) |
| `-Lang xx` / `-En`, `-Fr`, `-De`, `-Es`, `-It`, `-Pt`, `-Nl`, `-Ru`, `-Zh`, `-Ar` | idioma del instalador e idioma inicial del panel (por defecto: idioma del sistema si es compatible, si no inglés; véase [Idioma del instalador](#idioma-del-instalador)); con `iwr … \| iex`: `$env:TOUTPANEL_LANG = "fr"` antes del comando |
| `-Help` | ayuda del script |

### Puertos que hay que abrir

| Puerto | Uso | Abierto por el instalador |
|---|---|---|
| **8888** (configurable) | interfaz del panel en **HTTP** | sí |
| **8443** (configurable) | interfaz del panel en **HTTPS** (certificado autofirmado al principio) | sí (vuelva a ejecutar el instalador o ábralo a mano en una instalación existente) |
| **80 / 443** | sitios web | no: se abren con el servidor web, cuando lo elija (si ToutPanel gestiona un cortafuegos activo) |
| 21 + 60000-60100 | FTP (integrado, o el motor elegido: rango pasivo del motor) | no: el 21 se abre con el FTP, cuando lo elija; abra usted el rango pasivo |
| 25, 465, 587, 143, 993, 110, 995, 4190 | correo (SMTP, IMAP, POP3, ManageSieve) | no: se abren con el servidor de correo, cuando lo elija (4190: que abrir para Sieve remoto) |
| 53 (UDP y TCP) | DNS (BIND, PowerDNS o Knot) si aloja sus zonas | no: Seguridad › Cortafuegos |
| 9443 / 7000 | consolas ToutWAF y SafeLine (9443), BunkerWeb (7000) | no: con el WAF, instalado después (`toutpanel waf install`) |
| 3306 / 5432 | acceso remoto a las bases de datos (opcional) | no: solo si lo activa |

No olvide el **cortafuegos de su proveedor de alojamiento** (grupo de seguridad): si bloquea los puertos del panel (8888 y 8443), el navegador no muestra nada. Con `--firewall off` (o el modo «Externo» de Seguridad › Cortafuegos), ToutPanel no toca ninguna regla del sistema y **enumera los puertos que hay que abrir** en el proveedor (`toutpanel firewall ports`, copia o descarga CSV en la interfaz); con `--firewall on`, los abre él mismo y una **salvaguarda de 60 s** anula cualquier cambio no confirmado que le cortaría el acceso.

## Primer arranque

Al final de la instalación, el script muestra un resumen (aquí tal como lo muestra el instalador en español):

```
╔══════════════════════════════════════════════════════════════════╗
║  ¡ToutPanel está instalado!                                      ║
╚══════════════════════════════════════════════════════════════════╝

  URL del panel (HTTP)      : http://203.0.113.10:8888/tp_dchwp7kmkf
  URL del panel (HTTPS)     : https://203.0.113.10:8443/tp_dchwp7kmkf   certificado autofirmado: la advertencia del navegador es normal
  Usuario                   : admin_gbhjkv
  Contraseña                : D9nYzTSKHbX8FTqC
  Asistente de configuración : https://203.0.113.10:8443/tp_dchwp7kmkf#/setup?token=npSj7xpVzJOI8weJl8R00AdQ18MHYn8YIJCbOYi43B8
  Este enlace (24 h, un solo uso) permite cambiar la dirección del panel, el usuario y la contraseña generados arriba.
  Nuevo enlace: toutpanel setup-link
  Pila de software          : no instalada: a elegir en el asistente de configuración (#/setup) o con toutpanel stack plan | apply
  Paso siguiente: elegir la pila de software (servidor web, PHP, bases de datos, correo, DNS…) en el asistente de configuración (enlace de arriba), o con: toutpanel stack plan | toutpanel stack apply

  Esta información se guarda en: /var/toutpanel/data/install-info.txt
  La URL contiene la entrada segura: sin ella, el panel responde 404.
```

1. **Anote la URL completa** (HTTP y HTTPS): contiene la **entrada segura** (`/tp_…`). Sin ella, el panel responde `404 Not Found`, lo que lo hace invisible a los barridos de puertos. `toutpanel info` la vuelve a mostrar. El certificado HTTPS es **autofirmado** al principio: la advertencia del navegador es normal; el asistente de configuración se abre en HTTPS para que su token no circule en claro.
2. **Abra el enlace «Asistente de configuración»** (`#/setup?token=…`, válido 24 h, un solo uso): en **nueve pasos** y sin iniciar sesión, sustituya los valores generados por los suyos (nombre de usuario, contraseña, puerto, entrada segura, nombre de host, idioma, modo, tema, color principal y densidad), después **elija el perfil de su servidor y componga su pila** (perfil, composición con esquema de arquitectura, resumen e instalación reanudable) y **quién gestiona el cortafuegos** (ToutPanel, externo o más tarde). ¿Enlace caducado? `toutpanel setup-link` genera uno nuevo. El asistente sigue accesible una vez iniciada la sesión (inicio › Accesos rápidos).
3. **Proteja la cuenta**: doble autenticación (TOTP) y, si es posible, una llave de seguridad WebAuthn; IP autorizadas si tiene una IP fija; certificado HTTPS reconocido (Ajustes › Acceso e interfaz, Let's Encrypt si un dominio apunta al servidor) y, si lo desea, redirección de HTTP a HTTPS.
4. **Cree un primer sitio**: Sitios web › Nuevo sitio (o el botón **Asistente** para sitio + base de datos + certificado + buzones de correo), apunte el DNS al servidor y después candado › Let's Encrypt y «Forzar HTTPS».
5. **Active las protecciones**: WAF › Aplicar (o WAF › Motor › Instalar ToutWAF en la edición Profesional), reglas del cortafuegos (Seguridad › Cortafuegos), copia de seguridad diaria programada, alertas (Ajustes › Alertas).
6. **Verifique el servidor**: Sistema › Diagnóstico (844 comprobaciones, correcciones automáticas con vista previa) y, en cada página, el botón **Asistente** para configurar paso a paso un sitio, una base de datos, un buzón de correo, una copia de seguridad o el cortafuegos con una prueba real al final.
7. **Haga evolucionar la pila** en cualquier momento: Ajustes › Pila de software (estado real, adición de un componente, de una versión de PHP, de un motor), página Aceleradores, pestañas Motor de las páginas FTP, DNS y Servidor de correo.

## Actualización

Todos los métodos conservan cuentas, ajustes, sitios, bases de datos y software.

- **Desde el panel**: **Actualizaciones › Panel** muestra la versión instalada, el canal seguido, las versiones disponibles y las notas de versión. **Actualizar** guarda primero `settings.json`, la base de datos del panel y la versión actual (`<home>/data/updates/<fecha>/`), instala el wheel de la nueva versión, migra la base de datos y reinicia; el panel comprueba después su salud y **vuelve solo a la versión anterior** si falla. **Volver a la versión anterior** sigue disponible en cualquier momento.
- **En línea de comandos**:

  ```bash
  toutpanel update --check              # versión instalada, versión disponible, notas de versión
  toutpanel update                      # instalar la versión del canal seguido
  toutpanel update --channel dev        # seguir la rama de desarrollo
  toutpanel update --rollback           # volver a la versión anterior (--restore-data: los datos también)
  ```

- **Con el script de instalación**: al ejecutarlo de nuevo en un servidor ya equipado, `install.sh` pasa al modo actualización (copia de `data/` en `<home>/backup/panel-update-<fecha>/`, nuevo wheel, `toutpanel migrate`, reinicio). La pila no se toca (el instalador ya no instala ninguna; para cambiarla, use `toutpanel stack` o Ajustes › Pila de software); el cortafuegos existente nunca se modifica. En Windows: `.\install.ps1 -Update`.

## Desinstalación

```bash
curl -sSL https://repo.qu3ntin.com/toutpanel/toutpanel/-/raw/main/install.sh | sudo bash -s -- --uninstall
```

Elimina el servicio, `/var/toutpanel` (o la instalación detectada, p. ej. `/www/toutpanel`: panel, entorno Python, registros, certificados), `/usr/local/bin/toutpanel` y las configuraciones Nginx / Apache generadas por el panel. Los datos del panel se archivan primero en `/root/toutpanel-backup-<fecha>.tar.gz`. **Los sitios (`/www/wwwroot`), las bases de datos y el software de la pila permanecen en su sitio.** Añada `--yes` para no confirmar.

En Windows: `.\install.ps1 -Uninstall` (datos archivados en `C:\toutpanel-backup-<fecha>.zip`, sitios movidos a `C:\toutpanel-wwwroot-<fecha>`, Nginx, PHP y MariaDB conservados).

## Instalación manual desde un wheel

Para entornos particulares, sin el script. Elija el wheel que corresponda a su intérprete (`cp311` para Python 3.11, etc.):

```bash
git clone --depth 1 https://repo.qu3ntin.com/toutpanel/toutpanel.git /var/toutpanel/src
python3 -m venv /var/toutpanel/venv
. /var/toutpanel/venv/bin/activate          # Windows: venv\Scripts\activate
TAG=$(python -c 'import sys;print(f"cp{sys.version_info[0]}{sys.version_info[1]}")')
(cd /var/toutpanel/src/dist && sha256sum -c --ignore-missing SHA256SUMS)
pip install /var/toutpanel/src/dist/toutpanel-*-$TAG-none-any.whl
# o, para Python 3.12: pip install dist/toutpanel-0.9.13-cp312-none-any.whl
export TOUTPANEL_HOME=/var/toutpanel         # Windows: $env:TOUTPANEL_HOME="C:\toutpanel"
toutpanel setup --username admin --password 'MiContrasena' --entrance /mi-acceso
toutpanel run
```

Mantener el clon en `<home>/src` permite después `toutpanel update` (canales y vuelta atrás). `toutpanel service install` crea el servicio systemd (o la tarea programada de Windows).

## Solución de problemas

| Síntoma | Solución |
|---|---|
| `404 Not Found` al abrir el panel | la URL no contiene la entrada segura: `toutpanel info` muestra la URL completa; `toutpanel entrance /nueva-ruta` la cambia |
| el navegador no muestra nada en el puerto del panel | cortafuegos del proveedor cerrado, o puerto modificado: abra el puerto, compruébelo con `toutpanel info`; `toutpanel port N` para cambiarlo |
| contraseña perdida o 2FA inaccesible | `toutpanel passwd` (nueva contraseña generada) o `toutpanel passwd 'Nueva' --disable-2fa` |
| el panel no arranca | `systemctl status toutpanel`, `journalctl -u toutpanel -n 50` y `<home>/logs/panel.log`; `toutpanel check` para el diagnóstico de la máquina |
| `El panel no responde en el puerto … tras 30 s.` | arranque lento o fallido: mismos registros, después `systemctl restart toutpanel` |
| `[ToutPanel] Error en la línea N (código C): …` | un comando del instalador ha fallado (repositorio, paquete, servicio): corrija la causa y vuelva a ejecutar con `--update` |
| `Se requiere Python 3.9+.` o ningún wheel para este Python | instale `python3.11` o `python3.12` (paquete de la distribución) y vuelva a ejecutar |
| sitio o PHP rechazado en Alma / Rocky / RHEL / Fedora | SELinux: `toutpanel selinux` vuelve a declarar los contextos (sobre todo tras un cambio de directorio) |
| un servicio o un sitio falla sin mensaje claro con SELinux | `ausearch -m avc,user_avc -ts recent` enumera las denegaciones, y después `audit2why` las explica (`ausearch -m avc,user_avc -ts recent \| audit2why`); el laboratorio `scripts/lab/alma_selinux.sh` del repositorio de desarrollo reproduce el recorrido validado |
| un servicio no responde, un sitio no se muestra, los correos no llegan | Sistema › Diagnóstico: perfiles «Mi sitio no se muestra» y «Mis correos no llegan», o `toutpanel diag run --profile …` |
| Windows: «Ejecute PowerShell como administrador.» | clic derecho › Ejecutar como administrador; `Set-ExecutionPolicy Bypass -Scope Process -Force` antes del script |

### Comandos útiles

```
toutpanel info                      URL completa, usuario, contraseña inicial
toutpanel check                     diagnóstico: SO, Python, permisos, systemd, SELinux, cortafuegos, servidor web, PHP, MariaDB, puerto
toutpanel setup-link                nuevo enlace al asistente de configuración (24 h, un solo uso)
toutpanel passwd [CONTRASEÑA] [--disable-2fa]
toutpanel username NOMBRE           renombrar al administrador
toutpanel port N                    cambiar el puerto (requiere reinicio)
toutpanel entrance [/ruta]          definir o desactivar la entrada segura
toutpanel ssl on|off                HTTPS del panel (certificado autofirmado)
toutpanel start|stop|restart|status
toutpanel service install|uninstall
toutpanel selinux | apparmor        contextos SELinux / perfiles AppArmor
toutpanel php install|remove VERSION [--extensions a,b]
toutpanel waf status|install|remove|sync [toutwaf|bunkerweb|safeline]
toutpanel waf update|links|doctor toutwaf   actualización, enlaces de la consola, diagnóstico de ToutWAF
toutpanel waf connect|disconnect toutwaf    conectar / desconectar un ToutWAF remoto (token mediante TOUTPANEL_WAF_TOKEN o entrada estándar)
toutpanel stack profiles|plan|apply|status  compositor de pila (--profile, --web, --php, --db… ; plan y --dry-run no modifican nada)
toutpanel firewall status|mode|enable|ports cortafuegos: modo panel / externo, puertos que abrir en el proveedor
toutpanel compat [--json]           distribuciones admitidas y nivel de este servidor
toutpanel accel …                   aceleradores (Varnish, Memcached, JIT, Zstandard, HTTP/3)
toutpanel ols|caddy|litespeed …     servidores web alternativos: status, install, switch, test, reload, unsupported
toutpanel runtimes list|install|remove   versiones de Node.js, Python, Go, Java, Ruby, .NET
toutpanel isolation status|sync|restart  aislamiento de cuentas (PHP-FPM por cuenta, jaulas)
toutpanel diag list|run|fix|report|runs  Diagnóstico (--category, --profile, --json)
toutpanel cron list|add|del|run|backend  tareas programadas y planificador (interno, temporizadores systemd, cron)
toutpanel backup list|run|restore|encryption|decrypt|extract|restore-server
toutpanel dns engine [NOMBRE] | mail engine [NOMBRE]   motor DNS / de correo (con --dry-run y --rollback)
toutpanel update [--check] [--channel stable|dev] [--rollback]
toutpanel node enroll [--master URL] | status
toutpanel licence status|activate CLAVE|deactivate|refresh
toutpanel site|account|db|mail|dns|ftp|task …   comandos de negocio (--json)
```

Referencia completa: [Línea de comandos](https://toutpanel.com/docs/reference/cli/) · [API REST](https://toutpanel.com/docs/reference/api/) · [Códigos de error](https://toutpanel.com/docs/reference/codes-erreur/).

## Canales

| Canal | Contenido | Instalación | Después |
|---|---|---|---|
| **stable** (por defecto) | última versión publicada, etiqueta `vX.Y.Z` en la rama [`main`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/main) | `install.sh` | Actualizaciones › Panel o `toutpanel update` |
| **dev** | rama [`dev`](https://repo.qu3ntin.com/toutpanel/toutpanel/-/tree/dev): novedades aún no publicadas, sin garantía | `install.sh --channel dev` | `toutpanel update --channel stable` para volver |

## Limitaciones conocidas

Para ser transparentes sobre lo que está menos cubierto. Los detalles por función figuran en las [secciones](#funcionalidades) y en la tabla [Qué se ha probado de verdad, simulado o sin probar](#qué-se-ha-probado-de-verdad-simulado-o-sin-probar).

**Plataformas y distribuciones**

- Las pruebas de funciones se han hecho en **Ubuntu 24.04**. El recorrido completo de instalación (instalador mínimo, pila estándar Nginx + PHP + MariaDB, sitio, SSL autofirmado, actualización del sistema, reinicio, desinstalación) se ha ejecutado con éxito en máquinas virtuales QEMU con **Ubuntu 22.04, Ubuntu 24.04, Debian 12 y Debian 13** (sin aceleración por hardware, por tanto sin medidas de rendimiento; un solo nodo; imagen «cloud» mínima). **AlmaLinux 9.8 y 10.2 con SELinux Enforcing** se validaron en un laboratorio anterior (4 de octubre de 2026: 69/69 y 68/68 comprobaciones, 0 denegaciones AVC, reinicio incluido), antes del instalador mínimo: ese recorrido debe repetirse. **AlmaLinux 8, Rocky Linux, RHEL, CentOS Stream, Fedora, openSUSE, Alpine, Arch, Amazon Linux, Debian 11 y Ubuntu 26.04 están reconocidos pero aún no validados: sus pruebas están en curso.** El nivel «completo» de las distribuciones es el nivel **previsto**, no una garantía. Apache, OpenLiteSpeed, Caddy, Exim, ProFTPD, vsftpd, PostgreSQL, multiservidor, ToutWAF, Docker y el aislamiento PHP-FPM por cuenta con SELinux no están cubiertos por estos laboratorios (varios se probaron por separado en Ubuntu 24.04: véase la tabla). La arquitectura `aarch64` no se ha validado. Una máquina real, otra política SELinux (MLS, personalizada) o módulos de terceros pueden producir otras denegaciones (`ausearch -m avc,user_avc -ts recent` y después `audit2why`). Valide en un servidor de pruebas antes de pasar a producción. Arch, Alpine, openSUSE y Amazon Linux funcionan en **nivel reducido** (PHP del sistema, una sola versión, sin repositorios de terceros), **sin haber sido probados**.
- **ARM64**: el panel compilado es portable y sus dependencias existen para ARM64, pero no se ha validado ninguna instalación completa en esta arquitectura. Las arquitecturas de 32 bits están en nivel reducido.
- **Windows** está menos probado que Linux: sin servidor de correo, sin `chmod` en el gestor de archivos, PHP ejecutado como `php-cgi` por el panel, sin aislamiento por usuario del sistema, servicio PHP-FPM por cuenta ni jaula, sin límites cgroups, tareas programadas de los clientes rechazadas, IIS admitido de forma básica (prefiera Nginx), terminal simplificado sin el módulo `pywinpty`, compositor de pila reservado a Linux, **sin LiteSpeed Enterprise** (`-AcceptLitespeedLicense` se rechaza).

**Canal estable y canal de desarrollo** (la versión estable no incluye ninguna función experimental)

- **Reservado al canal de desarrollo**: la instalación de ToutWAF por la pila (nunca probada con un ToutWAF real) y los módulos del Store beta o generados. En la versión estable están ocultos y se rechazan en todas partes: API (403, `error.code = experimental_unavailable`), línea de comandos (código de salida 3), asistente y compositor de pila; la vinculación a un ToutWAF existente sigue siendo posible. Apache + mod_php está **disponible y es estable** (probado de verdad en AlmaLinux 10, `toutpanel modphp enable`). **Probados de verdad y luego pasados a estable** en AlmaLinux 9 y Debian 12 (contenedores systemd, informes en `scripts/lab/reports/`): Caddy, Varnish, MySQL (distribución y repositorio de Oracle), Percona Server, Gitea, LiteSpeed Enterprise (prueba oficial de 15 días) y el webmail SOGo; el perfil «LAMP clásico» sigue con MariaDB. Ya no son experimentales desde la 0.6.1, tras pruebas reales en Ubuntu 24.04 (sin systemd; familia Red Hat e IPv6 sin probar): OpenLiteSpeed, LSCache, HTTP/3, Zstandard (necesita un módulo de Nginx ausente de los paquetes estándar), la inyección de etiqueta de Matomo (Nginx), Exim, Pure-FTPd, ProFTPD, vsftpd, solo SFTP, SpamAssassin con amavis (Debian / Ubuntu), phpMyAdmin, Adminer y el runtime .NET.
- **LiteSpeed Enterprise**: producto comercial. Probado de verdad con la prueba oficial de 15 días (clave descargada sin cuenta) en AlmaLinux 9 y Debian 12: LiteSpeed 6.3.7 instalado con el instalador oficial, licencia de prueba validada por LiteSpeed Technologies, vhost, LSPHP, `.htaccess`, recarga suave, HTTPS, vuelta a Nginx y desinstalación (36 comprobaciones en cada uno de los dos sistemas, informe `scripts/lab/reports/litespeed-2026-10-24.md`). Reservas: desde el entorno aislado de pruebas solo se llegaba al servidor de licencias mediante un relé de transporte (`scripts/lab/license_shim.py`, que no fabrica ninguna respuesta); no se probó la licencia Starter (gratuita) ni una de pago; el WAF integrado, ModSecurity, el filtrado por país y el límite de conexiones no son compatibles; `aarch64`, SELinux activo y HTTP/3 no ejecutados; se rechaza la actualización de una instalación de LiteSpeed existente. Instalación: `toutpanel stack apply --web litespeed[:6.3] --accept-litespeed-license` (opción **obligatoria**; `install.sh` ya no instala servidor web y la ignora); solo Linux, **Windows no gestiona LiteSpeed**. Enterprise nunca se instala sin licencia (número de serie, eventualmente leído de un archivo con `--license-file`, o prueba oficial solicitada explícitamente); sin licencia, `toutpanel litespeed install --edition free` (o `--web litespeed:free`) instala OpenLiteSpeed, la edición gratuita de LiteSpeed.
- **Caddy**: probado de verdad con Caddy 2.11 en AlmaLinux 9 (COPR) y Debian 12 (repositorio apt oficial): instalación, PHP-FPM, SSL (certificado autofirmado), HTTP/3, recarga sin corte, actualización, vuelta a Nginx y desinstalación (30 comprobaciones en cada sistema, informe `scripts/lab/reports/caddy-2026-10-24.md`), y en Ubuntu (HTTP, HTTPS, HTTP/2, HTTP/3, PHP-FPM, proxy, mantenimiento); **no ejecutado** en Fedora, Arch, Alpine y SUSE, ni con una emisión ACME real; el WAF integrado, ModSecurity, el filtrado por país, el límite de conexiones, la caché FastCGI, Brotli, `.htaccess` y las directivas de Nginx / Apache no se reproducen (lista mostrada por `toutpanel caddy unsupported`). Versión mínima: Caddy 2.8 (las versiones 2.6 y 2.7 se rechazan).
- **OpenLiteSpeed**: el WAF integrado del panel, ModSecurity, el filtrado por país y el límite de conexiones por sitio no se aplican (lo señala la interfaz); coloque un WAF externo delante. Distribuciones: Debian / Ubuntu y familia Red Hat 8 a 10.

**Seguridad y aislamiento**

- **El aislamiento de cuentas es un equivalente PARCIAL de CageFS**: usuario del sistema por cuenta, servicio PHP-FPM por cuenta (opción), endurecimiento systemd y jaula del sistema de archivos (bind mounts + bubblewrap); el kernel y la red siguen compartidos. Los límites cgroup cubren las peticiones PHP **solo** con el servicio PHP-FPM por cuenta (opción, desactivada por defecto); el límite de conexiones simultáneas solo se aplica con Nginx. **Sin probar**: SELinux enforcing con la jaula, cgroups v2 reales con límites aplicados, un servidor completo bajo un systemd real.
- **WAF integrado**: se apoya en las directivas nativas de Nginx / Apache y **no analiza el cuerpo de las peticiones POST**; para una inspección completa, añada ToutWAF (recomendado), ModSecurity + OWASP CRS, BunkerWeb o SafeLine (edición Profesional). ToutWAF (consola, modo remoto), BunkerWeb y SafeLine no se han probado con servicios reales.
- **Antimalware**: ImunifyAV / Imunify360 nunca los instala el panel (productos de terceros con licencia) y su integración se probó con una CLI simulada; Linux Malware Detect se instala a mano.
- **Cortafuegos**: un cortafuegos externo no es visible para el panel (los bloqueos de Fail2ban siguen siendo locales); la salvaguarda protege de la pérdida de acceso de red pero no sustituye la consola de rescate de su proveedor de alojamiento.
- **Accesibilidad**: el panel **aspira** a las WCAG 2.1 AA pero **no se ha realizado ninguna auditoría completa**; la conformidad AA no está demostrada.

**Correo, DNS, SSL**

- **Correo**: un servidor de correo fiable requiere una IP pública fija, un DNS inverso correcto y los puertos 25 / 465 / 587 no bloqueados por el proveedor; Exim no tiene seguimiento de mensajes ni listas de distribución; el límite de envío del `mail()` de PHP no cubre un script que llame directamente a `sendmail` o abra una conexión SMTP; BIMI: cadena del VMC sin verificar; DANE: firma DNSSEC sin verificar; los informes DMARC recibidos no se analizan.
- **DNS**: las API de los proveedores (Cloudflare, OVH, Route 53, PowerDNS) y el clúster de servidores secundarios solo se han probado con simulaciones; la rotación de claves DNSSEC de PowerDNS se hace fuera del panel; el PTR en el proveedor de IP no se automatiza.
- **SSL**: no se ha ejecutado ninguna emisión real ante Let's Encrypt, ZeroSSL o Buypass (pruebas con Pebble); DNS-01 exige que la zona esté gestionada por el panel.

**Bases de datos, archivos, aplicaciones**

- **Bases de datos**: PostgreSQL y la capa de administración SQL de MariaDB / MySQL se prueban con un ejecutor simulado; MySQL de Oracle y Percona nunca se han instalado con el gestor de paquetes (su funcionamiento bajo el panel se probó en instancias privadas); las credenciales root de los motores se guardan en claro en `settings.json` (permisos 0600); `mongodump` expone la contraseña como argumento de comando; pgAdmin no está integrado (Adminer sirve PostgreSQL).
- **Módulos opcionales**: MongoDB (`pymongo`), WebDAV (`wsgidav` + `a2wsgi`), GeoIP (`geoip2` + base de datos MaxMind) y SAML (`python3-saml`) requieren instalar un módulo Python adicional (véase [Instalación completa](#instalación-completa)).
- **Runtimes**: Go y Java simulados (.NET 8 probado de verdad), Ruby sin compilar, unidades systemd de aplicaciones no arrancadas de verdad; **Matomo** (estadísticas) probado solo con una instancia 5.14 real (inyección Nginx); instalaciones de CMS probadas con descargas simuladas, salvo WordPress (instalación real); GitHub y GitLab reales nunca contactados.
- **Tareas programadas**: temporizadores systemd nunca disparados de verdad; con el planificador interno, no se ejecuta nada cuando el panel está detenido.

**Copias de seguridad, migración, alta disponibilidad**

- **Copias de seguridad**: restic, S3, Backblaze B2 y rclone nunca se han ejecutado contra servicios reales; rsync y Borg 1.2.8 probados en local y mediante un `sshd` efímero, nunca hacia un servidor remoto; el nombre de un archivo cifrado está en claro; rsync «tree» está en claro; el «servidor completo» no incluye ni el sistema, ni los paquetes, ni los propietarios de los archivos.
- **Migración**: los importadores cPanel, Plesk y DirectAdmin solo se han probado con archivos fabricados; la transferencia entre servidores nunca se ha probado en dos servidores físicos; Maildir mediante archivo HTTPS; modo en caliente limitado a sitios, bases de datos y zonas.
- **Multiservidor y alta disponibilidad**: probados con nodos y servicios simulados; **no se ha probado entre dos máquinas reales ninguna conmutación VRRP, ninguna replicación Dovecot o de bases de datos, ningún volumen GlusterFS ni montaje NFS**; el panel maestro y el frontal de un grupo web siguen siendo únicos; la suspensión de una cuenta en el maestro no se propaga a sus cuentas espejo; el WAF externo y las estadísticas se configuran en cada nodo.

**Comercial, idiomas, documentación**

- **Facturación y pasarelas**: Stripe y PayPal nunca probados contra los servicios reales; las 200 pasarelas del Marketplace están «generadas» (nunca probadas con el servicio real); el módulo WHMCS solo se ha ejecutado en un simulador; Blesta y HostBill solo mediante pruebas unitarias con clases falsas; solo FOSSBilling, WooCommerce, PrestaShop y Easy Digital Downloads se han ejecutado en la plataforma real.
- **Idiomas**: «10 idiomas» designa la **interfaz**, los mensajes del servidor y los instaladores. La **documentación** existe en cada uno de los 9 idiomas distintos del francés, inglés incluido; a 14 de noviembre de 2026, las guías recientes de motores de correo aún no están traducidas y unas veinte páginas (sobre todo las referencias generadas) están marcadas «traducción posiblemente obsoleta» (`scripts/docs_i18n.py status`). Las páginas de referencia generadas (mensajes del servidor…) dejan en francés los mensajes aún no traducidos. Algunos mensajes del servidor compuestos dinámicamente siguen en francés.
- **Cumplimiento**: «alojamiento de datos localizado» es un simple campo informativo, sin restricción técnica; la retención por defecto de los registros (90 días) debe ampliarse si tiene una obligación legal más larga.
- **API y CLI**: la CLI no cubre toda la API.

## Versiones y descargas

**Version 0.6.1** (2026-10-11) — **canal estable sin funciones experimentales, LiteSpeed gratuito y pruebas reales**: la versión estable ya no incluye ninguna función experimental (Caddy, LiteSpeed Enterprise, Varnish, MySQL de Oracle, Percona Server, SOGo, la instalación de ToutWAF por la pila y los módulos beta o generados del Store están reservados al canal de desarrollo: invisibles, rechazados por la API con el código 403 `experimental_unavailable` y por la línea de comandos con el código 3); LiteSpeed gratuito incluido: `toutpanel litespeed install --edition free` (o `--web litespeed:free`) instala OpenLiteSpeed, y LiteSpeed Enterprise ya nunca se instala sin licencia; el recorrido completo de instalación (instalador mínimo, panel, pila estándar, sitio PHP con base de datos, SSL autofirmado, actualización del sistema, reinicio, desinstalación) se ha ejecutado en máquinas virtuales QEMU con **Ubuntu 22.04, Ubuntu 24.04, Debian 12 y Debian 13**, lo que reveló y permitió corregir varios defectos (bloqueo de apt mantenido en el primer arranque, Fail2ban sin registro syslog en Debian, desinstalación, plazo de la actualización del sistema); pruebas reales retiran la etiqueta «experimental» de OpenLiteSpeed, LSCache, HTTP/3, Zstandard, la inyección de la etiqueta de Matomo, Pure-FTPd, ProFTPD, vsftpd, solo SFTP, Exim + Dovecot, SpamAssassin (amavis), phpMyAdmin, Adminer y el runtime .NET, con numerosos defectos corregidos (Caddy sin systemd, cambio a OpenLiteSpeed, antispam de amavis, restauración en MySQL 9, descargas interrumpidas…); páginas de error predeterminadas y página «servidor sin sitio» también con Caddy y OpenLiteSpeed; los ajustes de la antigua pila predeterminada recuperados por el compositor. Demostrado de verdad en Ubuntu 22.04 y 24.04 y Debian 12 y 13 (máquinas virtuales sin aceleración por hardware, un solo nodo, pila estándar); AlmaLinux, Rocky Linux, Fedora, openSUSE, Alpine, Arch, Debian 11, Ubuntu 26.04 y Windows están **reconocidos pero aún no validados (pruebas en curso)**; nunca se han probado un ToutWAF real ni una licencia validada de LiteSpeed Enterprise; no se anuncia ninguna tasa de detección sobre malware real.

**Version 0.6.0** (2026-10-10) — **asistente, seguridad de los sitios y presentación rediseñados**: elección de la protección (ToutWAF, WAF del panel o ninguna) desde el inicio del asistente; el panel solo ofrece ya lo que realmente se instala en la distribución (matriz leída en los repositorios de Debian, Ubuntu, AlmaLinux, Rocky, Fedora, Alpine…, con el motivo y la alternativa); WAF reforzado (OWASP CRS 4.x, parches virtuales, reputación de IP) y antimalware con autoprueba; páginas predeterminadas de los sitios rediseñadas y personalizables; phpMyAdmin y Adminer sin nombre de dominio, con inicio de sesión único; logotipo y pantalla de carga de ToutPanel, menú contraído centrado; instalador reducido al panel solo (la pila se instala después con el asistente o `toutpanel stack`); correcciones de maquetación (terminal en árabe, móvil) y de traducción (≈ 600 textos de catálogo y 305 textos de asistentes) procedentes de un banco de pruebas de 947 vistas y 1030 llamadas a la API. Demostrado de verdad en Ubuntu 24.04; AlmaLinux, Rocky, Debian, Windows y un ToutWAF real nunca se han probado con esta versión; no se anuncia ninguna tasa de detección sobre malware real.

**Version 0.5.6** (2026-10-09) — **todos los destinos de copia de seguridad que necesita un panel grande**: Azure Blob, Google Cloud Storage, OpenStack Swift, servidor REST de restic, WebDAV (Nextcloud, ownCloud, SharePoint), SMB, OneDrive, Dropbox, Box, pCloud y unos quince proveedores S3 (Wasabi, Cloudflare R2, Scaleway, OVH, Hetzner…); inicio: recursos del servidor en dos líneas sin parpadeo y una línea Analytics en los contadores; **edición Personal: 3 sitios** (los sitios existentes siguen activos); la contraseña inicial ya no se escribe en el diario de systemd; los enlaces «Abrir ToutWAF» incluyen ahora la ruta secreta de la consola. Demostrado de verdad (restic 0.16 y rclone 1.60): carpeta local, servidor REST, WebDAV, FTP, SFTP, S3 (servidor moto) y SMB (Samba); Azure, Google Cloud Storage, Swift, OneDrive, Dropbox, Box, pCloud y los proveedores S3 citados nunca se han probado contra el servicio real.

**Version 0.5.5** (2026-10-09) — **las actualizaciones del sistema lanzadas desde el panel ya no se bloquean** por la unidad systemd (`RestrictSUIDSGID`, `ProtectClock`, `ProtectKernelTunables` eliminadas): caso observado, `dnf upgrade sudo` fallaba en AlmaLinux 10. Las instalaciones existentes se reparan sin reinstalar (archivo complementario escrito por el panel), los comandos de paquetes pasan por `systemd-run` cuando el panel está restringido y el fallo se explica. Demostrado con un systemd real y dpkg; rpm, dnf y AlmaLinux reales no probados aquí.

**Version 0.5.4** (2026-10-06) — **el puerto HTTPS del panel se abre automáticamente** en un cortafuegos ya activo (caso observado: AlmaLinux 10 con `firewalld`, instalación dirigida por ToutWAF, panel inaccesible); nuevo comando `toutpanel firewall open-panel`, estado del puerto en `firewall status` y `waf status`, bloque `firewall` en `--result-json`. Un `--firewall off` o `--firewall later` explícito sigue respetándose, con una advertencia. Demostrado por simulación: no se probó ningún AlmaLinux, Debian ni Ubuntu real.

**Version 0.5.3** (2026-10-06) — peticiones del equipo de ToutWAF tras pruebas reales en AlmaLinux 10: aplicación de **una sola zona DNS** con el token de ToutWAF (`dns.zone_apply`, solo las zonas creadas por el mismo token) y **versión de PHP determinista** en la instalación (ya no hay retroceso silencioso a 8.3 tras un error de red; `--php-fallback` lo permite; `stack.php` en `--result-json`). No se probó nada contra un ToutWAF real ni un repositorio Remi real: comportamiento demostrado por simulación.

**Version 0.5.2** (2026-10-06) — **PHP 8.5** compatible de forma nativa y propuesto por defecto en las **nuevas** instalaciones (recurre a 8.4 y luego a 8.3 si el repositorio de la distribución no lo publica; no se modifica ningún sitio ni pila existente), OPcache integrado gestionado correctamente, catálogo de extensiones e instaladores corregidos según los repositorios. No se probó una instalación real de PHP 8.5: solo se comprobaron los metadatos de los repositorios.

**Version 0.5.1** (2026-10-06) — peticiones del equipo de ToutWAF tras pruebas reales de instalación: huella del certificado del panel en el latido, `--waf-strict`, `toutpanel uninstall`, `toutpanel waf connect --json` y `--lang`, errores de la API más claros (`Retry-After`, dirección rechazada), enlace directo a la pestaña SSL de un sitio, comprobación del proxy de confianza, opciones del instalador publicadas.

**Version 0.5.0** (2026-10-06) — sección **Analytics** (visitantes en línea, mapa mundial, geolocalización DB-IP), **integración con ToutWAF** (creación de sitios, SSL gestionado desde ToutWAF, sección «Servidor web», capacidades de la API, progreso de las tareas), correcciones de seguridad (tokens de API, registros, clave privada TLS, Analytics), traducciones a los 10 idiomas.

**Version 0.4.0** (2026-10-04) — escucha HTTP y HTTPS simultánea, instalación de una versión concreta, `/var/toutpanel` por defecto, **cortafuegos** gestionado por el panel o externo, **compositor de pila** y asistente de configuración en 9 pasos, motores **FTP, DNS y de correo**, servidores web **OpenLiteSpeed, Caddy y LiteSpeed Enterprise** y **aceleradores** (experimentales en parte), **ToutWAF remoto**, **aislamiento de cuentas** (equivalente parcial de CageFS), **runtimes por sitio**, **copias de seguridad cifradas, incrementales, rsync y Borg**, **mensajería** ampliada (DMARC, BIMI, DANE, `mail()` de PHP limitado, SpamAssassin, SOGo), **migración** ampliada, **alta disponibilidad** (IP flotante, almacenamiento compartido, correo replicado), **Diagnóstico de 844 comprobaciones**, **16 asistentes guiados**, mensajes del servidor traducidos, **Marketplace de 800 módulos**, compatibilidad ampliada de distribuciones, instalador multilingüe con opciones de pila. Versión estable anterior: 0.3.1 (CMS, ToutWAF, tema Horizon). Notas completas en [CHANGELOG.md](CHANGELOG.md), que el panel también muestra antes de una actualización.

| Archivo | Contenido |
|---|---|
| `install.sh`, `install.ps1` | instaladores de Linux y Windows |
| `dist/toutpanel-0.9.13-cp3XY-none-any.whl` | el panel, **un wheel por versión de CPython**: `cp39`, `cp310`, `cp311`, `cp312`, `cp313`, `cp314` (de 20 a 28 MB cada uno, solo bytecode, portables Linux / Windows) |
| `dist/manifest.json` | versión, fecha de construcción, versiones de Python admitidas, tamaño y SHA-256 de cada wheel |
| `dist/SHA256SUMS` | sumas de control de los wheels (verificadas automáticamente por el instalador y por `toutpanel update`) |
| `version.json` | versión publicada y fecha, Python mínimo, wheels disponibles: leído por la página Actualizaciones |
| `CHANGELOG.md`, `LICENSE` | notas de versión, licencia de uso |
| `screenshots/` | capturas de pantalla de este README |

Verificar los wheels a mano:

```bash
cd dist && sha256sum -c SHA256SUMS
```

Las versiones estables se etiquetan `vX.Y.Z` en `main`; las versiones preliminares no tienen etiqueta y se publican en `dev` (encuéntrelas con `install.sh --list-versions`); cada publicación es un único commit.

## Licencia

ToutPanel es un **software propietario**, distribuido bajo la **[Licencia ToutPanel (CLUF)](LICENSE)** (francés, que prevalece, y luego inglés; identificador SPDX `LicenseRef-ToutPanel-EULA`). Puede instalarlo y usarlo en sus propios servidores dentro de los límites de su plan ([precios](https://toutpanel.com/tarifs)) y escribir módulos, plugins y temas con las interfaces proporcionadas; la reventa, la redistribución y la elusión de la verificación de licencia están prohibidas. Los componentes de terceros siguen bajo sus propias licencias: vea [Licencia y agradecimientos](https://toutpanel.com/docs/legal/licence/). Resumen en lenguaje claro: [toutpanel.com/licence.php](https://toutpanel.com/licence.php).

---

<div align="center">

**[toutpanel.com](https://toutpanel.com)** · **[Documentación](https://toutpanel.com/docs/)** · **[Tarifas](https://toutpanel.com/tarifs)** · **[Versión en inglés](README.en.md)**

</div>
