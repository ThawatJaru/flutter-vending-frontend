# Automatic Plant Shop – Frontend

The customer and staff interface for **Automatic Plant Shop**, a movable plant vending machine
built as a senior project at KMITL (Software Engineering, 2022). The machine can be placed
anywhere, so people outside Bangkok can buy plants and learn how to care for them.

> **Note:** This repo holds only the frontend. The backend and hardware controller are
> separate, so the app won't run fully on its own.

## My role
Front-end development and UI design. [See the Figma design](https://www.figma.com/design/ZHPLP8AvMk2GZoIJEW9vYx/Automated_Plant_Shop-First-Design?node-id=0-1)

## Features
**Customer screens**
- Browse available plants with photos and prices
- Plant details and care instructions (watering, light, etc.)
- QR payment, then the plant's slot unlocks for pickup

**Staff screens**
- Machine management (choose and set up machines and locations)
- Plant type management (add, edit, remove plant types)
- Plant management (track each plant's status, e.g. ready, sold)
- Plant insertion into machine slots

## How it fits together
| Part | Tech | Built by |
|---|---|---|
| Frontend (this repo) | Flutter | Thawat Jarupenpat |
| Backend & database | Node.js, Express, PostgreSQL, REST API | Kritapas Chutiwanichyakul |
| Hardware controller | Raspberry Pi 4, MQTT | Tinchupeam Weerayutvilai |

## Reference & Papers
Read the full project report, with the system design, database, state diagrams,
hardware and results: [Automatic Plant Shop – Final Report](https://drive.google.com/drive/folders/1F4CU49RHVSxzposyDtufEMdz5rqNrJQA?usp=sharing)

