BackEnd:
RDAM Santa Fe - Backend Oficial

Este es el backend oficial del sistema de gestión de trámites RDAM. Desarrollado con FastAPI, SQLAlchemy y PostgreSQL.



🚀 Características



Simuladas (Futuro Desarrollo Completo cuando se integre el FrontEnd):

Autenticación: JWT con validación de tokens y OTP vía Mailtrap.



Seguridad: Integración con Google reCAPTCHA v3.



Pagos: Integración con Mock de PlusPagos.



Completas:

Certificados: Generación automática de PDFs con ReportLab.



🛠️ Instalación y Configuración

1\. Requisitos Previos

Python 3.10+



PostgreSQL instalado y corriendo.



2\. Clonar el repositorio

Bash

git clone https://github.com/tu-usuario/rdam-backend.git

cd rdam-backend



3\. Instalar dependencias

Ejecuta el siguiente comando para instalar todas las librerías necesarias:



Bash

pip install fastapi uvicorn sqlalchemy pydantic\[email] reportlab requests python-multipart pycryptodome psycopg2-binary python-jose\[cryptography] python-dotenv mailtrap



4\. Variables de Entorno

Crea un archivo .env dentro de la carpeta app/ con el siguiente contenido:



Fragmento de código

SECRET\_KEY=tu\_clave\_secreta\_super\_larga

SMTP\_USER=tu\_usuario\_mailtrap

SMTP\_PASS=tu\_password\_mailtrap

SMTP\_SERVER=smtp.mailtrap.io

SMTP\_PORT=2525

API\_TOKEN=tu\_token\_mailtrap

MERCHANT\_GUID=tu\_guid\_comercio

PLUSPAGOS\_URL=url\_del\_mock\_pluspagos

RECAPTCHA\_SECRET\_KEY=tu\_clave\_google\_recaptcha



🏃‍♂️ Cómo ejecutar el proyecto

Iniciar el servidor:



Bash

uvicorn app.main:app --reload



Acceder a la documentación:

Una vez iniciado, entra en http://localhost:8000/docs. Allí podrás probar todos los endpoints usando la interfaz de Swagger UI.



🧪 Pruebas con Postman

Para facilitar las pruebas, hemos incluido una colección.



Importa el archivo RDAM\_Collection.json en Postman.



Asegúrate de configurar la variable base\_url como http://localhost:8000.



Para endpoints protegidos, primero verifica el código del ciudadano, copia el access\_token y pégalo en el header Authorization (formato: Bearer <TOKEN>).



📝 Notas de Desarrollo

Captcha: En desarrollo, puedes usar el token token\_prueba\_123 para saltar la validación de Google reCAPTCHA.



Base de Datos: El sistema creará las tablas automáticamente al iniciar gracias a models.Base.metadata.create\_all.

-----------------------------------------------------------
FrontEnd:
# 🚀 RDAM Frontend - Sistema de Gestión de Trámites

Este es el frontend del sistema **RDAM**, desarrollado con **React + Vite**. La aplicación permite a los ciudadanos solicitar certificados mediante validación por correo electrónico y a los operadores gestionar dichas solicitudes.

## 🛠️ Tecnologías Utilizadas

* **React 20** (Hooks, Context, Router)
* **Vite** (Build tool ultra rápido)
* **Axios** (Peticiones HTTP)
* **Google ReCAPTCHA** (Seguridad en formularios)
* **Docker** (Containerización)

---

## 📦 Instalación y Setup

### Requisitos Previos
* [Docker](https://www.docker.com/) y Docker Desktop instalado.
* El backend de RDAM corriendo (por defecto en el puerto `8000`).

### Corriendo con Docker (Recomendado)

Para levantar el entorno de desarrollo con **Hot Reload** (refresco automático) activado:

1.  Asegúrate de estar en la raíz del proyecto.
2.  Ejecuta el siguiente comando:
    ```bash
    docker compose up --build
    ```
3.  La aplicación estará disponible en: `http://localhost:5173`

---

## 🎨 Características Principales

### 👤 Flujo del Ciudadano (`/citizen`)
* **Validación de Identidad:** Ingreso de email + ReCAPTCHA.
* **Código de Seguridad:** Validación por código de 6 dígitos.
* **Sesión Temporizada:** El formulario expira a los **15 minutos** por seguridad, redirigiendo al inicio.
* **Formulario de Trámite:** Carga de datos personales y creación de solicitud.

### 👷 Panel del Operador (`/operador`)
* **Gestión en Tiempo Real:** Visualización de trámites con estados dinámicos.
* **Filtros Avanzados:** Búsqueda por CUIL, Estado (Pendiente, Pagada, Rechazada, Emitida) y Fecha.
* **Acciones Rápidas:**
    * `Rechazar`: Cambia el estado a RECHAZADA.
    * `Emitir Certificado`: Genera el documento final para trámites pagados.
* **Optimistic UI:** Los cambios se reflejan en la tabla instantáneamente antes de confirmar con el servidor.

---

## 📂 Estructura del Proyecto

```text
src/
 ├── components/   
 ├── App.jsx         # Enrutamiento principal
 └── main.jsx        # Punto de entrada 