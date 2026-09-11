### Instalación de los paquetes necesarios

#### Requisitos mínimos

| Componente | Versión / detalle |
|------------|-------------------|
| PHP | >= 7.4 |
| Extensiones PHP | curl, xml, openssl, mysqli |
| Base de datos | MySQL o MariaDB |
| Servidor web | Apache, Nginx o IIS |

#### Instalación en Ubuntu/Debian

```bash
sudo apt update
sudo apt install php php-cli php-curl php-xml php-mysqli php-openssl \
  mysql-server apache2 libapache2-mod-php composer
```

#### Instalación en CentOS/RHEL

```bash
sudo yum install php php-cli php-curl php-xml php-mysqli php-openssl \
  mariadb-server httpd composer
```

#### Verificar extensiones PHP

```bash
php -m | grep -E 'curl|xml|openssl|mysqli'
```

#### Instalar dependencias del proyecto

Desde la raíz del repositorio:

```bash
composer install
```

#### Configuración posterior

1. Crear el archivo `.env` según [[Instalación]].
2. Importar la base de datos según [[Instalación de Base de Datos]].
3. Verificar el funcionamiento con [[Primera petición al API]].

#### Docker (opcional)

El repositorio incluye archivos Docker en `docker-php-apache/` y un `docker-compose.yml`. Consulte el archivo `docker-compose.md` en el repositorio para instrucciones detalladas.
