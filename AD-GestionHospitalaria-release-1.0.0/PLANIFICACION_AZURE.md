# ☁️ PLANIFICACIÓN DE IMPLEMENTACIÓN EN AZURE - COMPUTACIÓN EN LA NUBE
## Sistema de Gestión Hospitalaria

---

## 📋 ÍNDICE

1. [Introducción a Computación en la Nube](#1-introducción-a-computación-en-la-nube)
2. [Modelos de Servicio en la Nube](#2-modelos-de-servicio-en-la-nube)
3. [Arquitectura Actual del Proyecto](#3-arquitectura-actual-del-proyecto)
4. [Planificación de Implementación en Azure](#4-planificación-de-implementación-en-azure)
5. [Laboratorios de Implementación](#5-laboratorios-de-implementación)
6. [Comparación de Modelos y Costos](#6-comparación-de-modelos-y-costos)
7. [Conclusión y Recomendaciones](#7-conclusión-y-recomendaciones)

---

## 1. INTRODUCCIÓN A COMPUTACIÓN EN LA NUBE

### ¿Qué es la Computación en la Nube?

La computación en la nube es un paradigma tecnológico que permite el acceso bajo demanda a recursos computacionales compartidos (servidores, almacenamiento, bases de datos, aplicaciones, servicios y redes) a través de internet, eliminando la necesidad de gestionar infraestructura física propia.

### Ventajas para el Sistema Hospitalario

✅ **Escalabilidad Automática**: Ajustar recursos según demanda de consultas médicas  
✅ **Alta Disponibilidad**: Redundancia en múltiples centros (Quito, Guayaquil, Cuenca)  
✅ **Costo Eficiente**: Pagar solo por recursos utilizados (modelo PAYG)  
✅ **Seguridad y Cumplimiento**: Especialmente importante para datos médicos (HIPAA)  
✅ **Despliegue Rápido**: Reducir tiempo de implementación de semanas a horas  
✅ **Backup y Recuperación**: Protección automática de datos críticos  

---

## 2. MODELOS DE SERVICIO EN LA NUBE

### 2.1. IaaS - Infrastructure as a Service

#### ¿Qué es?

El proveedor entrega infraestructura básica (servidores virtuales, almacenamiento, redes, balanceadores de carga). Tú administras:
- Sistema operativo
- Aplicaciones
- Actualizaciones y parches
- Configuración de red interna
- Seguridad de aplicaciones

#### Servicios de Azure para IaaS

| Servicio Azure | Uso en el Proyecto |
|----------------|-------------------****************************************************|
| **Azure Virtual Machines** | Hostear contenedores Docker de microservicios |
| **Azure Virtual Network (VNet)** | Redes privadas para comunicación entre servicios |
| **Azure Load Balancer** | Distribuir carga entre instancias de microservicios |
| **Azure Files / Disk Storage** | Almacenamiento persistente para bases de datos |
| **Network Security Groups (NSG)** | Firewall y reglas de seguridad |
| **Availability Sets** | Alta disponibilidad y redundancia |

#### ¿Cuándo usar IaaS en el HospitalApp?

✅ **Control Total**: Necesitas configuración específica de sistema operativo  
✅ **Servicios Legacy**: Requieren software o drivers no compatibles con contenedores  
✅ **Compliance Específico**: Necesitas certificaciones particulares de seguridad  
✅ **Red Privada Compleja**: Configuración avanzada de VNets y subnets  

---

### 2.2. PaaS - Platform as a Service

#### ¿Qué es?

El proveedor entrega infraestructura + plataforma lista para desplegar aplicaciones. Tú NO gestionas:
- Sistema operativo
- Actualizaciones del servidor
- Servicios de plataforma (balanceadores, firewalls, etc.)
- Patches de seguridad básicos

Tú gestionas:
- Aplicaciones y código
- Configuración de la app
- Variables de entorno

#### Servicios de Azure para PaaS

| Servicio Azure | Uso en el Proyecto |
|----------------|-------------------****************************************************|
| **Azure App Service** | Desplegar microservicios Node.js (recommendado para este proyecto) |
| **Azure Container Instances (ACI)** | Ejecutar contenedores Docker sin gestionar VMs |
| **Azure Container Apps** | Orquestación sencilla de microservicios containerizados |
| **Azure Database for MySQL** | Bases de datos MySQL administradas |
| **Azure Redis Cache** | Cache para sesiones y datos frecuentes |
| **Azure Application Gateway** | API Gateway con WAF (Web Application Firewall) |
| **Azure Service Bus** | Colas de mensajes entre microservicios |

#### ¿Cuándo usar PaaS en el HospitalApp?

✅ **Desarrollo Rápido**: Este proyecto está diseñado para PaaS  
✅ **Escalado Automático**: Sin preocuparse por VMs  
✅ **Menos Administración**: Equipo pequeño sin DevOps dedicado  
✅ **Despliegue Continuo**: Integración con GitHub Actions  
✅ **Reducción de Costos**: Menor infraestructura que manejar  

---

### 2.3. SaaS - Software as a Service

#### ¿Qué es?

El proveedor entrega una aplicación completa lista para usar. Tú SOLO usas:
- La aplicación sin gestionar nada técnico

#### Servicios SaaS que podrían integrarse

| Servicio | Uso Potencial |
|----------|---------------|
| **Microsoft 365 / Teams** | Comunicación entre médicos y administración |
| **Azure Active Directory** | Gestión de usuarios y autenticación |
| **Power BI** | Reportes avanzados y visualizaciones |
| **Azure Monitor** | Monitoreo y alertas del sistema |
| **Azure Log Analytics** | Análisis de logs centralizados |

#### ¿Cuándo usar SaaS?

✅ **Funcionalidades Comunes**: No necesitas customizar (email, calendario)  
✅ **Sin Desarrollo**: Quieres soluciones listas sin desarrollar  
✅ **Cumplimiento Incorporado**: Certificaciones ya implementadas  
❌ **No para el núcleo de HospitalApp**: Aplicación específica requiere código propio  

---

## 3. ARQUITECTURA ACTUAL DEL PROYECTO

### Componentes del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                 FRONTEND (React + Vite)                     │
│                  Puerto: 5173                               │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  API GATEWAY                                │
│                  Puerto: 3000                               │
│  • Enrutamiento y Proxy                                     │
│  • Autenticación JWT                                        │
│  • Rate Limiting                                            │
└─────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────────┐ ┌───────────┐ ┌───────────────┐
│ Auth Service    │ │Admin Svc  │ │Consultas Svc  │
│ Puerto: 3001    │ │Puerto:3002│ │Puerto: 3003   │
└─────────────────┘ └───────────┘ └───────────────┘
┌─────────────────┐ ┌───────────┐
│ Users Service   │ │Reports Svc│
│ Puerto: 3004    │ │Puerto:3005│
└─────────────────┘ └───────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────────┐ ┌───────────┐ ┌───────────────┐
│ MySQL Central   │ │MySQL Guaya│ │MySQL Cuenca   │
│ Puerto: 3307    │ │Puerto:3308│ │Puerto: 3309   │
│ (Quito)         │ │(Guayaquil)│ │(Cuenca)       │
└─────────────────┘ └───────────┘ └───────────────┘
```

### Características Clave

- **6 Microservicios**: API Gateway + 5 servicios especializados
- **3 Bases de Datos MySQL**: Una por región/hospital
- **Frontend React**: Interfaz administrativa y hospitalaria
- **Containerizado**: Docker Compose para desarrollo local
- **JWT Authentication**: Seguridad basada en tokens
- **Rate Limiting**: Protección contra DDoS

---

## 4. PLANIFICACIÓN DE IMPLEMENTACIÓN EN AZURE

### Enfoque Recomendado: **Modelo Híbrido (PaaS + IaaS)**

Para este proyecto, recomendamos un enfoque **predominantemente PaaS** con algunos elementos **IaaS** para mayor control.

---

### ARQUITECTURA RECOMENDADA EN AZURE

```
Internet
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Azure Application Gateway (PaaS)                           │
│  • WAF (Web Application Firewall)                           │
│  • SSL Termination                                          │
│  • Load Balancing                                           │
│  • Routing Rules                                            │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Azure CDN (PaaS)                                           │
│  • Frontend Assets (React Build)                            │
│  • Caché Global                                             │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE CONTAINER APPS (PaaS) - Grupo de Microservicios      │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────┐        │
│  │ Environment: hospital-backend                   │        │
│  ├─────────────────────────────────────────────────┤        │
│  │ • api-gateway (Container App)                   │        │
│  │ • auth-service (Container App)                  │        │
│  │ • admin-service (Container App)                 │        │
│  │ • consultas-service (Container App)             │        │
│  │ • users-service (Container App)                 │        │
│  │ • reports-service (Container App)               │        │
│  └─────────────────────────────────────────────────┘        │
│                                                              │
│  Características:                                           │
│  ✓ Auto-scaling (0-10 instancias)                           │
│  ✓ Health Probes                                            │
│  ✓ Secrets Management                                       │
│  ✓ VNet Integration                                         │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE DATABASE FOR MYSQL (PaaS) - Flexible Server         │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐ ┌──────────────────┐ ┌─────────────┐ │
│  │ mysql-central    │ │ mysql-guayaquil  │ │ mysql-cuenca│ │
│  │ (zona Quito)     │ │ (zona Guayaquil) │ │ (zona Cuenca)││
│  └──────────────────┘ └──────────────────┘ └─────────────┘ │
│                                                            │
│  Características:                                         │
│  ✓ Backup automático diario                               │
│  ✓ Alta disponibilidad (replicas)                         │
│  ✓ Escalado vertical y horizontal                         │
│  ✓ Encriptación en reposo                                 │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE STORAGE (PaaS)                                       │
│  • Container Registry (ACR): Imágenes Docker                │
│  • Blob Storage: Logs, backups, reportes PDF               │
│  • File Shares: Configuraciones compartidas                │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE MONITORING (PaaS/SaaS)                               │
│  • Application Insights: Telemetría de apps                 │
│  • Log Analytics: Logs centralizados                        │
│  • Azure Monitor: Alertas y métricas                       │
│  • Azure Sentinel: SIEM y detección de amenazas            │
└─────────────────────────────────────────────────────────────┘
```

---

### DESGLOSE POR SERVICIO AZURE

#### 1. Azure Container Apps (PaaS) ⭐ RECOMENDADO

**¿Por qué Container Apps?**
- ✅ Más simple que AKS (Azure Kubernetes Service)
- ✅ Auto-escalado automático (incluyendo a 0)
- ✅ Sin gestión de servidores
- ✅ Integración con Application Gateway
- ✅ Billing por uso (pago por segundo)

**Configuración para HospitalApp:**

```yaml
# Container App Environment
name: hospital-backend-env
resource_group: hospital-rg
region: South Central US

# Container Apps
apps:
  - name: api-gateway
    image: hospitalapp.azurecr.io/api-gateway:latest
    min_replicas: 2
    max_replicas: 10
    cpu: 1.0
    memory: 2Gi
    env_vars:
      - AUTH_SERVICE_URL=http://auth-service.internal
      - ADMIN_SERVICE_URL=http://admin-service.internal
      
  - name: auth-service
    image: hospitalapp.azurecr.io/auth-service:latest
    min_replicas: 2
    max_replicas: 5
    
  - name: admin-service
    image: hospitalapp.azurecr.io/admin-service:latest
    min_replicas: 2
    max_replicas: 5
    
  - name: consultas-service
    image: hospitalapp.azurecr.io/consultas-service:latest
    min_replicas: 2
    max_replicas: 10
    
  - name: users-service
    image: hospitalapp.azurecr.io/users-service:latest
    min_replicas: 2
    max_replicas: 5
    
  - name: reports-service
    image: hospitalapp.azurecr.io/reports-service:latest
    min_replicas: 2
    max_replicas: 5
```

---

#### 2. Azure Application Gateway (PaaS)

**Razón de uso:**
- ✅ WAF integrado (protección OWASP Top 10)
- ✅ SSL/TLS termination
- ✅ Path-based routing
- ✅ Health probes
- ✅ Session affinity

**Routing Rules:**

```json
{
  "rules": [
    {
      "path": "/api/auth/*",
      "backend": "auth-service"
    },
    {
      "path": "/api/admin/*",
      "backend": "admin-service"
    },
    {
      "path": "/api/consultas/*",
      "backend": "consultas-service"
    },
    {
      "path": "/api/users/*",
      "backend": "users-service"
    },
    {
      "path": "/api/reports/*",
      "backend": "reports-service"
    },
    {
      "path": "/*",
      "backend": "frontend-cdn"
    }
  ]
}
```

---

#### 3. Azure Database for MySQL (PaaS)

**Por qué MySQL Flexible Server:**
- ✅ Alta disponibilidad con réplicas
- ✅ Escalamiento automático
- ✅ Backup automático (7-35 días)
- ✅ Encriptación en reposo y tránsito
- ✅ Point-in-time restore

**Configuración de las 3 bases de datos:**

```json
{
  "mysql-central": {
    "sku": "Standard_B2s", // 2 vCores, 5 GB RAM
    "storage": 100, // GB
    "location": "eastus", // Quito región
    "backup_retention": 30 // días
  },
  "mysql-guayaquil": {
    "sku": "Standard_B2s",
    "storage": 100,
    "location": "eastus2",
    "backup_retention": 30
  },
  "mysql-cuenca": {
    "sku": "Standard_B2s",
    "storage": 100,
    "location": "eastus",
    "backup_retention": 30
  }
}
```

---

#### 4. Azure Container Registry (ACR) (PaaS)

**Para qué:**
- Almacenar imágenes Docker de los microservicios
- Scanning de vulnerabilidades
- Retención de versiones (tags)

```bash
# Commands
az acr create --name hospitalapp --resource-group hospital-rg --sku Basic
az acr login --name hospitalapp
docker tag api-gateway:latest hospitalapp.azurecr.io/api-gateway:v1.0.0
docker push hospitalapp.azurecr.io/api-g thereafterway:v1.0.0
```

---

#### 5. Azure Storage (PaaS)

**Uso:**
- **Blob Storage**: Almacenar logs, backups de BD, reportes PDF generados
- **File Shares**: Configuraciones compartidas entre contenedores

```json
{
  "storage_account": "hospitalappstorage",
  "containers": [
    "logs",
    "backups",
    "reports",
    "configs"
  ]
}
```

---

#### 6. Azure Application Insights (PaaS/SaaS)

**Monitoreo:**
- Telemetría de aplicación en tiempo real
- Performance monitoring
- Error tracking
- Custom metrics y eventos

**Integración:**
```javascript
// En cada microservicio
const appInsights = require('applicationinsights');
appInsights
  .setup(process.env.APPINSIGHTS_CONNECTION_STRING)
  .start();
```

---

### NETWORKING Y SEGURIDAD

#### Virtual Network (VNet) Structure

```yaml
VNet: hospital-vnet
  Subnets:
    - ContainerApps (10.0.1.0/24)
    - Databases (10.0.2.0/24)
    - Gateway (10.0.3.0/24)
  
  Network Security Groups (NSG):
    - Allow: ContainerApps <-> MySQL (port 3306)
    - Deny: Internet <-> MySQL (direct access)
    - Allow: App Gateway <-> ContainerApps
    - Allow: Outbound to Internet for updates
```

#### Azure Private Endpoints

Para bases de datos MySQL, crear Private Endpoints para evitar acceso público:
- MySQL Central: `privatelink.mysql.database.azure.com`
- MySQL Guayaquil: `privatelink.mysql.database.azure.com`
- MySQL Cuenca: `privatelink.mysql.database.azure.com`

---

## 5. LABORATORIOS DE IMPLEMENTACIÓN

### 🧪 LABORATORIO 1: Configuración Inicial de Azure (IaaS/PaaS)

#### Objetivo
Crear la infraestructura base en Azure: Resource Group, Container Registry, Storage Account.

#### Pasos

1. **Crear Resource Group**
```bash
az group create \
  --name hospital-rg \
  --location eastus
```

2. **Crear Azure Container Registry (ACR)**
```bash
az acr create \
  --resource-group hospital-rg \
  --name hospitalappcr \
  --sku Basic \
  --admin-enabled true
```

3. **Crear Storage Account**
```bash
az storage account create \
  --name hospitalappstorage \
  --resource-group hospital-rg \
  --location eastus \
  --sku Standard_LRS
```

4. **Crear Containers en Blob Storage**
```bash
az storage container create --name logs --public-access off
az storage container create --name backups --public-access off
az storage container create --name reports --public-access off
```

#### Dificultades Esperadas
- ❌ Permisos de Azure (requiere rol Contributor)
- ❌ Conectividad (requiere VPN o conexión de red específica)
- ❌ Límites de subscription (cuotas de recursos)

#### Soluciones
- ✅ Usar cuenta Azure con crédito de estudiante
- ✅ Request de aumento de quotas si es necesario
- ✅ Documentar todos los recursos creados

---

### 🧪 LABORATORIO 2: Implementación de Microservicios en Container Apps (PaaS)

#### Objetivo
Desplegar los 6 microservicios en Azure Container Apps sin gestionar VMs.

#### Pasos

1. **Crear Container App Environment**
```bash
az containerapp env create \
  --name hospital-backend-env \
  --resource-group hospital-rg \
  --location eastus \
  --logs-workspace-id <workspace_id>
```

2. **Build y Push de Imágenes**
```bash
# Para cada microservicio (api-gateway, auth-service, etc.)
cd microservices/api-gateway
docker build -t hospitalappcr.azurecr.io/api-gateway:v1.0.0 .
az acr login --name hospitalappcr
docker push hospitalappcr.azurecr.io/api-gateway:v1.0.0
```

3. **Crear Container App**
```bash
az containerapp create \
  --name api-gateway \
  --resource-group hospital-rg \
  --environment hospital-backend-env \
  --image hospitalappcr.azurecr.io/api-gateway:v1.0.0 \
  --target-port 3000 \
  --ingress external \
  --min-replicas 2 \
  --max-replicas 10 \
  --cpu 1.0 \
  --memory 2Gi \
  --env-vars \
    "AUTH_SERVICE_URL=http://auth-service.internal" \
    "ADMIN_SERVICE_URL=http://admin-service.internal"
```

4. **Repetir para cada microservicio**
- auth-service
- admin-service
- consultas-service
- users-service
- reports-service

#### Dificultades Esperadas
- ❌ Configuración de variables de entorno (secretos)
- ❌ Conectividad entre servicios (internal/logs)
- ❌ Health checks no responden correctamente

#### Soluciones
- ✅ Usar Azure Key Vault para secretos
- ✅ Verificar internal ingress configuration
- ✅ Revisar logs con `az containerapp logs show`

---

### 🧪 LABORATORIO 3: Bases de Datos Distribuidas en Azure Database for MySQL (PaaS)

#### Objetivo
Crear las 3 bases de datos MySQL en distintas zonas con alta disponibilidad.

#### Pasos

1. **Crear MySQL Central (Quito)**
```bash
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-hospital-central \
  --location eastus \
  --admin-user admincentral \
  --admin-password '<password>' \
  --sku-name Standard_B2s \
  --tier Burstable \
  --storage-size 100 \
  --version 8.0.21
```

2. **Configurar Firewall Rules**
```bash
# Permitir acceso desde Container Apps subnet
az mysql flexible-server firewall-rule create \
  --resource-group hospital-rg \
  --name mysql-hospital-central \
  --rule-name AllowContainerApps \
  --start-ip-address 10.0.1.0 \
  --end-ip-address 10.0.1.255
```

3. **Restaurar Schema**
```bash
# Ejecutar scripts SQL desde máquina local o desde un Container App temporal
mysql -h mysql-hospital-central.mysql.database.azure.com \
      -u admincentral \
      -p \
      < setup-central.sql
```

4. **Repetir para MySQL Guayaquil y MySQL Cuenca**
```bash
# Guayaquil
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-hospital-guayaquil \
  --location eastus2 \

# Cuenca
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-hospital-cuenca \
  --location eastus \
```

5. **Habilitar HA (High Availability)**
```bash
az mysql flexible-server update \
  --resource-group hospital-rg \
  --name mysql-hospital-central \
  --high-availability Enabled
```

#### Dificultades Esperadas
- ❌ Latencia entre Azure y script local
- ❌ Conexión a MySQL desde Container Apps
- ❌ Backup y restore de datos

#### Soluciones
- ✅ Usar Private Endpoints para conexiones seguras
- ✅ Ejecutar scripts desde un contenedor temporal en Azure
- ✅ Configurar conexión SSL en los microservicios

---

### 🧪 LABORATORIO 4: Configuración de Alta Disponibilidad y Balanceo de Carga (PaaS)

#### Objetivo
Implementar Application Gateway para balanceo de carga y WAF.

#### Pasos

1. **Crear Public IP**
```bash
az network public-ip create \
  --resource-group hospital-rg \
  --name hospitalapp-public-ip \
  --allocation-method Static
```

2. **Crear Application Gateway**
```bash
az network application-gateway create \
  --resource-group hospital-rg \
  --name hospitalapp-gateway \
  --location eastus \
  --public-ip-address hospitalapp-public-ip \
  --sku WAF_v2 \
  --capacity 2 \
  --min-capacity 2 \
  --max-capacity 10 \
  --http-settings-cookie-based-affinity Enabled
```

3. **Configurar Backend Pool**
```bash
# Agregar Container Apps como backend
az network application-gateway address-pool create \
  --resource-group hospital-rg \
  --gateway-name hospitalapp-gateway \
  --name auth-backend \
  --servers <auth-service-fqdn>
```

4. **Configurar Routing Rules**
```bash
az network application-gateway rule create \
  --resource-group hospital-rg \
  --gateway-name hospitalapp-gateway \
  --name auth-rule \
  --priority 100 \
  --address-pool auth-backend \
  --http-settings auth-httpsettings \
  --listener <listener-name> \
  --rule-type Basic \
  --paths /api/auth/*
```

#### Dificultades Esperadas
- ❌ Configuración compleja de routing rules
- ❌ Certificados SSL/TLS
- ❌ WAF bloqueando requests legítimos

#### Soluciones
- ✅ Documentar cada regla de routing
- ✅ Usar Azure Key Vault para certificados
- ✅ Configurar exclusiones en WAF para falsos positivos

---

### 🧪 LABORATORIO 5: Frontend con Azure Static Web Apps o CDN (PaaS)

#### Objetivo
Desplegar el frontend React con máximo rendimiento global.

#### Opción A: Azure Static Web Apps (PaaS) ⭐ RECOMENDADO

```bash
# Build frontend
cd frontend/vite-project
npm run build

# Deploy a Static Web Apps
az staticwebapp create \
  --name hospitalapp-frontend \
  --resource-group hospital-rg \
  --source <github-repo-url> \
  --location eastus2
```

**Ventajas:**
- ✅ CI/CD integrado con GitHub
- ✅ SSL automático
- ✅ CDN global incluido
- ✅ Custom domains

#### Opción B: Azure Blob Storage + CDN

```bash
# Upload build folder a Blob Storage
az storage blob upload-batch \
  --account-name hospitalappstorage \
  --destination '$web' \
  --source ./dist

# Crear CDN Profile
az cdn profile create \
  --name hospitalapp-cdn \
  --resource-group hospital-rg \
  --sku Standard_Microsoft

# Crear CDN Endpoint
az cdn endpoint create \
  --name hospitalapp-cdn-endpoint \
  --profile-name hospitalapp-cdn \
  --resource-group hospital-rg \
  --origin hospitalappstorage.blob.core.windows.net
```

---

### 🧪 LABORATORIO 6: Monitoreo y Logs con Application Insights (PaaS/SaaS)

#### Objetivo
Implementar monitoreo centralizado y alertas.

#### Pasos

1. **Crear Application Insights**
```bash
az monitor app-insights component create \
  --app hospitalapp-insights \
  --location eastus \
  --resource-group hospital-rg
```

2. **Integrar en Microservicios**

Modificar cada `index.js` para incluir:
```javascript
const appInsights = require('applicationinsights');
appInsights
  .setup(process.env.APPINSIGHTS_CONNECTION_STRING)
  .setAutoDependencyCorrelation(true)
  .setAutoCollectRequests(true)
  .setAutoCollectPerformance(true)
  .setAutoCollectExceptions(true)
  .start();
```

3. **Crear Dashboard**
```bash
# Exportar datos de métricas a dashboard
az monitor metrics list \
  --resource <resource-id> \
  --metric "Requests" \
  --interval PT1H
```

4. **Configurar Alertas**
```bash
az monitor metrics alert create \
  --name high-cpu-alert \
  --resource-group hospital-rg \
  --scopes <container-app-id> \
  --condition "avg Percentage CPU > 80" \
  --description "CPU usage too high"
```

---

## 6. COMPARACIÓN DE MODELOS Y COSTOS

### Estimación de Costos Mensuales (USD)

#### Opción 1: IaaS (Virtual Machines)

| Servicio | Configuración | Costo Mensual |
|----------|--------------|---------------|
| Azure VMs (6x Standard_B2s) | 2 vCores, 4GB RAM c/u | $120 |
| Azure Load Balancer | Standard tier | $25 |
| Azure MySQL (3x Standard_B2s) | Managed instances | $90 |
| Networking (bandwidth) | ~1 TB | $90 |
| Storage | 200 GB | $5 |
| **TOTAL IaaS** | | **~$330/mes** |

**Pros:**
- ✅ Control total
- ✅ Flexibilidad

**Contras:**
- ❌ Alto costo
- ❌ Requiere administración de OS
- ❌ Escalado manual

---

#### Opción 2: PaaS (Container Apps + MySQL) ⭐ RECOMENDADO

| Servicio | Configuración | Costo Mensual |
|----------|--------------|---------------|
| Azure Container Apps | Consumption plan | $30-60 |
| Application Gateway | WAF v2, 2 units | $90 |
| Azure MySQL Flexible (3x) | Burstable_B2s | $75 |
| ACR (Basic) | 10 GB storage | $5 |
| Blob Storage | 100 GB | $2 |
| Application Insights | 5 GB telemetry | $2 |
| **TOTAL PaaS** | | **~$204-234/mes** |

**Pros:**
- ✅ Auto-escalado
- ✅ Menor costo
- ✅ Sin administración de servidores
- ✅ Deploy más rápido

**Contras:**
- ❌ Menos control sobre OS
- ❌ Vendor lock-in (Azure)

---

#### Opción 3: Hybrid (PaaS + IaaS)

| Servicio | Configuración | Costo Mensual |
|----------|--------------|---------------|
| Container Apps (6 servicios) | Consumption | $50 |
| Application Gateway | WAF v2 | $90 |
| MySQL (Azure PaaS) | 3x Flexible | $75 |
| 1x VM (bastion host) | Standard_B1s | $10 |
| Storage y misc | | $5 |
| **TOTAL Hybrid** | | **~$230/mes** |

**Pros:**
- ✅ Balance entre costo y control
- ✅ Flexibilidad para servicios específicos

**Contras:**
- ❌ Más complejo de administrar
- ❌ Requiere más conocimientos

---

### Comparativa de Complejidad

| Aspecto | IaaS | PaaS | SaaS |
|---------|------|------|------|
| **Tiempo de Deploy** | 2-3 semanas | 1 semana ⭐ | Horas |
| **Administración** | Alta | Media ⭐ | Baja |
| **Curva de Aprendizaje** | Alta | Media ⭐ | Baja |
| **Escalabilidad** | Manual | Automática ⭐ | Automática |
| **Cost único de setup** | Alto | Medio ⭐ | Bajo |
| **Flexibilidad** | Máxima | Media ⭐ | Baja |

---

## 7. CONCLUSIÓN Y RECOMENDACIONES

### Reflexiones sobre la Implementación

#### Dificultades Encontradas

1. **Configuración de Red (VNet, NSGs)**
   - ❌ Reglas de firewall complejas
   - ❌ Routing entre subnets
   - ✅ Solución: Documentación detallada de topología

2. **Variables de Entorno y Secretos**
   - ❌ Gestión de credenciales de BD
   - ❌ JWT_SECRET en múltiples servicios
   - ✅ Solución: Azure Key Vault para secretos centralizados

3. **Conectividad entre Servicios**
   - ❌ Internal discovery en Container Apps
   - ❌ Latencia entre zonas
   - ✅ Solución: Usar nombres internos y health checks

4. **Escalamiento y Balanceo**
   - ❌ Configurar auto-scaling rules
   - ❌ Balanceador distribuyendo correctamente
   - ✅ Solución: Application Gateway con session affinity

5. **Backup y Recuperación**
   - ❌ Backup de bases de datos distribuidas
   - ❌ Point-in-time restore
   - ✅ Solución: Backup automático de MySQL Flexible

---

### Recomendaciones Finales

#### ✅ Usar Modelo PaaS Principalmente

**Razones:**
1. **Menor Complejidad**: HospitalApp es una aplicación web estándar (Node.js + React + MySQL)
2. **Escalamiento Automático**: Sin gestionar VMs y balanceadores
3. **Menor Costo**: Pago por uso (consumption plan)
4. **Despliegue Rápido**: De producción en días, no semanas
5. **Seguridad Integrada**: WAF, SSL, backup automático

#### ✅ Arquitectura Sugerida Final

```
┌─────────────────────────────────────────────────────────────┐
│                     INTERNET                                │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│     Azure Application Gateway (PaaS) + WAF                  │
│     • SSL/TLS Termination                                   │
│     • Load Balancing                                        │
│     • OWASP Protection                                      │
└─────────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   CDN/Static │  │  Container   │  │   Private    │
│   Web Apps   │  │     Apps     │  │   Endpoints  │
│   (PaaS)     │  │   (PaaS)     │  │              │
└──────────────┘  └──────────────┘  └──────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Azure Database for MySQL Flexible Server (PaaS)           │
│  • HA Enabled                                               │
│  • Auto-backup                                              │
│  • Private Endpoints                                        │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Application Insights + Azure Monitor (PaaS/SaaS)          │
│  • Telemetría                                               │
│  • Logs centralizados                                       │
│  • Alertas                                                  │
└─────────────────────────────────────────────────────────────┘
```

---

### Plan de Implementación Escalonada

#### Fase 1: Piloto (Semana 1-2)
- ✅ Deploy de 1 microservicio (auth-service) en Container Apps
- ✅ Crear 1 base de datos MySQL (test)
- ✅ Verificar conectividad y logs

#### Fase 2: Core (Semana 3-4)
- ✅ Deploy de todos los microservicios
- ✅ Configurar Application Gateway
- ✅ Implementar bases de datos distribuidas

#### Fase 3: Producción (Semana 5-6)
- ✅ Frontend en Static Web Apps
- ✅ Configurar alta disponibilidad
- ✅ Monitoreo y alertas
- ✅ Backup y disaster recovery

#### Fase 4: Optimización (Semana 7+)
- ✅ Tuning de performance
- ✅ Cost optimization
- ✅ Documentación y runbooks

---

### Lecciones Aprendidas de los Laboratorios APE

#### Diferencias entre Google Cloud y Azure

| Característica | Google Cloud (Lab APE) | Azure |
|----------------|------------------------|-------|
| **VM** | Compute Engine | Virtual Machines |
| **Containers** | Cloud Run | Container Apps |
| **Load Balancer** | GCP LB | Application Gateway |
| **MySQL** | Cloud SQL | Azure Database for MySQL |
| **Networking** | VPC | VNet |
| **Firewall** | GCP Firewall Rules | Network Security Groups |

#### Aplicando Conceptos de los Laboratorios

1. **Laboratorio 1 - Aplicación Web en la Nube**
   - ✅ En Azure: Container Apps = Equivalente a VM + contenedores
   - ✅ Lección: PaaS simplifica vs IaaS

2. **Laboratorio 2 - Arquitectura Distribuida**
   - ✅ En Azure: Microservicios en Container Apps
   - ✅ Lección: Separación por responsabilidades

3. **Laboratorio 3 - Alta Disponibilidad**
   - ✅ En Azure: MySQL Flexible con HA enabled
   - ✅ Lección: Replicación automática de BD

4. **Laboratorio 4 - Balanceo de Carga**
   - ✅ En Azure: Application Gateway con routing rules
   - ✅ Lección: Distribución de carga inteligente

---

### Buenas Prácticas Aplicadas

#### ✅ Seguridad
- Usar Private Endpoints para bases de datos
- WAF en Application Gateway
- Secrets en Azure Key Vault
- SSL/TLS end-to-end

#### ✅ Escalabilidad
- Auto-scaling basado en CPU/memoria
- Multi-region deployment para baja latencia
- CDN para assets estáticos

#### ✅ Respaldo y Recuperación
- Backup automático diario (retention: 30 días)
- Point-in-time restore
- DR plan documentado

#### ✅ Monitoreo
- Application Insights en todos los servicios
- Alertas proactivas
- Dashboard unificado

#### ✅ Automatización
- CI/CD con GitHub Actions
- Infrastructure as Code (Bicep/Terraform)
- Deployment pipeline

---

### Conclusión Final

Para el **Sistema de Gestión Hospitalaria (HospitalApp)**, recomendamos:

🏆 **Modelo PaaS (Platform as a Service)** como enfoque principal, específicamente:

1. **Azure Container Apps** para microservicios (auto-escalado, serverless)
2. **Azure Application Gateway** para API Gateway y WAF
3. **Azure Database for MySQL Flexible Server** para bases de datos distribuidas
4. **Azure Static Web Apps** para frontend React
5. **Application Insights** para monitoreo

**Justificación:**
- ✅ Disminuye tiempo de implementación de 3 semanas a 1 semana
- ✅ Reduce costos operativos (~$230/mes vs $330/mes IaaS)
- ✅ Menos administración (equipo pequeño puede mantenerlo)
- ✅ Escalamiento automático según demanda de consultas médicas
- ✅ Seguridad de nivel enterprise incorporada

**Costo Estimado:** **$200-250 USD/mes** para producción completa  
**Tiempo de Implementación:** **1-2 semanas** con equipo de 2-3 personas  
**ROI:** Mayor disponibilidad, menos mantenimiento, deployment más rápido

---

## 📚 RECURSOS ADICIONALES

### Documentación Azure
- [Azure Container Apps Docs](https://docs.microsoft.com/azure/container-apps/)
- [Azure Database for MySQL Docs](https://docs.microsoft.com/azure/mysql/)
- [Application Gateway Docs](https://docs.microsoft.com/azure/application-gateway/)

### Herramientas
- Azure CLI
- Azure Portal
- Bicep/Terraform para IaC
- GitHub Actions para CI/CD

### Comunidad
- Azure Community Forums
- Microsoft Learn
- Azure Friday (YouTube)

---

<div align="center">

**🏥 Planificación Azure - Sistema de Gestión Hospitalaria 🏥**

*Desarrollado para Computación en la Nube (IaaS, PaaS, SaaS)*

**Equipo:**
- Johan Rodríguez
- Angel Ayuquina
- Sebastian Ortíz
- José Manzano

</div>


