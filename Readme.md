# RDAM Santa Fe: Sistema de Gestión de Trámites

Sistema full stack para solicitar, pagar y emitir certificados del **Registro de Deudores Alimentarios Morosos (RDAM)**. Incluye backend, frontend y un simulador de la pasarela PlusPagos.

> ⚠️ **Proyecto en desarrollo, solo para uso local con datos ficticios.** La autorización está incompleta, los pagos son simulados y el certificado no consulta ningún registro de deudas, por lo que no tiene validez. No lo publiques en un servidor accesible ni cargues datos personales reales.

## 📑 Contenido

- [Funcionalidades](#-funcionalidades)
- [Tecnologías](#️-tecnologías)
- [Estructura](#-estructura)
- [Puesta en marcha](#-puesta-en-marcha)
- [Primer administrador](#-primer-administrador)
- [Uso](#-uso)
- [API](#-api)
- [Pruebas](#-pruebas)
- [Limitaciones](#-limitaciones)

## ✨ Funcionalidades

**Ciudadano**
- Verificación del email con reCAPTCHA y un código de 6 caracteres (letras y números), válido por 15 minutos.
- Creación de solicitudes, con un contador de 15 minutos en el formulario.
- Consulta de trámites, pago y descarga del certificado emitido.

**Operador**
- Listado de trámites con filtros por CUIL, estado y fecha.
- Rechazo de solicitudes pendientes (la tabla se actualiza antes de la respuesta del servidor).
- Emisión de certificados para trámites pagados.

**Administrador**
- Las funciones del operador, más el alta y la edición de usuarios.

### Estados de un trámite

```
PENDIENTE ──pago aprobado──▶ PAGADA ──emisión──▶ EMITIDA
    └────rechazo del operador───▶ RECHAZADA
```

Los estados `VENCIDA` y `EMITIDA_VENCIDA` están definidos, pero todavía no hay vencimiento automático. El costo del trámite está fijado en `1250.00`.

## 🛠️ Tecnologías

| Parte | Stack |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, PostgreSQL, JWT, Argon2, ReportLab, Mailtrap |
| Frontend | React 19, React Router 7, Vite 8, Axios, reCAPTCHA v2 |
| Pasarela simulada | Node.js, Express, CryptoJS (AES-256-CBC) |
| Entorno | Docker Compose |

## 📂 Estructura

```
├── rdam-backend/
│   ├── app/
│   │   ├── main.py            # Endpoints y configuración de FastAPI
│   │   ├── crud.py            # Operaciones de base de datos
│   │   ├── models.py          # Modelos y estados
│   │   ├── schemas.py         # Validación con Pydantic
│   │   ├── security.py        # JWT y hash de contraseñas
│   │   ├── crypto_pay.py      # Cifrado para la pasarela
│   │   └── services/          # Generación de PDF y servicio de pagos (sin uso)
│   ├── docker-compose.yml     # API y PostgreSQL
│   ├── requirements.txt
│   └── RDAM_Collection.postman_collection.json
└── rdam-frontend/
    ├── rdam-front/src/        # Aplicación React
    ├── pasarela-campus-2026/  # Mock de PlusPagos
    └── docker-compose.yml     # Frontend y pasarela
```

## 🚀 Puesta en marcha

### Requisitos

- Git
- [Docker](https://www.docker.com/) con Docker Compose
- Una cuenta de [Mailtrap](https://mailtrap.io/) (Email Sandbox)
- Un par de claves de reCAPTCHA v2 (casilla "No soy un robot") habilitado para `localhost`

Para ejecutar sin Docker: Python 3.10+, PostgreSQL y Node.js 20.19+ o 22.12+.

### 1. Clonar

```bash
git clone https://github.com/maariasGH/Sistema-RDAM-Completo---Back-Front-Pasarela.git
cd Sistema-RDAM-Completo---Back-Front-Pasarela
```

### 2. Configurar el backend

Creá `rdam-backend/app/.env` (o reemplazá el contenido del existente):

```env
# Para Docker. La contraseña debe coincidir con POSTGRES_PASSWORD en docker-compose.yml
DATABASE_URL=postgresql://postgres:TU_PASSWORD@db:5432/rdam_db

# Debe coincidir con la clave del mock. Valor de prueba, solo para uso local
SECRET_KEY=clave-secreta-campus-2026
MERCHANT_GUID=test-merchant-001
PLUSPAGOS_URL=http://localhost:3000

# Mailtrap
API_TOKEN=tu_token_de_mailtrap

# reCAPTCHA v2
RECAPTCHA_SECRET_KEY=tu_clave_secreta_recaptcha
```

No subas este archivo a Git.

Además:

- **reCAPTCHA:** reemplazá `sitekey` en `CitizenFlow.jsx` y `MisTramites.jsx` (en `rdam-frontend/rdam-front/src/components/`) por la clave de sitio que corresponde a tu clave secreta.
- **Mailtrap:** reemplazá `inbox_id` en la función `enviar_email` de `rdam-backend/app/main.py` por el ID de tu inbox. El envío usa la API de Mailtrap, no SMTP.

En desarrollo, el código de acceso queda en la tabla `codigos_temporales`. Si `API_TOKEN` está definido, también se imprime en la consola del backend, aunque falle el envío.

### 3. Levantar el backend y la base de datos

> **Primer arranque en un clon nuevo:** la carpeta `rdam-backend/postgres_data/` del repositorio está incompleta para PostgreSQL (Git no guarda las carpetas vacías). Movela fuera del repo antes de iniciar para que Docker cree una base limpia. Si ya tenés una instalación funcionando con datos en esa carpeta, no la muevas.

```bash
cd rdam-backend
docker compose up --build
```

| Servicio | Dirección |
|---|---|
| API | `http://localhost:8000` |
| Swagger UI | `http://localhost:8000/docs` |
| PostgreSQL | `localhost:5433` |

Las tablas se crean automáticamente al iniciar la API. El código del backend no se monta como volumen: después de modificarlo, volvé a ejecutar el comando con `--build`.

### 4. Levantar el frontend y la pasarela

En otra terminal, desde la raíz del repo:

```bash
cd rdam-frontend
docker compose up --build
```

| Servicio | Dirección |
|---|---|
| Frontend | `http://localhost:5173` |
| Pasarela simulada | `http://localhost:3000` |
| Panel de la pasarela | `http://localhost:3000/dashboard` |

Este Compose no monta el código del frontend, así que **los cambios no se reflejan solos**. Para trabajar con recarga automática, usá la opción local.

<details>
<summary><strong>Ejecución local (backend y frontend sin Docker)</strong></summary>

**Backend.** Creá la base `rdam_db` en PostgreSQL y cambiá el host en `.env`:

```env
DATABASE_URL=postgresql://postgres:TU_PASSWORD@localhost:5432/rdam_db
```

```bash
cd rdam-backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Pasarela** (desde la raíz del repo):

```bash
cd rdam-frontend/pasarela-campus-2026/pluspagos-mock-simple
npm install
npm start
```

**Frontend** (desde la raíz del repo):

```bash
cd rdam-frontend/rdam-front
npm install
npm install axios    # todavía no figura en este package.json
npm run dev
```

La pasarela notifica los pagos a `http://host.docker.internal:8000/api/pagos/webhook`. Si la ejecutás sin Docker, cambiá esa dirección en su panel a `http://localhost:8000/api/pagos/webhook`.

</details>

## 👤 Primer administrador

Con la base **recién creada y vacía**, creá el primer usuario desde Swagger (`POST /api/usuarios`) con este cuerpo:

```json
{
  "nombre_completo": "Admin Sistema",
  "login": "admin",
  "rol": "ADMINISTRADOR",
  "registrador_id": 1,
  "password": "elegi-una-contraseña"
}
```

El `registrador_id: 1` hace que el primer usuario figure como registrado por sí mismo.

> `datos-de-prueba.sql` usa valores de relleno en lugar de hashes, así que sus usuarios no sirven para iniciar sesión.

## 🧭 Uso

| Ruta del frontend | Para qué sirve |
|---|---|
| `/` | Inicio |
| `/sol-cert` | Solicitar un certificado |
| `/mis-tramites` | Consultar, pagar y descargar |
| `/login` | Acceso del personal; muestra el panel según el rol |

### Recorrido completo

1. En `/sol-cert`, verificá tu email y cargá la solicitud.
2. En `/mis-tramites`, pagá el trámite pendiente.
3. En `/login`, entrá como operador o administrador y emití el certificado.
4. Volvé a `/mis-tramites` y descargá el PDF.

### Tarjetas de prueba

| Número | Resultado |
|---|---|
| `4242 4242 4242 4242` | ✅ Aprobada |
| `4000 0000 0000 0002` | ❌ Rechazada |

Usá cualquier CVV de 3 dígitos y una fecha de vencimiento futura. Un pago rechazado deja el trámite en `PENDIENTE`.

## 🔌 API

La documentación interactiva está en `http://localhost:8000/docs`.

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/auth/login` | Login del personal |
| POST | `/api/auth/ciudadano/solicitar-codigo` | Envía el código por email |
| POST | `/api/auth/ciudadano/verificar` | Valida el código y devuelve un JWT |
| POST | `/api/tramites/crear` | Crea un trámite (requiere `Authorization: Bearer <token>`) |
| GET | `/api/tramites` | Lista y filtra trámites |
| GET | `/api/tramites/mis-solicitudes` | Trámites de un email |
| PATCH | `/api/tramites/{id}` | Cambia el estado |
| POST | `/api/pagos/checkout` | Prepara el pago cifrado |
| POST | `/api/pagos/webhook` | Recibe el resultado del pago |
| GET | `/api/pagos/exito` | Redirige al frontend tras un pago exitoso |
| GET | `/api/pagos/error` | Redirige al frontend tras un error |
| POST | `/api/certificados/emitir` | Emite el certificado de un trámite pagado |
| GET | `/api/certificados/{tramite_id}` | Descarga el PDF |
| GET | `/api/admin/users` | Lista usuarios |
| POST | `/api/usuarios` | Crea un usuario |
| PUT | `/api/admin/users/{id}` | Edita un usuario |

## 🧪 Pruebas

1. Importá `rdam-backend/RDAM_Collection.postman_collection.json` en Postman.
2. Configurá la variable `base_url` como `http://localhost:8000`.
3. Para crear un trámite, verificá un código de ciudadano y usá el `access_token` en el header `Authorization: Bearer <token>`.

La solicitud del código requiere un token válido de reCAPTCHA; no hay un token de prueba para saltear la validación.

El plan de pruebas del backend está en el PDF incluido en `rdam-backend/`.

## 🚧 Limitaciones

- La autenticación y la autorización por roles están incompletas.
- La pasarela es un simulador y no procesa dinero real.
- El PDF tiene un resultado fijo y se genera al descargarlo. La URL de S3 que se guarda es de ejemplo.
- Las direcciones del frontend, la API y las redirecciones de pago apuntan a `localhost` desde el código. La variable `VITE_API_URL` del Compose no se usa.
