---
sidebar_position: 3
title: Manual de Usuario
description: Guía de uso para la aplicación de rastreo GPS
---

# Manual de Usuario

Guía completa para el uso de la aplicación de rastreo GPS en automóviles.

## 👥 Información del Proyecto

**Programación Móvil 2025-2026**

| N° | Nombres y Apellidos | Cédula de Identidad | Celular | Correo |
|----|---------------------|---------------------|---------|---------|
| 1 | Kevin Aldair Cisneros Patiño | 0402189328 | 0992324387 | ka.cisneros@intsuperior.edu.ec |
| 2 | Alexis Neider Noquez Quishpe | 1728490127 | 0992228224 | a.noquez@intsuperior.edu.ec |

---

## 1. 📖 Introducción

Este sistema permite rastrear en tiempo real la ubicación de un vehículo equipado con un **GPS 303FG**, utilizando una aplicación Android que muestra en Google Maps:

- 📍 La ubicación actual del vehículo
- 🗺️ El historial de rutas recorridas
- ⚡ Control de envío automático de ubicaciones

:::info Sistema Multiplataforma
El sistema está disponible tanto en **aplicación móvil Android** como en **plataforma web**.
:::

---

## 2. ✅ Requisitos para Utilizar el Sistema

### Requisitos de Hardware

- ✅ Dispositivo **GPS 303FG** con chip SIM
- ✅ Chip SIM con saldo para SMS o datos
- ✅ Smartphone Android con conexión a internet

### Requisitos de Software

- ✅ Aplicación **GPSUbicacionApp** instalada
- ✅ Permisos habilitados en Android:
  - 📱 Envío y recepción de SMS
  - 📍 Acceso a ubicación
  - 🌐 Conexión a internet

---

## 3. 🎯 Funcionalidades Disponibles

### a) 📍 Visualización en Tiempo Real

Al abrir la aplicación se muestra en Google Maps la última ubicación registrada del vehículo.

#### Solicitar Ubicación Actual

1. Presiona el botón **"Ubicación Actual"**
2. La app enviará un SMS al GPS solicitando su posición
3. La ubicación se actualizará automáticamente al recibir la respuesta
4. El mapa se centrará en la nueva posición

:::tip Tiempo de respuesta
La respuesta del GPS suele tardar entre 5 y 15 segundos dependiendo de la señal.
:::

---

### b) ⚡ Rastreo Automático por Intervalos

Permite monitorear el vehículo de forma continua enviando solicitudes automáticas.

#### Activar Rastreo Automático

1. Presiona **"Iniciar Envío Automático"**
2. El sistema enviará la ubicación del GPS cada **30 segundos**
3. El mapa se actualizará automáticamente con cada respuesta

#### Detener Rastreo Automático

- Presiona nuevamente el botón para detener el envío automático

:::warning Consumo de batería
El rastreo automático consume más batería. Úsalo solo cuando sea necesario.
:::

---

### c) 🗺️ Visualización de Ruta Histórica

Permite ver todas las rutas recorridas previamente por el vehículo.

#### Mostrar Rutas

1. Presiona el botón **"Mostrar Ruta"**
2. Se dibujarán todas las rutas registradas en el mapa
3. Podrás ver el recorrido completo del vehículo

#### Limpiar Mapa

1. El botón cambiará a **"Limpiar Mapa"**
2. Presiónalo para ocultar las rutas y limpiar el mapa

:::info Historial
Todas las rutas quedan almacenadas en Firebase y pueden consultarse en cualquier momento.
:::

---

### d) ℹ️ Visualización de Detalles

Al interactuar con los marcadores en el mapa puedes ver información detallada.

#### Ver Información del Marcador

1. Presiona cualquier **marcador** en el mapa
2. Se mostrarán los siguientes detalles:
   - 📍 **Latitud**
   - 📍 **Longitud**
   - 🕒 **Fecha y hora** de captura

---

## 4. 📱 Uso de la Aplicación Android

### 4.1 Primer Acceso

#### 1. Abrir la Aplicación

1. Localiza el ícono de **GPSUbicacionApp** en tu dispositivo
2. Presiona para abrir

#### 2. Iniciar Sesión

