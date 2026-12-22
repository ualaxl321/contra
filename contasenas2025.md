1. **Crea un proyecto GCP denominado *ConvOrd-login-2025* (sustituyendo *login* por el login de tu cuenta en la Universidad de Almería), realizando la configuración necesaria para que el usuario jsanjuan@ual.es sea propietario del proyecto. Recuerda que si el docente no es propietario del proyecto no podrá evaluar el examen. Además, *vincula el proyecto a tu cuenta de facturación*, verificando que dispone de saldo suficiente para el examen.**  
     
   **Importante: Revisa la configuración del proyecto, verificando que el usuario jsanjuan@ual.es, aparece como propietario del mismo, además localiza el ID del proyecto asignado por GCP al proyecto.**  
     
   Proyecto nuevo 🡪 Nombre: ConvOrd-LOGIN-2025 🡪 Organización: ual.es 🡪 Recurso superior: ual.es 🡪 Crear   
   Seleccionamos proyecto ConvOrd-LOGIN-2025  
     
   IAM y Administración 🡪 Cuentas de servicio 🡪 Crear Cuenta de servicio  
   Nombre: CuentaServicioConvOrd2025  
   Crear y continuar  
   Permisos  
   Rol propietario y rol administrador  
   Continuar  
   Principales con acceso:  
   YO@inlumine.es y **jsanjuan@ual.es**  
   YO@inlumine.es y **jsanjuan@ual.es** 

		Crear

IAM y Administración \-\> IAM 🡪 ¿Debería meter a jsanjuan aquí también?

Entro dentro de mi cuenta de servicio 🡪 Claves 🡪 Agregar clave 🡪 Crear clave nueva 🡪 JSON 🡪 Crear

2. **Crear en GCP una MV con sistema operativo Ubuntu, denominada *examen-login* (sustituyendo *login* por el login de tu cuenta en la UAL) en la red *default*, con los recursos necesarios que te permitan instalar las herramientas: lynx, curl, nmap y sshpass. A esta MV deben tener acceso via SSH con contraseña segura el usuario con privilegios de administrador *login* (sustituyendo *login* por el login de tu cuenta en la UAL). Además, debe tener acceso vía SSH el usuario sin privilegios de administrador *cliente-login* (sustituyendo *login* por el login de tu cuenta en la UAL) con clave asimétrica.**  
     
   Compute Engine 🡪 Instancias de VM 🡪 Crear Instancia 🡪 examen-login 🡪 Nuestra región 🡪 E2 micro 🡪 Ubuntu 24.04 🡪 Sin copias, sin agente 🡪 Crear  
     
   sudo apt-get update && sudo apt-get upgrade \-y  
   sudo apt install lynx \-y  
   sudo apt install curl \-y  
   sudo apt install nmap \-y  
   sudo apt install sshpass \-y  
     
   Gitbash 🡪 ssh-keygen \-t rsa 🡪 Creo claves para cliente-LOGIN y LOGIN  
     
   sudo usermod \-aG sudo axl321  
   cd .ssh   
   sudo nano authorized\_keys 🡪 Pego la pública de LOGIN  
   sudo passwd axl321 🡪 LOGIN-2025  
   sudo adduser cliente-login 🡪 LOGIN-2025  
     
   sudo nano /etc/ssh/sshd\_config 🡪 Pass y Kbd en yes  
   sudo systemctl restart ssh  
     
   Gitbash:  
   	ssh LOGIN@IP\_externa  
   	ssh cliente-LOGIN@IP\_EXTERNA  
   ssh \-i LOGIN.pem LOGIN@IP\_externa  
   	ssh \-i cliente-LOGIN cliente-LOGIN@IP\_EXTERNA  
     
   ¿Por qué? El enunciado dice con contraseña segura y claves asimétricas  
 


