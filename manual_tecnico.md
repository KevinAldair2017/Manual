---
sidebar_position: 2
title: Manual Técnico
description: Documentación técnica completa del sistema de rastreo GPS
---

# Manual Técnico

Aplicación de rastreo GPS en automóviles - Documentación técnica detallada.

## 👥 Información del Proyecto

**Programación Móvil 2025-2026**

| N° | Nombres y Apellidos | Cédula de Identidad | Celular | Correo |
|----|---------------------|---------------------|---------|---------|
| 1 | Kevin Aldair Cisneros Patiño | 0402189328 | 0992324387 | ka.cisneros@intsuperior.edu.ec |
| 2 | Alexis Neider Noquez Quishpe | 1728490127 | 0992228224 | a.noquez@intsuperior.edu.ec |

---

## 🎯 Objetivo

Desarrollar e implementar un sistema integral de geolocalización vehicular mediante tecnología GPS 303FG, integrado con una plataforma cloud (Firebase) y una aplicación móvil Android, que permita el monitoreo en tiempo real, generación de alertas de seguridad y acceso a reportes históricos de rutas, con el fin de mejorar el control, la seguridad y la gestión del automóvil.

---

## 1. 🔧 Componentes Utilizados

### 1.1 Hardware

| Componente | Descripción |
|------------|-------------|
| **GPS 303FG** | Dispositivo GPS con chip SIM configurado |
| **VPS Linux** | Ubuntu 20.04+ con IP pública |
| **Chip SIM** | Con saldo de datos/SMS activo |
| **Batería del automóvil** | Conexión opcional para alimentación continua |

### 1.2 Software

| Herramienta | Propósito |
|-------------|-----------|
| **Android Studio** | Desarrollo de app Android con Google Maps API |
| **Firebase** | Almacenamiento de coordenadas en tiempo real |
| **Node.js** | Servidor TCP para recepción de datos GPS |
| **PM2** | Gestor de procesos en VPS para mantener el servidor activo |

---

## 2. 📡 Configuración del GPS 303FG

### 2.1 Comandos SMS de Configuración

Envía los siguientes comandos por SMS al GPS:

#### Inicializar el dispositivo

```
begin123456
```

#### Configurar APN del operador

```
apn123456 internet.claro.com.ec
```

:::info APN
Reemplaza con el APN de tu operador móvil si es diferente.
:::

#### Configurar servidor y puerto

```
adminip123456 <IP_VPS> 5050
```

:::warning Importante
Reemplaza `<IP_VPS>` con la IP pública de tu servidor VPS.
:::

#### Envío automático cada 60 segundos

```
fix060s***n123456
```

#### Solicitar ubicación puntual

```
position123456
```

### 2.2 Configuración Física

1. **Insertar SIM** con saldo de datos/SMS
2. **Conectar a batería** del automóvil (opcional)
3. **Verificar LED** parpadeando que indica conexión GPS/GSM activa

:::tip Indicadores LED
- 🟢 **LED parpadeante**: conexión GPS/GSM activa
- 🔴 **LED apagado**: sin conexión o sin alimentación
:::

---

## 3. 🖥️ Configuración del Servidor en VPS

### 3.1 Instalar Node.js y PM2

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verificar instalación
node -v
npm -v

# Instalar PM2 globalmente
sudo npm install -g pm2
```

### 3.2 Subir servidor.js

El archivo `servidor.js` debe:
- ✅ Escuchar en el puerto **5050**
- ✅ Extraer **latitud** y **longitud** de los datos recibidos
- ✅ Enviar datos a Firebase con **timestamp**

```bash
# Subir archivos mediante SSH o editor de Google Cloud
# Archivos necesarios:
# - servidor.js
# - package.json
# - firebase-key.json
```

### 3.3 Instalar Dependencias y Ejecutar

```bash
# Navegar a la carpeta del proyecto
cd /ruta/del/proyecto

# Instalar dependencias
npm install

# Ejecutar con PM2
pm2 start servidor.js --name gps-server

# Guardar configuración PM2
pm2 save

# Habilitar inicio automático
pm2 startup
```

### 3.4 Verificar Apertura de Puerto

```bash
# Verificar que el servidor esté escuchando
sudo netstat -tuln | grep 5050

# Ver logs en tiempo real
pm2 logs gps-server

# Ver estado del proceso
pm2 status
```

---

## 4. 🔥 Configuración de Firebase

### Pasos de Configuración

1. **Crear proyecto** en [Firebase Console](https://console.firebase.google.com/)
2. **Habilitar Realtime Database**
3. **Configurar reglas** en modo prueba:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

4. **Descargar credencial** `firebase-key.json` para el servidor
5. **Definir nodo principal** en la base de datos

### Estructura de Datos en Firebase

```json
{
  "ubicaciones": {
    "IMEI_DEL_GPS": {
      "lat": -0.123456,
      "lon": -78.654321,
      "timestamp": 1234567890,
      "fechaHora": "2025-01-14 10:30:45"
    }
  }
}
```

---

## 5. 📱 Aplicación Android

### 5.1 Funcionalidades

- ✅ Mostrar última ubicación al abrir el mapa
- ✅ Mostrar ruta histórica al presionar el botón
- ✅ Limpiar mapa con el mismo botón
- ✅ Enviar `position123456` vía SMS
- ✅ Activar envío automático cada 30 segundos vía SMS
- ✅ Mostrar latitud/longitud al pulsar sobre el marcador

### 5.2 Permisos en AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.SEND_SMS" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.READ_SMS" />
```

