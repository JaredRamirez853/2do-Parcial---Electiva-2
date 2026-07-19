# Laboratorio de Ansible con Docker

## Objetivo
El objetivo de esta práctica fue aprender a administrar varios servidores Linux utilizando Ansible y contenedores Docker. Para ello se crearon dos servidores Ubuntu, se configuró un inventario y se ejecutó un playbook que automatiza tareas básicas en ambos servidores al mismo tiempo.

## Estructura del proyecto

```text
ansible-lab/
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
└── README.md
```

## Levantar los contenedores
Para iniciar los servidores se ejecuta:

```bash
docker compose up -d
```

Para comprobar que están funcionando:

```bash
docker ps
```

## Ejecutar el playbook
Una vez configurado el inventario y teniendo Python instalado en ambos contenedores, el playbook se ejecuta con:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## ¿Qué realiza el playbook?

- Muestra el nombre del servidor.
- Muestra el sistema operativo.
- Crea el directorio `/tmp/ansible-demo`.
- Crea el archivo `info.txt` con información del servidor.
- Crea los directorios:
  - logs
  - backup
  - config
- Muestra un mensaje cuando el sistema operativo es Ubuntu.

## Evidencia
Agregar aquí una captura de pantalla donde se vea la ejecución exitosa del playbook.

![Ejecución del playbook](capturas/playbook.png)

