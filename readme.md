# Proyecto WordPress con Docker

## Requisitos
- Docker Desktop instalado

## Iniciar el proyecto
```bash
docker-compose up -d
```

## Accesos
- **WordPress**: http://localhost:8080
- **phpMyAdmin**: http://localhost:8081 (usuario: root, contraseña: root_password)

## Comandos WP-CLI más usados

### Información del sistema
```bash
docker-compose run --rm wpcli wp --info
docker-compose run --rm wpcli wp core version

# Usar alias para acortar el código de wpcli
function wp { docker-compose run --rm wpcli wp $args }
# En lugar de: docker-compose run --rm wpcli wp core version
wp core version

# En lugar de: docker-compose run --rm wpcli wp plugin list
wp plugin list
```

### Gestión de plugins
```bash
# Listar plugins
docker-compose run --rm wpcli wp plugin list

# Instalar plugin
docker-compose run --rm wpcli wp plugin install contact-form-7 --activate

# Desactivar plugin
docker-compose run --rm wpcli wp plugin deactivate contact-form-7
```

### Gestión de temas
```bash
# Listar temas
docker-compose run --rm wpcli wp theme list

# Activar tema
docker-compose run --rm wpcli wp theme activate twentytwentyfour
```

### Base de datos
```bash
# Exportar backup
docker-compose run --rm wpcli wp db export backup.sql

# Importar backup
docker-compose run --rm wpcli wp db import backup.sql
```

### Usuarios
```bash
# Listar usuarios
docker-compose run --rm wpcli wp user list

# Crear usuario
docker-compose run --rm wpcli wp user create editor editor@ejemplo.com --role=editor
```

## Parar el proyecto
```bash
docker-compose down
```