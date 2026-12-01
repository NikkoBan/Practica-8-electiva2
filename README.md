# Practica 8 Electiva2: Ansible y Docker

Laboratorio educativo para administrar cinco contenedores Ubuntu 24.04 mediante Ansible y SSH.

## Requisitos

- Docker Desktop ejecutandose con integracion WSL 2 habilitada (Windows).
- Ubuntu en WSL 2 y conexion a Internet.
- Ansible, sshpass y Git instalados en Ubuntu/WSL.

## Preparar WSL y Ansible

En PowerShell como administrador, instala WSL si aun no lo tienes y reinicia cuando se solicite:

    wsl --install -d Ubuntu

Abre Ubuntu (WSL) e instala las herramientas:

    sudo apt update
    sudo apt install -y ansible sshpass git

Asegurate de que Docker Desktop esta iniciado y que la integracion con tu distribucion Ubuntu de WSL esta habilitada.

## Iniciar los cinco servidores

Desde Ubuntu/WSL, clona el repositorio y entra al directorio:

    git clone https://github.com/NikkoBan/Practica-8-electiva2.git
    cd Practica-8-electiva2

Construye la imagen y levanta los contenedores:

    docker compose up -d --build
    docker compose ps

Se crean server1 a server5. Sus puertos SSH se publican solo en la maquina local: 2221 a 2225.

## Probar la conexion y ejecutar Ansible

El inventario usa 127.0.0.1 con un puerto distinto para cada contenedor:

    ansible servidores -m ping
    ansible-playbook playbook.yml

El playbook actualiza la cache de APT, crea el usuario itla, crea /home/itla/app/hola.txt e instala cowsay y htop en cada servidor. Para verificar los resultados:

    ansible servidores -b -m shell -a "id itla && cat /home/itla/app/hola.txt && dpkg-query -W cowsay htop"

## Archivos

- Dockerfile y start-sshd.sh: imagen Ubuntu con OpenSSH, Python 3, sudo y el usuario de automatizacion.
- docker-compose.yml: cinco servidores Docker con puertos SSH separados.
- inventario.ini: direcciones, puertos y credenciales para Ansible.
- ansible.cfg: inventario por defecto y configuracion de SSH.
- playbook.yml: tareas automatizadas solicitadas.

## Detener el laboratorio

    docker compose down

**Solo para practicas locales:** este laboratorio usa el usuario y la contrasena ansible y desactiva la comprobacion de claves de host. No reutilices estas credenciales ni esta configuracion en servidores reales o expuestos a Internet.
