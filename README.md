# Proyecto MaquiGest

Documentación, análisis de requisitos y estructura general del proyecto *MaquiGest* (ADSO - SENA).

## 📊 Matriz de Requisitos y Documentación en Línea
Haz clic en el siguiente enlace para revisar las hojas de cálculo interactivas en Google Sheets:

🔗 *[Abrir Documento en Google Sheets](https://docs.google.com/spreadsheets/d/1fIkaLwQx8SZK8ujD1_7PPIrsaVXJ69WTRqTn6jCkX2A/edit?usp=sharing)*

---


## 📁 Estructura del Proyecto
* **[`_docs_/`](./_docs_)**: Documentación por trimestres (SRS IEEE 830, épicas e historias de usuario).
* **[`backend/`](./backend)**: Lógica del servidor y API.
* **[`database/`](./database)**: Scripts y modelado de base de datos.
* **[`frontend_web/`](./frontend_web)**: Interfaz web del sistema.
* **[`frontend_mobile/`](./frontend_mobile)**: Reservado. Esta versión no incluye aplicación móvil nativa: el sistema se usa desde el navegador, con diseño adaptable a celular.

## 🧩 Módulos (objetivos específicos)
Usuarios · Equipos · Pedidos · Servicio técnico · Pagos · Reportes gráficos e impresos.

## 🛠️ Tecnologías (propuesta)
* **Arquitectura:** cliente-servidor por capas (patrón de diseño MVC).
* **Front-End:** HTML5, CSS3, JavaScript (ECMAScript 2025) y Bootstrap 5.3.8.
* **Back-End:** PHP 8.5 · **Framework:** Laravel 13.
* **Base de datos:** MySQL 8.4 LTS · **Servidor web:** Apache 2.4.
* **Seguridad:** ingreso por roles; los técnicos entran con su cédula.

## 📅 Cronograma
7 trimestres (21 meses): análisis y diseño (T1–T2), base de datos y desarrollo (T3–T4), pruebas (T5), instalación (T6) y despliegue (T7). Los entregables de cada trimestre están en `_docs_/trim_N`.