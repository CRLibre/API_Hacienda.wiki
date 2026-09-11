### Instalación de Base de Datos

#### Crear la base de datos

```sql
CREATE DATABASE crlibre_api CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'crlibre_user'@'localhost' IDENTIFIED BY 'su_contraseña';
GRANT ALL PRIVILEGES ON crlibre_api.* TO 'crlibre_user'@'localhost';
FLUSH PRIVILEGES;
```

Configure estos valores en el archivo `.env` (ver [[Instalación]]):

```
DB_NAME=crlibre_api
DB_USERNAME=crlibre_user
DB_PASSWORD=su_contraseña
DB_HOST=localhost
```

#### Importar el esquema base

Desde la raíz del repositorio, importe el archivo SQL base:

```bash
mysql -u crlibre_user -p crlibre_api < recursos/sql/api_base.sql
```

#### Actualizaciones posteriores

Si ya tiene una instalación previa, revise los scripts de actualización en `recursos/sql/updates/`. Cada archivo SQL sigue la convención de nombre `AAAA_MM_DD_NN_descripcion.sql`.

#### Ajuste recomendado

Si su instalación es anterior, ejecute:

```sql
ALTER TABLE files MODIFY COLUMN md5 VARCHAR(40);
```

#### Siguiente paso

Cree un usuario del API según [[Creación de Usuario]].
