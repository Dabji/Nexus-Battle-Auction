<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🔨 Nexus Battles VI — Auction

**El mercado entre jugadores: pujas en vivo, puja automática y compra inmediata.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/WebSocket-en%20vivo-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSocket en vivo" />
<img src="https://img.shields.io/badge/Pruebas-135%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 135 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Listado de subastas, detalle y puja de 5.200 créditos que pasa a ser la oferta líder" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [💸 La puja](#-el-recorrido-de-una-puja) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Auction permite vender lo que ganaste y pujar por lo que te falta. Los créditos de una puja quedan **reservados** y vuelven solos en cuanto alguien la supera.

|                           |                                              |
| ------------------------- | -------------------------------------------- |
| 🏷️ **Publicar**           | 24 horas por 1 crédito o 48 horas por 3      |
| 🙋 **Pujar**              | A mano o con puja automática hasta tu límite |
| ⚡ **Compra inmediata**   | Precio fijo opcional                         |
| 👀 **Seguimiento**        | Lista de subastas favoritas con avisos       |
| 🎁 **Reclamar**           | Siete días para recoger lo ganado            |
| 🏛️ **Subastas oficiales** | Publicadas por el Maestro de Juego           |
| 📊 **Métricas**           | Panel de administración del mercado          |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/subastas.webp" alt="Listado de subastas activas" /><br /><sub>Subastas activas</sub></td>
<td align="center" width="50%"><img src="docs/media/inventario.webp" alt="Inventario desde el que se publica" /><br /><sub>Lo que vendes sale de tu inventario</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + WebSocket"| entrada
  subgraph srv["🔨 Auction"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>subasta, puja, cierre"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"reservas y cobros"| wal["💰 Wallet"]
  salida -->|"objetos"| inv["🎒 Player-Inventory"]
  salida -->|"condición de venta"| cat["📚 Catalog"]
  salida -->|"avisos"| notif["🔔 Notifications"]
```

- Dos pujas simultáneas **se ordenan en la base de datos**, no en la memoria del servicio.
- La hora de cierre la fija el servidor.
- Una subasta se liquida **una sola vez**.
- Límites contra el abuso: 10 subastas activas por vendedor, 50 pujas activas por jugador y 5 segundos entre pujas.

## 💸 El recorrido de una puja

```mermaid
sequenceDiagram
  actor A as Ana
  participant S as Auction
  participant W as Wallet
  actor B as Bruno
  A->>S: puja 5.200
  S->>W: reserva 5.200 de Ana
  S-->>B: «te superaron», al instante
  B->>S: puja 5.500
  S->>W: reserva 5.500 de Bruno
  S->>W: libera 5.200 de Ana
  Note over S: vence el plazo
  S->>W: cobra 5.500
  S-->>B: 7 días para reclamar
```

El tiempo real usa un ticket de un solo uso y mensajes de hasta 1 KB: el aviso dice **que algo cambió**, y la pantalla consulta el estado. Así un mensaje perdido nunca deja un precio falso.

## 🔧 Cómo se hizo

A cargo de **Team Gama**, desde el segundo sprint. Es el servicio con más archivos de prueba de los que usan PostgreSQL, y con razón: casi todo aquí ocurre a la vez y mueve créditos.

**Lo que se complicó**

- **Devolver dos veces la misma reserva.** Al superar una puja se liberaba su reserva; al cerrar la subasta se intentaba liberar otra vez, y el cierre quedaba bloqueado. El cierre aprendió a reconocer lo ya devuelto.
- **Cuatro migraciones olvidadas.** El código nuevo estaba en producción, pero sus tablas no. El contenedor aparecía sano mientras una tarea interna fallaba cada 30 segundos.
- **Cerrar sin repetir.** Varias copias del servicio podrían cerrar la misma subasta. Cada trabajo se toma con un arrendamiento y se salta lo que otro ya tiene.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Auction.git
cd Nexus-Battle-Auction
npm ci
npm run build
npm start
```

|                              |                                          |
| ---------------------------- | ---------------------------------------- |
| Documentación de la API      | <http://localhost:3008/api/docs>         |
| Estado del servicio          | <http://localhost:3008/api/health/ready> |
| Subastas (vacías al empezar) | <http://localhost:3008/api/v1/auctions>  |

Para publicar y pujar necesita [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet) y [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Subasta, pujas y validaciones, sin dependencias
├── application/     Casos de uso, servicios y puertos
├── adapters/        HTTP, WebSocket, PostgreSQL, mensajería y clientes
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Maestro de Juego](docs/hu-66-game-master-identity.md) · [Seguimiento](docs/HU-68-CHANGELOG.md) · [Historial de actividad](docs/HU-89-CHANGELOG.md)
- [Evidencia de publicación](docs/hu-62-acceptance-evidence.md) · [Evidencia de pujas](docs/hu-63-acceptance-evidence.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | **Auction** ← estás aquí                                                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/oscarsantoya"><img src="https://github.com/oscarsantoya.png?size=120" width="64" alt="oscarsantoya" /><br /><sub><b>oscarsantoya</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/STICHWAR"><img src="https://github.com/STICHWAR.png?size=120" width="64" alt="STICHWAR" /><br /><sub><b>STICHWAR</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/GabrielSastoque"><img src="https://github.com/GabrielSastoque.png?size=120" width="64" alt="GabrielSastoque" /><br /><sub><b>GabrielSastoque</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="https://github.com/xocamacho"><img src="https://github.com/xocamacho.png?size=120" width="64" alt="xocamacho" /><br /><sub><b>xocamacho</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Auction** is the player market of Nexus Battles VI: live bids, auto-bidding, buy-now and claims.

- **Held credits:** a bid reserves its amount in Wallet and releases it as soon as someone outbids it.
- **Database-ordered bids**, so simultaneous offers never conflict.
- **Exactly-once settlement** with leases and `SKIP LOCKED`.
- **Small real-time signals:** WebSocket says something changed; the screen fetches the state.
- **Clean + Hexagonal**, 135 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3008/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | **Auction** ← you are here                                                 | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
