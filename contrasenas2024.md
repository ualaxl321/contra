1. **Se ha asignado un proyecto en Google Cloud Platform (GCP), denominado *ConvOrd-login-año* (donde *login* es tu login en la Universidad de Almería) a tu correo *login@inlumine.ual.es*, por lo que accede a la consola de GCP, selecciona el proyecto *ConvOrd-login-año* y vincula el proyecto a tu cuenta de facturación, verificando que dispone de saldo suficiente para el examen.**  
     
   **Generar un archivo JSON que contenga las credenciales del servicio Compute Engine asociadas a la cuenta de servicio seleccionada, para autenticar y autorizar remotamente las solicitudes de API y servicios de Google Cloud sin necesidad de acceder a la web de GCP.**  
     
   Proyecto nuevo 🡪 Nombre: ConvOrd-LOGIN-2024 🡪 Organización: ual.es 🡪 Recurso superior: ual.es 🡪 Crear   
   Seleccionamos proyecto ConvOrd-LOGIN-2024  
     
   IAM y Administración 🡪 Cuentas de servicio 🡪 Crear Cuenta de servicio  
   Nombre: CuentaServicioConvOrd2024   
   Crear y continuar  
   Permisos  
   Rol propietario y rol administrador  
   Continuar  
   Principales con acceso:  
   YO@inlumine.es y SANJUAN@inlumine.es  
   YO@inlumine.es y SANJUAN@inlumine.es

		Crear

Entro dentro de mi cuenta de servicio 🡪 Claves 🡪 Agregar clave 🡪 Crear clave nueva 🡪 JSON 🡪 Crear

2. **Crear en GCP una MV con sistema operativo Ubuntu, denominada examen-login (sustituyendo login por el login de tu cuenta en la Universidad de Almería), con los recursos mínimos necesarios. Además, a esta MV deben tener acceso los usuarios: "gerente-login" y "admin-login" (sustituyendo login por el login de tu cuenta en la Universidad de Almería) que sólo pueden acceder con sus respectivas claves asimétricas vía SSH.**  
     
   Compute Engine 🡪 Instancias de VM 🡪 Crear Instancia 🡪 examen-login 🡪 Nuestra región 🡪 E2 micro 🡪 Ubuntu 24.04 🡪 Sin copias, sin agente 🡪 Crear  
     
   Entro a la mv por ssh  
   sudo apt-get update && sudo apt-get upgrade \-y  
   sudo adduser gerente-LOGIN \--disabled-password  
   sudo adduser admin- LOGIN \--disabled-password  
   sudo usermod \-aG sudo admin-LOGIN  
     
   Gitbash 🡪 ssh-keygen \-t rsa  
     
   sudo su \- admin-LOGIN  
   mkdir .ssh 🡪 (SIN SUDO)  
   cd .ssh  
   nano authorized\_keys 🡪 pego la clave pública  
   exit  
     
   sudo su \- gerente-LOGIN  
   mkdir ./ssh 🡪 (SIN SUDO)  
   nano authorized\_keys 🡪 pego la clave pública  
     
   Gitbash 🡪 ssh \-i clave.pem usuario@IP  
3. **Crear varios discos de 20GB, en GCP, denominándolos *volumenX-login* (sustituyendo X por1, 2, ..., y *login* por el login de tu cuenta en la Universidad de Almería) y montar un RAID 5 de forma permanente sobre la MV *examen-login*.**  
     
   Compute Engine 🡪 Instancias de VM 🡪 examen-LOGIN 🡪 Editar 🡪 Discos adicionales 🡪 Agregar disco nuevo 🡪 volumenX-LOGIN de 20GB (RAID5 \= 3 DISCOS)  
     
   lsblk 🡪 Saber cuales son los discos nuevos  
   sudo mkfs.ext4 /dev/sdb  
   sudo mkfs.ext4 /dev/sdc  
   sudo mkfs.ext4 /dev/sdd  
     
   sudo apt install fdisk \-y  
   sudo fdisk /dev/sdb \--\> n p enter enter enter w  
   sudo fdisk /dev/sdc \--\> n p enter enter enter w  
   sudo fdisk /dev/sdd \--\> n p enter enter enter w  
     
   sudo apt install mdadm \-y  
   sudo mdadm \--create \--verbose /dev/md0 \--level=5 \--raid-devices=3 /dev/sd\[b-d\]1  
   sudo mkfs.ext4 /dev/md0  
     
   sudo mkdir /mnt/raid5  
   sudo chmod a+w /mnt/raid5  
     
   sudo mount /dev/md0 /mnt/raid5  
   sudo blkid /dev/md0  
   sudo nano /etc/fstab \--\> UUID /mnt/raid5 ext4 discard,defaults,nofail 0 1  
   lsblk  
   sudo umount /mnt/raid5  
   sudo mount \-a remount  
   lsblk  
     
   sudo nano /etc/mdadm/mdadm.conf \--\> DEVICES /dev/sd\[b-d\]1  
   NOTA: Si los discos no son consecutivos: DEVICES /dev/sdb1 /dev/sdd1 /dev/sdf1  
     
   sudo update-initramfs \-u  
     
   sudo nano /mnt/raid5/hola.txt \--\> CROQUETAS  
   sudo reboot  
     
   lsblk \--\> sale un nuevo raid \--\> OK  
   sudo cat /mnt/raid5/hola.txt \--\> CROQUETAS  
 