1. **Regístrate** o **inicia sesión** con las credenciales proporcionadas por el administrador
2. Espera a que cargue el mapa
3. Se mostrará automáticamente la última ubicación disponible

:::caution Credenciales
Las credenciales de acceso son proporcionadas por el propietario del sistema. No las compartas.
:::

---

### 4.2 Obtener Ubicación Actual

```mermaid
graph LR
    A[Presionar Ubicación Actual] --> B[Envío SMS al GPS]
    B --> C[GPS responde con coordenadas]
    C --> D[Actualización en el mapa]
    D --> E[Visualización de ubicación]
```

**Pasos:**

1. Presiona el botón **"Ubicación Actual"**
2. Espera unos segundos (5-15 seg)
3. Verás la ubicación actual reflejada en el mapa

---

### 4.3 Activar Rastreo Automático

**Para activar:**

1. Presiona el botón **"Envío Automático"**
2. El GPS enviará su ubicación cada **30 segundos**
3. El mapa se actualizará automáticamente

**Para detener:**

1. Presiona nuevamente el botón **"Envío Automático"**
2. El rastreo se detendrá inmediatamente

:::tip Uso recomendado
Usa el rastreo automático durante viajes largos o cuando necesites monitoreo continuo.
:::

---

### 4.4 Ver Historial de Rutas

**Mostrar rutas:**

1. Presiona **"Mostrar Ruta"**
2. Se dibujarán todas las rutas históricas
3. Podrás ver el recorrido completo del vehículo

**Limpiar rutas:**

1. El botón cambiará a **"Limpiar Mapa"**
2. Presiónalo para ocultar las rutas

---

### 4.5 Descargar la Aplicación

📥 **Enlace de descarga APK:**

