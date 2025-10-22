# 🚀 Guía de Despliegue en Ionos

Este documento describe los pasos necesarios para desplegar correctamente el proyecto **Laravel** en un servidor **Ionos**.

---

## 🧰 Requisitos previos

Antes de comenzar, asegúrate de contar con:

- Acceso **SSH completo** al servidor.  
- Credenciales de la **base de datos** (host, nombre, usuario y contraseña) Si no crea unos nuevos.  
- Acceso al **repositorio de GitHub** donde se encuentra el proyecto.  

---

## ⚙️ Clonación del proyecto

1. Conéctate al servidor mediante SSH.  
2. Clona el repositorio en el directorio correspondiente:
   ```bash
   git clone git@github.com:usuario/repositorio.git
   ```
3. Una vez clonado, ubica la carpeta del proyecto (por ejemplo, `api-v1`).

---

## 🌐 Configuración del dominio

1. Crea un **subdominio** desde el panel de control de Ionos.  
2. Configura la ruta del subdominio para que apunte al directorio:  
   ```
   public_html/tu_proyecto/public
   ```
   > La carpeta `public` debe ser la raíz visible del sitio web.

---

## 🧾 Configuración del entorno

1. Copia el archivo de entorno:
   ```bash
   cp .env.example .env
   ```
2. Edita el archivo `.env` y configura los valores de producción:

   ```env
   APP_ENV=production
   APP_DEBUG=false
   APP_URL=https://tu-dominio.com

   DB_CONNECTION=mysql
   DB_HOST=localhost
   DB_PORT=3306
   DB_DATABASE=nombre_base
   DB_USERNAME=usuario
   DB_PASSWORD=contraseña
   ```

3. Genera la clave de la aplicación:
   ```bash
   php artisan key:generate
   ```

4. Configura también cualquier otra variable necesaria para producción (por ejemplo, `MAIL_`, `QUEUE_`, `CACHE_`, etc.).

---

## 🛠️ Configuración de PHP y comandos Artisan

En Ionos, las versiones de PHP se ejecutan con rutas específicas.  
Por ejemplo, para PHP 8.4:

```bash
/usr/bin/php8.4-cli artisan migrate
```

También puedes usar el **alias personalizado** que configure en el servidor:

1. Ingresa al modo `bash`:
   ```bash
   bash
   ```
2. Usa el alias para ejecutar comandos Artisan:
   ```bash
   phpcli artisan migrate
   ```

> ⚠️ Antes de ejecutar migraciones o comandos Artisan, asegúrate de que tu archivo `.env` esté correctamente configurado con los datos de la base de datos.

---

## 🔒 Archivo `.htaccess`

Es necesario reemplazar el archivo `.htaccess` dentro de la carpeta `public` por el que se proporciona en este repositorio.  
Este archivo permite que las rutas de Laravel funcionen correctamente en el entorno de Ionos.

---


## 🧹 Instalación del proyecto

Para instalar la carpeta `vendor`usa el comando 

```bash
composer install
```

Para subir los estilos de npm, es necesario que en tu local ejecutes:

```bash
npm run build
```

para que generes los estilos, despues en tu local comprime la carpeta `public/build` y extraela en la carpeta `public` del proyecto


---

## 🧹 Permisos de carpetas

Asegúrate de otorgar los permisos correctos a las carpetas necesarias para que Laravel pueda escribir logs y caché:

```bash
chmod -R 775 storage bootstrap/cache
```

En caso de problemas de escritura, también puedes asignar el grupo de usuario correcto:
```bash
chown -R usuario:grupo storage bootstrap/cache
```

---

## ✅ Finalización

Una vez completados los pasos anteriores:

1. Verifica que el sitio cargue correctamente desde el navegador.  
2. Si es necesario, limpia las cachés del framework:
   ```bash
   phpcli artisan optimize:clear
   ```
3. El proyecto debería estar funcionando correctamente en producción. 🎉

---

## 🧩 Tareas adicionales (opcional)

Si el proyecto utiliza **colas o jobs**, asegúrate de configurar correctamente el **cron job** o **supervisor** en Ionos.

Por ejemplo, para ejecutar el scheduler de Laravel cada minuto:

```bash
* * * * * /usr/bin/php8.4-cli /ruta/a/tu_proyecto/artisan schedule:run >> /dev/null 2>&1
```

---

## 🛠️ Solución de problemas comunes (Troubleshooting)

### ❌ Error 500 en el navegador
- Verifica los permisos de las carpetas `storage` y `bootstrap/cache`.
- Asegúrate de que el `.env` tenga valores válidos.
- Ejecuta:
  ```bash
  phpcli artisan config:clear
  phpcli artisan cache:clear
  phpcli artisan route:clear
  ```

### ⚠️ Comandos Artisan no funcionan
- Comprueba la versión de PHP que estás usando.
- Usa la ruta completa del ejecutable PHP:
  ```bash
  /usr/bin/php8.4-cli artisan migrate
  ```

### 🔑 APP_KEY no configurada
- Genera la clave de aplicación:
  ```bash
  phpcli artisan key:generate
  ```

---

## 📄 Información adicional

- **Framework:** Laravel  
- **Servidor:** Ionos  
- **Versión PHP recomendada:** 8.3 o superior  
- **Autor:** _CzarGarcia_

---
