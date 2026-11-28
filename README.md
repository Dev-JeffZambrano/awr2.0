# AWR — Aplicativo Web Resiliente

Sistema web académico para **facturación y análisis histórico de ventas en supermercados bajo alta latencia**.

Stack:

- PHP 8.3 + Apache (WampServer)
- PostgreSQL 18 (Docker)
- Eloquent (`illuminate/database`)
- Axios (frontend)
- Toxiproxy (latencia artificial en confirmación de factura)
- Redpanda (cola de recuperación)
- ClickHouse (analítica; opcional para la demo básica)

Repositorio: [https://github.com/Dev-JeffZambrano/awr2.0](https://github.com/Dev-JeffZambrano/awr2.0)

---

## 1. Requisitos

| Herramienta | Versión sugerida | Para qué |
|---|---|---|
| Windows 10/11 | — | Entorno de evaluación |
| [WampServer](https://www.wampserver.com/) | 3.3+ con PHP **8.3** | Apache + PHP |
| Extensiones PHP | `pdo_pgsql`, `pgsql`, `mbstring`, `openssl`, `curl`, `json` | Conexión y runtime |
| [Composer](https://getcomposer.org/) | 2.x | Dependencias PHP |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | vigente | PostgreSQL, Toxiproxy, Redpanda, ClickHouse |
| Git | vigente | Clonar el código |

Puerto libre recomendado: **80** (Apache), **5433** (PostgreSQL), **15433** (Toxiproxy), **19092** (Redpanda).

---

## 2. Credenciales de prueba (por rol)

Después de restaurar la base y ejecutar el script de credenciales (paso 6), usar:

| Rol | Usuario | Contraseña | Destino al iniciar sesión |
|---|---|---|---|
| **Administrador** | `jzambrano` | `AwrDemo2026*` | `dashboardAdministrador.php` |
| **Administrativo** | `rsaenz` | `AwrDemo2026*` | `dashboardAdministrativo.php` |
| **Operador** | `asaenz` | `AwrDemo2026*` | `dashboardOperador.php` |

Usuarios adicionales (misma clave `AwrDemo2026*`):

- Administrativo: `iramirez`
- Operador: `azambrano`, `gzambrano`, `rzambrano`

> `ezambrano` está inactivo a propósito; no debe poder iniciar sesión.

### Módulos relevantes por rol

**Administrador:** dashboard, monitoreo (resiliencia / Redpanda), servicios, bases de datos, usuarios y accesos, clientes, configuración, portafolio.

**Administrativo:** dashboard, cartera de clientes, catálogo de precios, analítica.

**Operador:** dashboard, punto de venta (facturación resiliente), facturas emitidas, catálogo, stock, fichero de clientes.

---

## 3. Instalación paso a paso (máquina nueva)

### Paso 1 — Clonar o descomprimir

**Opción A (Git):**

```bash
cd C:\wamp64\www
git clone https://github.com/Dev-JeffZambrano/awr2.0.git awr
cd awr
```

**Opción B (ZIP de Google Drive):**

1. Descargar el ZIP del Drive.
2. Extraerlo en `C:\wamp64\www\awr`
3. Verificar que existan `login.php`, `composer.json`, `docker-compose.yml` y `database\awr_db.sql`

La URL de acceso quedará:

```text
http://localhost/awr/login.php
```

### Paso 2 — Dependencias PHP

En PowerShell, dentro de la carpeta del proyecto:

```powershell
cd C:\wamp64\www\awr
composer install
```

Debe crearse la carpeta `vendor/`.

### Paso 3 — Archivo `.env`

```powershell
copy .env.example .env
```

Valores mínimos que deben coincidir con Docker:

- `DB_HOST=127.0.0.1`
- `DB_PORT=5433`
- `DB_DATABASE=awr_db`
- `DB_USERNAME=awr_user`
- `DB_PASSWORD=Awr2026Db*`
- `DB_FACTURACION_HOST=127.0.0.1`
- `DB_FACTURACION_PORT=15433`
- `POSTGRES_PASSWORD=Awr2026Db*`
- `REDPANDA_BROKERS=127.0.0.1:19092`

### Paso 4 — ClickHouse (archivo montado por Compose)

Si no existe `tools\clickhouse\powerbi-reader.xml`:

```powershell
copy tools\clickhouse\powerbi-reader.example.xml tools\clickhouse\powerbi-reader.xml
```

Ajusta la contraseña del XML para que coincida con `CLICKHOUSE_POWERBI_PASSWORD` del `.env` si cambias los valores por defecto.

### Paso 5 — Red y volúmenes Docker (primera vez)

Este `docker-compose.yml` usa red y volumen de PostgreSQL externos. Créalos una sola vez:

```powershell
docker network create awr_default
docker volume create awr_postgres_data
```

Si ya existen, Docker avisará y puedes continuar.

### Paso 6 — Levantar contenedores

```powershell
cd C:\wamp64\www\awr
docker compose up -d
docker compose ps
```

Espera a que `awr_postgres` y `awr_redpanda` queden **healthy**.

Comprobar PostgreSQL:

```powershell
docker exec awr_postgres pg_isready -U awr_user -d awr_db
```

### Paso 7 — Restaurar la base de datos

El dump de entrega debe estar en:

```text
database\awr_db.sql
```

Restaurar:

```powershell
# Si el volumen es nuevo, la BD awr_db ya fue creada por el contenedor.
# Cargar el dump:
Get-Content -Raw .\database\awr_db.sql | docker exec -i awr_postgres psql -U awr_user -d awr_db
```

Si el dump falla por objetos ya existentes (reintento), recrea el volumen limpio:

```powershell
docker compose stop postgres
docker volume rm awr_postgres_data
docker volume create awr_postgres_data
docker compose up -d postgres
# esperar healthy y volver a cargar el dump
Get-Content -Raw .\database\awr_db.sql | docker exec -i awr_postgres psql -U awr_user -d awr_db
```

### Paso 8 — Credenciales de prueba

Con contenedores arriba y `.env` listo:

```powershell
php tools\setup\establecer-credenciales-prueba.php
```

Salida esperada: `OK` para los usuarios demo y la clave `AwrDemo2026*`.

### Paso 9 — Apache / WampServer

1. Abrir WampServer (icono verde).
2. Confirmar PHP **8.3** y extensión **pgsql / pdo_pgsql** activas.
3. Abrir: [http://localhost/awr/login.php](http://localhost/awr/login.php)
4. Iniciar sesión con un usuario de la tabla de credenciales.

### Paso 10 — (Recomendado) Consumidor de facturas pendientes

Para materializar ventas diferidas cuando hay latencia alta:

```powershell
php tools\consumidor\facturasPendientes.php
```

Dejar esa ventana abierta durante la demo de resiliencia.

---

## 4. Verificación rápida

1. Login Administrador → Monitoreo muestra estado de PostgreSQL / Redpanda.
2. Login Operador → Punto de venta: buscar producto, agregar, cobrar.
3. Login Administrativo → Catálogo / Analítica.
4. (Opcional) Latencia: con Toxiproxy activo, la confirmación de factura usa el puerto `15433`.

Herramientas auxiliares (CLI, no por navegador):

| Script | Uso |
|---|---|
| `tools/toxiproxy/latencia.ps1` | Activar / quitar latencia artificial |
| `tools/consumidor/facturasPendientes.php` | Consumir cola Redpanda |
| `tools/setup/establecer-credenciales-prueba.php` | Resetear claves demo |

---

## 5. Estructura del proyecto

```text
awr/
├── login.php, puntoVenta.php, dashboard*.php   # Vistas
├── app/
│   ├── Controllers/     # Axios → switch(op) → JSON
│   ├── Models/          # Eloquent
│   ├── Services/        # Lógica (venta, resiliencia, Redpanda)
│   └── config/          # database.php, seguridad.php
├── public/css | js | img
├── tools/               # Docker helpers, consumidor, setup
├── database/awr_db.sql  # Dump para restaurar (paquete Drive)
├── docker-compose.yml
├── bootstrap.php
├── composer.json
├── .env.example
└── README.md
```

Flujo típico:

```text
Vista PHP → JavaScript → Axios → Controller PHP → Service (si aplica) → Model → PostgreSQL
```

---

## 6. Empaquetar para Moodle / Google Drive (código fuente)

La entrega pide un ZIP con fuentes + base + instrucciones.

1. En la máquina de desarrollo, asegurar dump actualizado:

```powershell
docker exec awr_postgres pg_dump -U awr_user -d awr_db --no-owner --no-acl -F p -f /tmp/awr_db.sql
docker cp awr_postgres:/tmp/awr_db.sql .\database\awr_db.sql
php tools\setup\establecer-credenciales-prueba.php
# volver a exportar el dump si acabas de resetear claves
```

2. Crear ZIP **sin** incluir:

- `vendor/` (se regenera con `composer install`)
- `.env` (llevar solo `.env.example`)
- `.git/`
- `documentacion/`
- videos (`.mp4`)

3. Sí incluir:

- Todo el código fuente
- `database/awr_db.sql`
- `README.md`
- `.env.example`
- `composer.json` / `composer.lock`
- `docker-compose.yml`
- `tools/` (incluye setup y toxiproxy)

4. Subir el ZIP a Google Drive con permiso de **ver y descargar**.
5. En Moodle registrar:
   - Enlace 1: código fuente (Drive)
   - Enlace 2: video demostrativo (Drive)

---

## 7. Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| `No se encontró el archivo .env` | Copiar `.env.example` → `.env` |
| Error PDO / connection refused | `docker compose ps` y puerto `5433` |
| Login falla con clave demo | Ejecutar `php tools/setup/establecer-credenciales-prueba.php` |
| Página en blanco | Extensión `pgsql` en Wamp; logs de Apache |
| `composer install` falla | PHP 8.3 en PATH; Composer instalado |
| ClickHouse no arranca | Falta `tools/clickhouse/powerbi-reader.xml` |
| Red/volumen Docker | Crear `awr_default` y `awr_postgres_data` (paso 5) |
| 403 en `/tools` | Es correcto: `.htaccess` bloquea ejecución HTTP de herramientas |

---

## 8. Autores

- Jefferson Antonio Zambrano Jama — [Dev-JeffZambrano](https://github.com/Dev-JeffZambrano)
- Proyecto de Ingeniería en Software — Universidad Estatal de Milagro (UNEMI)

---

## 9. Licencia de uso académico

Material de entrega académica. Uso permitido para evaluación docente y reproducción local del caso práctico.
