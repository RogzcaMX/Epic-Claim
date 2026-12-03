<div align="center">

<p align="center">
  <a href="README_EN.md">
    <img src="https://img.shields.io/badge/%F0%9F%8C%90%20Read%20this%20in%20English-FA9191?style=for-the-badge&logoColor=black&labelColor=FA9191" height="42" alt="Read in English">
  </a>
</p>

<br>

<h1 align="center">
  🎮 Epic-Claim
</h1>

### Reclama tus juegos gratis de Epic Games en Android, Windows y Linux en cuestión de segundos

[![Release](https://img.shields.io/github/v/release/RogzcaMX/Epic-Claim?color=6366f1&style=for-the-badge&logo=github)](https://github.com/RogzcaMX/Epic-Claim/releases)
[![License](https://img.shields.io/badge/License-Open%20Source-emerald?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20|%20Windows%20|%20Linux-blue?style=for-the-badge&logo=linux)](https://github.com/RogzcaMX/Epic-Claim/releases)
[![Ko-Fi](https://img.shields.io/badge/Ko--Fi-Buy%20a%20Coffee-ff5e5b?style=for-the-badge&logo=kofi)](https://ko-fi.com/rogzca)

<p align="center">
  <b>Epic-Claim</b> es una herramienta multiplataforma ligera diseñada para reclamar los regalos semanales de Epic Games al instante. Especialmente pensada si administras múltiples cuentas y quieres evitar el proceso repetitivo de iniciar y cerrar sesión continuamente.
</p>

[Descargar Última Versión](https://github.com/RogzcaMX/Epic-Claim/releases) • [Sitio Web](https://rogzcamx.github.io/Epic-Claim/) • [Preguntas Frecuentes](#-preguntas-frecuentes)

</div>

---

## ✨ Características Principales

- 👥 **Soporte Multicuenta Sin Límites:** Vincula todas las cuentas que quieras y alterna entre ellas con un solo toque/clic desde la barra superior.
- ⚡ **Canje Asistido Rápido:** Acceso directo a la pasarela de $0 con la sesión inyectada por cookies. Confirma el pedido y registra el canje.
- 🔒 **Sesiones Persistentes (Android V3.0):** Con la nueva arquitectura de perfiles aislados en Android, ¡las cuentas se mantienen autenticadas por semanas sin que caduquen las sesiones!
- 📦 **Insignia "En Biblioteca":** Identifica al instante si la cuenta activa ya reclamó el título actual para no repetir procesos ni gastar datos.
- 📜 **Historial Independiente por Cuenta:** Cada perfil lleva su propio registro de juegos canjeados con fecha, hora y buscador en tiempo real.
- 🔔 **Alertas en Segundo Plano:** Notificaciones automáticas configurables para el reseteo oficial de Epic (jueves 15:00 UTC), cada 24 horas o en horarios personalizados.
- 🔒 **100% Privado y Local:** Sin servidores externos ni telemetría oculta. Tus sesiones se almacenan cifradas localmente en tu dispositivo mediante AES-256.
- 🌍 **Soporte Multilingüe Extendido (18 Idiomas):** Interfaz adaptativa para móvil y escritorio con selector dinámico de idioma.

---

## 🚀 ¿Cómo funciona el flujo de reclamo?

1. **Añade tu cuenta:** Inicia sesión una única vez mediante la ventana segura integrada para registrar las cookies de sesión.
2. **Revisa los juegos activos:** La aplicación consulta directamente la API oficial de promociones de Epic Games.
3. **Canjea rápidamente:** Pulsa **Canjear** para acceder directamente a la pasarela de costo $0 con tu sesión ya cargada. Confirma el pedido en Epic Games y marca el botón de confirmación (✓) para guardarlo en tu historial.
4. **Alterna:** Cambia a tu siguiente cuenta desde el menú superior y repite el proceso sin volver a escribir contraseñas.

---

## 📥 Descarga e Instalación

Dirígete a la sección de [Releases de GitHub](https://github.com/RogzcaMX/Epic-Claim/releases) y descarga la versión correspondiente a tu sistema operativo:

### 📱 Android (Nueva Versión 3.0 «Yei» 🎉)
1. Descarga el paquete `.apk` más reciente de la **Versión 3.0 «Yei»** (ej. `Epic-Claim.v3.0.Yei.apk`).
2. **¡Sesiones Persistentes!** Gracias a la nueva tecnología de perfiles independientes, tus cuentas se mantendrán autenticadas semana tras semana sin cerrarse.
3. Abre el archivo en tu dispositivo y concede permisos de instalación desde orígenes desconocidos si el sistema lo requiere.
4. *Nota si vienes de V2:* Exporta tus cuentas desde Ajustes en la V2, instálate la V3 e impórtalas para conservar todo tu historial de canjes.

### 💻 Windows
- 🚀 **Versión 3.0:** *¡Próximamente!* La nueva versión V3 con todas las mejoras está en desarrollo para Windows.
- 📦 **Versión 1.0 (Disponible actualmente):** Si deseas usar la aplicación en escritorio mientras tanto, la V1.0 sigue disponible en Releases:
  * **Instalador de 64 bits:** `Epic-Claim.v1.0.Archikos.x64.Windows.exe`
  * **Instalador de 32 bits:** `Epic-Claim.v1.0.Archikos.x32.Windows.exe`
  * **Versión Portable:** `Epic-Claim.v1.0.Archikos.Portable.Windows.rar` *(descomprime la carpeta y ejecuta directamente la aplicación)*.

### 🐧 Linux
- 🚀 **Versión 3.0:** *¡Próximamente!* La nueva versión V3 estará disponible muy pronto para Linux.
- 📦 **Versión 1.0 (Disponible actualmente):** La versión V1.0 se encuentra totalmente funcional y disponible en la sección de Releases:
  * **Paquete Debian / Ubuntu / Mint (.deb):** `Epic-Claim.v1.0.Archikos.amd64.Linux.deb`
  * **Paquete Fedora / RHEL / openSUSE (.rpm):** `Epic-Claim.v1.0.Archikos.x86_64.Linux.rpm`
  * **Universal (AppImage):** `Epic-Claim.v1.0.Archikos.Linux.Universal.AppImage` *(asigna permisos de ejecución con `chmod +x` y ejecuta directamente)*.

---

## ❓ Preguntas Frecuentes

<details>
<summary><b>¿Por qué la app no automatiza el reclamo al 100%?</b></summary>
<br>
Epic Games cuenta con protecciones anti-bot (hCaptcha) y pasarelas de pago que requieren interacción humana para evitar abusos automatizados. Epic-Claim se encarga de saltarse toda la navegación tediosa e inyectar tu sesión para que solo tengas que confirmar la orden.
</details>

<details>
<summary><b>¿El creador puede ver mis contraseñas o cuentas?</b></summary>
<br>
No. La aplicación no tiene servidores intermedios, bases de datos ni conexión remota con el desarrollador. Todo el inicio de sesión se realiza directamente contra los servidores oficiales de Epic Games y las credenciales/cookies se guardan exclusivamente en el almacenamiento cifrado de tu propio dispositivo.
</details>

<details>
<summary><b>¿Por qué en versiones anteriores me pedía renovar sesión periódicamente?</b></summary>
<br>
En versiones anteriores (Android V1/V2 y Escritorio V1), Epic Games invalidaba las cookies de sesión con frecuencia. <b>¡Esto fue resuelto en Android V3.0 «Yei»!</b> Con la nueva tecnología de perfiles aislados, la sesión se mantiene viva de forma permanente durante semanas. (Próximamente disponible también para Windows y Linux).
</details>

---

## ☕ Apoyo y Donaciones

Epic-Claim es un proyecto personal, gratuito y de código abierto. Si te resulta útil y te ahorra tiempo semana tras semana, puedes invitarme un café:

<div align="center">
  <a href="https://ko-fi.com/rogzca" target="_blank">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apoyar en Ko-Fi">
  </a>
</div>

---

## 📬 Contacto

- **Reportes de errores o fallos:** `soporte_rogzca@yahoo.com`
- **Comentarios y sugerencias:** `feedback_rogzca@yahoo.com`

---

<div align="center">
  <sub>Desarrollado con dedicación por <b>Rogzca</b> con asistencia de Gemini AI.</sub><br>
  <sub>Este proyecto no está afiliado, respaldado ni asociado con Epic Games, Inc.</sub>
</div>
