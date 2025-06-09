# 📝 Proyecto de Encuestas Anónimas - FCAD UNER

Este proyecto fue desarrollado como parte de la carrera **Tecnicatura Universitaria en Desarrollo Web** de la **Facultad de Ciencias de la Administración (FCAD), Universidad Nacional de Entre Ríos (UNER)**.

El sistema permite realizar **encuestas anónimas online**, accediendo mediante un token único y seguro enviado por email. Está compuesto por un backend robusto y un frontend moderno y responsivo.

## 🚀 Tecnologías utilizadas

### Backend

- NestJS
- TypeScript
- TypeORM
- PostgreSQL
- Node.js
- Node-Cache
- Nodemailer
- Swagger
- PNPM

### Frontend

- Angular
- TailwindCSS

## 🧠 Objetivo del Proyecto

Brindar una plataforma segura y anónima para que los estudiantes y docentes puedan completar encuestas sin necesidad de iniciar sesión, utilizando un **token único de acceso al dashboard**, enviado vía **email mediante Nodemailer**.

Las encuestas son respondidas de forma anónima y sus resultados se almacenan en una base de datos relacional.

## 🔐 Seguridad y Acceso

- No se utiliza autenticación JWT.
- Cada encuesta genera un **token UUID único** para acceder a un dashboard privado.
- El acceso al dashboard se realiza mediante **link seguro enviado al email**.
- Cada token se cachea por tiempo limitado usando **Node-Cache** para mayor rendimiento.

## 🧱 Arquitectura General

```text
Frontend (Angular + Tailwind)
      ↓
Backend (NestJS + TypeORM + PostgreSQL)
      ↓
Nodemailer (envío de tokens por email)
      ↓
Token UUID ↔ Node-Cache ↔ Base de Datos