4. **Desplegar un servidor web Apache en la MV *examen-login* en el que se muestre, únicamente, el mensaje *"Página web diseñada por login."* (sustituyendo *login* por el login de tu cuenta en la Universidad de Almería). De tal forma, que el fichero index.html se encuentre almacenado en el directorio montado en el RAID5 del apartado anterior. Externamente, también se podrá navegar a la página web (puerto 80\) de la MV (aunque se reinicie).**  
     
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-http-default  
   Compute Engine 🡪 Instancias de VM 🡪 examen-LOGIN 🡪 Editar 🡪 Pegar etiqueta de red allow-http-default  
     
   sudo apt install apache2   
   sudo mv /var/www/html/index.html /var/www/html/index.html.old  
   sudo nano /var/www/html/index.html \--\> P\&aacute;gina dise\&ntilde;ada por LOGIN.  
   sudo mkdir /mnt/raid5/html  
   sudo chown \-R www-data:www-data /mnt/raid5/html  
   sudo chmod \-R 755 /mnt/raid5/html  
     
   http\://IP\_EXTERNA 🡪 SALE Página diseñada por LOGIN.  
     
   sudo ln \-sf /var/www/html/index.html /mnt/raid5/html/index.html  
     
   Comprobamos:  
   sudo nano /var/www/html/index.html 🡪 P\&aacute;gina dise\&ntilde;ada por LOGIN. 2  
   http\://IP\_EXTERNA 🡪 SALE Página diseñada por LOGIN. 2  
     
   sudo nano /mnt/raid5/html/index.html 🡪 P\&aacute;gina dise\&ntilde;ada por LOGIN. 5  
   http\://IP\_EXTERNA 🡪 SALE Página diseñada por LOGIN. 5  
     
   **NOTA:** NO se necesita rsync, ni renombrar a .old la carpeta html, solo movemos un archivo. Tampoco necesitamos mariadb o php, no dice nada

5. **Crear en GCP una MV con sistema operativo Ubuntu, denominada internal-login (sustituyendo login por el login de tu cuenta en la Universidad de Almería), con los recursos mínimos necesarios, y realizar la configuración necesaria para que:**  
   * **No se permita ningún tipo de conexión desde el exterior a la MV internal-login.**  
   * **Solo se puede acceder vía ssh a la MV internal-login desde la MV examen-login con el usuario login y la contraseña login-2024 (sustituyendo login por el login de tu cuenta en la Universidad de Almería).**  
     

   Internal-LOGIN:  
   sudo passwd LOGIN  
   sudo nano /etc/ssh/sshd\_config 🡪 Pass y kbd en yes  
   sudo systemctl restart ssh  
     
   examen-LOGIN: (De algún modo tendrá que acceder a la mv el test ¿No?)  
   sudo passwd LOGIN  
   sudo nano /etc/ssh/sshd\_config 🡪 Pass y kbd en yes  
   sudo systemctl restart ssh  
     
   Red de VPC 🡪 Firewall 🡪 Modifico regla default-allow-ssh 🡪 Cambio Destinos de Todas las instancias de red a Etiquetas de destino especificadas 🡪 default-allow-ssh  
     
   Compute Engine 🡪 Instancias de VM 🡪 examen-LOGIN 🡪 Editar 🡪 Etiquetas de red: default-allow-ssh  
     
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-ssh-default-internal con rango de origen la ip externa de examen-login  
     
   Compute Engine 🡪 Instancias de VM 🡪 internal-LOGIN 🡪 Editar 🡪 Etiquetas de red: allow-ssh-default-internal  
     
   SSH examen-login 🡪 ssh login@IP\_Internal \--\> FUNCIONA  
   Gitbash 🡪 ssh login@IP\_internal \--\> FALLA