3. **Crear la red completamente privada (no se permite el acceso desde el exterior a las MVs conectadas a esta red) denominada *red-privada-login* (sustituyendo *login* por el login de tu cuenta en la UAL), y crear una MV con sistema operativo Ubuntu, denominada *internal-login* (sustituyendo *login* por el login de tu cuenta en la UAL), conectada a la *red-privada-login* con los recursos necesarios que te permitan desplegar un servidor web Apache en el que se muestre, únicamente, el mensaje *"Página web diseñada por login."* (sustituyendo *login* por el login de tu cuenta en la UAL). A esta MV deben tener acceso via SSH con la misma contraseña segura el usuario con privilegios de administrador *login* (sustituyendo *login* por el login de tu cuenta en la UAL) utilizada en la MV *examen-login*.**  
     
   Red de VPC 🡪 Redes de VPC 🡪 Crear red de VPC 🡪 Nombre: red-privada-login 🡪 Rango el que queramos, no dice nada  
     
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-ssh-redprivada  
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-http-redprivada  
     
   Compute Engine 🡪 Instancias de VM 🡪 Crear Instancia 🡪 internal-login 🡪 Nuestra región 🡪 E2 micro 🡪 Ubuntu 24.04 🡪 Etiquetas de red: allow-ssh-redprivada allow-http-redprivada 🡪 Sin copias, sin agente 🡪 Crear  
     
   sudo apt-get update && sudo apt-get upgrade \-y  
   sudo apt install apache2 \-y  
   sudo systemctl enable apache2  
     
   sudo mv /var/www/html/index.html /var/www/html/index.html.old  
   sudo nano /var/www/html/index.html 🡪 P\&aacute;gina web dise\&ntilde;ada por LOGIN. (CUIDADO CON EL “.” DEL FINAL)  
     
   http\://IP\_Externa 🡪 Página web diseñada por LOGIN.  
     
   sudo passwd LOGIN 🡪 LOGIN-2025  
   sudo nano /etc/ssh/sshd\_config 🡪 Pass y Kbd en yes  
   sudo systemctl restart ssh  
     
   GitBash 🡪 ssh LOGIN@IP  
 


4. **Crear una imagen mikrotik-login (sustituyendo login de tu cuenta en la UAL)  descargada de mikrotik.com, y crear una MV mikrotik-login (sustituyendo login por el login de tu cuenta en la UAL) a partir de esa imagen, que comunique la red default con la red privada red-privada-login (sustituyendo login por el login de tu cuenta en la UAL), a la cual se puede acceder desde el exterior vía SSH con el usuario admin y vía WebFig a través del puerto 3389\.**  
     
   Mikrotic download 🡪 chr 🡪 stable 🡪 Raw disk 🡪 Descomprimir  
   Abro git bash en la carpeta donde descomprimí el archivo:  
   mv chr-7.25.3.img disk.raw  
   tar \-Sczf chr-7.25.3.img.tar.gz disk.raw  
     
   Buckets 🡪 Crear → bucket-LOGIN → región iowa → se desmarca protección de datos 🡪 Crear 🡪 Confirmar  
   Subir archivo en el bucket \--\> subir chr-7.24.5.img.tar.gz  
     
   Compute Engine 🡪 Imágenes 🡪 Crear Imagen 🡪 Nombre: imagen-mikrotik 🡪 Fuente: Archivo de cloud storage 🡪 Explorar 🡪 Seleccionar chr-7.24.5.img.tar.gz 🡪 Ubicación: Regional  
     
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-http-default  
   Red de VPC 🡪 Firewall 🡪 Crear regla de firewall 🡪 allow-icmp-redprivada  
     
   Compute Engine 🡪 Instancias de VM 🡪 Crear Instancia 🡪 Nombre: Mikrotik-LOGIN 🡪 E2 micro 🡪 Imágenes personalizadas 🡪 imagen-mikrotik 🡪 Seleccionar 🡪 Redes 🡪 Habilitar reenvío de IP 🡪 default con IPs interna y externa, red-privada-LOGIN con IP interna 🡪 Etiquetas de red: allow-http-default allow-icmp-redprivada 🡪 Sin copias, sin agente 🡪 Crear  
     
   Gitbash 🡪 ssh admin@IP\_Externa 🡪 LOGIN-2025  
     
   http\://IP\_Externa  
   IP 🡪 Services 🡪 www 🡪 Modifico 80 por 3389  
   http\://IP\_externa:3389 🡪 Funciona porque default ya tiene rdp por defecto  
     
   Interfaces 🡪 Interface 🡪 Entro en cada ether 🡪 Modifico MTU a 1454  
     
   IP 🡪 Address 🡪 Aparece solo ether1 🡪 Creo la address con la IP de la interfaz mikrotik que sale por redprivada. Le pongo su Gateway. Y le pongo ether2 (Es la redprivada)  
     
   IP 🡪 Routes 🡪 Salen 2 de ether1 y 1 de ether2, me falta la equivalente para ether2  
     
   IP 🡪 Firewall 🡪 NAT 🡪 New 🡪 Chain: src-nat 🡪 Out. Interface: ether1 (La que sale a internet) 🡪 Action: Masquerade  
     
   Vuelvo a Gcloud 🡪 Red de VPC 🡪 Rutas 🡪 Administración de rutas 🡪 Elimino ruta por defecto de redprivada  
     
   Red de VPC 🡪 Rutas 🡪 Crear ruta 🡪 ruta-redprivada-internet 🡪 En redprivada 🡪 Rango todos 🡪 Siguiente Salto: Especificar la dirección IP de una instancia 🡪 Ponemos la IP interna de la interfaz de mikrotik que está en redprivada 🡪 Prioridad 900  
     
   Red de VPC 🡪 Rutas 🡪 Crear ruta 🡪 ruta- default-red-privada 🡪 En default 🡪 Rango de destino redprivada/24 🡪 Siguiente Salto: Especificar la dirección IP de una instancia 🡪 Ponemos la IP interna de la interfaz de mikrotik que está en default 🡪 Prioridad 900  
     
   Para que las comprobaciones de lo que hemos hecho funcionen, necesito la pegatina allow-icmp-redprivada en internal-LOGIN  
     
