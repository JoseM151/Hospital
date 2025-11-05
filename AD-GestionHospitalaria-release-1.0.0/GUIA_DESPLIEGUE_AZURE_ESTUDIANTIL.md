# 🚀 GUÍA DE DESPLIEGUE EN AZURE - PLAN ESTUDIANTIL $100
## Sistema de Gestión Hospitalaria con Microservicios

---

## 📊 ANÁLISIS DEL PROYECTO

### Arquitectura Actual

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React + Vite)                 │
│                    Build estático + Nginx                  │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  API GATEWAY (Puerto 3000)                 │
│                  Node.js + Express                         │
└─────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Auth Service │ │Admin Service │ │Consultas Svc │
│   :3001      │ │   :3002      │ │   :3003      │
└──────────────┘ └──────────────┘ └──────────────┘
┌──────────────┐ ┌──────────────┐
│ Users Service│ │Reports Service│
│   :3004      │ │   :3005      │
└──────────────┘ └──────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ MySQL Central│ │MySQL Guayaquil│ │MySQL Cuenca │
│   :3307      │ │   :3308      │ │   :3309      │
└──────────────┘ └──────────────┘ └──────────────┘
```

### Recursos Necesarios

- **6 Microservicios Node.js**: API Gateway + 5 servicios especializados
- **3 Bases de Datos MySQL**: Central, Guayaquil, Cuenca
- **1 Frontend React**: Build estático servido con Nginx
- **Docker Compose**: Orquestación actual

---

## 💰 ANÁLISIS DE COSTOS Y RECURSOS

### Restricciones del Plan Estudiantil Azure ($100 crédito)

✅ **4 Máquinas Virtuales** disponibles  
✅ **$100 USD de crédito** (12 meses)  
⚠️ **Límites de recursos** en servicios PaaS  
⚠️ **No incluye** algunos servicios premium gratuitos

### Opciones de Despliegue

---

## 🎯 RECOMENDACIÓN: MODELO HÍBRIDO OPTIMIZADO

### ¿Por qué NO solo VMs?

❌ **Alto costo de VMs**: $30-50/mes por VM (solo 4 disponibles)  
❌ **Necesitarías 6+ VMs**: Una por cada microservicio  
❌ **Administración compleja**: Actualizaciones, seguridad, backups manuales  
❌ **Escalado manual**: Ajustar recursos es costoso

### ¿Por qué NO solo PaaS?

❌ **Puede agotar el crédito rápido**: Algunos servicios son costosos  
❌ **Menos control**: Dependencia de Azure  
⚠️ **Requisitos de aprendizaje**: Nueva plataforma

### ✅ RECOMENDACIÓN FINAL: **HÍBRIDO ECONÓMICO**

**Combinar servicios gratuitos/baratos de PaaS con VMs estratégicas**

---

## 🏗️ ARQUITECTURA RECOMENDADA (OPTIMIZADA PARA $100)

```
┌─────────────────────────────────────────────────────────────┐
│           AZURE STATIC WEB APPS (GRATIS)                    │
│           Frontend React (Build estático)                   │
│           • 100 GB storage gratis                           │
│           • SSL automático                                  │
│           • CDN global incluido                             │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│           VM 1: API GATEWAY + LOAD BALANCER (IaaS)         │
│           • Standard_B1s (1 vCore, 1GB RAM)                │
│           • Nginx como reverse proxy                        │
│           • Docker ejecutando API Gateway                   │
│           • Costo: ~$8-10/mes                               │
└─────────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  VM 2:       │ │  VM 3:       │ │  VM 4:       │
│  Microservicios│ │  Microservicios│ │  Bases de  │
│  Grupo A     │ │  Grupo B     │ │  Datos      │
│              │ │              │ │              │
│ • Auth       │ │ • Admin      │ │ • MySQL      │
│ • Consultas  │ │ • Users      │ │   Central    │
│              │ │ • Reports    │ │ • MySQL      │
│ Standard_B1s │ │ Standard_B1s │ │   Guayaquil  │
│ ~$8-10/mes   │ │ ~$8-10/mes   │ │ • MySQL      │
│              │ │              │ │   Cuenca     │
│              │ │              │ │ Standard_B1s │
│              │ │              │ │ ~$8-10/mes   │
└──────────────┘ └──────────────┘ └──────────────┘
```

### Distribución de Recursos

| VM | Servicios | Especificaciones | Costo Mensual |
|----|-----------|------------------|---------------|
| **VM 1** | API Gateway + Nginx | Standard_B1s (1 vCore, 1GB RAM) | ~$8-10 |
| **VM 2** | Auth Service + Consultas Service | Standard_B1s (1 vCore, 1GB RAM) | ~$8-10 |
| **VM 3** | Admin Service + Users Service + Reports Service | Standard_B1s (1 vCore, 1GB RAM) | ~$8-10 |
| **VM 4** | MySQL Central + MySQL Guayaquil + MySQL Cuenca | Standard_B2s (2 vCore, 4GB RAM) | ~$15-18 |
| **Static Web Apps** | Frontend React | Gratis (dentro del límite) | $0 |

**COSTO TOTAL ESTIMADO: ~$40-50/mes**  
**DURACIÓN CON $100: ~2-2.5 meses de funcionamiento completo**

---

## 🔄 ALTERNATIVA MÁS ECONÓMICA: PAAS DONDE SEA POSIBLE

Si quieres **maximizar el crédito**, esta opción es mejor:

### Opción 2: Máximo uso de PaaS (RECOMENDADA)

```
┌─────────────────────────────────────────────────────────────┐
│     Azure Static Web Apps (GRATIS) - Frontend              │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│     VM 1: API Gateway (IaaS) - Standard_B1s               │
│     Costo: ~$8-10/mes                                       │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│     Azure Container Instances (ACI) - Consumption          │
│     • 5 microservicios como contenedores                    │
│     • Se factura por segundo de ejecución                  │
│     • Costo: ~$5-10/mes (dependiendo del uso)              │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│     Azure Database for MySQL Flexible Server               │
│     • Burstable_B1s (1 vCore, variable RAM)                │
│     • 3 instancias (Central, Guayaquil, Cuenca)            │
│     • Costo: ~$12-15/mes c/u = $36-45/mes total            │
└─────────────────────────────────────────────────────────────┘
```

**COSTO TOTAL: ~$50-65/mes**  
**DURACIÓN: ~1.5-2 meses con $100**

---

## 📝 PLAN DE IMPLEMENTACIÓN PASO A PASO

### PREPARACIÓN LOCAL

#### 1. Instalar Azure CLI

```bash
# Windows (PowerShell como administrador)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'

