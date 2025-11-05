# 🚀 GUÍA COMPLETA: DESPLEGAR MICROSERVICIOS HOSPITALARIOS EN AZURE
## Basado en tu práctica de WordPress distribuido con Load Balancer

> **Esta guía sigue el mismo patrón que usaste para WordPress**, adaptado a tu arquitectura de microservicios con 3 bases de datos distribuidas y 6 microservicios.

---

## 📋 TABLA DE CONTENIDOS

1. [Arquitectura Propuesta](#arquitectura-propuesta)
2. [FASE 1: Crear Grupo de Recursos y Red Virtual](#fase-1-crear-grupo-de-recursos-y-red-virtual)
3. [FASE 2: Crear VMs para Bases de Datos](#fase-2-crear-vms-para-bases-de-datos)
4. [FASE 3: Crear VMs para Microservicios](#fase-3-crear-vms-para-microservicios)
5. [FASE 4: Configurar Bases de Datos MySQL](#fase-4-configurar-bases-de-datos-mysql)
6. [FASE 5: Configurar Microservicios en las VMs](#fase-5-configurar-microservicios-en-las-vms)
7. [FASE 6: Configurar Load Balancer](#fase-6-configurar-load-balancer)
8. [FASE 7: Desplegar Frontend](#fase-7-desplegar-frontend)
9. [FASE 8: Verificación y Pruebas](#fase-8-verificación-y-pruebas)
10. [Optimización de Costos](#optimización-de-costos)

---

## 🏗️ ARQUITECTURA PROPUESTA

Basándome en tu práctica de WordPress, esta es la arquitectura recomendada:

```
┌─────────────────────────────────────────────────────────────┐
│         AZURE STATIC WEB APPS (GRATIS)                      │
│         Frontend React                                      │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│         LOAD BALANCER (LB-HospitalApp)                      │
│         IP Pública: 20.x.x.x                               │
└─────────────────────────────────────────────────────────────┘
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
┌─────────────────────┐   ┌─────────────────────┐
│  VM-API-Gateway-1   │   │  VM-API-Gateway-2   │
│  (Puerto 3000)      │   │  (Puerto 3000)      │
│  IP: 10.0.1.4      │   │  IP: 10.0.1.5      │
└─────────────────────┘   └─────────────────────┘
              │                       │
              └───────────┬───────────┘
                          ▼
        ┌─────────────────────────────────┐
        │   VMs de Microservicios         │
        │   VM-Services-A (Puertos 3001-3003)│
        │   VM-Services-B (Puertos 3004-3005)│
        └─────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│         VM-DATABASES                                        │
│         ┌────────────┐ ┌────────────┐ ┌────────────┐        │
│         │MySQL Cent │ │MySQL Guaya│ │MySQL Cuenca│        │
│         │Puerto 3306│ │Puerto 3306│ │Puerto 3306│        │
│         │IP: 10.0.2.4│ │IP: 10.0.2.4│ │IP: 10.0.2.4│        │
│         └────────────┘ └────────────┘ └────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

### Distribución de Recursos

| VM | Servicios | Especificaciones | IP Privada | Costo Mensual |
|----|-----------|-------------------|------------|---------------|
| **VM-API-Gateway-1** | API Gateway | Standard_B1s (1 vCore, 1GB RAM) | 10.0.1.4 | ~$8-10 |
| **VM-API-Gateway-2** | API Gateway (réplica) | Standard_B1s (1 vCore, 1GB RAM) | 10.0.1.5 | ~$8-10 |
| **VM-Services-A** | Auth (3001), Admin (3002), Consultas (3003) | Standard_B1s (1 vCore, 1GB RAM) | 10.0.1.6 | ~$8-10 |
| **VM-Services-B** | Users (3004), Reports (3005) | Standard_B1s (1 vCore, 1GB RAM) | 10.0.1.7 | ~$8-10 |
| **VM-DATABASES** | MySQL Central, Guayaquil, Cuenca | Standard_B2s (2 vCore, 4GB RAM) | 10.0.2.4 | ~$15-18 |
| **Static Web Apps** | Frontend React | Gratis | - | $0 |

**COSTO TOTAL ESTIMADO: ~$47-58/mes**  
**DURACIÓN CON $100: ~1.7-2 meses**

### ⚠️ IMPORTANTE: ¿Puedo poner las VMs en diferentes regiones?

**RESPUESTA CORTA: NO es recomendable para tu arquitectura.**

#### ❌ Problemas de poner VMs en diferentes regiones:

1. **Red Virtual (VNet) no puede extenderse entre regiones**
   - Las VMs en diferentes regiones NO pueden estar en la misma VNet
   - No podrás usar IPs privadas para comunicación interna
   - Tendrías que usar IPs públicas para todo (menos seguro y más costoso)

2. **Load Balancer solo funciona en la misma región**
   - Los Load Balancers regionales solo pueden balancear VMs en la misma región
   - Si pones `vm-api-gateway-1` en East US y `vm-api-gateway-2` en West US, el Load Balancer NO funcionará

3. **Latencia alta entre servicios**
   - Comunicación entre regiones: 50-200ms adicionales
   - Tus microservicios se comunican frecuentemente entre sí
   - Esto hará que tu aplicación sea **muy lenta**

4. **Costos de transferencia de datos**
   - Azure cobra por transferencia de datos entre regiones
   - Costo adicional: ~$0.02-0.08 por GB transferido
   - Con microservicios que se comunican constantemente, esto puede ser costoso

5. **Complejidad de configuración**
   - Tendrías que configurar VNet Peering o VPN entre regiones
   - Más complejo de mantener y debuggear

#### ✅ Cuándo SÍ tiene sentido usar múltiples regiones:

- **Redundancia geográfica**: Para aplicaciones críticas que necesitan sobrevivir a fallos de toda una región
- **Aplicaciones distribuidas globalmente**: Si quieres que usuarios en diferentes continentes tengan baja latencia
- **Tu caso**: NO es necesario para un proyecto académico con plan estudiantil

#### 🎯 RECOMENDACIÓN:

**Pon TODAS las VMs en la MISMA región** (por ejemplo: `East US 2`). Esto te dará:
- ✅ Comunicación rápida (latencia < 1ms entre VMs)
- ✅ Sin costos adicionales de transferencia
- ✅ Load Balancer funcionando correctamente
- ✅ Configuración más simple
- ✅ Mejor rendimiento general

---

## 📍 FASE 1: CREAR GRUPO DE RECURSOS Y RED VIRTUAL

### Paso 1.1: Crear Grupo de Recursos

1. Ingresa al portal: **https://portal.azure.com**
2. Busca **"Grupos de recursos"** → **Crear**
3. Configurar:
   - **Nombre**: `RG-HospitalApp`
   - **Región**: `East US 2` (o la más barata disponible)
4. **Crear** y verificar que quede disponible

### Paso 1.2: Crear Red Virtual (VNet)

1. Ir a **Redes Virtuales** → **Crear**
2. Configurar:
   - **Nombre**: `VNET-HospitalApp`
   - **Espacio de direcciones**: `10.0.0.0/16`
   - **Grupo de recursos**: `RG-HospitalApp`
   - **Región**: `East US 2`
3. **Pestaña "Direcciones IP"**:
   - **Subredes**:
     - **Nombre**: `subred-web`
     - **Rango de direcciones**: `10.0.1.0/24`
     - Haz clic en **"Agregar"**
     
     - **Nombre**: `subred-db`
     - **Rango de direcciones**: `10.0.2.0/24`
     - Haz clic en **"Agregar"**
4. **Revisar y crear** → **Crear**
5. Validar que no existan solapamientos

---

## 🗄️ FASE 2: CREAR VMs PARA BASES DE DATOS

### Paso 2.1: Crear VM para Bases de Datos (vm-databases)

1. Ir a **Máquinas virtuales** → **Crear** → **Azure virtual machine**
2. **Pestaña "Basics" (Básicos)**:
   - **Subscription**: Tu suscripción estudiantil
   - **Resource group**: `RG-HospitalApp`
   - **Virtual machine name**: `vm-databases`
   - **Region**: `East US 2`
   - **Image**: **Ubuntu Server 24.04 LTS** (x64, Gen2)
   - **Size**: Haz clic en **"See all sizes"** → Busca **"Standard_B2s"** (2 vCPU, 4GB RAM)
   - **Username**: `azureuser`
   - **Authentication type**: **SSH public key** (recomendado)
     - Haz clic en **"Create new key pair"**
     - **Key pair name**: `vm-databases-key`
     - **Download private key** (guarda el archivo `.pem` de forma segura)
   - **Public inbound ports**: Selecciona **"Allow selected ports"**
     - Marca: ✅ **SSH (22)**

3. **Pestaña "Networking" (Redes)**:
   - **Virtual network**: `VNET-HospitalApp`
   - **Subnet**: `subred-db` (10.0.2.0/24)
   - **Public IP**: **"Create new"**
     - **Name**: `vm-databases-ip`
   - **NIC network security group**: **"Basic"**
   - **Public inbound ports**: **"Allow selected ports"**
     - ✅ **SSH (22)**
   - **Load balancing**: **"No"**

4. **Pestaña "Management"**: Dejar por defecto
5. **Pestaña "Advanced"**: Dejar por defecto
6. **Pestaña "Tags"**: Opcional
7. **Revisar y crear** → **Crear**
8. Espera 3-5 minutos hasta que aparezca **"Your deployment is complete"**

### Paso 2.2: Obtener IP Pública de vm-databases

1. Ve a **Máquinas virtuales** → `vm-databases`
2. En **Essentials**, copia la **"Public IP address"**
3. **¡Guarda esta IP!** Ejemplo: `20.123.45.67`

---

## 🚨 SOLUCIÓN DE PROBLEMAS DE CUOTA

### Problema: "QuotaExceeded" o "ResourceCountExceedsLimit"

Si te sale un error como:
- `"La suscripción tiene una cuota de 3 para los recursos del tipo PublicIpAddress"`
- `"No se pudo completar la operación porque supera la cuota de Total Regional Cores"`

#### Solución 1: Cambiar a una Región Diferente (RECOMENDADO)

**El problema**: Estás usando `CanadaCentral` y ya tienes recursos ahí que consumen tu cuota.

**Solución**: Cambia a `East US 2` (más barata y con más cuota disponible):

1. **Verifica qué recursos tienes en CanadaCentral:**
   - Azure Portal → Busca "All resources" → Filtra por región: `CanadaCentral`
   - Anota qué VMs o recursos tienes ahí

2. **Crea el Resource Group en East US 2:**
   - Ve a "Resource groups" → Si ya tienes uno en CanadaCentral, puedes:
     - **Opción A**: Eliminar el Resource Group de CanadaCentral (si no lo necesitas)
     - **Opción B**: Crear un nuevo Resource Group en `East US 2`

3. **Sigue la guía pero usa `East US 2` en lugar de `CanadaCentral`**

#### Solución 2: Optimizar IPs Públicas

**El problema**: Tienes 3 IPs públicas y el límite es 3.

**Soluciones**:

**Opción A: Eliminar IPs Públicas No Usadas**
1. Azure Portal → Busca **"Public IP addresses"**
2. Revisa cuáles están **"Not associated"** (no asociadas)
3. Selecciona las no usadas → **"Delete"**

**Opción B: Usar IPs Privadas para VMs Internas**
- Las VMs de microservicios (`vm-services-a`, `vm-services-b`) NO necesitan IP pública si están en la misma VNet
- Solo necesitan IP pública:
  - `vm-api-gateway-1` y `vm-api-gateway-2` (para el Load Balancer)
  - `vm-databases` (para conectarte por SSH)

**Para crear VMs sin IP pública:**
- En la pestaña **"Networking"** de la VM:
  - **Public IP**: Selecciona **"None"** (Ninguna)
  - Solo tendrás IP privada (10.0.x.x)
  - Para conectarte, usa Azure Bastion o conecta desde otra VM

**Opción C: Solicitar Aumento de Cuota**
1. Azure Portal → Busca **"Subscriptions"**
2. Selecciona tu suscripción → **"Usage + quotas"**
3. Busca **"Public IP addresses"** o **"Regional vCPUs"**
4. Haz clic en **"Request increase"**
5. Solicita aumento (puede tomar 1-2 días en aprobarse)

#### Solución 3: Reducir Recursos Existentes

**Si ya tienes VMs creadas que no necesitas:**
1. Azure Portal → **"Virtual machines"**
2. Selecciona las VMs que no necesitas
3. Haz clic en **"Delete"** (esto liberará vCores e IPs)

**Si tienes VMs de pruebas antiguas:**
- Elimínalas para liberar recursos
- Puedes crear snapshots antes de eliminar si quieres guardar la configuración

#### Solución 4: Usar Tamaños Más Pequeños

**Si necesitas crear más VMs pero no tienes vCores:**
- En lugar de `Standard_B1s` (1 vCore), podrías usar:
  - **Standard_B1ls** (1 vCore, pero menos memoria) - No siempre disponible
  - O consolidar servicios en menos VMs

**Ejemplo de consolidación:**
- En lugar de 2 VMs para API Gateway, usa 1 VM más grande
- O combina `vm-services-a` y `vm-services-b` en una sola VM

#### Verificar Cuotas Actuales

Para ver tus cuotas actuales:

1. **Azure Portal** → Busca **"Subscriptions"**
2. Selecciona tu suscripción → **"Usage + quotas"**
3. Busca:
   - **"Public IP addresses"** → Ver cuántas tienes y el límite
   - **"Regional vCPUs"** → Ver cuántos vCores usas por región

**Para ver qué recursos están usando tus cuotas:**
- Azure Portal → **"All resources"**
- Filtra por región para ver qué hay en cada región

---

## 🖥️ FASE 3: CREAR VMs PARA MICROSERVICIOS

### Paso 3.1: Crear VM para API Gateway 1 (vm-api-gateway-1)

1. **Máquinas virtuales** → **Crear** → **Azure virtual machine**
2. **Pestaña "Basics"**:
   - **Resource group**: `RG-HospitalApp`
   - **Virtual machine name**: `vm-api-gateway-1`
   - **Region**: `East US 2`
   - **Image**: **Ubuntu Server 24.04 LTS**
   - **Size**: **Standard_B1s** (1 vCPU, 1GB RAM)
   - **Username**: `azureuser`
   - **Authentication type**: **SSH public key**
     - **Create new key pair**: `vm-api-gateway-1-key`
     - **Download private key**

3. **Pestaña "Networking"**:
   - **Virtual network**: `VNET-HospitalApp`
   - **Subnet**: `subred-web` (10.0.1.0/24)
   - **Public IP**: **"Create new"** → `vm-api-gateway-1-ip`
   - **Public inbound ports**: **"Allow selected ports"**
     - ✅ **SSH (22)**
     - ✅ **HTTP (80)**
     - ✅ **Custom (3000)** ← Para API Gateway

4. **Revisar y crear** → **Crear**

### Paso 3.2: Crear VM para API Gateway 2 (vm-api-gateway-2)

**Repite el Paso 3.1** con estos cambios:
- **Virtual machine name**: `vm-api-gateway-2`
- **Key pair name**: `vm-api-gateway-2-key`
- **Public IP name**: `vm-api-gateway-2-ip`

### Paso 3.3: Crear VM para Microservicios Grupo A (vm-services-a)

**⚠️ IMPORTANTE**: Si tienes problemas de cuota de IPs públicas, esta VM NO necesita IP pública (usa IP privada).

1. **Máquinas virtuales** → **Crear** → **Azure virtual machine**
2. **Pestaña "Basics"**:
   - **Resource group**: `RG-HospitalApp`
   - **Virtual machine name**: `vm-services-a`
   - **Region**: `East US 2` ⚠️ **DEBE ser la misma que las otras VMs**
   - **Image**: **Ubuntu Server 24.04 LTS**
   - **Size**: **Standard_B1s**
   - **Username**: `azureuser`
   - **Authentication**: SSH (crea nueva key: `vm-services-a-key`)

3. **Pestaña "Networking"**:
   - **Virtual network**: `VNET-HospitalApp`
   - **Subnet**: `subred-web` (10.0.1.0/24)
   - **Public IP**: **"None"** ⚠️ **SIN IP pública** (solo IP privada)
   - **Public inbound ports**: **"None"** (no se puede elegir si no hay IP pública)
   - **NIC network security group**: **"Basic"** (creará reglas de firewall internas)

4. **Revisar y crear** → **Crear**

**Nota**: Para conectarte a esta VM después, usa Azure Bastion o conecta desde otra VM (como `vm-api-gateway-1`).

### Paso 3.4: Crear VM para Microservicios Grupo B (vm-services-b)

**Repite el Paso 3.3** con estos cambios:
- **Virtual machine name**: `vm-services-b`
- **Key pair name**: `vm-services-b-key`
- **Public IP**: **"None"** (sin IP pública, igual que `vm-services-a`)
- **Puertos**: No se configuran puertos públicos (solo internos)

**Resumen de IPs necesarias:**
- ✅ **Con IP pública**: `vm-api-gateway-1`, `vm-api-gateway-2`, `vm-databases` (3 IPs)
- ❌ **Sin IP pública**: `vm-services-a`, `vm-services-b` (solo IPs privadas: 10.0.1.x)

### Paso 3.5: Obtener IPs de Todas las VMs

1. Ve a cada VM y anota sus IPs:

**VMs con IP pública:**
- `vm-api-gateway-1`: 
  - **Public IP**: `[IP_GATEWAY_1]` 
  - **Private IP**: `[IP_PRIVADA_GATEWAY_1]` (10.0.1.x)
- `vm-api-gateway-2`: 
  - **Public IP**: `[IP_GATEWAY_2]`
  - **Private IP**: `[IP_PRIVADA_GATEWAY_2]` (10.0.1.x)
- `vm-databases`: 
  - **Public IP**: `[IP_DATABASES]`
  - **Private IP**: `[IP_PRIVADA_DATABASES]` (10.0.2.4)

**VMs solo con IP privada:**
- `vm-services-a`: 
  - **Private IP**: `[IP_PRIVADA_SERVICES_A]` (10.0.1.x) - Solo privada
- `vm-services-b`: 
  - **Private IP**: `[IP_PRIVADA_SERVICES_B]` (10.0.1.x) - Solo privada

**Para ver la IP privada:**
1. Ve a la VM en Azure Portal
2. **Networking** → Verás la IP privada en la lista de interfaces de red

2. **¡Guarda todas estas IPs!** Las necesitarás más adelante.

### Paso 3.6: Conectarse a VMs sin IP Pública

**Opción A: Conectarse desde otra VM (Recomendado)**

1. Conecta primero a `vm-api-gateway-1` (que sí tiene IP pública):
```powershell
ssh -i vm-api-gateway-1-key.pem azureuser@[IP_GATEWAY_1]
```

2. Desde dentro de `vm-api-gateway-1`, conecta a `vm-services-a`:
```bash
# Copiar la clave SSH a vm-api-gateway-1 primero
# (Desde tu computadora local, sube el archivo .pem)
# O genera una nueva clave SSH en vm-api-gateway-1

# Conectar a vm-services-a usando su IP privada
ssh azureuser@[IP_PRIVADA_SERVICES_A]
```

**Opción B: Usar Azure Bastion (Más fácil pero requiere configuración)**

1. Azure Portal → Busca **"Bastion"** → **Crear**
2. Configurar:
   - **Name**: `bastion-hospitalapp`
   - **Virtual network**: `VNET-HospitalApp`
   - **Subnet**: Se creará automáticamente
   - **Public IP**: Crear nueva
3. Una vez creado, ve a cualquier VM → **"Connect"** → **"Bastion"**
4. Ingresa usuario y contraseña (o SSH key)

---

## 💾 FASE 4: CONFIGURAR BASES DE DATOS MYSQL

### Paso 4.1: Conectar a vm-databases

**Si usas Windows (PowerShell):**

```powershell
# Cambiar permisos del archivo .pem (solo la primera vez)
icacls vm-databases-key.pem /inheritance:r
icacls vm-databases-key.pem /grant:r "$($env:USERNAME):(R)"

# Conectar
ssh -i vm-databases-key.pem azureuser@[IP_DATABASES]
```

**Si usas Mac/Linux:**

```bash
chmod 400 vm-databases-key.pem
ssh -i vm-databases-key.pem azureuser@[IP_DATABASES]
```

### Paso 4.2: Instalar MySQL en vm-databases

Una vez conectado, ejecuta:

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar MySQL Server
sudo apt install mysql-server -y

# Iniciar MySQL
sudo systemctl start mysql
sudo systemctl enable mysql

# Verificar que MySQL está corriendo
sudo systemctl status mysql
```

### Paso 4.3: Configurar MySQL para Escuchar en Todas las Interfaces

```bash
# Editar configuración de MySQL
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Busca la línea: `bind-address = 127.0.0.1`  
Cámbiala por: `bind-address = 0.0.0.0`

Guarda con `Ctrl+O`, `Enter`, `Ctrl+X`

```bash
# Reiniciar MySQL
sudo systemctl restart mysql
```

### Paso 4.4: Configurar MySQL - Crear Bases de Datos y Usuarios

```bash
# Acceder a MySQL
sudo mysql
```

Ejecuta estos comandos SQL:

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

-- Aplicar cambios
FLUSH PRIVILEGES;

-- Salir de MySQL
EXIT;
```

### Paso 4.5: Abrir Puerto MySQL en Azure (Firewall)

1. En Azure Portal, ve a `vm-databases` → **Networking**
2. Haz clic en **"Add inbound port rule"**
3. Configurar:
   - **Source**: `Virtual network` (o `Any` temporalmente)
   - **Source port ranges**: `*`
   - **Destination**: `Any`
   - **Destination port ranges**: `3306`
   - **Protocol**: `TCP`
   - **Action**: `Allow`
   - **Priority**: `1000`
   - **Name**: `AllowMySQL`
4. Haz clic en **"Add"**

### Paso 4.6: Subir Scripts SQL a la VM

**Opción A: Con GitHub (Recomendado)**

```bash
# En la VM, instalar Git
sudo apt install git -y

# Clonar tu repositorio
git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git
cd AD-GestionHospitalaria-release-1.0.0/hospital-app/microservices/sql
```

**Opción B: Con SCP desde tu computadora local**

En tu PowerShell/Terminal local (NO en la VM):

```powershell
# Si usas SSH key
scp -i vm-databases-key.pem -r hospital-app/microservices/sql azureuser@[IP_DATABASES]:~/sql

# Si usas password
scp -r hospital-app/microservices/sql azureuser@[IP_DATABASES]:~/sql
```

### Paso 4.7: Ejecutar Scripts SQL

De vuelta en la VM (conectado por SSH):

```bash
# Si clonaste el repo
cd AD-GestionHospitalaria-release-1.0.0/hospital-app/microservices/sql

# Si subiste los archivos con SCP
cd ~/sql

# Importar esquemas a cada base de datos
mysql -u admin_central -p hospital_central < setup-central.sql
# Cuando te pida la contraseña: SuperPasswordCentral123!

mysql -u admin_guayaquil -p hospital_guayaquil < setup-guayaquil.sql
# Contraseña: SuperPasswordGye123!

mysql -u admin_cuenca -p hospital_cuenca < setup-cuenca.sql
# Contraseña: SuperPasswordCuenca123!

# Si existe el archivo setup-users.sql, también ejecútalo
mysql -u admin_central -p hospital_central < setup-users.sql
```

✅ **¡Bases de datos configuradas!** Puedes desconectar de la VM (`exit`).

---

## 🔧 FASE 5: CONFIGURAR MICROSERVICIOS EN LAS VMs

### Paso 5.1: Instalar Docker y Node.js en vm-api-gateway-1

1. Conecta por SSH a `vm-api-gateway-1`:

```powershell
ssh -i vm-api-gateway-1-key.pem azureuser@[IP_GATEWAY_1]
```

2. Ejecuta estos comandos:

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Agregar usuario al grupo docker
sudo usermod -aG docker azureuser

# Instalar Docker Compose
sudo apt install docker-compose -y

# Instalar Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalaciones
docker --version
node --version
npm --version

# Reiniciar para aplicar cambios de grupo
sudo reboot
```

### Paso 5.2: Subir Código del Proyecto a vm-api-gateway-1

Después de reiniciar, reconecta por SSH:

```bash
# Instalar Git
sudo apt install git -y

# Crear directorio
mkdir -p /opt/hospital-app
cd /opt/hospital-app

# Clonar repositorio (reemplaza con tu URL)
git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git .
# O si es un subdirectorio:
# git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git temp
# cp -r temp/AD-GestionHospitalaria-release-1.0.0/hospital-app/* .
```

### Paso 5.3: Configurar Variables de Entorno en vm-api-gateway-1

```bash
cd /opt/hospital-app/microservices/api-gateway
nano env.local
```

Edita el archivo con estas variables (reemplaza `[IP_SERVICES_A]` y `[IP_SERVICES_B]` con las IPs reales):

```env
PORT=3000
NODE_ENV=production
JWT_SECRET=SuperJWTSecret123!
FRONTEND_URL=http://localhost:5173

# Usar IPs PRIVADAS de las VMs (10.0.1.x)
AUTH_SERVICE_URL=http://[IP_PRIVADA_SERVICES_A]:3001
ADMIN_SERVICE_URL=http://[IP_PRIVADA_SERVICES_A]:3002
CONSULTAS_SERVICE_URL=http://[IP_PRIVADA_SERVICES_A]:3003
USERS_SERVICE_URL=http://[IP_PRIVADA_SERVICES_B]:3004
REPORTS_SERVICE_URL=http://[IP_PRIVADA_SERVICES_B]:3005
```

**Nota**: Si las VMs están en la misma VNet, puedes usar las **IPs privadas**:
- `vm-services-a` probablemente tenga IP privada: `10.0.1.6`
- `vm-services-b` probablemente tenga IP privada: `10.0.1.7`

Para verificar las IPs privadas:
1. Ve a Azure Portal → `vm-services-a` → **Networking** → Verás la IP privada

Guarda con `Ctrl+O`, `Enter`, `Ctrl+X`.

### Paso 5.4: Instalar Dependencias y Ejecutar API Gateway

```bash
cd /opt/hospital-app/microservices/api-gateway
npm install
npm start
```

**Para que el servicio siga corriendo después de desconectar SSH**, usa PM2:

```bash
# Instalar PM2
sudo npm install -g pm2

# Detener el servicio actual (Ctrl+C si está corriendo)
# Ejecutar con PM2
pm2 start index.js --name api-gateway

# Guardar configuración
pm2 save
pm2 startup
# Copia el comando que te muestra y ejecútalo
```

### Paso 5.5: Repetir para vm-api-gateway-2

**Repite los Pasos 5.1-5.4** para `vm-api-gateway-2`:
- Conecta por SSH: `ssh -i vm-api-gateway-2-key.pem azureuser@[IP_GATEWAY_2]`
- Mismo proceso de instalación y configuración

### Paso 5.6: Configurar vm-services-a (Auth, Admin, Consultas)

1. Conecta por SSH a `vm-services-a`:

```bash
ssh -i vm-services-a-key.pem azureuser@[IP_SERVICES_A]
```

2. Instala Docker y Node.js (igual que en Paso 5.1)

3. Sube el código del proyecto (igual que en Paso 5.2)

4. Configura variables de entorno para cada servicio:

**auth-service/env.local:**
```bash
cd /opt/hospital-app/microservices/auth-service
nano env.local
```

```env
PORT=3001
NODE_ENV=production
JWT_SECRET=SuperJWTSecret123!
DB_HOST=[IP_PRIVADA_DATABASES]
DB_USER=admin_central
DB_PASSWORD=SuperPasswordCentral123!
DB_PORT=3306
DB_NAME=hospital_central
```

**⚠️ IMPORTANTE**: Usa la IP **privada** de `vm-databases` (10.0.2.4), no la pública.

**admin-service/env.local:**
```bash
cd /opt/hospital-app/microservices/admin-service
nano env.local
```

```env
PORT=3002
NODE_ENV=production
JWT_SECRET=SuperJWTSecret123!
DB_HOST=[IP_PRIVADA_DATABASES]
DB_USER=admin_central
DB_PASSWORD=SuperPasswordCentral123!
DB_PORT=3306
DB_NAME=hospital_central
DB_GUAYAQUIL_HOST=[IP_PRIVADA_DATABASES]
DB_GUAYAQUIL_USER=admin_guayaquil
DB_GUAYAQUIL_PASSWORD=SuperPasswordGye123!
DB_GUAYAQUIL_PORT=3306
DB_GUAYAQUIL_NAME=hospital_guayaquil
DB_CUENCA_HOST=[IP_PRIVADA_DATABASES]
DB_CUENCA_USER=admin_cuenca
DB_CUENCA_PASSWORD=SuperPasswordCuenca123!
DB_CUENCA_PORT=3306
DB_CUENCA_NAME=hospital_cuenca
```

**⚠️ IMPORTANTE**: Usa la IP **privada** de `vm-databases` (10.0.2.4).

**consultas-service/env.local:** (Misma estructura que admin-service)

5. Instala dependencias y ejecuta con PM2:

```bash
# Instalar PM2
sudo npm install -g pm2

# Para cada servicio:
cd /opt/hospital-app/microservices/auth-service
npm install
pm2 start index.js --name auth-service

cd /opt/hospital-app/microservices/admin-service
npm install
pm2 start index.js --name admin-service

cd /opt/hospital-app/microservices/consultas-service
npm install
pm2 start index.js --name consultas-service

# Guardar configuración
pm2 save
pm2 startup
# Ejecuta el comando que te muestra
```

### Paso 5.7: Configurar vm-services-b (Users, Reports)

**Repite el Paso 5.6** para `vm-services-b`, pero ejecuta:
- `users-service` (puerto 3004)
- `reports-service` (puerto 3005)

### Paso 5.8: Abrir Puertos en Azure (Firewall)

Para cada VM, abre los puertos correspondientes:

**vm-api-gateway-1 y vm-api-gateway-2:**
1. Azure Portal → VM → **Networking**
2. Agregar regla: Puerto `3000`, Protocolo `TCP`, Action `Allow`

**vm-services-a:**
1. Azure Portal → `vm-services-a` → **Networking**
2. Agregar reglas:
   - Puerto `3001` (Auth Service)
   - Puerto `3002` (Admin Service)
   - Puerto `3003` (Consultas Service)

**vm-services-b:**
1. Azure Portal → `vm-services-b` → **Networking**
2. Agregar reglas:
   - Puerto `3004` (Users Service)
   - Puerto `3005` (Reports Service)

✅ **¡Microservicios configurados!**

---

## ⚖️ FASE 6: CONFIGURAR LOAD BALANCER

### Paso 6.1: Crear Load Balancer

1. Ir a **Crear recurso** → Buscar **"Load Balancer"** → **Crear**
2. **Pestaña "Basics"**:
   - **Subscription**: Tu suscripción
   - **Resource group**: `RG-HospitalApp`
   - **Name**: `LB-HospitalApp`
   - **Region**: `East US 2`
   - **Type**: **"Public"**
   - **SKU**: **"Standard"**
   - **Tier**: **"Regional"**

3. **Pestaña "Frontend IP configuration"**:
   - Haz clic en **"Create new"**
   - **Name**: `lb-hospitalapp-ip`
   - **IP version**: **IPv4**
   - **Type**: **Public IP address**
   - **Public IP address**: **"Create new"**
     - **Name**: `lb-hospitalapp-public-ip`
     - **Assignment**: **Static**
   - Haz clic en **"Add"**

4. **Pestaña "Backend pools"**: Lo configuraremos después
5. **Pestaña "Inbound rules"**: Lo configuraremos después
6. **Revisar y crear** → **Crear**

### Paso 6.2: Configurar el Backend Pool

1. Ve a `LB-HospitalApp` → **Backend pools** → **Agregar**
2. Configurar:
   - **Name**: `backend-api-gateways`
   - **Virtual network**: `VNET-HospitalApp`
   - **Associated to**: **Network interface** (NIC)
3. En **Virtual machines**, marca:
   - ✅ `vm-api-gateway-1`
   - ✅ `vm-api-gateway-2`
4. Haz clic en **"Add"**

### Paso 6.3: Crear el Health Probe

1. Ve a `LB-HospitalApp` → **Health probes** → **Agregar**
2. Configurar:

| Campo | Valor |
|-------|-------|
| **Name** | `HTTP-HealthProbe-API` |
| **Protocol** | `HTTP` |
| **Port** | `3000` |
| **Path** | `/health` |
| **Interval (seconds)** | `5` |
| **Unhealthy threshold** | `2` |

3. Haz clic en **"Save"**

### Paso 6.4: Crear la Regla de Balanceo

1. Ve a `LB-HospitalApp` → **Load balancing rules** → **Agregar**
2. Configurar:

| Campo | Valor |
|-------|-------|
| **Name** | `HTTP-Rule-API-Gateway` |
| **IP version** | `IPv4` |
| **Frontend IP address** | `lb-hospitalapp-ip` |
| **Backend pool** | `backend-api-gateways` |
| **Health probe** | `HTTP-HealthProbe-API` |
| **Session persistence** | `None` |
| **Idle timeout (minutes)** | `4` |
| **Floating IP** | `Disabled` |
| **Protocol** | `TCP` |
| **Port** | `3000` |
| **Backend port** | `3000` |

3. Haz clic en **"Save"**

### Paso 6.5: Obtener IP del Load Balancer

1. Ve a `LB-HospitalApp` → **Frontend IP configuration**
2. Copia la **IP pública** del Load Balancer
3. **¡Guarda esta IP!** Ejemplo: `20.85.123.45`

---

## 🎨 FASE 7: DESPLEGAR FRONTEND

### Paso 7.1: Preparar el Frontend Localmente

En tu computadora local:

```powershell
# Navegar a la carpeta del frontend
cd hospital-app/frontend/vite-project

# Instalar dependencias
npm install

# Crear archivo .env.production
```

Crea un archivo `.env.production` en `hospital-app/frontend/vite-project/`:

```env
VITE_API_URL=http://[IP_LOAD_BALANCER]:3000/api
```

**Reemplaza `[IP_LOAD_BALANCER]` con la IP pública del Load Balancer.**

```powershell
# Build del frontend
npm run build
```

Esto creará una carpeta `dist/` con los archivos estáticos.

### Paso 7.2: Crear Static Web App en Azure

1. En Azure Portal, busca: **"Static Web Apps"**
2. Haz clic en **"+ Create"**
3. **Pestaña "Basics"**:
   - **Subscription**: Tu suscripción
   - **Resource Group**: `RG-HospitalApp`
   - **Name**: `hospital-frontend-[TU_NOMBRE]` (debe ser único)
   - **Plan type**: **"Free"**
   - **Region**: `East US 2`
   - **Source**: **"Other"** (subiremos manualmente)

4. **Revisar y crear** → **Crear**

### Paso 7.3: Subir Frontend a Static Web App

1. Ve a tu Static Web App en Azure Portal
2. En el menú izquierdo, busca **"Overview"**
3. Busca la sección **"Deployment token"** o **"Manage deployment token"**
4. Copia el token

**Opción A: Usar Azure CLI (si lo tienes instalado):**

```powershell
# Instalar Azure Static Web Apps CLI
npm install -g @azure/static-web-apps-cli

# Deploy
swa deploy ./dist --deployment-token [TU_TOKEN] --env production
```

**Opción B: Usar GitHub (Recomendado):**

1. Sube tu código a GitHub (si no lo has hecho)
2. En Azure Portal → Static Web App → **"Deployment Center"**
3. Conecta con GitHub y selecciona tu repositorio
4. Configura:
   - **Build Presets**: `Custom`
   - **App location**: `/`
   - **Output location**: `dist`
5. Azure hará el deploy automáticamente

### Paso 7.4: Obtener URL del Frontend

1. Ve a tu Static Web App
2. En **"Overview"**, copia la **"URL"**
3. Ejemplo: `https://hospital-frontend-xxxxx.azurestaticapps.net`

✅ **¡Frontend desplegado!**

---

## ✅ FASE 8: VERIFICACIÓN Y PRUEBAS

### Paso 8.1: Verificar que Todos los Servicios Están Corriendo

**En vm-api-gateway-1 y vm-api-gateway-2:**

```bash
ssh -i vm-api-gateway-1-key.pem azureuser@[IP_GATEWAY_1]
pm2 list
curl http://localhost:3000/health
```

**En vm-services-a (sin IP pública):**

Primero conéctate a `vm-api-gateway-1`, luego desde ahí:

```bash
# Desde vm-api-gateway-1
ssh azureuser@[IP_PRIVADA_SERVICES_A]
# O si configuraste la clave SSH:
ssh -i /path/to/vm-services-a-key.pem azureuser@[IP_PRIVADA_SERVICES_A]
```
pm2 list
curl http://localhost:3001/health  # Auth Service
curl http://localhost:3002/health  # Admin Service
curl http://localhost:3003/health  # Consultas Service
```

**En vm-services-b (sin IP pública):**

Igual que `vm-services-a`, desde `vm-api-gateway-1`:

```bash
# Desde vm-api-gateway-1
ssh azureuser@[IP_PRIVADA_SERVICES_B]
```
pm2 list
curl http://localhost:3004/health  # Users Service
curl http://localhost:3005/health  # Reports Service
```

### Paso 8.2: Probar Load Balancer

Desde tu computadora local:

```powershell
# Probar Load Balancer
curl http://[IP_LOAD_BALANCER]:3000/health

# Probar API Gateway a través del Load Balancer
curl http://[IP_LOAD_BALANCER]:3000/api/test-services
```

### Paso 8.3: Prueba de Tolerancia a Fallos

1. En Azure Portal, ve a `vm-api-gateway-1`
2. Haz clic en **"Stop"** (Detener)
3. Espera 1-2 minutos
4. Prueba nuevamente: `curl http://[IP_LOAD_BALANCER]:3000/health`
5. Debería seguir funcionando (el Load Balancer redirige a `vm-api-gateway-2`)
6. Vuelve a iniciar `vm-api-gateway-1`

### Paso 8.4: Probar el Frontend

1. Abre tu navegador
2. Ve a la URL de tu Static Web App
3. Intenta hacer login
4. Navega por las diferentes secciones
5. Verifica que los datos se cargan correctamente

### Paso 8.5: Verificar Conectividad a Bases de Datos

Desde `vm-services-a`:

```bash
# Probar conexión a MySQL
mysql -h [IP_DATABASES_PRIVADA] -u admin_central -p hospital_central
# Contraseña: SuperPasswordCentral123!
# Si conecta, escribe: EXIT;
```

---

## 💰 OPTIMIZACIÓN DE COSTOS

### 1. Apagar VMs cuando no las uses

```powershell
# En Azure Portal, ve a cada VM y haz clic en "Stop"
# O usar Azure CLI:
az vm deallocate --resource-group RG-HospitalApp --name vm-api-gateway-1
```

**⚠️ Nota**: Las VMs consumen crédito incluso apagadas (solo el disco). Para ahorrar completamente, usa **"Deallocate"**, pero esto eliminará las IPs públicas.

### 2. Configurar Alertas de Presupuesto

1. Azure Portal → **Cost Management + Billing** → **Budgets**
2. **"+ Add"** → Configurar:
   - **Name**: `hospital-budget-alert`
   - **Budget amount**: `80` USD
   - **Period**: `Monthly`
3. Agregar alertas: 50%, 80%, 100%
4. **Create**

### 3. Monitorear Costos

1. Azure Portal → **Cost Management + Billing** → **Cost analysis**
2. Filtrar por Resource Group: `RG-HospitalApp`
3. Ver cuánto has gastado

---

## 🚨 SOLUCIÓN DE PROBLEMAS

### Problema 1: No puedo conectar por SSH

**Solución:**
1. Verifica que la IP pública es correcta
2. Verifica que la regla de firewall permite SSH (puerto 22)
3. Si usas SSH key, verifica permisos del archivo `.pem`

### Problema 2: Los microservicios no se conectan a la base de datos

**Solución:**
1. Verifica que MySQL está corriendo: `sudo systemctl status mysql`
2. Verifica que el puerto 3306 está abierto en Azure (Networking)
3. Verifica las variables de entorno (`env.local`) tienen las IPs correctas
4. Prueba conectarte manualmente:
   ```bash
   mysql -h [IP_DATABASES] -u admin_central -p hospital_central
   ```

### Problema 3: El Load Balancer no balancea correctamente

**Solución:**
1. Verifica que el Health Probe está configurado correctamente
2. Verifica que ambas VMs de API Gateway están en el Backend Pool
3. Verifica que el Health Probe responde: `curl http://[IP_GATEWAY_1]:3000/health`

### Problema 4: El frontend no carga datos

**Solución:**
1. Abre la consola del navegador (F12) y busca errores
2. Verifica que la URL del API Gateway es correcta en `.env.production`
3. Verifica que CORS está configurado correctamente en el API Gateway
4. Verifica que el Load Balancer es accesible desde Internet

### Problema 5: Error "Quota exceeded" al crear VMs

**Solución:**
1. El plan estudiantil permite 4 VMs (pero puedes tener más si usas tamaños pequeños)
2. Si ya tienes 4, elimina alguna que no uses
3. O usa tamaños más pequeños (Standard_B1s en lugar de B2s)

---

## 📝 CHECKLIST FINAL

Marca cada paso cuando lo completes:

- [ ] Resource Group creado (`RG-HospitalApp`)
- [ ] Virtual Network creada con 2 subredes
- [ ] VM para bases de datos creada y MySQL instalado
- [ ] 3 bases de datos MySQL creadas y configuradas
- [ ] Scripts SQL ejecutados
- [ ] 2 VMs para API Gateway creadas y configuradas
- [ ] VM para microservicios grupo A creada y configurada
- [ ] VM para microservicios grupo B creada y configurada
- [ ] Docker y Node.js instalados en todas las VMs
- [ ] Microservicios ejecutándose con PM2
- [ ] Puertos abiertos en Azure Firewall
- [ ] Load Balancer creado y configurado
- [ ] Backend Pool configurado con las 2 VMs de API Gateway
- [ ] Health Probe funcionando
- [ ] Regla de balanceo creada
- [ ] Frontend desplegado en Static Web Apps
- [ ] Variables de entorno configuradas correctamente
- [ ] Pruebas de conectividad realizadas
- [ ] Prueba de tolerancia a fallos realizada
- [ ] Alertas de presupuesto configuradas

---

## 🎉 ¡FELICITACIONES!

Has desplegado exitosamente tu sistema de gestión hospitalaria con microservicios en Azure, siguiendo el mismo patrón que usaste para WordPress distribuido.

**Tu aplicación ahora está:**
- ✅ Accesible desde cualquier lugar
- ✅ Con balanceador de carga para alta disponibilidad
- ✅ Con bases de datos distribuidas
- ✅ Con microservicios escalables
- ✅ Frontend desplegado en Azure Static Web Apps

**¡Éxito con tu proyecto! 🚀**

---

**Última actualización**: Enero 2025  
**Versión**: 1.0  
**Basado en**: Práctica de WordPress distribuido con Load Balancer

