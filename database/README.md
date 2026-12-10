# Base de datos AWR

Coloca aquí el archivo:

```text
awr_db.sql
```

## Generar el dump (máquina de desarrollo)

```powershell
docker exec awr_postgres pg_dump -U awr_user -d awr_db --no-owner --no-acl -F p -f /tmp/awr_db.sql
docker cp awr_postgres:/tmp/awr_db.sql .\database\awr_db.sql
```

No publicar contraseñas de usuarios en el README ni en scripts de setup.

## Restaurar (máquina de evaluación)

Ver sección **Paso 7** del `README.md` raíz.
