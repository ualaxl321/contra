**GHOST CON PUERTOS**

**Instalar desde el usuario ubuntu, el servicio de blog Ghost con base de datos MySQL en la MV backend-login, usando los puertos por defecto 2368 y 3306, de forma que los datos persistentes de las rutas /var/lib/ghost/content (Ghost) y /var/lib/mysql (MySQL) se almacenen en el directorio /backend/login/. (Más información: consultar la imagen oficial de Ghost en Docker Hub).**

**Recuerda mantener operativos los diferentes servicios contenerizados al reiniciar las MVs, usando la opción --restart, por ejemplo:**

**docker run --restart unless-stopped imagen**

**docker-compose restart**

**https://docker.com**

**docker update --restart unless-stopped $(docker-compose ps -q)**





**1. En Google Cloud Console (Requisitos previos de red y MVs)**

Asegúrate de que examen-axl321 y backend-axl321 están en la misma red VPC para que se vean por IP interna, SALVO que haya mikrotik de por medio y tengas que que crear rutas y todo. 
**(Nota: como solo va 1 contenedor de Ghost y 1 de MySQL, usar e2-medium)**

En la red VPC donde estén las máquinas, debe estar abierto el puerto 22 (SSH) para el salto entre máquinas y el puerto 2368 (TCP) (y el 3306 si quieres comprobarlo desde fuera) para poder navegar a Ghost (http://IP\_BACKEND:2368).



**2. Configurar acceso SSH de ubuntu desde examen-axl321 hacia backend-axl321**

**(El enunciado dice explícitamente que si no puedes entrar con ubuntu desde examen-axl321 a backend-axl321, la pregunta vale 0 puntos).**

**En la MV examen-axl321 (como usuario ubuntu):**

**1. Genera un par de claves SSH sin contraseña:**

su - ubuntu

ssh-keygen -t rsa -b 4096 -f \~/.ssh/id\_rsa -N ""

cat \~/.ssh/id\_rsa.pub

2\. Copia toda la línea que empieza por ssh-rsa ....

**En la MV backend-axl321 (como usuario ubuntu):**

**1. Pega esa clave pública en su authorized\_keys:**

su - ubuntu

mkdir -p \~/.ssh \&\& chmod 700 \~/.ssh

echo "PEGA\_AQUI\_LA\_CLAVE\_PUBLICA\_DE\_EXAMEN" >> \~/.ssh/authorized\_keys

chmod 600 \~/.ssh/authorized\_keys

**2. Comprobación obligatoria: Vuelve a la consola de examen-axl321 y prueba a entrar por IP interna a backend-axl321:**

ssh ubuntu@IP\_INTERNA\_BACKEND

**(Si entras directo sin que te pida contraseña ni dé error, ya tienes asegurada la condición del examen).**



**3. Instalar Docker y desplegar Ghost + MySQL en backend-axl321**

**Ya dentro de backend-axl321 como usuario ubuntu (como ya hiciste update y upgrade):**



**A. Instalar Docker y activar su arranque automático**

sudo apt-get install -y docker.io docker-compose-v2

sudo systemctl enable --now docker

sudo usermod -aG docker ubuntu

newgrp docker



**B. Crear las carpetas en /backend/axl321/**

sudo mkdir -p /backend/axl321/ghost /backend/axl321/mysql

sudo chown -R ubuntu:ubuntu /backend/axl321



**C. Crear el docker-compose.yml (sin Swarm, con puertos 2368 y 3306, y restart: unless-stopped)**

**NOTA: Si hay Mikrotik entre examen-axl321 y backend-axl321: si backend-axl321 está en una subred privada sin IP pública (detrás de Mikrotik), en la variable url: del docker-compose.yml pon la IP interna de backend-axl321 (o la IP pública de Mikrotik si te piden hacer un Port Forwarding / DNAT del puerto 2368).**





**(Cambia IP\_EXTERNA\_BACKEND por la IP pública de backend-axl321 en url:):**

cd /backend/axl321

cat > docker-compose.yml <<'EOF'

services:

&#x20; ghost:

&#x20;   image: ghost:latest

&#x20;   restart: unless-stopped

&#x20;   ports:

&#x20;     - "2368:2368"

&#x20;   environment:

&#x20;     database\_\_client: mysql

&#x20;     database\_\_connection\_\_host: db

&#x20;     database\_\_connection\_\_user: root

&#x20;     database\_\_connection\_\_password: Lim0ne12E

&#x20;     database\_\_connection\_\_database: ghost

&#x20;     url: http://IP\_EXTERNA\_BACKEND:2368

&#x20;   volumes:

&#x20;     - /backend/axl321/ghost:/var/lib/ghost/content

&#x20;   depends\_on:

&#x20;     - db



&#x20; db:

&#x20;   image: mysql:8.0

&#x20;   restart: unless-stopped

&#x20;   ports:

&#x20;     - "3306:3306"

&#x20;   environment:

&#x20;     MYSQL\_ROOT\_PASSWORD: Lim0ne12E

&#x20;     MYSQL\_DATABASE: ghost

&#x20;   volumes:

&#x20;     - /backend/axl321/mysql:/var/lib/mysql

EOF



**D. Levantar los contenedores y comprobar**

docker compose up -d

**ESPERA 60-90s**

docker compose ps

**(Si por algún motivo te piden ejecutar el comando del enunciado explícitamente, también puedes lanzar docker update --restart unless-stopped $(docker compose ps -q)).**



**4. Verificaciones finales para el examen**

**1. Persistencia de datos: Comprueba que ambas carpetas tienen los archivos creados por los contenedores:**

ls -la /backend/axl321/ghost /backend/axl321/mysql

**2. Navegación web: Entra desde el navegador a http://IP\_EXTERNA\_BACKEND:2368 (o desde examen-axl321 ejecuta curl -I http://IP\_INTERNA\_BACKEND:2368).**

**3. Persistencia tras reinicio: Haz un sudo reboot en backend-axl321, vuelve a entrar tras 1 minuto y ejecuta docker ps para demostrar que ambos contenedores siguen Up automáticamente gracias a restart: unless-stopped.**