# Verificar instalación
az --version
```

#### 2. Login en Azure

```bash
az login
# Esto abrirá el navegador para autenticación
az account show  # Ver cuenta actual
```

#### 3. Configurar suscripción (si tienes múltiples)

```bash
az account list --output table
az account set --subscription "Nombre de tu suscripción estudiantil"
```

---

### FASE 1: CREAR RECURSOS BASE (Semana 1)

#### Paso 1.1: Crear Resource Group

```bash
az group create \
  --name hospital-rg \
  --location eastus
```

#### Paso 1.2: Crear Virtual Network

```bash
az network vnet create \
  --resource-group hospital-rg \
  --name hospital-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name backend-subnet \
  --subnet-prefix 10.0.1.0/24
```

---

### FASE 2: DESPLEGAR BASES DE DATOS (Opción recomendada: Azure MySQL)

#### Opción A: Azure MySQL Flexible Server (PaaS) ⭐ RECOMENDADO

```bash
# MySQL Central
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-central-$(whoami) \
  --location eastus \
  --admin-user admincentral \
  --admin-password 'TuPasswordSeguro123!' \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 8.0.21 \
  --public-access 0.0.0.0

# MySQL Guayaquil
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-guayaquil-$(whoami) \
  --location eastus \
  --admin-user adminguayaquil \
  --admin-password 'TuPasswordSeguro123!' \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 8.0.21 \
  --public-access 0.0.0.0

# MySQL Cuenca
az mysql flexible-server create \
  --resource-group hospital-rg \
  --name mysql-cuenca-$(whoami) \
  --location eastus \
  --admin-user admincuenca \
  --admin-password 'TuPasswordSeguro123!' \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 8.0.21 \
  --public-access 0.0.0.0
```

**Nota**: Cambia `$(whoami)` por tu nombre de usuario único, o usa otro identificador.

#### Opción B: MySQL en VM (IaaS) - Más económico a largo plazo si usas el crédito sabiamente

Crearemos una VM dedicada para las 3 bases de datos MySQL.

---

### FASE 3: DESPLEGAR MICROSERVICIOS

#### Opción A: Azure Container Instances (PaaS) - Más fácil

```bash
# 1. Crear Azure Container Registry (gratis tier)
az acr create \
  --resource-group hospital-rg \
  --name hospitalapp$(whoami) \
  --sku Basic \
  --admin-enabled true

# 2. Login al registry
az acr login --name hospitalapp$(whoami)

