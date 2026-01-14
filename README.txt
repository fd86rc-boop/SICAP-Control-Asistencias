# SICAP - Sistema de Control de Asistencias (Tungurahua)
**Desarrollado por:** Daniela Resabala
**Asignatura:** Sistemas de Información

## 1. Descripción del Proyecto
Sistema de escritorio desarrollado en Python para la gestión automatizada de asistencias del personal de CONAGOPARE. Implementa una arquitectura en N-Capas (Presentación, Lógica de Negocio y Datos) para garantizar escalabilidad y mantenibilidad.

## 2. Características Técnicas
* **Lenguaje:** Python 3.x
* **Interfaz Gráfica (GUI):** Tkinter (Nativo)
* **Base de Datos:** MySQL 8.0
* **Validaciones:** Algoritmo Módulo 10 (Cédula Ecuatoriana) y Reglas de Negocio Temporales.

## 3. Instalación y Despliegue
1.  Clonar este repositorio.
2.  Instalar dependencias:
    ```bash
    pip install mysql-connector-python
    ```
3.  Ejecutar el script SQL ubicado en `/database/script_inicial.sql` en su servidor MySQL local.
4.  Configurar las credenciales de BD en `src/main.py`.
5.  Ejecutar la aplicación:
    ```bash
    python src/main.py

    ```