* Mikrotik  
  * ping 8.8.8.8  
  * ping IP interna de la interfaz de mikrotik a default  
  * ping IP interna de la interfaz de mikrotik a redprivada  
  * ping IP interna internal  
  * ping IP interna examen  
* Examen  
  * ping IP interna de la interfaz de mikrotik a default  
  * ping IP interna de la interfaz de mikrotik a redprivada  
  * ping IP interna internal  
  * ping IP interna examen  
* Internal  
  * ping 8.8.8.8  
  * ping IP interna de la interfaz de mikrotik a default  
  * ping IP interna de la interfaz de mikrotik a redprivada  
  * ping IP interna internal  
  * ping IP interna examen

  Si todos los pings funcionan, está OK


  

5. **Realizar la configuración necesaria para que:**  
   1. **No se permita ningún tipo de conexión desde el exterior a la MV internal-login, salvo navegar HTTP.**  
      Quitar IP externa de la MV internal  
      Probar curl http\://IP\_interna\_internal 🡪 Sale Página web diseñada por LOGIN.  
        
   2. **Solo se puede acceder vía SSH a la MV internal-login desde la MV examen-login con el usuario login y la contraseña login-2025 (sustituyendo login por el login de tu cuenta en la UAL).**  
      Si la contraseña es distinta:  
      sudo passwd LOGIN 🡪 LOGIN-2025  
      Si no, directamente:  
      Red de VPC 🡪 Firewall 🡪 allow-ssh-redprivada 🡪 Editar 🡪 Cambio el rango de todos a la IP interna de examen  
        
      Me conecto por ssh a examen y dentro hago ssh LOGIN@IP  
        
   3. **Externamente, solo se podrá navegar a la página web del internal-login usando HTTP a través de la MV mikrotik-login (aunque se reinicien las MVs).**  
      IP 🡪 Firewall 🡪 NAT 🡪 New 🡪 Chain: dst-nat 🡪 Protocol: tcp 🡪 Dst. Port: 80 🡪 Action: dst-nat 🡪 To Addres: IP interna internal 🡪 To Ports: 80  
        
      http\://IP\_Mikro 🡪 Sale Página web diseñada por LOGIN.  
      

   Reiniciar todas las MVs y compruebo, creo que no falta nada en este punto  
   http\://IP\_Mikrotik 🡪 Página web diseñada por LOGIN.  
   http\://IP\_Mikrotik:3389 🡪 Web mikrotik  
   Desde examen-LOGIN 🡪 ssh LOGIN@IP\_internal