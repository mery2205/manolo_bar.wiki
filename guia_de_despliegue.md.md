# Guía de Despliegue - Bar App 
Esta guía detalla los pasos necesarios para desplegar la aplicación **Bar App** en las diferentes plataformas compatibles (**Web, Android e iOS**) utilizando el framework **Flutter**.

---

## 1. Despliegue en la Web (Vercel)

Vercel permite un despliegue rápido y automatizado conectando directamente nuestro repositorio de GitHub.

---

###  Requisitos previos

* Tener el código subido a un repositorio de **GitHub**.
* Disponer de una cuenta en **Vercel**.

---

###  Pasos para configurar Vercel

1. Inicia sesión en **Vercel** y hacer clic en
   **"Add New..." > "Project"**.

2. Importa el repositorio del proyecto **Bar App**.

3. En la sección **Build & Development Settings**, configuramos:

   * **Framework Preset:** `Other`
   * **Build Command:**

     ```bash
     flutter build web --release
     ```
   * **Output Directory:**

     ```
     build/web
     ```

4. Hacer clic en **Deploy**.

---

Una vez finalizado el proceso, Vercel nos proporcionará una URL
(ejemplo: `bar-app.vercel.app`) para acceder a la aplicación desde cualquier navegador.

## 2. Despliegue en Android (Google Play / APK)

Para Android, generaremos un archivo binario que puede instalarse manualmente o subirse a la **Play Store**.

---

###  Requisitos previos

* Tener instalado **Flutter SDK**.
* Disponer de **Android Studio** configurado junto con los comandos de **Java (JDK)**.

---

###  Pasos técnicos

#### 1 Configurar el nombre y el ID

Revisar en el archivo:

```
android/app/build.gradle
```

Que el **applicationId** sea único para la aplicación.

---

#### 2 Generar APK de lanzamiento

Abrir una terminal en la raíz del proyecto y ejecutar:

```bash
flutter build apk --release
```

---

#### 3 Firmado de la App

*(Opcional para pruebas, obligatorio para Play Store)*

* Crear un archivo `key.properties` dentro de la carpeta:

```
android/
```

* Generar una clave de firma utilizando **keytool**.

---

#### 4 Localización del archivo generado

Una vez finalizado el proceso, el archivo instalable estará en:

```
build/app/outputs/flutter-apk/app-release.apk
```
## 3. Despliegue en iOS (App Store)

El despliegue en iOS requiere obligatoriamente el uso de un ordenador con **macOS** y **Xcode**.

---

###  Requisitos previos

* Ordenador **Mac**.
* **Xcode** instalado.
* Suscripción al **Apple Developer Program** (necesaria para publicar).

---

###  Pasos técnicos

####  1 Configuración en Xcode

Ejecutar desde la terminal:

```bash
open ios/Runner.xcworkspace
```

Luego:

* En a la pestaña **Signing & Capabilities**.
* Seleccionamos nuestra cuenta de desarrollador para firmar la aplicación.

---

#### 2 Preparar el icono

Aseguramos de que los iconos estén configurados en:

```
ios/Runner/Assets.xcassets
```

---

#### 3 Compilar para producción

Ejecutar en la terminal:

```bash
flutter build ipa
```

---

#### 4 Subida a TestFlight / App Store

Una vez generado el archivo:

* Abrimos **Xcode Organizer**.
* Subimos el paquete `.ipa` a **App Store Connect** para su distribución en **TestFlight** o publicación en la **App Store**.

> **Importante**
> Para que el despliegue funcione correctamente, aseguramos siempre de haber ejecutado previamente el siguiente comando para descargar todas las dependencias del proyecto:
>
> ```bash
> flutter pub get
> ```
