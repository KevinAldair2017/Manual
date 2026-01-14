---
sidebar_position: 1
title: Manual de Instalación
description: Guía completa para la instalación del sistema de rastreo GPS
---

# Manual de Instalación

Proyecto académico de **rastreo vehicular mediante GPS**, desarrollado como parte de la asignatura de Programación Móvil.

## 📋 Descripción

El sistema permite:
- Visualizar la ubicación del vehículo en tiempo real
- Dibujar rutas históricas en Google Maps
- Guardar historial de recorridos
- Enviar comandos SMS al dispositivo GPS 303FG
- Monitorear desde aplicación Android y página web

## 🛠️ Tecnologías utilizadas

- Android Studio (Java)
- Google Maps API
- Firebase Realtime Database
- Firebase Authentication
- GPS Tracker 303FG
- Node.js (Backend)
- Google Cloud Platform

## 👥 Información del Proyecto

**Programación Móvil 2025-2026**

| N° | Nombres y Apellidos | Cédula de Identidad | Celular | Correo |
|----|---------------------|---------------------|---------|---------|
| 1 | Kevin Aldair Cisneros Patiño | 0402189328 | 0992324387 | ka.cisneros@intsuperior.edu.ec |
| 2 | Alexis Neider Noquez Quishpe | 1728490127 | 0992228224 | a.noquez@intsuperior.edu.ec |

---

## 📦 1. Repositorio Backend

### Enlace GitHub Backend Servidor Node.js