### 5.3 Componentes Principales

| Componente | Función |
|------------|---------|
| **MainActivity** | Interfaz con Google Maps y botones de control |
| **SMSReceiver** | Procesar SMS recibidos y extraer lat/lon |
| **Firebase Connection** | Conexión en tiempo real con la base de datos |
| **Google Maps** | Visualización del mapa con marcadores |
| **Polyline** | Dibujar rutas históricas en el mapa |

### 5.4 Flujo de Funcionamiento

```mermaid
graph TD
    A[Usuario presiona Ubicación actual] --> B[App envía SMS position123456]
    B --> C[GPS responde con coordenadas]
    C --> D[SMSReceiver procesa el SMS]
    D --> E[Guarda en Firebase]
    E --> F[App muestra ubicación en mapa]
    F --> G[Usuario puede ver histórico de rutas]
```

---

## 6. 🧪 Pruebas de Funcionamiento

### 6.1 Prueba SMS

#### Verificar Respuesta del GPS

1. Enviar comando:
```
position123456
```

2. Comprobar que el GPS responda con latitud y longitud
3. Revisar en Firebase que se guarde correctamente el nodo

### 6.2 Prueba TCP

#### Verificar Conexión del GPS con el Servidor

1. Encender GPS con GPRS activo
2. Verificar en el VPS:

```bash
pm2 logs gps-server
```

3. Confirmar que lleguen datos y se guarden en Firebase

### 6.3 Prueba App Android

#### Verificaciones

- ✅ Confirmar que muestre la última ubicación
- ✅ Probar botón de mostrar rutas
- ✅ Verificar el envío automático cada 30 segundos
- ✅ Comprobar actualización en Firebase en tiempo real

---

## 7. 🌐 Aplicación Web

### 7.1 Funcionalidades

- ✅ Mostrar la última ubicación del GPS al cargar el mapa
- ✅ Actualización automática de la ubicación en tiempo real
- ✅ Mostrar el histórico de rutas del vehículo
- ✅ Dibujar la ruta mediante líneas (polylines)
- ✅ Mostrar marcadores de inicio y fin del recorrido
- ✅ Visualizar latitud, longitud y fecha/hora del último registro
- ✅ Acceso desde cualquier navegador web

### 7.2 Tecnologías Utilizadas

| Tecnología | Uso |
|------------|-----|
| **HTML5** | Estructura de la página |
| **CSS3** | Diseño de la interfaz |
| **JavaScript** | Lógica de funcionamiento |
| **Firebase Realtime Database** | Obtención de datos en tiempo real |
| **Google Maps JavaScript API** | Visualización del mapa |

### 7.3 Componentes Principales

```
GPS/
├── index.html    # Contiene el mapa y la estructura visual
├── script.js     # Conexión con Firebase y control del mapa
└── style.css     # Estilos de la interfaz web
```

#### index.html

Estructura básica con el contenedor del mapa:

```html
<!DOCTYPE html>
<html>
<head>
    <title>GPS Tracking</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="map"></div>
    <script src="script.js"></script>
    <script src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY&callback=initMap"></script>
</body>
</html>
```

#### script.js

Lógica de conexión con Firebase y Google Maps:

```javascript
// Configuración Firebase
const firebaseConfig = {
    apiKey: "TU_API_KEY",
    databaseURL: "https://tu-proyecto.firebaseio.com"
};

// Inicializar Firebase y Google Maps
// Obtener última ubicación
// Dibujar rutas
```

#### style.css

Estilos para la interfaz:

```css
#map {
    height: 100vh;
    width: 100%;
}
```

### 7.4 Flujo de Funcionamiento

```mermaid
graph LR
    A[Usuario accede a la web] --> B[Conexión con Firebase]
    B --> C[Obtener última ubicación]
    C --> D[Centrar mapa en posición]
    D --> E[Cargar historial opcional]
    E --> F[Dibujar ruta completa]
```

1. El usuario accede a la página web desde un navegador
2. La página se conecta a Firebase Realtime Database
3. Se obtiene la última ubicación registrada del GPS
4. El mapa se centra automáticamente en la posición recibida
5. Al seleccionar el historial, se cargan los puntos almacenados
6. Se dibuja la ruta completa del vehículo en el mapa

---

## 8. 📊 Diagrama de Flujo General

```mermaid
graph TB
    A[GPS 303FG] -->|SMS/TCP| B[VPS Servidor Node.js]
    B -->|Datos procesados| C[Firebase Realtime Database]
    C -->|Sincronización| D[App Android]
    C -->|Sincronización| E[Aplicación Web]
    D -->|Visualización| F[Google Maps]
    E -->|Visualización| G[Google Maps]
    A -->|SMS Respuesta| H[Usuario]
    H -->|Comandos SMS| A
```

