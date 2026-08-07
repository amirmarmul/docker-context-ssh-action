

[![GitHub release](https://img.shields.io/github/v/release/amirmarmul/docker-context-ssh-action.svg?style=flat-square)](https://github.com/amirmarmul/docker-context-ssh-action/releases/latest)
[![GitHub marketplace](https://img.shields.io/badge/marketplace-docker--context--over--ssh-blue?logo=github&style=flat-square)](https://github.com/marketplace/actions/docker-context-over-ssh)

## Acerca de 

[Github Action](https://github.com/features/actions) para crear un contexto de Docker mediante autenticación SSH.

## Variables de entrada 

Consulta [action.yml](./action.yml) para obtener información más detallada.

* `ssh-host` - host SSH 
* `ssh-port` - puerto SSH, predeterminado 22
* `ssh-username` - nombre de usuario SSH
* `ssh-private-key` - contenido de la clave privada SSH. Ej: contenido en texto plano de ~/.ssh/id_rsa
* `ssh-passphrase` - frase de contraseña para la clave privada SSH. Sin valor predeterminado.
* `ssh-socket` - socket SSH, predeterminado /tmp/ssh-auth.sock
* `context-name` - nombre del contexto de Docker. Predeterminado: remote
* `context-use` - indica si este contexto se establece como el contexto actual de Docker. Predeterminado: false

## Uso 

```yaml
on: [push]

jobs:
  docker_context_over_ssh_job: 
    runs-on: ubuntu-latest
    steps:
      - name: Configurar contexto de Docker mediante autenticación SSH
        uses: amirmarmul/docker-context-ssh-action@v1
        with:
          ssh-host: ${{ secrets.SSH_HOST }}
          ssh-username: ${{ secrets.SSH_USERNAME }}
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
          ssh-passphrase: ${{ secrets.SSH_PASSPHRASE }}
      
      - name: Inspeccionar contexto de Docker  
        run: docker context ls -q
```