[Descargar GPSUbicacionApp](https://www.dropbox.com/scl/fi/vtqd8g9t52dcrc3c0gwvm/apprelease.apk?rlkey=zx0q056thbmagx5drzplim9c3&dl=0)

:::warning Instalación
Es posible que necesites habilitar la instalación de aplicaciones de fuentes desconocidas en tu dispositivo Android.
:::

---

## 5. 🌐 Plataforma Web

La plataforma web está conectada a **Firebase Realtime Database** y utiliza **Google Maps API** para la visualización.

### 5.1 Acceso a la Plataforma

🔗 **URL de acceso:**

[https://fir-authentication-64f53.web.app/](https://fir-authentication-64f53.web.app/)

---

### 5.2 Inicio de Sesión

1. Ingresa a la URL de la plataforma
2. Introduce tu **correo electrónico** y **contraseña**
3. Las credenciales son proporcionadas por el administrador del sistema
4. Haz clic en **"Iniciar Sesión"**

:::info Acceso
Solo usuarios autorizados pueden acceder a la plataforma web.
:::

---

### 5.3 Interfaz Principal

Al iniciar sesión verás:

- 🗺️ **Mapa interactivo** con todos los dispositivos GPS activos
- 📍 **Marcadores** que representan cada vehículo monitoreado
- 📊 **Panel de información** con detalles de los dispositivos

---

### 5.4 Visualización de Dispositivos

#### Información del Marcador

Al hacer clic sobre un marcador se despliega:

| Campo | Descripción |
|-------|-------------|
| **ID del dispositivo** | Identificador único del GPS |
| **Latitud** | Coordenada latitudinal |
| **Longitud** | Coordenada longitudinal |
| **Fecha y hora** | Timestamp del último reporte |

---

### 5.5 Funciones Disponibles

#### Funcionalidades Principales

- ✅ **Visualización en tiempo real** de la ubicación
- ✅ **Historial de rutas** recorridas
- ✅ **Alertas configurables:**
  - Velocidad excesiva
  - Apagado del dispositivo
  - Entrada/salida de zonas geográficas

---

### 5.6 Requisitos Técnicos Web

| Requisito | Especificación |
|-----------|----------------|
| **Navegador** | Chrome, Edge, Firefox (versiones recientes) |
| **Conexión** | Internet estable (mínimo 1 Mbps) |
| **Cuenta** | Usuario activo en la plataforma |
| **Resolución** | Mínimo 1024x768 px |

---

## 6. 💡 Recomendaciones de Uso

### Antes de Usar el Sistema

- ✅ Verifica que el GPS esté encendido
- ✅ Confirma que el chip SIM tenga saldo de datos
- ✅ Asegúrate de tener conexión a internet estable
- ✅ Mantén tu teléfono con batería suficiente

### Durante el Uso

- 📱 Mantén la aplicación actualizada a la última versión
- 🔋 Carga tu dispositivo durante rastreos prolongados
- 🌐 Mantén una conexión a internet estable para mejor rendimiento
- 📍 Coloca el GPS en una posición con buena visibilidad al cielo

### Seguridad

- 🔒 No compartas el número del GPS con personas no autorizadas
- 🔐 Cambia tu contraseña periódicamente
- 👤 No compartas tus credenciales de acceso
- 📵 Cierra sesión al terminar de usar la plataforma web

:::danger Seguridad
El acceso no autorizado al sistema puede comprometer la seguridad de tu vehículo.
:::

---

## 7. 🆘 Soporte Técnico

### Contacto

Para consultas técnicas o soporte, contacta al propietario del sistema a través de su contacto oficial.

### Problemas Comunes

#### El GPS no responde

**Posibles causas:**
- Sin saldo en el chip SIM
- GPS apagado
- Sin señal GPS o GSM

**Soluciones:**
- Verifica el saldo del chip
- Reinicia el dispositivo GPS
- Coloca el GPS en un lugar con mejor señal

#### No se actualiza la ubicación

**Posibles causas:**
- Sin conexión a internet
- Permisos de SMS deshabilitados
- Servidor inactivo

**Soluciones:**
- Verifica tu conexión a internet
- Habilita los permisos necesarios
- Contacta al administrador del sistema

#### No puedo iniciar sesión

**Posibles causas:**
- Credenciales incorrectas
- Cuenta no activada
- Problemas de conexión

**Soluciones:**
- Verifica tus credenciales
- Contacta al administrador
- Revisa tu conexión a internet

---

## 8. 📚 Recursos Adicionales

### Documentación Relacionada

- 📖 [Manual de Instalación](./instalacion) - Configuración inicial del sistema
- 🔧 [Manual Técnico](./manual-tecnico) - Información técnica detallada
- 🎓 [Tutoriales en Video](./tutoriales) - Guías paso a paso

### Enlaces Útiles

| Recurso | Enlace |
|---------|--------|
| **APK Android** | [Descargar](https://www.dropbox.com/scl/fi/vtqd8g9t52dcrc3c0gwvm/apprelease.apk?rlkey=zx0q056thbmagx5drzplim9c3&dl=0) |
| **Plataforma Web** | [Acceder](https://fir-authentication-64f53.web.app/) |
| **Repositorio GitHub** | [Ver código](https://github.com/JuanChimarro/Rastreo-GPS) |

---

## 9. ❓ Preguntas Frecuentes (FAQ)

### ¿Cuánto consume de datos el sistema?

El consumo es mínimo, aproximadamente 1-2 MB por día con rastreo automático activado.

### ¿Funciona sin internet?

La aplicación necesita internet para mostrar el mapa y sincronizar con Firebase. El GPS puede enviar datos por SMS, pero la visualización requiere conexión.

### ¿Puedo usar varios dispositivos GPS?

Sí, el sistema soporta múltiples dispositivos GPS. Cada uno debe configurarse con un IMEI único.

### ¿Es necesario tener la app abierta todo el tiempo?

No, el GPS envía datos al servidor independientemente. La app solo se necesita para visualizar la información.

### ¿Qué hago si pierdo mis credenciales?

Contacta al administrador del sistema para recuperar o restablecer tu acceso.

---

## ✨ Conclusión

Este sistema de rastreo GPS proporciona una solución completa y accesible para el monitoreo vehicular. Con las funcionalidades disponibles en la aplicación móvil y la plataforma web, podrás mantener un control efectivo de tu vehículo en todo momento.

:::tip Disfruta del sistema
Explora todas las funcionalidades y aprovecha al máximo las herramientas disponibles para mantener tu vehículo seguro y monitoreado.
:::

---

**¿Necesitas más ayuda?** Consulta los demás manuales o contacta al soporte técnico.