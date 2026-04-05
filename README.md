# 🚁 Tactical Drone Simulator & Fleet Manager

[![Build Status](https://img.shields.io/badge/.NET-6.0-purple.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Architecture-MVC-green.svg)](#)

## 📋 Descripción del Proyecto

**Tactical Drone Simulator** es una plataforma web robusta desarrollada en **C# con ASP.NET Core MVC** diseñada para la gestión, interceptación y simulación de escuadrones de drones tácticos. 

El núcleo del sistema se enfoca en la eficiencia algorítmica y el control estricto de la memoria dinámica, implementando estructuras de datos puras para el procesamiento de mensajes encriptados y el cálculo del tiempo óptimo de vuelo en misiones de reconocimiento.

---

## 🛠️ Características Técnicas Principales

* **Gestión de Memoria Dinámica Pura:** Implementación de Listas Enlazadas Dobles y Simples personalizadas, evitando el uso de colecciones genéricas (`System.Collections.Generic`) para garantizar un control absoluto de los punteros y el ciclo de vida de los objetos.
* **Motor de Simulación de Vuelo:** Algoritmo avanzado que calcula el tiempo óptimo de vuelo basándose en desplazamientos verticales concurrentes y emisiones de luz secuenciales.
* **Procesamiento XML (DOM):** Carga y persistencia de datos mediante el análisis jerárquico de archivos XML para la configuración de sistemas y mensajes.
* **Visualización Dinámica:** Generación de grafos y diagramas de flujo en tiempo real utilizando el motor **Graphviz** y renderizado vectorial (SVG).
* **Interfaz Profesional:** Panel de control responsivo construido con Bootstrap 5 y Razor Pages.

---

## 🏗️ Arquitectura del Sistema

El sistema sigue el patrón **Modelo-Vista-Controlador (MVC)**, separando la lógica de negocio y las estructuras de datos de la interfaz de usuario.

### Diagrama de Clases (Estructura de Datos)
```mermaid
classDiagram
    direction TB
    ListaSistemas *-- SistemaDrones
    SistemaDrones *-- ListaDronesSistema
    ListaDronesSistema *-- DronSistema
    DronSistema *-- ListaAlturas
    ListaMensajes *-- Mensaje
    Mensaje *-- ListaInstrucciones
```
🚀 Instalación y Ejecución
Para ejecutar este proyecto de forma local, asegúrate de tener instalado el SDK de .NET 6.0 o superior.

1. Clonar el repositorio:
    ```Bash
    git clone [https://github.com/TU_USUARIO/Tactical-Drone-Simulator.git](https://github.com/TU_USUARIO/Tactical-Drone-Simulator.git)
2. Navegar a la carpeta del proyecto:
    ```Bash
    cd Tactical-Drone-Simulator

3. Restaurar dependencias y ejecutar:
    ```Bash
    dotnet watch run
4. Acceder al sistema:
Abre tu navegador en https://localhost:5001 o http://localhost:5000.

📁 Estructura del Repositorio
`/Controllers:` Lógica de navegación y procesamiento de archivos.

`/Models:` Implementación de las estructuras dinámicas y nodos de memoria.

`/Views:` Interfaces de usuario desarrolladas con Razor.

`/wwwroot:` Recursos estáticos (CSS, JS, Imágenes).