# 3. Build y push de imágenes (desde tu máquina local)
cd hospital-app/microservices

# Para cada microservicio:
cd api-gateway
docker build -t hospitalapp$(whoami).azurecr.io/api-gateway:latest .
docker push hospitalapp$(whoami).azurecr.io/api-gateway:latest

cd ../auth-service
docker build -t hospitalapp$(whoami).azurecr.io/auth-service:latest .
docker push hospitalapp$(whoami).azurecr.io/auth-service:latest

# Repetir para admin-service, consultas-service, users-service, reports-service

# 4. Crear Container Instances
az container create \
  --resource-group hospital-rg \
  --name api-gateway \
  --image hospitalapp$(whoami).azurecr.io/api-gateway:latest \
  --cpu 1 \
  --memory 1.5 \
  --registry-login-server hospitalapp$(whoami).azurecr.io \
  --registry-username $(az acr credential show --name hospitalapp$(whoami) --query username -o tsv) \
  --registry-password $(az acr credential show --name hospitalapp$(whoami) --query passwords[0].value -o tsv) \
  --dns-name-label api-gateway-$(whoami) \
  --ports 3000 \
  --environment-variables \
    PORT=3000 \
    AUTH_SERVICE_URL=http://auth-service:3001 \
    ADMIN_SERVICE_URL=http://admin-service:3002
```

**Problema**: Container Instances no se comunican fácilmente entre sí. Mejor usar VMs.

#### Opción B: VMs con Docker (IaaS) - MÁS RECOMENDADO para tu caso

##### Crear VM 1: API Gateway

```bash
az vm create \
  --resource-group hospital-rg \
  --name vm-api-gateway \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name hospital-vnet \
  --subnet backend-subnet \
  --public-ip-sku Standard \
  --nsg "" \
  --custom-data cloud-init-api-gateway.sh
```

**Script cloud-init para API Gateway** (`cloud-init-api-gateway.sh`):

```yaml
#cloud-config
package_update: true
packages:
  - docker.io
  - docker-compose
  - nginx
  - git
runcmd:
  - systemctl enable docker
  - systemctl start docker
  - usermod -aG docker azureuser
  - mkdir -p /opt/hospital-app
  - echo "Configuración lista"
```

##### Crear VM 2: Microservicios Grupo A (Auth + Consultas)

```bash
az vm create \
  --resource-group hospital-rg \
  --name vm-services-a \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name hospital-vnet \
  --subnet backend-subnet \
  --public-ip-sku Standard
```

##### Crear VM 3: Microservicios Grupo B (Admin + Users + Reports)

```bash
az vm create \
  --resource-group hospital-rg \
  --name vm-services-b \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name hospital-vnet \
  --subnet backend-subnet \
  --public-ip-sku Standard
```

##### Crear VM 4: Bases de Datos MySQL

```bash
az vm create \
  --resource-group hospital-rg \
  --name vm-databases \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name hospital-vnet \
  --subnet backend-subnet \
  --public-ip-sku Standard
```

---

### FASE 4: CONFIGURAR VMs

#### Conectar a cada VM y configurar Docker

```bash
# Obtener IP pública de la VM
az vm show -d -g hospital-rg -n vm-api-gateway --query publicIps -o tsv

# SSH a la VM
ssh azureuser@<IP_PUBLICA>

# En la VM, instalar Docker
sudo apt update
sudo apt install -y docker.io docker-compose git
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker azureuser
newgrp docker  # Recargar grupo

# Clonar repositorio (o subir archivos)
git clone <tu-repo-url> /opt/hospital-app
cd /opt/hospital-app/microservices

# O subir archivos con SCP desde tu máquina local
# scp -r hospital-app/microservices azureuser@<IP>:/opt/hospital-app/
```

#### Configurar Variables de Entorno

En cada VM, editar archivos `env.local` con las IPs correctas:

```bash
# En vm-api-gateway
cd /opt/hospital-app/microservices/api-gateway
nano env.local
```

```env
PORT=3000
JWT_SECRET=TuJWTSecretSuperSeguro123!
AUTH_SERVICE_URL=http://<IP_VM_SERVICES_A>:3001
ADMIN_SERVICE_URL=http://<IP_VM_SERVICES_B>:3002
CONSULTAS_SERVICE_URL=http://<IP_VM_SERVICES_A>:3003
USERS_SERVICE_URL=http://<IP_VM_SERVICES_B>:3004
REPORTS_SERVICE_URL=http://<IP_VM_SERVICES_B>:3005
FRONTEND_URL=https://tu-static-web-app.azurestaticapps.net
```

#### Ejecutar Microservicios

```bash
# En cada VM, según corresponda
cd /opt/hospital-app/microservices

