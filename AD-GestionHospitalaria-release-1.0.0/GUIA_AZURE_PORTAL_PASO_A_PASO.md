# 🚀 GUÍA COMPLETA DE DESPLIEGUE EN AZURE - SIN CLI
## Sistema de Gestión Hospitalaria - Plan Estudiantil $100

> **¡Bienvenido!** Esta guía está diseñada para estudiantes que **nunca han usado Azure** y prefieren usar la interfaz web (Azure Portal) en lugar de comandos de terminal.

---

## 📚 TABLA DE CONTENIDOS

1. [Preparación y Requisitos](#preparación-y-requisitos)
2. [Estrategia de Despliegue](#estrategia-de-despliegue)
3. [FASE 1: Crear Cuenta y Resource Group](#fase-1-crear-cuenta-y-resource-group)
4. [FASE 2: Desplegar Bases de Datos](#fase-2-desplegar-bases-de-datos)
5. [FASE 3: Desplegar Microservicios](#fase-3-desplegar-microservicios)
6. [FASE 4: Desplegar Frontend](#fase-4-desplegar-frontend)
7. [FASE 5: Configurar Conectividad](#fase-5-configurar-conectividad)
8. [FASE 6: Verificación y Pruebas](#fase-6-verificación-y-pruebas)
9. [Monitoreo de Costos](#monitoreo-de-costos)
10. [Solución de Problemas](#solución-de-problemas)

---

## 🎯 PREPARACIÓN Y REQUISITOS

### Lo que necesitas:

✅ **Cuenta de Azure con Plan Estudiantil** ($100 crédito gratis)  
✅ **Git instalado** en tu computadora (https://git-scm.com/downloads)  
✅ **Docker Desktop instalado** (opcional, solo para desarrollo local)  
✅ **GitHub** (o GitHub Desktop) para subir tu código  
✅ **Conexión a Internet** estable  
✅ **2-3 horas** para completar el despliegue  
✅ **Cliente SSH** (PuTTY para Windows, Terminal para Mac/Linux)  

### Si no tienes cuenta de Azure:

1. Ve a: https://azure.microsoft.com/es-es/free/students/
2. Haz clic en **"Activar ahora"**
3. Inicia sesión con tu cuenta de estudiante (.edu)
4. Verifica tu identidad como estudiante
5. Recibirás $100 de crédito gratis válido por 12 meses

---

## 💡 ESTRATEGIA DE DESPLIEGUE

### Arquitectura Simplificada para $100:

```
┌─────────────────────────────────────┐
│  Azure Static Web Apps (GRATIS)    │
│  Frontend React                     │
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  VM 1: API Gateway (Standard_B1s)  │
│  Costo: ~$8-10/mes                  │
└─────────────────────────────────────┘
              │
     ┌────────┴────────┐
     ▼                 ▼
┌─────────┐     ┌─────────┐
│  VM 2:  │     │  VM 3:  │
│Microsvc │     │MySQL x3 │
│Grupo A  │     │Standard │
│~$8-10   │     │_B2s     │
└─────────┘     │~$15-18  │
                └─────────┘
```

**Distribución de Servicios:**
- **VM 1**: API Gateway
- **VM 2**: Auth Service + Admin Service + Consultas Service + Users Service + Reports Service
- **VM 3**: 3 Bases de datos MySQL (Central, Guayaquil, Cuenca)

**Costo Total Estimado:** ~$32-38/mes  
**Duración con $100:** ~2.5-3 meses

---

## 📍 FASE 1: CREAR CUENTA Y RESOURCE GROUP

### Paso 1.1: Iniciar sesión en Azure Portal

1. Abre tu navegador y ve a: **https://portal.azure.com**
2. Inicia sesión con tu cuenta de estudiante
3. Si es tu primera vez, acepta los términos de servicio

### Paso 1.2: Crear un Resource Group

1. En la página principal de Azure Portal, busca en la barra superior: **"Resource groups"**
2. Haz clic en **"Resource groups"** en los resultados
3. Haz clic en el botón azul **"+ Create"** (Crear) en la parte superior izquierda
4. Completa el formulario:
   - **Subscription (Suscripción)**: Selecciona tu suscripción con crédito estudiantil
   - **Resource group name (Nombre del grupo de recursos)**: `hospital-rg`
   - **Region (Región)**: Selecciona **"East US"** o **"West US"** (las más baratas)
5. Haz clic en **"Review + create"** (Revisar y crear)
6. Haz clic en **"Create"** (Crear)
7. Espera unos segundos hasta que aparezca el mensaje de éxito

✅ **¡Listo!** Ya tienes tu Resource Group creado.

---

## 🗄️ FASE 2: DESPLEGAR BASES DE DATOS

Vamos a crear una VM para alojar las 3 bases de datos MySQL.

### Paso 2.1: Crear la VM para Bases de Datos

1. En Azure Portal, busca: **"Virtual machines"**
2. Haz clic en **"+ Create"** → **"Azure virtual machine"**
3. **Pestaña "Basics" (Básicos)**:
   - **Subscription**: Tu suscripción
   - **Resource group**: Selecciona `hospital-rg` (el que creamos)
   - **Virtual machine name**: `vm-databases`
   - **Region**: La misma que elegiste para el Resource Group
   - **Image**: Selecciona **"Ubuntu Server 22.04 LTS"**
   - **Size**: Haz clic en **"See all sizes"** y busca **"Standard_B2s"** (2 vCPU, 4 GB RAM)
     - *Consejo: Si no encuentras Standard_B2s, usa Standard_B1ms (más pequeño pero funcionará)*
   - **Authentication type**: **"SSH public key"** (recomendado) o **"Password"**
   - Si elegiste SSH: Haz clic en **"Create new key pair"** y descarga la clave (guárdala en un lugar seguro)
   - Si elegiste Password: Crea una contraseña segura y **GUÁRDALA** (la necesitarás)
   - **Username**: `azureuser`
   - **SSH public key source**: Si elegiste SSH, selecciona "Generate new key pair" o usa una existente

4. **Pestaña "Networking" (Redes)**:
   - **Virtual network**: Se creará automáticamente (por ejemplo: `vm-databases-vnet`)
   - **Subnet**: Se creará automáticamente
   - **Public IP**: Debe estar **"Create new"** (seleccionado por defecto)
   - **NIC network security group**: **"Basic"**
   - **Public inbound ports**: Selecciona **"Allow selected ports"** y marca:
     - ✅ **SSH (22)**
     - ✅ **HTTP (80)** (para pruebas)
   - **Load balancing**: **"No"**

5. **Pestaña "Management" (Administración)**:
   - Deja todo por defecto

6. **Pestaña "Advanced" (Avanzado)**:
   - Deja todo por defecto

7. **Pestaña "Tags"**:
   - Puedes dejarlo vacío o agregar: `Project: HospitalApp`

8. **Revisar y crear**:
   - Haz clic en **"Review + create"** (Revisar y crear)
   - Espera a que valide (aparecerá un check verde)
   - Haz clic en **"Create"** (Crear)

9. **Descarga de clave SSH (si elegiste SSH)**:
   - Si elegiste crear nueva clave SSH, descarga el archivo `.pem` y guárdalo de forma segura
   - Ejemplo: `vm-databases_key.pem`

10. Espera 3-5 minutos mientras se crea la VM. Verás el mensaje **"Your deployment is complete"**

### Paso 2.2: Obtener la IP Pública de la VM

1. En Azure Portal, ve a **"Virtual machines"**
2. Haz clic en `vm-databases`
3. En la página de la VM, verás una sección **"Essentials"** (Información esencial)
4. Copia la **"Public IP address"** (Dirección IP pública)
   - Ejemplo: `20.123.45.67`
   - **¡Guarda esta IP!** La necesitarás más adelante

### Paso 2.3: Conectar a la VM e Instalar MySQL

#### Si usas Windows:

1. **Instala PuTTY o usa PowerShell**:
   - Abre **PowerShell** como administrador
   - O descarga PuTTY desde: https://www.putty.org/

2. **Conectar con SSH (si elegiste SSH)**:
   
   **Con PowerShell:**
   ```powershell
   # Cambiar permisos del archivo .pem (solo la primera vez)
   icacls vm-databases_key.pem /inheritance:r
   icacls vm-databases_key.pem /grant:r "$($env:USERNAME):(R)"
   
   # Conectar
   ssh -i vm-databases_key.pem azureuser@[TU_IP_PUBLICA]
   ```
   
   **Con PuTTY:**
   - Abre PuTTY
   - En "Host Name": `azureuser@[TU_IP_PUBLICA]`
   - En "Connection > SSH > Auth > Credentials":
     - Haz clic en "Browse" y selecciona tu archivo `.ppk` (necesitas convertir .pem a .ppk con PuTTYgen)
   - Haz clic en "Open"

3. **Si elegiste Password**, simplemente usa:
   ```powershell
   ssh azureuser@[TU_IP_PUBLICA]
   ```
   Ingresa tu contraseña cuando te la pida.

#### Si usas Mac/Linux:

```bash
# Si usaste SSH key
chmod 400 vm-databases_key.pem
ssh -i vm-databases_key.pem azureuser@[TU_IP_PUBLICA]

# Si usaste password
ssh azureuser@[TU_IP_PUBLICA]
```

### Paso 2.4: Instalar MySQL en la VM

Una vez conectado a la VM (verás un prompt como `azureuser@vm-databases:~$`), ejecuta estos comandos uno por uno:

```bash
# Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# Instalar MySQL Server
sudo apt install mysql-server -y

# Iniciar MySQL
sudo systemctl start mysql
sudo systemctl enable mysql

# Verificar que MySQL está corriendo
sudo systemctl status mysql
```

### Paso 2.5: Configurar MySQL para Escuchar en Todas las Interfaces

```bash
# Editar configuración de MySQL
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

1. Busca la línea que dice: `bind-address = 127.0.0.1`
2. Cámbiala por: `bind-address = 0.0.0.0`
3. Presiona `Ctrl + O` para guardar
4. Presiona `Enter` para confirmar
5. Presiona `Ctrl + X` para salir

```bash
# Reiniciar MySQL
sudo systemctl restart mysql
```

### Paso 2.6: Configurar MySQL - Crear Bases de Datos y Usuarios

```bash
# Acceder a MySQL
sudo mysql
```

Ahora estás dentro de MySQL (verás `mysql>`). Ejecuta estos comandos SQL:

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

### Paso 2.7: Abrir Puerto MySQL en Azure (Firewall)

1. En Azure Portal, ve a tu VM `vm-databases`
2. En el menú izquierdo, busca **"Networking"** (Redes)
3. Haz clic en **"Add inbound port rule"** (Agregar regla de puerto de entrada)
4. Completa:
   - **Source**: `Any`
   - **Source port ranges**: `*`
   - **Destination**: `Any`
   - **Destination port ranges**: `3306`
   - **Protocol**: `TCP`
   - **Action**: `Allow`
   - **Priority**: `1000`
   - **Name**: `AllowMySQL`
5. Haz clic en **"Add"**

### Paso 2.8: Subir Scripts SQL a la VM

Necesitas subir los scripts SQL del proyecto a la VM. Opción más fácil: usar `scp` o GitHub.

**Opción A: Con GitHub (Recomendado)**

```bash
# En la VM, instalar Git
sudo apt install git -y

# Clonar tu repositorio (reemplaza con tu URL de GitHub)
git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git

# O si es privado, necesitarás autenticarte
cd AD-GestionHospitalaria-release-1.0.0/hospital-app/microservices/sql
```

**Opción B: Con SCP desde tu computadora local**

En tu PowerShell o Terminal local (NO en la VM):

```powershell
# Si usas SSH key
scp -i vm-databases_key.pem -r hospital-app/microservices/sql azureuser@[TU_IP_PUBLICA]:~/sql

# Si usas password
scp -r hospital-app/microservices/sql azureuser@[TU_IP_PUBLICA]:~/sql
```

### Paso 2.9: Ejecutar Scripts SQL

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

✅ **¡Bases de datos configuradas!** Ya puedes desconectar de la VM (escribe `exit`).

---

## 🖥️ FASE 3: DESPLEGAR MICROSERVICIOS

Vamos a crear 2 VMs para los microservicios: una para el API Gateway y otra para el resto de servicios.

### Paso 3.1: Crear VM para API Gateway

Sigue los mismos pasos que en **Fase 2.1**, pero con estos cambios:

1. **Virtual machine name**: `vm-api-gateway`
2. **Size**: Selecciona **"Standard_B1s"** (1 vCPU, 1 GB RAM)
3. **Same Resource Group**: `hospital-rg`
4. **Virtual network**: Selecciona la misma red que creaste antes (o deja que se cree una nueva)

Cuando termine, anota la **IP pública** de `vm-api-gateway`.

### Paso 3.2: Crear VM para Microservicios

Crea otra VM:

1. **Virtual machine name**: `vm-microservices`
2. **Size**: Selecciona **"Standard_B1s"**
3. **Same Resource Group**: `hospital-rg`
4. **Same Virtual Network**: Selecciona la misma red que las otras VMs

Anota la **IP pública** de `vm-microservices`.

### Paso 3.3: Instalar Docker en vm-api-gateway

1. Conecta por SSH a `vm-api-gateway` (igual que en Paso 2.3):

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Agregar tu usuario al grupo docker
sudo usermod -aG docker azureuser

# Instalar Docker Compose
sudo apt install docker-compose -y

# Reiniciar para aplicar cambios (o cerrar sesión y volver a entrar)
sudo reboot
```

### Paso 3.4: Instalar Docker en vm-microservices

Repite los mismos pasos del **Paso 3.3** pero en `vm-microservices`.

### Paso 3.5: Subir Código del Proyecto a las VMs

**Para vm-api-gateway:**

```bash
# Conectar por SSH a vm-api-gateway
ssh -i vm-api-gateway_key.pem azureuser@[IP_VM_API_GATEWAY]

# Instalar Git
sudo apt install git -y

# Crear directorio
mkdir -p /opt/hospital-app
cd /opt/hospital-app

# Clonar repositorio (reemplaza con tu URL)
git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git .

# O si prefieres subir solo el microservicio:
mkdir -p /opt/hospital-app/microservices/api-gateway
cd /opt/hospital-app/microservices/api-gateway
```

**Para vm-microservices:**

```bash
# Conectar por SSH
ssh -i vm-microservices_key.pem azureuser@[IP_VM_MICROSERVICIOS]

# Mismo proceso
sudo apt install git -y
mkdir -p /opt/hospital-app
cd /opt/hospital-app
git clone https://github.com/TU_USUARIO/AD-GestionHospitalaria.git .
```

### Paso 3.6: Configurar Variables de Entorno

**En vm-api-gateway:**

```bash
cd /opt/hospital-app/microservices/api-gateway
nano env.local
```

Edita el archivo con estas variables (reemplaza `[IP_VM_MICROSERVICIOS]` y `[IP_VM_DATABASES]` con las IPs reales):

```env
PORT=3000
NODE_ENV=production
FRONTEND_URL=http://localhost:5173
JWT_SECRET=SuperJWTSecret123!

# Usar IPs públicas de las VMs (reemplaza con tus IPs)
AUTH_SERVICE_URL=http://[IP_VM_MICROSERVICIOS]:3001
ADMIN_SERVICE_URL=http://[IP_VM_MICROSERVICIOS]:3002
CONSULTAS_SERVICE_URL=http://[IP_VM_MICROSERVICIOS]:3003
USERS_SERVICE_URL=http://[IP_VM_MICROSERVICIOS]:3004
REPORTS_SERVICE_URL=http://[IP_VM_MICROSERVICIOS]:3005
```

Guarda con `Ctrl+O`, `Enter`, `Ctrl+X`.

**En vm-microservices:**

Necesitas crear/editar archivos `env.local` para cada servicio. Usa estas plantillas:

**auth-service/env.local:**
```env
PORT=3001
NODE_ENV=production
JWT_SECRET=SuperJWTSecret123!
DB_HOST=[IP_VM_DATABASES]
DB_USER=admin_central
DB_PASSWORD=SuperPasswordCentral123!
DB_PORT=3306
DB_NAME=hospital_central
```

**admin-service/env.local:**
```env
PORT=3002
NODE_ENV=production
JWT_SECRET=SuperJWTSecret123!
DB_HOST=[IP_VM_DATABASES]
DB_USER=admin_central
DB_PASSWORD=SuperPasswordCentral123!
DB_PORT=3306
DB_NAME=hospital_central
DB_GUAYAQUIL_HOST=[IP_VM_DATABASES]
DB_GUAYAQUIL_USER=admin_guayaquil
DB_GUAYAQUIL_PASSWORD=SuperPasswordGye123!
DB_GUAYAQUIL_PORT=3306
DB_GUAYAQUIL_NAME=hospital_guayaquil
DB_CUENCA_HOST=[IP_VM_DATABASES]
DB_CUENCA_USER=admin_cuenca
DB_CUENCA_PASSWORD=SuperPasswordCuenca123!
DB_CUENCA_PORT=3306
DB_CUENCA_NAME=hospital_cuenca
```

Repite para `consultas-service`, `users-service`, y `reports-service` con la misma estructura.

### Paso 3.7: Instalar Node.js en las VMs

**En ambas VMs (vm-api-gateway y vm-microservices):**

```bash
# Instalar Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalación
node --version
npm --version
```

### Paso 3.8: Instalar Dependencias y Ejecutar Servicios

**En vm-api-gateway:**

```bash
cd /opt/hospital-app/microservices/api-gateway
npm install
npm start
```

**En vm-microservices:**

Necesitas ejecutar los 5 servicios. La forma más fácil es usar `pm2` o ejecutar cada uno en una terminal separada con `screen` o `tmux`.

**Opción A: Usando PM2 (Recomendado)**

```bash
# Instalar PM2
sudo npm install -g pm2

# Ejecutar cada servicio
cd /opt/hospital-app/microservices/auth-service
npm install
pm2 start index.js --name auth-service

cd ../admin-service
npm install
pm2 start index.js --name admin-service

cd ../consultas-service
npm install
pm2 start index.js --name consultas-service

cd ../users-service
npm install
pm2 start index.js --name users-service

cd ../reports-service
npm install
pm2 start index.js --name reports-service

# Guardar configuración de PM2
pm2 save
pm2 startup
```

**Opción B: Usando screen (más simple pero menos robusto)**

```bash
# Instalar screen
sudo apt install screen -y

# Para cada servicio, crear una pantalla y ejecutar
screen -S auth-service
cd /opt/hospital-app/microservices/auth-service
npm install
npm start
# Presiona Ctrl+A luego D para desconectar

# Repite para cada servicio
```

### Paso 3.9: Abrir Puertos en Azure (Firewall)

Para cada VM, necesitas abrir los puertos correspondientes:

**Para vm-api-gateway:**
1. Ve a Azure Portal → `vm-api-gateway` → **Networking**
2. Agrega regla de entrada:
   - **Port**: `3000`
   - **Protocol**: `TCP`
   - **Action**: `Allow`
   - **Name**: `AllowAPIGateway`

**Para vm-microservices:**
1. Ve a Azure Portal → `vm-microservices` → **Networking**
2. Agrega reglas de entrada para:
   - Puerto `3001` (Auth Service)
   - Puerto `3002` (Admin Service)
   - Puerto `3003` (Consultas Service)
   - Puerto `3004` (Users Service)
   - Puerto `3005` (Reports Service)

✅ **¡Microservicios desplegados!**

---

## 🎨 FASE 4: DESPLEGAR FRONTEND

Vamos a usar **Azure Static Web Apps** (GRATIS) para el frontend.

### Paso 4.1: Preparar el Frontend Localmente

En tu computadora local:

```powershell
# Navegar a la carpeta del frontend
cd hospital-app/frontend/vite-project

# Instalar dependencias
npm install

# Crear archivo .env.production
# Crea un archivo .env.production con:
```

Crea un archivo `.env.production` en `hospital-app/frontend/vite-project/`:

```env
VITE_API_URL=http://[IP_VM_API_GATEWAY]:3000/api
VITE_AUTH_URL=http://[IP_VM_API_GATEWAY]:3000/api/auth
VITE_CONSULTAS_URL=http://[IP_VM_API_GATEWAY]:3000/api/consultas
VITE_REPORTS_URL=http://[IP_VM_API_GATEWAY]:3000/api/reports
VITE_USERS_URL=http://[IP_VM_API_GATEWAY]:3000/api/users
```

**Reemplaza `[IP_VM_API_GATEWAY]` con la IP real de tu VM API Gateway.**

```powershell
# Build del frontend
npm run build
```

Esto creará una carpeta `dist/` con los archivos estáticos.

### Paso 4.2: Subir Frontend a GitHub

1. Crea un repositorio en GitHub (si no lo tienes)
2. Sube el código del frontend:

```powershell
# En la carpeta del frontend
git init
git add .
git commit -m "Frontend para Azure"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/hospital-frontend.git
git push -u origin main
```

### Paso 4.3: Crear Static Web App en Azure

1. En Azure Portal, busca: **"Static Web Apps"**
2. Haz clic en **"+ Create"**
3. Completa el formulario:

   **Basics (Básicos)**:
   - **Subscription**: Tu suscripción
   - **Resource Group**: `hospital-rg`
   - **Name**: `hospital-frontend-[TU_NOMBRE]` (debe ser único)
   - **Plan type**: **"Free"** (Gratis)
   - **Region**: Misma región que usaste antes
   - **Source**: **"GitHub"**
   - **Sign in with GitHub**: Haz clic y autoriza Azure
   - **Organization**: Tu organización de GitHub
   - **Repository**: El repositorio que creaste
   - **Branch**: `main`
   - **Build Presets**: **"Custom"**

   **Build Details (Detalles de Build)**:
   - **App location**: `/` (raíz)
   - **Api location**: `_` (dejar vacío, no tenemos API en el frontend)
   - **Output location**: `dist` (carpeta donde está el build)

4. Haz clic en **"Review + create"** luego **"Create"**
5. Espera 2-3 minutos mientras se crea y hace el primer deploy

### Paso 4.4: Configurar Variables de Entorno en Static Web App

1. Ve a tu Static Web App en Azure Portal
2. En el menú izquierdo, busca **"Configuration"** (Configuración)
3. Haz clic en **"Application settings"** (Configuración de la aplicación)
4. Haz clic en **"+ Add"** y agrega:
   - **Name**: `VITE_API_URL`
   - **Value**: `http://[IP_VM_API_GATEWAY]:3000/api`
5. Repite para las otras variables de entorno
6. Haz clic en **"Save"**

**⚠️ IMPORTANTE:** Las variables de entorno que empiezan con `VITE_` deben estar en el build. Si ya hiciste el build, necesitas hacerlo de nuevo con las variables correctas.

### Paso 4.5: Obtener la URL del Frontend

1. En Azure Portal, ve a tu Static Web App
2. Busca la sección **"Essentials"** o **"Overview"**
3. Copia la **"URL"** (algo como: `https://hospital-frontend-xxxxx.azurestaticapps.net`)
4. **¡Esta es la URL de tu aplicación!**

✅ **¡Frontend desplegado!**

---

## 🔗 FASE 5: CONFIGURAR CONECTIVIDAD

### Paso 5.1: Actualizar Frontend con la URL del API Gateway

1. Ve a tu repositorio de GitHub del frontend
2. Edita el archivo `.env.production` (o crea uno nuevo)
3. Actualiza con la IP real de tu API Gateway
4. Haz commit y push
5. Azure Static Web Apps se actualizará automáticamente (puede tomar 1-2 minutos)

### Paso 5.2: Configurar CORS en API Gateway

En `vm-api-gateway`, edita el código del API Gateway para permitir el dominio de Static Web Apps:

```bash
ssh -i vm-api-gateway_key.pem azureuser@[IP_VM_API_GATEWAY]
cd /opt/hospital-app/microservices/api-gateway
nano index.js
```

Busca la configuración de CORS y actualízala:

```javascript
app.use(cors({
  origin: [
    'http://localhost:5173',
    'https://hospital-frontend-xxxxx.azurestaticapps.net' // Tu URL de Static Web App
  ],
  credentials: true
}));
```

Reinicia el servicio:
```bash
# Si usas PM2
pm2 restart api-gateway

# Si ejecutas directamente
# Detén el proceso (Ctrl+C) y vuelve a ejecutar npm start
```

### Paso 5.3: Verificar Conectividad

1. Abre tu navegador
2. Ve a la URL de tu Static Web App
3. Deberías ver la aplicación
4. Intenta hacer login (si tienes usuarios creados)

---

## ✅ FASE 6: VERIFICACIÓN Y PRUEBAS

### Paso 6.1: Verificar que Todos los Servicios Están Corriendo

**En vm-api-gateway:**
```bash
curl http://localhost:3000/health
```

**En vm-microservices:**
```bash
curl http://localhost:3001/health  # Auth Service
curl http://localhost:3002/health  # Admin Service
curl http://localhost:3003/health  # Consultas Service
curl http://localhost:3004/health  # Users Service
curl http://localhost:3005/health  # Reports Service
```

### Paso 6.2: Probar desde tu Computadora

```powershell
# Probar API Gateway
curl http://[IP_VM_API_GATEWAY]:3000/health

# Probar microservicios
curl http://[IP_VM_MICROSERVICIOS]:3001/health
```

### Paso 6.3: Probar el Frontend

1. Abre tu Static Web App en el navegador
2. Intenta hacer login
3. Navega por las diferentes secciones
4. Verifica que los datos se cargan correctamente

---

## 💰 MONITOREO DE COSTOS

### Paso 7.1: Configurar Alertas de Presupuesto

1. En Azure Portal, busca: **"Cost Management + Billing"**
2. Haz clic en **"Budgets"** (Presupuestos)
3. Haz clic en **"+ Add"** (Agregar)
4. Configura:
   - **Scope**: Selecciona tu suscripción
   - **Name**: `hospital-budget-alert`
   - **Budget amount**: `80` (USD) - te avisará antes de gastar todo
   - **Period**: `Monthly` (Mensual)
5. Agrega alertas:
   - **50%**: Te avisa al 50%
   - **80%**: Te avisa al 80%
   - **100%**: Te avisa al 100%
6. Haz clic en **"Create"**

### Paso 7.2: Ver Costos Actuales

1. Ve a **"Cost Management + Billing"** → **"Cost analysis"**
2. Aquí verás cuánto has gastado hasta ahora
3. Puedes filtrar por Resource Group para ver solo los costos de `hospital-rg`

### Paso 7.3: Optimizar Costos

**Para ahorrar dinero:**
- **Apaga las VMs cuando no las uses**:
  1. Ve a cada VM en Azure Portal
  2. Haz clic en **"Stop"** (Detener)
  3. Cuando las necesites, haz clic en **"Start"** (Iniciar)

⚠️ **Nota**: Las VMs consumen crédito incluso cuando están apagadas (solo el disco). Para ahorrar completamente, necesitas **"Deallocate"** (Desasignar), pero esto eliminará las IPs públicas.

---

## 🚨 SOLUCIÓN DE PROBLEMAS

### Problema 1: No puedo conectar por SSH

**Solución:**
1. Verifica que la IP pública es correcta
2. Verifica que la regla de firewall permite SSH (puerto 22)
3. Si usas SSH key, verifica que el archivo tiene los permisos correctos

### Problema 2: Los microservicios no se conectan a la base de datos

**Solución:**
1. Verifica que MySQL está corriendo en `vm-databases`:
   ```bash
   sudo systemctl status mysql
   ```
2. Verifica que el puerto 3306 está abierto en Azure (Networking)
3. Verifica las variables de entorno (`env.local`) tienen las IPs correctas
4. Prueba conectarte manualmente:
   ```bash
   mysql -h [IP_VM_DATABASES] -u admin_central -p hospital_central
   ```

### Problema 3: El frontend no carga datos

**Solución:**
1. Abre la consola del navegador (F12) y busca errores
2. Verifica que la URL del API Gateway es correcta en `.env.production`
3. Verifica que CORS está configurado correctamente
4. Verifica que el API Gateway está accesible desde Internet

### Problema 4: Error "Quota exceeded" al crear VMs

**Solución:**
1. Verifica cuántas VMs tienes:
   - Ve a **"Virtual machines"** en Azure Portal
2. El plan estudiantil permite 4 VMs
3. Si ya tienes 4, elimina alguna que no uses o usa tamaños más pequeños

### Problema 5: Los servicios se detienen después de desconectar SSH

**Solución:**
Usa PM2 (instalado en Paso 3.8) o ejecuta los servicios como servicios del sistema:

```bash
# Con PM2 (ya lo instalamos)
pm2 startup
pm2 save
```

---

## 📝 CHECKLIST FINAL

Marca cada paso cuando lo completes:

- [ ] Resource Group creado
- [ ] VM para bases de datos creada y MySQL instalado
- [ ] Bases de datos MySQL creadas y configuradas
- [ ] VM para API Gateway creada y configurada
- [ ] VM para microservicios creada y configurada
- [ ] Docker y Node.js instalados en las VMs
- [ ] Microservicios ejecutándose
- [ ] Puertos abiertos en Azure Firewall
- [ ] Frontend desplegado en Static Web Apps
- [ ] Variables de entorno configuradas
- [ ] Frontend puede conectarse al backend
- [ ] Alertas de presupuesto configuradas
- [ ] Pruebas realizadas exitosamente

---

## 🎓 RECURSOS ADICIONALES

- **Documentación oficial de Azure**: https://docs.microsoft.com/es-es/azure/
- **Azure para estudiantes**: https://azure.microsoft.com/es-es/free/students/
- **Precios de Azure**: https://azure.microsoft.com/es-es/pricing/
- **Azure Static Web Apps**: https://docs.microsoft.com/es-es/azure/static-web-apps/

---

## 🎉 ¡FELICITACIONES!

Has desplegado exitosamente tu sistema de gestión hospitalaria en Azure. Ahora puedes:

✅ Acceder a tu aplicación desde cualquier lugar  
✅ Compartir la URL con tus profesores y compañeros  
✅ Continuar desarrollando y desplegando actualizaciones  
✅ Aprender más sobre Azure en el proceso  

**¡Éxito con tu proyecto! 🚀**

---

**Última actualización**: Enero 2025  
**Versión**: 1.0  
**Autor**: Guía para estudiantes
