**GHOST**

**Instalar el servicio de blog Ghost contenerizado con base de datos MySQL en la máquina virtual examen-login, de forma que los datos persistentes de las rutas /var/lib/ghost/content (Ghost) y /var/lib/mysql (MySQL) se almacenen en el directorio /backend/login/ (Más información: consultar la imagen oficial de Ghost en Docker Hub).**

**Recuerda escalar a 10 contenedores el servicio Ghost.**



**MV EN MEDIUM CON CONTENEDORES PARA QUE NO REVIENTE**

sudo apt-get update \&\& sudo apt-get upgrade -y \&\& sudo apt-get install -y docker.io docker-compose-v2

sudo systemctl enable --now docker



sudo usermod -aG docker ubuntu



sudo mkdir -p /backend/axl321/ghost /backend/axl321/mysql

sudo chown -R ubuntu:ubuntu /backend/axl321



**Crear la estructura de directorios para los datos persistentes**

sudo mkdir -p /backend/axl321/ghost

sudo mkdir -p /backend/axl321/mysql

sudo chown -R $USER:$USER /backend/axl321





**Inicializar Docker Swarm (necesario para escalar servicios con puertos)**

sudo docker swarm init



**Crear el archivo docker-compose.yml**

cd /backend/axl321

cat > docker-compose.yml <<'EOF'

services:

&#x20; ghost:

&#x20;   image: ghost:latest

&#x20;   ports:

&#x20;     - "80:2368"

&#x20;   environment:

&#x20;     database\_\_client: mysql

&#x20;     database\_\_connection\_\_host: db

&#x20;     database\_\_connection\_\_user: root

&#x20;     database\_\_connection\_\_password: Lim0ne12E

&#x20;     database\_\_connection\_\_database: ghost

&#x20;     url: http://IP\_EXTERNA\_DE\_TU\_MV

&#x20;   volumes:

&#x20;     - /backend/axl321/ghost:/var/lib/ghost/content

&#x20;   deploy:

&#x20;     replicas: 10

&#x20;     restart\_policy:

&#x20;       condition: on-failure



&#x20; db:

&#x20;   image: mysql:8.0

&#x20;   environment:

&#x20;     MYSQL\_ROOT\_PASSWORD: Lim0ne12E

&#x20;     MYSQL\_DATABASE: ghost

&#x20;   volumes:

&#x20;     - /backend/axl321/mysql:/var/lib/mysql

&#x20;   deploy:

&#x20;     replicas: 1

&#x20;     restart\_policy:

&#x20;       condition: on-failure

EOF



**ESPERAR 60-90s a que se cree todo y ghost pase de 0/10 a 10/10**



**Desplegar el stack y verificar el escalado a 10 contenedores**

sudo docker stack deploy --compose-file docker-compose.yml ghoststack

sudo docker stack services ghoststack

sudo docker service ps ghoststack\_ghost

sudo docker stack services ghoststack

ls -la /backend/axl321/ghost /backend/axl321/mysql



http://TU\_IP\_PUBLICA





**BALANCEADOR DE CARGA**

**Configurar un balanceador de carga HTTP, denominado ghost-login, para que por el puerto 80, se muestre el blog Ghost que está ejecutándose en las máquinas clona-login y clonb-login que son clones de la máquina examen-login.**



**1. Preparar examen-axl321 para que arranque sola al clonarla**

sudo systemctl enable docker

sudo docker stack services ghoststack



**2. Apagar examen-axl321 y crear una Imagen de su disco**



**1. Ve a Compute Engine → Instancias de VM, selecciona examen-axl321 y pulsa Detener (importante apagarla para que la base de datos MySQL no se corrompa al clonar).**

**2. Ve a Compute Engine → Almacenamiento → Imágenes → Crear imagen:**

&#x09;• Nombre: imagen-ghost-axl321

&#x09;• Origen: Disco (examen-axl321)

&#x09;• Ubicación: Regional (us-central1 o la misma región de tu MV)

&#x09;• Pulsa Crear.



**3. Crear los dos clones (clona-axl321 y clonb-axl321)**

**Crea dos máquinas virtuales nuevas a partir de esa imagen (o usa "Crear instancia" eligiendo en Disco de arranque → Imágenes personalizadas → imagen-ghost-axl321):**

**• Instancia 1: Nombre clona-axl321, misma región/zona y misma red/subred que examen-axl321, marca Permitir el tráfico HTTP (puerto 80).**

**• Instancia 2: Nombre clonb-axl321, exactamente igual, marcando Permitir el tráfico HTTP.**

**• Verifica que ambas están encendidas (tic verde) y espera 1 minuto a que Docker Swarm levante los contenedores automáticamente dentro de ambas.**

**Si Swarm falla al arrancar por haber cambiado la IP interna del clon, ejecuta en cada clon:**

sudo docker swarm leave --force

sudo docker swarm init

cd /backend/axl321 \&\& sudo docker stack deploy --compose-file docker-compose.yml ghoststack





**4. Meter ambos clones en un Grupo de Instancias (Backend del balanceador)**



En Google Cloud, un balanceador de carga HTTP necesita apuntar a un Grupo de instancias (no directamente a MVs sueltas):

**1. Ve a Compute Engine → Grupos de instancias → Crear grupo de instancias.**

**2. Selecciona Nuevo grupo de instancias no administrado (Unmanaged instance group, ideal cuando ya tienes las 2 MVs creadas a mano).**

**3. Configura:**

&#x09;• Nombre: grupo-ghost-axl321

&#x09;• Ubicación: Zona única (la misma zona donde creaste clona y clonb).

&#x09;• Red y subred: Las mismas de tus MVs.

&#x09;• Instancias de VM: Selecciona clona-axl321 y clonb-axl321.

&#x09;• Asignación de puertos: Nombre del puerto http, Puerto 80.

**4. Pulsa Crear.**



**5. Crear el Balanceador de Carga HTTP (ghost-axl321)**

Igual que en el ejercicio 14 de tu Práctica 6:

1\. Ve a Servicios de red → Balanceo de cargas → Crear balanceador de cargas.

2\. Elige Balanceador de cargas de aplicaciones (HTTP/S) → Desde Internet a mis VMs → Balanceador de cargas de aplicaciones clásico (o global).

3\. Nombre del balanceador: ghost-axl321

4\. Configuración de Frontend:

&#x09;• Protocolo: HTTP

&#x09;• Dirección IP: Efímera (o reserva una estática)

&#x09;• Puerto: 80

5\. Configuración de Backend:

&#x09;• Crear un servicio de backend: Nombre backend-ghost-axl321

&#x09;• Tipo de backend: Grupo de instancias

&#x09;• Grupo de instancias: Selecciona grupo-ghost-axl321

&#x09;• Números de puerto: 80

&#x09;• Comprobación de estado (Health Check): Crea una nueva (check-ghost-axl321) con protocolo HTTP y puerto 80.

6\. Pulsa Crear y espera 2-3 minutos a que el balanceador aprovisione y la comprobación de estado salga en verde (2/2 en buen estado).



**6. Verificación final**

• Copia la IP externa del balanceador ghost-axl321 y ábrela en el navegador (http://IP\_BALANCEADOR).

• Si ves el blog de Ghost cargando y en el panel del balanceador ambos backends (clona-axl321 y clonb-axl321) aparecen en verde, está listo. (Nota: si el navegador te redirige a la IP vieja de examen-axl321, entra por SSH a clona y clonb, cambia url: http://IP\_BALANCEADOR en /backend/axl321/docker-compose.yml y relanza sudo docker stack deploy -c docker-compose.yml ghoststack).



