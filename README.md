# Red-hat-modulo-9
comandos del modulo 9
==================================================
PRACTICA 1: INSTALACION DE WEBMIN
1. Actualizar e instalar dependencias

sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget gnupg apt-transport-https software-properties-common

2. Agregar el repositorio oficial y instalar Webmin

curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
sudo apt install -y webmin --install-recommends

3. Verificar el servicio y abrir el puerto

sudo systemctl status webmin
sudo systemctl enable webmin
sudo ufw allow 10000/tcp

4. Acceder desde el navegador

https://IP_DEL_SERVER:10000
(Usuario: root o tu usuario con sudo, y su contraseña. Acepta el aviso del certificado.)

5. Opciones de administración a demostrar (capturas de pantalla de cada una)

a) Administración de usuarios:
System > Users and Groups > Create a new user
Rellenar nombre, contraseña, grupo > Create
Para eliminar: seleccionar el usuario > Delete Selected

b) Gestión de servicios:
System > Bootup and Shutdown
Seleccionar "ssh" (o "sshd") > Start / Stop / Restart

c) Configuración de red (IP estática):
Networking > Network Configuration > Network Interfaces
Pestaña "Activated at Boot" > seleccionar la interfaz (ej. ens33)
Cambiar a "Static configuration", poner IP, Netmask > Save and Apply

d) Administración de software:
System > Software Packages
Para actualizar: "Package Updates" > Update Selected Packages
Para instalar: "Install a New Package" > From APT > buscar (ej. htop) > Install
Para eliminar: en "Software Packages" seleccionar el paquete > Uninstall

e) Gestión de archivos y directorios:
Tools > File Manager
Navegar > seleccionar archivo > Edit (editar y guardar) > Delete (eliminar)

f) Monitorización del sistema:
Dashboard (pantalla principal): muestra CPU, memoria, disco y uptime
System > System Status o Others > System and Server Status
Para historial: System > Historic System Statistics

==================================================
PRACTICA 2: DESPLIEGUE DE VM CON TERRAFORM EN DIGITAL OCEAN
1. Instalar Terraform en la VM-Server

sudo apt update && sudo apt install -y gnupg software-properties-common curl
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform -version

2. Generar la llave SSH del server (si no existe)

ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
cat ~/.ssh/id_rsa.pub

3. Crear el token en Digital Ocean

Portal DO > API > Generate New Token (con permisos Read y Write). Copiarlo.
export DO_TOKEN="tu_token_aqui"

4. Crear el directorio del proyecto

mkdir ~/terraform-do && cd ~/terraform-do

5. Crear el archivo main.tf

cat > main.tf << 'EOF'
terraform {
required_providers {
digitalocean = {
source = "digitalocean/digitalocean"
version = "~> 2.0"
}
}
}

variable "do_token" {}

provider "digitalocean" {
token = var.do_token
}

resource "digitalocean_ssh_key" "default" {
name = "llave-ansible-server"
public_key = file("~/.ssh/id_rsa.pub")
}

resource "digitalocean_droplet" "os3vm" {
image = "ubuntu-22-04-x64"
name = "OS3vm"
region = "nyc1"
size = "s-1vcpu-1gb"
ssh_keys = [digitalocean_ssh_key.default.fingerprint]
}

output "ip_droplet" {
value = digitalocean_droplet.os3vm.ipv4_address
}
EOF

6. Inicializar, validar y desplegar

terraform init
terraform validate
terraform plan -var "do_token=$DO_TOKEN"
terraform apply -var "do_token=$DO_TOKEN" -auto-approve

7. Ver la IP de la VM creada

terraform output ip_droplet

8. Validar por SSH

ssh root@IP_DEL_DROPLET

9. Validar por el portal web

Entrar a cloud.digitalocean.com > Droplets > debe aparecer "OS3vm" en nyc1 con estado activo.
(Toma captura de pantalla del portal y de la sesión SSH.)

10. Para destruir la VM (opcional, al terminar)

terraform destroy -var "do_token=$DO_TOKEN" -auto-approve

==================================================
PRACTICA 3: INSTALACION DE ANSIBLE
---------- A. INSTALAR ANSIBLE EN LA VM-SERVER (CONTROLLER) ----------