# Opción 1: Docker Compose completo (si todas las BD están en una VM)
docker-compose up -d

# Opción 2: Ejecutar servicios individualmente
cd api-gateway
docker build -t api-gateway .
docker run -d -p 3000:3000 --env-file env.local --name api-gateway api-gateway
```

---

### FASE 5: CONFIGURAR BASES DE DATOS EN VM

```bash
# SSH a vm-databases
ssh azureuser@<IP_VM_DATABASES>

# Instalar MySQL
sudo apt update
sudo apt install -y mysql-server

# Configurar MySQL para escuchar en todas las interfaces
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# Cambiar: bind-address = 0.0.0.0

sudo systemctl restart mysql
sudo systemctl enable mysql

# Crear bases de datos y usuarios
sudo mysql -u root -p
```

```sql
-- Crear bases de datos
CREATE DATABASE hospital_central;
CREATE DATABASE hospital_guayaquil;
CREATE DATABASE hospital_cuenca;

-- Crear usuarios
CREATE USER 'admin_central'@'%' IDENTIFIED BY 'SuperPasswordCentral123!';
CREATE USER 'admin_guayaquil'@'%' IDENTIFIED BY 'SuperPasswordGye123!';
CREATE USER 'admin_cuenca'@'%' IDENTIFIED BY 'SuperPasswordCuenca123!';

-- Otorgar privilegios
GRANT ALL PRIVILEGES ON hospital_central.* TO 'admin_central'@'%';
GRANT ALL PRIVILEGES ON hospital_guayaquil.* TO 'admin_guayaquil'@'%';
GRANT ALL PRIVILEGES ON hospital_cuenca.* TO 'admin_cuenca'@'%';

FLUSH PRIVILEGES;
EXIT;
```

#### Importar esquemas

```bash
# Desde tu máquina local o desde la VM
cd /opt/hospital-app/microservices/sql

mysql -h <IP_VM_DATABASES> -u admin_central -p hospital_central < setup-central.sql
mysql -h <IP_VM_DATABASES> -u admin_guayaquil -p hospital_guayaquil < setup-guayaquil.sql
mysql -h <IP_VM_DATABASES> -u admin_cuenca -p hospital_cuenca < setup-cuenca.sql
```

---

### FASE 6: CONFIGURAR FRONTEND (Azure Static Web Apps - GRATIS)

```bash
# 1. Build del frontend localmente
cd hospital-app/frontend/vite-project
npm install
npm run build

# 2. Instalar SWA CLI
npm install -g @azure/static-web-apps-cli

# 3. Crear Static Web App
az staticwebapp create \
  --name hospitalapp-frontend-$(whoami) \
  --resource-group hospital-rg \
  --sku Free \
  --location eastus2

# 4. Obtener token de deploy
az staticwebapp secrets list \
  --name hospitalapp-frontend-$(whoami) \
  --resource-group hospital-rg

# 5. Deploy
swa deploy ./dist \
  --deployment-token <TOKEN> \
  --env production
```

#### Configurar variables de entorno del frontend

En Azure Portal:
1. Ir a Static Web App → Configuration → Application settings
2. Agregar: `VITE_API_URL=http://<IP_VM_API_GATEWAY>:3000/api`

---

### FASE 7: CONFIGURAR NGINX COMO REVERSE PROXY (Opcional)

En `vm-api-gateway`, configurar Nginx para enrutar:

```bash
sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/default
```

```nginx
server {
    listen 80;
    server_name tu-dominio.com;

    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## 🔒 CONFIGURAR SEGURIDAD

### Network Security Groups (NSG)

```bash
# Permitir HTTP/HTTPS
az network nsg rule create \
  --resource-group hospital-rg \
  --nsg-name vm-api-gateway-nsg \
  --name allow-http \
  --priority 1000 \
  --protocol Tcp \
  --destination-port-ranges 80 443

# Permitir API Gateway
az network nsg rule create \
  --resource-group hospital-rg \
  --nsg-name vm-api-gateway-nsg \
  --name allow-api \
  --priority 1100 \
  --protocol Tcp \
  --destination-port-ranges 3000

# Permitir MySQL solo desde VNets internas
az network nsg rule create \
  --resource-group hospital-rg \
  --nsg-name vm-databases-nsg \
  --name allow-mysql-internal \
  --priority 1000 \
  --protocol Tcp \
  --destination-port-ranges 3306 \
  --source-address-prefixes 10.0.1.0/24