---

## 9. 🏗️ Esquema del Proyecto

### Arquitectura del Sistema

```
┌─────────────────┐
│   GPS 303FG     │
│  (Hardware)     │
└────────┬────────┘
         │
         ├─── SMS ───────┐
         │               │
         └─── TCP/IP ────┼──► ┌──────────────┐
                         │    │ VPS Server   │
                         │    │ Node.js      │
                         │    │ Puerto 5050  │
                         │    └──────┬───────┘
                         │           │
                         │           ▼
                         │    ┌──────────────┐
                         │    │   Firebase   │
                         │    │   Realtime   │
                         │    │   Database   │
                         │    └──────┬───────┘
                         │           │
         ┌───────────────┴───────────┴─────────────┐
         │                                         │
         ▼                                         ▼
┌─────────────────┐                       ┌─────────────────┐
│  App Android    │                       │  Aplicación Web │
│  Google Maps    │                       │  Google Maps    │
└─────────────────┘                       └─────────────────┘
```

---

## 10. 🔗 Enlaces del Proyecto

### Repositorios GitHub

| Recurso | Enlace |
|---------|--------|
| **Proyecto Principal** | [https://github.com/JuanChimarro/Rastreo-GPS](https://github.com/JuanChimarro/Rastreo-GPS) |
| **Backend API Node.js** | [https://github.com/JuanChimarro/Rastreo-GPS](https://github.com/JuanChimarro/Rastreo-GPS) |

---

## 11. ⚙️ Configuración VM (Google Cloud)

### 11.1 Crear la Instancia VPS

1. Ingresa a [Google Cloud Console](https://console.cloud.google.com/)
2. Activar la facturación si es necesario
3. Ve a **Compute Engine** → **Instancias de VM** → **Crear instancia**

#### Configuración Recomendada

| Parámetro | Valor |
|-----------|-------|
| **Nombre** | servidor-gps |
| **Región y zona** | us-central1 (o la más cercana) |
| **Serie y tipo de máquina** | e2-micro |
| **Sistema operativo** | Ubuntu 22.04 LTS |

#### Firewall

- ✅ Permitir tráfico HTTP
- ✅ Permitir tráfico HTTPS

4. Haz clic en **Crear**

### 11.2 Conectarse a la VPS por SSH

1. Desde Google Cloud Console, haz clic en **Conectar** → **SSH**
2. Se abrirá una terminal web

### 11.3 Actualizar e Instalar Node.js y npm

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js 18.x
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verificar instalación
node -v
npm -v
```

### 11.4 Instalar PM2

```bash
# Instalar PM2 para mantener el servidor activo
sudo npm install -g pm2

# Verificar instalación
pm2 -v
```

### 11.5 Subir Servidor Node.js a la VPS

#### Usar el Editor de Archivos en Google Cloud Console

Archivos necesarios:
- `servidor.js`
- `package.json`
- `firebase-key.json`

### 11.6 Configurar Puerto en el Firewall

1. Ve a **VPC** → **Reglas de firewall** → **Crear regla**
2. Configura:

| Campo | Valor |
|-------|-------|
| **Nombre** | allow-gps-5050 |
| **Objetivo** | Todas las instancias en la red |
| **Filtro IP de origen** | 0.0.0.0/0 |
| **Protocolos y puertos** | tcp:5050 |

3. Haz clic en **Crear**

### 11.7 Ejecutar el Servidor con PM2

```bash
# Navegar al directorio del proyecto
cd /ruta/del/proyecto

# Instalar dependencias
npm install

# Ejecutar con PM2
pm2 start servidor.js --name gps-server

# Guardar el proceso en PM2
pm2 save

# Habilitar inicio automático
pm2 startup

# Verificar logs
pm2 logs gps-server

# Ver estado
pm2 status
```

---

## 📝 Conclusión

El proyecto de geolocalización vehicular con el GPS 303FG permitió desarrollar un sistema funcional y confiable para el monitoreo en tiempo real de vehículos, integrando de manera adecuada el dispositivo GPS, un servidor backend en Node.js, Firebase Realtime Database y una aplicación Android con Google Maps.

### Logros Alcanzados

- ✅ Sistema estable de captura y transmisión de coordenadas geográficas
- ✅ Implementación exitosa mediante SMS y TCP/IP
- ✅ Integración completa entre hardware y software
- ✅ Solución escalable y económica
- ✅ Mejora en la seguridad y gestión vehicular

### Beneficios

- 📍 Monitoreo en tiempo real
- 📊 Historial de rutas
- 💰 Solución económica
- 🔒 Mejora en seguridad
- 📱 Acceso multiplataforma (Android + Web)

---

## 🎯 Próximos Pasos

Una vez implementado el sistema, puedes:

1. Consultar el [Manual de Instalación](./instalacion) para detalles de configuración
2. Revisar el [Manual de Usuario](./manual-usuario) para aprender a usar la aplicación
3. Explorar mejoras y funcionalidades adicionales