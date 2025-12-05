# 🐶 SOS Mascota Tacna – Wiki Oficial

## 📱 Descripción del Proyecto

**SOS Mascota Tacna** es una aplicación móvil colaborativa desarrollada en **Flutter + Firebase**, cuyo objetivo es **ayudar a localizar mascotas perdidas y promover la adopción responsable** mediante la participación ciudadana.

La app permite:
- Reportar mascotas **perdidas o encontradas** con imagen, ubicación GPS y descripción.  
- Recibir **notificaciones automáticas** de avistamientos cercanos.  
- **Chatear en tiempo real** con otros usuarios.  
- Utilizar **Modelo Pre entrenado (Tflite)** para reconocer el tipo de animal.  
- Participar en un sistema de **ranking colaborativo** de usuarios confiables.

---
## 📲 Descarga y Acceso a Pruebas (Android)

Esta aplicación se encuentra en fase de **Prueba Interna en Google Play**. Para descargarla e instalarla en tu dispositivo Android, es necesario seguir estos pasos para obtener los permisos:

1.  **Paso 1: Unirse al Grupo de Testers (Obligatorio)** Primero debes unirte a nuestro grupo de Google para que la Play Store te reconozca como verificador.  
    🔗 **[Unirse al Grupo de Google - SOS Mascota](https://groups.google.com/g/testers-sos-mascota)** *(Clic en "Unirse al grupo")*

2.  **Paso 2: Descargar desde Google Play** Una vez dentro del grupo, usa este enlace para aceptar la invitación y descargar la app.  
    🔗 **[Descargar App en Google Play Store](https://play.google.com/apps/testing/com.smii.sosmascota)**

> **Nota:** Si el enlace de descarga muestra un error, asegúrate de haber completado el Paso 1 o abre el enlace en modo incógnito e inicia sesión con la cuenta que uniste al grupo.
---

## 🎯 Objetivo General

Desarrollar una aplicación móvil multiplataforma que fomente la **colaboración ciudadana** en la búsqueda de mascotas perdidas en Tacna, integrando **Inteligencia Artificial, geolocalización y mensajería en tiempo real**.

---

## ⚙️ Arquitectura del Proyecto

- **MVVM (Model–View–ViewModel)**: separación entre interfaz, lógica y datos.  
- **Firebase** como backend principal (Auth, Firestore, Storage, FCM).  
- **Servicios desacoplados**: cada módulo gestiona su propio servicio.  

---

## 🧠 Funcionalidades Principales

| Módulo | Funcionalidad |
|---------|----------------|
| **Autenticación** | Registro, login y verificación de email con Firebase Auth |
| **Reportes** | Registro y visualización de mascotas perdidas o encontradas |
| **Mapa** | Ubicación en tiempo real con Google Maps |
| **Chat** | Comunicación directa entre usuarios |
| **Notificaciones** | Alertas automáticas mediante FCM |
| **IA** | Reconocimiento de animales con modelo pre entrenado tflite |

---

## 🧾 Licencia

Proyecto bajo licencia **MIT**, desarrollado con fines académicos para el curso  
**Calidad Y Pruebas de Software – Universidad Privada de Tacna (2025-II)**.

---

➡️ **Sigue leyendo:**  
👉 [Roadmap](./Roadmap)  
👉 [Tecnologías](./Tecnologias)