```

---

## 💡 OPTIMIZACIÓN DE COSTOS

### 1. Apagar VMs cuando no las uses

```bash
# Apagar
az vm deallocate --resource-group hospital-rg --name vm-api-gateway

# Encender
az vm start --resource-group hospital-rg --name vm-api-gateway
```

### 2. Usar tamaños de VM más pequeños

- Standard_B1s: ~$8-10/mes (1 vCore, 1GB RAM)
- Standard_B1ms: ~$12-15/mes (1 vCore, 2GB RAM) - Mejor para BD

### 3. Usar Azure Dev/Test Pricing (si está disponible)

```bash
az vm create \
  --resource-group hospital-rg \
  --name vm-api-gateway \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --license-type None  # Para VMs Linux, esto habilita descuentos
```

### 4. Monitorear gastos

```bash
# Ver gastos actuales
az consumption usage list --start-date 2024-01-01 --end-date 2024-01-31

# Crear alerta de presupuesto
az consumption budget create \
  --budget-name hospital-budget \
  --amount 80 \
  --resource-group hospital-rg \
  --start-date 2024-01-01 \
  --end-date 2024-12-31 \
  --time-grain Monthly
```

---

## 📊 COMPARACIÓN FINAL: VM vs PaaS

| Aspecto | Solo VMs (4 VMs) | Híbrido (VMs + PaaS) | Solo PaaS |
|---------|------------------|----------------------|-----------|
| **Costo Mensual** | ~$40-50 | ~$50-65 | ~$60-80 |
| **Duración $100** | 2-2.5 meses | 1.5-2 meses | 1-1.5 meses |
| **Control** | ✅ Máximo | ⚠️ Medio | ❌ Mínimo |
| **Administración** | ❌ Alta | ⚠️ Media | ✅ Baja |
| **Escalabilidad** | ❌ Manual | ⚠️ Semi-auto | ✅ Automática |
| **Complejidad** | ❌ Alta | ⚠️ Media | ✅ Baja |
| **Tiempo Deploy** | 1 semana | 3-5 días | 2-3 días |

### 🏆 RECOMENDACIÓN FINAL

**Para plan estudiantil de $100, usa: HÍBRIDO OPTIMIZADO**

1. ✅ **Static Web Apps (GRATIS)** para frontend
2. ✅ **4 VMs Standard_B1s/B2s** para microservicios y BD
3. ✅ **Agrupar servicios** en menos VMs
4. ✅ **Apagar VMs** cuando no las uses (desarrollo/testing)

Esto te dará **~2 meses de funcionamiento completo** y experiencia práctica en ambas arquitecturas.

---

## 🚨 PROBLEMAS COMUNES Y SOLUCIONES

### Error: "Quota exceeded"
```bash
# Verificar quotas
az vm list-usage --location eastus --output table

# Solicitar aumento (puede tomar tiempo)
az vm list-sizes --location eastus --output table
```

### Error: "Insufficient funds"
```bash
# Verificar crédito restante
az consumption usage list --query "[].{Name:instanceName, Cost:pretaxCost}" --output table
```

### Las VMs no se comunican entre sí
```bash
# Verificar VNet y subnets
az network vnet list --resource-group hospital-rg --output table
az network vnet subnet list --resource-group hospital-rg --vnet-name hospital-vnet --output table

# Verificar NSG rules
az network nsg list --resource-group hospital-rg --output table
```

---

## 📚 RECURSOS ADICIONALES

- [Azure para Estudiantes](https://azure.microsoft.com/es-es/free/students/)
- [Azure CLI Documentation](https://docs.microsoft.com/cli/azure/)
- [Azure VM Pricing](https://azure.microsoft.com/pricing/details/virtual-machines/)
- [Azure Static Web Apps](https://docs.microsoft.com/azure/static-web-apps/)

---

## ✅ CHECKLIST DE DESPLIEGUE

- [ ] Azure CLI instalado y configurado
- [ ] Resource Group creado
- [ ] Virtual Network configurada
- [ ] 4 VMs creadas y configuradas
- [ ] Docker instalado en todas las VMs
- [ ] Microservicios desplegados
- [ ] Bases de datos MySQL configuradas
- [ ] Frontend desplegado en Static Web Apps
- [ ] Network Security Groups configurados
- [ ] Variables de entorno configuradas
- [ ] Pruebas de conectividad realizadas
- [ ] Monitoreo de costos configurado
- [ ] Documentación actualizada

---

**¡Éxito con tu despliegue! 🚀**

Si necesitas ayuda con algún paso específico, pregunta y te ayudo a resolverlo.
