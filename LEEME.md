# LEEME — Entrega final de OficiAR

**Programación de Dispositivos Móviles · Universidad Autónoma de Manizales · 30 de noviembre de 2026**

Equipo: Jacobo Arroyave Pérez, Santiago Triana Carvajal, Martín Pardo Aguilar y Víctor Manuel García Castañeda.

OficiAR es una aplicación móvil para Android que conecta a clientes con trabajadores de oficios (officers): el cliente elige un officer por oficio, le envía una solicitud, recibe su cotización dentro de la app, conversa con él por chat en tiempo real y sigue el trabajo por estados, con notificaciones push en cada cambio.

## Qué contiene la entrega

| Elemento | Dónde está |
|---|---|
| APK para Android (`OFICIAR-v1.0.apk`) | https://drive.google.com/file/d/1a1h-jRtOxrY10XtgfoBXVEs0vrJ8KBAg/view |
| Video de demostración (`OFICIAR-Demo.mp4`) | https://drive.google.com/file/d/1rSGnp0o2U9pcPl3qa06ddVnc22JUXPar/view |
| Evidencias del flujo de notificaciones | https://docs.google.com/document/d/1aw6vqb5vlCqGw-lTfW51xt7Bl2UvpFFYvh24ZmnkfFQ/edit |
| Documento del proyecto (13 secciones) | Entregado en la plataforma del curso |
| Código de la aplicación | Carpeta `my-expo-app/` (React Native + Expo) |
| Código del backend | Carpeta `oficiar/` (Spring Boot) |
| Cómo correr el proyecto en local | `README.md` |

## Cómo probar el APK

1. Descargar el APK desde el enlace de arriba en un celular Android e instalarlo (si Android lo pide, permitir la instalación de aplicaciones de origen desconocido).
2. Iniciar sesión con las cuentas de prueba del Anexo A del documento del proyecto (cliente, officer y administrador).
3. Tocar **Activar** en la alerta «Activa los avisos» para recibir las notificaciones.
4. La primera carga puede tardar cerca de un minuto: el backend está en el plan gratuito de Render y se suspende cuando no se usa.

## Despliegue

- **Backend:** Spring Boot en Render (Docker), `https://oficiar-backend-moviles.onrender.com/oficiar`
- **Base de datos:** MySQL gestionado en Aiven
- **Notificaciones:** Expo Push Service + Firebase Cloud Messaging
- **APK:** compilado con EAS Build (perfil `preview`)

## Seguridad de credenciales

Ninguna contraseña ni clave está en el repositorio. El backend lee la base de datos, el JWT y Cloudinary desde variables de entorno (en Render, desde su panel **Environment**; en local, desde `oficiar/.env`). Los archivos `.env` están en `.gitignore`, generado con https://www.toptal.com/developers/gitignore, y cada carpeta trae un `.env.example` como plantilla.
