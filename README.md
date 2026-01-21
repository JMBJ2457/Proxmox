# Instalación y Configuración de Immich en Proxmox con Tailscale

En este repositorio vamos a explicar cómo instalar y configurar Immich en Proxmox, utilizando un contenedor con Tailscale para acceder de forma segura. Este proceso se realizará paso a paso, desde la creación del contenedor hasta la configuración final. Para este proyecto vamos a necesitar un servidor Proxmox con acceso a internet y un cliente Tailscale, así como un dispositivo de almacenamiento externo (opcional) para levantar allí nuestro servicio y almacenar nuestras fotos y videos, manteniendo así una arquitectura segura, modular y escalable.

## Preparación del Disco Externo (Opcional)

En mi caso, quise mantener mi servicio de Immich desplegado en un disco diferente al del sistema operativo para mantener una arquitectura más modular y escalable. Para ello, seguiremos los siguientes pasos:

**Disco a utilizar:** Hitachi HTS725050A7E630  
**Capacidad:** 500GB

### Procedimiento:

#### 1. Acceder al servidor Proxmox vía SSH
Accede a tu servidor Proxmox desde tu dispositivo cliente usando SSH.

#### 2. Conectar e identificar el disco externo
Primero que nada, debemos conectar el disco externo al servidor Proxmox e identificarlo. Para ello, podemos usar el comando `lsblk` para listar los discos disponibles.

```bash
lsblk
```

#### 3. Formatear el disco con el sistema de archivos ext4
A partir de este punto, es muy importante tener extremo cuidado con los siguientes comandos, ya que son destructivos y pueden ocasionar pérdida de información.

**⚠️ ADVERTENCIA:** Estos comandos borrarán todos los datos del disco seleccionado.

Primero limpiamos el disco:
```bash
wipefs /dev/{nombre_del_disco}
```

Y borramos todas las particiones con:
```bash
wipefs -a /dev/{nombre_del_disco}
```

Después creamos una partición nueva:
```bash
gdisk /dev/{nombre_del_disco}
```

Dentro de gdisk, sigue estas opciones:
- `o` para eliminar la tabla de particiones existente
- `n` para crear una nueva partición (acepta los valores por defecto)
- `w` para escribir los cambios y salir

#### 4. Formatear la partición y configurar el montaje
Utilizando el comando `ls -la /dev/disk/by-id/` identificaremos el disco que acabamos de formatear.

En mi caso, el disco identificado como `ata-Hitachi_HTS725050A7E630_TF0500Y9K9HYDL-part1` es el que vamos a utilizar.

Formateamos la partición con ext4:
```bash
mkfs.ext4 /dev/disk/by-id/ata-Hitachi_HTS725050A7E630_TF0500Y9K9HYDL-part1
```

Creamos el punto de montaje:
```bash
mkdir /mnt/disco1
```

Para montar el disco permanentemente, añadimos la siguiente línea al archivo `/etc/fstab`:
```bash
nano /etc/fstab
```

Añadimos esta línea al final del archivo:
```
/dev/disk/by-id/ata-Hitachi_HTS725050A7E630_TF0500Y9K9HYDL-part1 /mnt/disco1 ext4 defaults,nofail 0 2
```

#### 5. Montar el disco
Recargamos la configuración del sistema:
```bash
systemctl daemon-reload
```

Montamos todos los dispositivos definidos en fstab:
```bash
mount -a
```

Verificamos que el disco esté montado correctamente:
```bash
mount | grep disco1
```

#### 6. Verificar montaje automático
El disco ya debería montarse automáticamente al arrancar el servidor gracias a la entrada en `/etc/fstab`. Para verificarlo, puedes reiniciar el servidor y comprobar que el disco siga montado.

#### 7. Configurar el disco para el contenedor
Ahora que el disco está montado en `/mnt/disco1`, podemos usar esta ruta en la configuración de Docker Compose para almacenar los datos de Immich de forma persistente.

## Preparación para el Despliegue de Immich con Tailscale

Una vez preparado el disco externo, podemos proceder con la configuración del contenedor y el despliegue de Immich con Tailscale.

### Archivos de Configuración
En los archivos del repositorio se encuentran los archivos necesarios para el despliegue de Immich con Tailscale:
- `immich/compose.yaml` - Archivo de configuración de Docker Compose
- `immich/ts-config/immich.json` - Configuración de Tailscale

### Creación de Directorios
Es recomendable crear manualmente los directorios donde se almacenarán los datos de Immich antes de ejecutar el despliegue. Esto puede ser llevado a cabo mediante CMD o con la extensión de Tailscale en tu IDE favorito. Esto facilita mucho el proceso de despliegue si no estás familiarizado con la terminal.

```bash
# Crear directorios necesarios
mkdir -p /mnt/disco1/appdata/immich/{database,ts-config,ts-state}
mkdir -p /mnt/disco1/data/photos/upload
```

### Configuración del Token de Tailscale
Es importante mencionar que debes generar un token de autenticación para Tailscale. Este token se puede generar desde la consola de administración de Tailscale. Una vez generado, debes sustituir el valor de la variable `TS_AUTHKEY` en el archivo `compose.yaml` por el token generado.

**Pasos para generar el token:**
1. Inicia sesión en [Tailscale Admin Console](https://login.tailscale.com/admin)
2. Ve a **Settings** > **Auth Keys**
3. Haz clic en **Generate auth key**
4. Configura las opciones según tus necesidades (expiración, dispositivos, etc.)
5. Copia el token generado y reemplaza `tskey-auth-xxxxxxxxx` en el archivo `compose.yaml`

### Despliegue de Immich
Finalmente, podemos proceder con el despliegue utilizando los siguientes comandos:

```bash
# Descargar las imágenes actualizadas
docker compose pull

# Iniciar los servicios en modo detached
docker compose up -d
```

### Verificación del Despliegue
Para verificar que todo funciona correctamente:

```bash
# Ver el estado de los contenedores
docker compose ps

# Ver los logs en tiempo real
docker compose logs -f
```

Una vez que los servicios estén en ejecución, podrás acceder a Immich a través de la URL de Tailscale asignada a tu contenedor.
