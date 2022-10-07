# Para escalar, lo óptimo es empezar con IaC desde cero

## Infraestructura como Código (IaC) en Terraform, Ansible, CloudFormation para la infra backend

### IaC empezando con las cuentas Admin de Nube AWS

### Permite Auditabilidad, Reproducibilidad, Disponibilidad, Seguridad

### IAM (Manejo de Accesso con Identidades) en código con Repositorio para self-service
#### Configuración automática para nuevos funcionarios e ingenierios. 
#### Ejemplo: Permisos de acceso a S3, BigQuery, Bases de Datos, pertenencia en grupos de accesso mediante el repo
#### Incluye acceso a la nube para correo, desarrollo, Notebooks Jupyter para Data Science, etc.

#### Solicitudes de accesso o modificación mediante Pull Request (PR) o sistema unificado Slack/Teams/Jira

### Módulos Terraform, Ansible, Puppet para Kubernetes y servidores desplegados según código lógico
### por zonas, regionas, grupos de paquete o tipo de servicio
### Ejemplo:   Bol1video001, Bol2video002, Bol1basedatos001, Bol2basedatos002

#### Imágen del Sistema Operativo construida con Packer
#### Imágen Base, Imagén Web, Kafka, ActiveMQ, Redis, Video, etc.

### Entorno de desarrollo local, entorno Dev, Staging, QA, Producción
#### Redundancia, interoperabilidad, zonas intra-regionales 

### Ejemplo:   us-west-1a, us-west-1b, us-west-1c, us-east-1a, us-east-1b, us-east-1c, sa-1a, sa-1b, canario, red/blue

###  Despliegue en IaC para Monitoreo, Dashboards, registros, trazas, métricas, SLA, SLO, contrato con el cliente final en código


### Luego: IaC para crear Pipelines para Integración Contínua, Despliegue Contínuo