🔗 **[https://github.com/JuanChimarro/Rastreo-GPS](https://github.com/JuanChimarro/Rastreo-GPS)**

:::info Puerto Configurado
En esta carpeta se encuentra configurado el **puerto 5050**, el cual puede ser modificado dependiendo del dispositivo GPS.
:::

---

## 🚀 2. Procedimiento de Instalación

### 2.1 Configuración Firebase

#### Crear el Proyecto

1. Ve a [Firebase Console](https://console.firebase.google.com/)
2. Crea un nuevo proyecto llamado **GPSUbicacionApp**
3. Activa **Realtime Database** en modo de prueba
4. Copia la URL de tu Realtime Database, por ejemplo:

```
https://gpsubicacionapp-xxxx-default-rtdb.firebaseio.com
```

#### Generar el JSON de Servicio (serviceAccountKey.json)

1. Ve a: **Configuración del proyecto** (ícono engranaje) → **Cuentas de servicio**
2. Haz clic en: **Generar nueva clave privada**
3. Descarga el archivo `.json` y nómbralo:

```
firebase-key.json
```

4. Guarda este archivo en la misma carpeta donde estará `servidor.js` en tu VPS

:::warning Importante
Mantén este archivo seguro y nunca lo subas a repositorios públicos.
:::

#### Reglas de la Base de Datos

Configura las reglas de seguridad en Firebase Realtime Database según tus necesidades de acceso.

---

### 2.2 Configuración en la VPS (Google Cloud Compute Engine)

#### Crear la Instancia VPS en Google Cloud

1. Ingresa a [Google Cloud Console](https://console.cloud.google.com/)
2. Activar la facturación si es necesario
3. Ve a **Compute Engine** → **Instancias de VM** → **Crear instancia**
4. Configura los siguientes parámetros:

| Parámetro | Valor |
|-----------|-------|
| **Nombre** | servidor-gps |
| **Región y zona** | us-central1 (o la más cercana) |
| **Serie y tipo de máquina** | e2-micro |
| **Sistema operativo** | Ubuntu 22.04 LTS (recomendado) |

5. En **Firewall**, marca:
   - ✅ Permitir tráfico HTTP
   - ✅ Permitir tráfico HTTPS

6. Haz clic en **Crear**

:::tip IP Pública
Aparecerá en tu pantalla la **IP Pública externa** que por defecto se asigna. Anótala para usarla más adelante.
:::

---

### 2.3 Preparar la VPS

#### Ingresar Terminal web SSH

Accede al terminal SSH desde Google Cloud Console.

#### Instalar Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### Instalar PM2

```bash
sudo npm install -g pm2
```

---

### 2.4 Subir Node.js a la VPS

#### Usar el Terminal Editor de Archivos en Google Cloud Console

1. En **SSH del navegador**, clic en **Subir archivos**
2. Elegir archivos
3. Buscar la carpeta del archivo en el ordenador
4. Subir archivos

:::note
Al subir el archivo ya sube automáticamente la configuración del puerto.
:::

---

### 2.5 Instalar Dependencias

En la VPS, navega a la carpeta del proyecto:

```bash
cd nombre-de-tu-carpeta
npm install
```

---

### 2.6 Ejecutar con PM2

#### Iniciar Servidor

```bash
pm2 start servidor.js --name gps-server
```

#### Verificar Logs

```bash
pm2 logs gps-server
```

#### Guardar Configuración para Reinicio Automático

```bash
pm2 save
pm2 startup
```

Sigue las instrucciones que aparecen en pantalla para completar la configuración de inicio automático.

---

## 📡 3. Configuración Dispositivo GPS 303FG

### 3.1 Materiales Necesarios

- ✅ GPS 303FG
- ✅ Cable de carga USB o pin de alimentación del GPS
- ✅ Power Bank cargado (mínimo 5000mAh recomendado)
- ✅ Chip SIM con saldo para SMS y datos ya insertado en el GPS
- ✅ Smartphone Android con la app GPSUbicacion App instalada y configurada
- ✅ Acceso a internet para la app (WiFi o datos móviles)

---

### 3.2 Paso 1: Verificar el Chip SIM

- Inserta correctamente el chip SIM en el GPS 303FG (**con PIN deshabilitado**)
- Asegúrate de que tenga saldo suficiente para SMS y datos

---

### 3.3 Paso 2: Conectar el GPS a la Fuente de Alimentación

- Usa el cable de carga del GPS
- Conecta el cable de carga al power bank o corriente eléctrica
- El GPS encenderá mostrando un LED indicando carga o funcionamiento

---

### 3.4 Paso 3: Comprobar Encendido del GPS

Observa el LED indicador:

- 🟢 **LED de señal GSM parpadeante**: indica conexión a red móvil
- 🔵 **LED de GPS parpadeante o fijo**: indica recepción de señal GPS

---

### 3.5 Paso 4: Configuración de Comandos Iniciales

Envía los siguientes comandos por SMS desde tu teléfono al número del chip SIM insertado en el GPS:

#### Comando 1: Inicializar

```
begin123456
```

**Respuesta esperada:** `Ok`

#### Comando 2: Configurar APN

```
apn123456 internet.claro.com.ec
```

**Respuesta esperada:** `APN OK`

:::info APN
Reemplaza `internet.claro.com.ec` con el APN de tu operador móvil si es diferente.
:::

#### Comando 3: Configurar IP del Servidor

```
Adminip123456 104.197.104.15 5050
```

**Respuesta esperada:** `Adminip OK`

:::warning Importante
Reemplaza `104.197.104.15` con la **IP pública** de tu VPS que obtuviste anteriormente.
:::

---

### 3.6 Paso 5: Verificación de Respuesta

Envía el siguiente comando para verificar la ubicación:

```
position123456
```

- Espera a recibir un SMS con la ubicación
- Verifica los datos de latitud / longitud

---

### 3.7 Paso 6: Prueba en la Aplicación GPSUbicacion App

1. Abre la app **GPSUbicacionApp** en tu smartphone
2. Presiona **Ubicación actual** y espera la actualización en el mapa
3. Si tienes habilitado el rastreo automático, activa el botón correspondiente para probar actualizaciones cada 30 segundos

---

## 📱 4. APK Aplicación

### Instalación

Descarga e instala el archivo:

```
app-release.apk
```

Instala la aplicación en tu teléfono móvil Android.

---

### Prueba de Funcionamiento

#### Verificar si Envía Datos desde tu GPS 303FG

1. Ingresa a tu **Firebase Realtime Database**
2. Verifica que se están creando registros con:
   - `lat` (latitud)
   - `lon` (longitud)
   - `timestamp`
   - `fechaHora`

#### Verificar en la App Android

Abre tu app Android y verifica que se muestra:
- La última ubicación en el mapa
- Las rutas históricas

---

## 💡 5. Recomendaciones

- 📡 Coloca el GPS cerca de una ventana para mejorar la señal satelital
- 🔋 Mantén el GPS cargado o conectado a la corriente eléctrica
- 🚶 Si deseas simular movimiento, puedes caminar con el GPS
- 🚫 Evita obstruir el GPS con metales para no interferir con la señal

---

## ⚠️ 6. Limitaciones de Instalación Temporal

:::caution Limitaciones
- El power bank o la instalación a la corriente eléctrica **no permite pruebas ACC** ni de corte de energía al vehículo
- Sin movimiento, la ubicación permanecerá casi estática
- Es solo para **pruebas de software**, comunicación, recepción de comandos y visualización de rutas
:::

---

## 🌐 7. Página Web

### 7.1 Requisitos Previos

- ✅ Servidor backend Node.js en ejecución
- ✅ Firebase Realtime Database configurado
- ✅ Dispositivo GPS 303FG enviando datos
- ✅ API Key de Google Maps JavaScript habilitada
- ✅ Navegador web con acceso a internet

---

### 7.2 Pasos de Instalación

1. Crear una carpeta denominada `GPS`
2. Crear los archivos:
   - `index.html`
   - `script.js`
   - `style.css`
3. Configurar en `script.js` las credenciales del proyecto Firebase
4. Incluir la API Key de Google Maps en `index.html`
5. Verificar la conexión con Firebase Realtime Database

---

### 7.3 Configuración Inicial

En el archivo `script.js`:

- Definir el **IMEI del GPS** en el código JavaScript
- Ajustar el **zoom inicial** del mapa
- Verificar que existan datos en los nodos correspondientes de Firebase

---

### 7.4 Verificación del Funcionamiento

1. Abrir la página web en el navegador
2. Confirmar la carga del mapa
3. Verificar la visualización de la última ubicación
4. Comprobar la actualización en tiempo real
5. Revisar el historial de rutas

---

## 🎯 Siguiente Paso

Una vez completada la instalación, consulta la [Guía de Uso](./guia-uso) para aprender a utilizar todas las funcionalidades del sistema.