sudo apt update
sudo apt install -y software-properties-common python3 python3-pip sshpass
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version

Dependencias para manejar Windows (WinRM)

sudo apt install -y python3-winrm
pip3 install pywinrm --break-system-packages
ansible-galaxy collection install ansible.windows community.windows

---------- B. CREAR USUARIO ansible EN LA VM-SERVER (CONTROLLER) ----------

sudo adduser ansible
sudo usermod -aG sudo ansible
echo "ansible ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/ansible
sudo chmod 440 /etc/sudoers.d/ansible

Cambiar al usuario ansible y generar el par de llaves SIN contraseña

su - ansible
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
exit

---------- C. CONFIGURAR EL CLIENTE LINUX (VM DE DIGITAL OCEAN) ----------
Conectarse al droplet como root

ssh root@IP_DEL_DROPLET

Dentro del droplet: crear usuario ansible con sudo sin contraseña

adduser ansible
usermod -aG sudo ansible
echo "ansible ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
apt update && apt install -y python3
mkdir -p /home/ansible/.ssh
chmod 700 /home/ansible/.ssh
exit

Desde el controller (como usuario ansible): copiar la llave pública al droplet

su - ansible
ssh-copy-id ansible@IP_DEL_DROPLET

Probar acceso sin contraseña

ssh ansible@IP_DEL_DROPLET
exit

Si ssh-copy-id falla (porque el droplet solo acepta llaves), hazlo manualmente:
En el controller: cat /home/ansible/.ssh/id_rsa.pub
En el droplet (como root):
echo "PEGA_AQUI_LA_LLAVE_PUBLICA" >> /home/ansible/.ssh/authorized_keys
chown -R ansible:ansible /home/ansible/.ssh
chmod 600 /home/ansible/.ssh/authorized_keys
---------- D. CONFIGURAR EL CLIENTE WINDOWS (PowerShell como Administrador) ----------
1. Crear usuario ansible y darle permisos de administrador

net user ansible TuPassword123! /add
net localgroup Administrators ansible /add

2. Habilitar WinRM con el script oficial de Ansible

[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$url = "https://raw.githubusercontent.com/ansible/ansible-documentation/devel/examples/scripts/ConfigureRemotingForAnsible.ps1"
$file = "$env:temp\ConfigureRemotingForAnsible.ps1"
(New-Object -TypeName System.Net.WebClient).DownloadFile($url, $file)
powershell.exe -ExecutionPolicy ByPass -File $file

3. Configuraciones adicionales de WinRM

winrm set winrm/config/service '@{AllowUnencrypted="true"}'
winrm set winrm/config/service/auth '@{Basic="true"}'
Set-NetFirewallRule -Name "WINRM-HTTP-In-TCP" -RemoteAddress Any
New-NetFirewallRule -Name "WinRM5985" -DisplayName "WinRM 5985" -Protocol TCP -LocalPort 5985 -Action Allow

4. Verificar

winrm enumerate winrm/config/listener
ipconfig

---------- E. CREAR EL INVENTARIO (en el controller) ----------

sudo mkdir -p /etc/ansible
sudo nano /etc/ansible/hosts

Pegar este contenido (cambia las IPs y la contraseña):

[linux]
droplet ansible_host=IP_DEL_DROPLET

[linux:vars]
ansible_user=ansible
ansible_ssh_private_key_file=/home/ansible/.ssh/id_rsa
ansible_python_interpreter=/usr/bin/python3
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[win]
windows ansible_host=IP_DE_WINDOWS

[win:vars]
ansible_user=ansible
ansible_password=TuPassword123!
ansible_connection=winrm
ansible_winrm_transport=basic
ansible_winrm_server_cert_validation=ignore
ansible_port=5985

(Guardar con Ctrl+O, Enter, Ctrl+X)
Nota: si tu profesor pide el archivo llamado "host", puedes usar /etc/ansible/host
y correr los comandos con: ansible -i /etc/ansible/host ...
---------- F. PROBAR CONEXION CON EL MODULO PING ----------
Ver el inventario

ansible-inventory --list

Ping a Linux

ansible linux -m ping

Ping a Windows (módulo especial de Windows)

ansible win -m win_ping

Ping a todos

ansible all -m ping
