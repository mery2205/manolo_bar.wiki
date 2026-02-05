# Guía de Despliegue: Manolo Bar

---

##  Índice

- [1. Requisitos previos](#1-requisitos-previos)
- [2. Configuración del entorno](#2-configuración-del-entorno)
- [3. Despliegue en Android](#3-despliegue-en-android)
  - [3.1. Generar APK de depuración](#31-generar-apk-de-depuración)
  - [3.2. Generar APK de producción](#32-generar-apk-de-producción)
  - [3.3. Generar Android App Bundle (AAB)](#33-generar-android-app-bundle-aab)
- [4. Despliegue en Web](#4-despliegue-en-web)
- [5. Pruebas antes del despliegue](#5-pruebas-antes-del-despliegue)
- [6. Troubleshooting](#6-troubleshooting)

---

## 1. Requisitos previos

| Plataforma | Herramientas necesarias |
|------------|-------------------------|
| **Android** | - Flutter SDK 3.0+<br>- Android Studio<br>- Java JDK 11+<br>- Dispositivo físico o emulador |
| **Web** | - Flutter SDK con web habilitado<br>- Google Chrome (para pruebas) |
| **iOS** | - Mac con Xcode 14+<br>- Cuenta de desarrollador Apple (para App Store) |

> **Nota**: Esta guía se enfoca en **Android** y **Web**, ya que son las plataformas accesibles sin hardware Apple.

---

## 2. Configuración del entorno

###  Verificar instalación de Flutter

```bash
# Ver versión de Flutter
flutter --version

# Verificar que todo esté configurado correctamente
flutter doctor