# Despliegue del Sistema Biblioteca

## Integrantes

- Mariano David Figueroa De La Cruz
- Claudia Estrella Morales Chininin

## Arquitectura

Navegador HTTPS -> Cloudflare Tunnel -> Nginx -> Payara -> MySQL -> Volumen persistente.

## Flujo de desarrollo

Actividad -> Rama -> Commit -> Pull Request -> CI y CD -> Revision -> Main -> Release -> Despliegue.

## Requisitos

- Java 17
- Apache Maven
- Docker
- Docker Compose
- MySQL 8.4
- Payara 6

## Configuracion

Configurar las variables de entorno mediante un archivo .env privado, utilizando credenciales propias.

## Ejecucion local

    docker compose up -d --build

http://localhost:8080/SistemaBiblioteca/

## Despliegue HTTPS

    docker compose -f docker-compose.yml -f compose.vps.yml up -d --build

    docker compose -f docker-compose.yml -f compose.vps.yml logs cloudflared

La configuracion consolidada debe validarse antes de sustituir el entorno existente.

## Resultados verificados

- 13 pruebas automatizadas satisfactorias.
- Cuatro contenedores operativos.
- Diez tablas en MySQL.
- Acceso publico HTTPS 200.
- Control de acceso HTTP 302.
- Respaldo de base de datos verificado.
- Integracion continua satisfactoria.
- Entrega automatizada de la imagen Docker satisfactoria.

## Evidencias

- Repositorio: https://github.com/Clau1210/SistemaBiblioteca
- CI: https://github.com/Clau1210/SistemaBiblioteca/actions/runs/47547017514
- CD: https://github.com/Clau1210/SistemaBiblioteca/actions/runs/47547017603
- Pull Request: https://github.com/Clau1210/SistemaBiblioteca/pull/8
- Actividades: https://github.com/users/Clau1210/projects/2
- Aplicacion: https://tales-lynn-tracker-project.trycloudflare.com/SistemaBiblioteca/login.xhtml

## Limitaciones

El enlace publico es temporal. La entrega de la imagen Docker esta automatizada y su instalacion en el VPS es manual. Las pruebas funcionales completas y la validacion integral de la configuracion consolidada permanecen pendientes.