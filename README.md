CUSTOMER MIND
Customer Mind es una herramienta desarrollada por SIDN para el procesamiento y categorización automática de tickets/mensajes mediante código y LLMs.
El objetivo de este repositorio es disponer de un entorno de desarrollo y pruebas independientes de producción para evolucionar la herramienta de forma controlada.
Objetivos

Revisar e implementar arquitectura y procesos de la herramienta.
Mejorar el sistema de categorización, añadiendo "nueva iteración".
Desarrollar todo la documentación de la herramienta así como notebooks.
Probar diferentes LLMs.
Probar LLMs en local.
Separar lógica de negocio, categorización y acciones.
Incorporar observabilidad a la herramienta.
Automatizar tests y despliegue mediante CI/CD.
Estandarizar archivos para poder implemtar a nuevos clientes.
Reestructuración de archivos de nuevos canales.
FindOps: Controlar costes de infraestructura y modelos.

Arquitectura prevista
El proyecto deberá permitir probar diferentes proveedores/modelos sin acoplar la lógica de negocio a un LLM concreto.
ENTORNO DE DESARROLLO
Stack previsto:

Python (Java en algún caso concreto)
Docker
Gitlab
Gitlab CI/CDBase de datos de pruebas
Google/Cloud/ Cloud functions
LLMs Clud y locales con OLLAMA.

SEGURIDAD
Las credenciales , API Keys se gestionan mediante Google Secret Manager.
No subir al repositorio:

API Keys
contraseñas
Tokens
Credenciales de bases de datos
Información sensible

ESTADO
Proyecto en fase de creación del entorno de desarrollo/sandbox y preparación de arquitectura para pruebas locales, contenerización y futura integración CI/CD.
