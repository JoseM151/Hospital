# 🛠️ PILA TECNOLÓGICA DEL PROYECTO
## Sistema de Gestión Hospitalaria - HospitalApp

---

## 📋 RESUMEN EJECUTIVO

El proyecto utiliza una **arquitectura de microservicios** moderna con separación completa entre frontend, backend y bases de datos. La pila tecnológica está diseñada para escalabilidad, mantenibilidad y alto rendimiento.

---

## 🏗️ ARQUITECTURA GENERAL

```
┌─────────────────────────────────────────────────────────┐
│                  FRONTEND (SPA)                        │
│           React 19 + TypeScript + Vite                 │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                 BACKEND (Microservicios)               │
│              Node.js 18 + Express 5                    │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│              BASES DE DATOS                            │
│              MySQL 8.0 (Distribuidas)                  │
└─────────────────────────────────────────────────────────┘
```

---

## 💻 FRONTEND

### Stack Principal

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **React** | 19.1.1 | Framework de UI principal |
| **TypeScript** | 5.8.3 | Tipado estático |
| **Vite** | 7.1.2 | Build tool y dev server (ultra rápido) |
| **React Router** | 7.8.2 | Enrutamiento SPA |
| **Zustand** | 5.0.8 | Gestión de estado global |

### Estilos y UI

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Tailwind CSS** | 4.1.13 | Framework CSS utility-first |
| **Lucide React** | 0.542.0 | Biblioteca de iconos |
| **Radix UI** | 1.2.3 | Componentes UI accesibles |
| **class-variance-authority** | 0.7.1 | Gestión de variantes de componentes |
| **clsx** | 2.1.1 | Utilidad para clases condicionales |
| **tailwind-merge** | 3.3.1 | Merge inteligente de clases Tailwind |

### Visualización y Reportes

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Recharts** | 3.2.1 | Gráficos y visualizaciones |
| **React Big Calendar** | 1.19.4 | Componente de calendario |
| **jsPDF** | 3.0.3 | Generación de PDFs |
| **jsPDF AutoTable** | 5.0.2 | Tablas en PDFs |
| **html2canvas** | 1.4.1 | Captura de pantalla para PDFs |

### Utilidades

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Moment.js** | 2.30.1 | Manipulación de fechas |
| **Axios** | (implícito) | Cliente HTTP para APIs |

### Desarrollo Frontend

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **@vitejs/plugin-react-swc** | 4.0.0 | Plugin React con SWC (compilador rápido) |
| **ESLint** | 9.33.0 | Linter de código |
| **TypeScript ESLint** | 8.39.1 | Reglas ESLint para TypeScript |
| **PostCSS** | 8.5.6 | Procesador CSS |
| **Autoprefixer** | 10.4.21 | Agregar prefijos CSS automáticamente |

---

## ⚙️ BACKEND - MICROSERVICIOS

### Runtime y Framework

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Node.js** | 18+ | Runtime de JavaScript |
| **Express.js** | 4.18.2 - 5.1.0 | Framework web |
| **JavaScript** | ES6+ | Lenguaje (backend sin TypeScript) |

### Microservicios Implementados

1. **API Gateway** (Puerto 3000)
2. **Auth Service** (Puerto 3001)
3. **Admin Service** (Puerto 3002)
4. **Consultas Service** (Puerto 3003)
5. **Users Service** (Puerto 3004)
6. **Reports Service** (Puerto 3005)

### Dependencias Comunes Backend

#### Seguridad y Autenticación

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| **jsonwebtoken** | 9.0.2 | Generación y verificación de JWT |
| **bcryptjs** | 2.4.3 | Encriptación de contraseñas |
| **helmet** | 7.0.0 | Headers de seguridad HTTP |
| **cors** | 2.8.5 | Cross-Origin Resource Sharing |

#### Base de Datos

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| **mysql2** | 3.6.0 - 3.15.0 | Driver MySQL para Node.js |
| **dotenv** | 16.3.1 | Variables de entorno |

#### Validación y Middleware

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| **express-validator** | 7.0.1 | Validación de datos |
| **express-rate-limit** | 6.8.1 - 7.1.5 | Rate limiting (protección DDoS) |
| **http-proxy-middleware** | 2.0.9 | Proxy para API Gateway |

#### Logging y Monitoreo

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| **winston** | 3.10.0 - 3.11.0 | Sistema de logging |

#### Desarrollo Backend

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| **nodemon** | 3.0.1 | Auto-reload en desarrollo |

---

## 🗄️ BASES DE DATOS

### Motor de Base de Datos

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **MySQL** | 8.0+ | Sistema de gestión de base de datos relacional |

### Arquitectura de Bases de Datos

- **MySQL Central** (Puerto 3307) - Quito
  - Datos administrativos centrales
  - Usuarios del sistema
  - Configuraciones globales

- **MySQL Guayaquil** (Puerto 3308) - Guayaquil
  - Datos específicos del hospital de Guayaquil
  - Consultas, pacientes, médicos del centro

- **MySQL Cuenca** (Puerto 3309) - Cuenca
  - Datos específicos del hospital de Cuenca
  - Consultas, pacientes, médicos del centro

### Características de BD

- **Charset**: UTF8MB4 (soporte completo Unicode)
- **Collation**: utf8mb4_unicode_ci
- **Arquitectura**: Distribuida por región/centro médico

---

## 🐳 CONTENEDORES Y ORQUESTACIÓN

### Tecnologías de Containerización

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Docker** | 24+ | Containerización |
| **Docker Compose** | 2.0+ (v3.8) | Orquestación de contenedores |

### Imágenes Docker Utilizadas

| Imagen | Versión | Uso |
|--------|---------|-----|
| **node:18-alpine** | latest | Backend microservicios |
| **mysql:8.0** | latest | Bases de datos |
| **nginx:alpine** | latest | Servidor web para frontend |

### Docker Compose Services

- 3 servicios MySQL (central, guayaquil, cuenca)
- 6 servicios de microservicios Node.js
- Network bridge personalizada (`hospital-network`)
- Volúmenes persistentes para datos MySQL

---

## 🚀 BUILD TOOLS Y DEVOPS

### Herramientas de Build

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| **Vite** | 7.1.2 | Build tool frontend (reemplaza Webpack) |
| **TypeScript Compiler** | 5.8.3 | Compilación TypeScript |
| **SWC** | (via plugin) | Compilador super rápido (reemplaza Babel) |

### Gestión de Paquetes

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| **npm** | (latest) | Gestor de paquetes Node.js |
| **package-lock.json** | - | Lockfile de dependencias |

---

## 🔧 SERVIDOR WEB Y PROXY

### Servidor Web Frontend

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Nginx** | alpine (latest) | Servidor web para frontend en producción |
| **Nginx Config** | Custom | Configuración personalizada para SPA |

### Proxy y Gateway

| Tecnología | Propósito |
|------------|-----------|
| **API Gateway (Express)** | Punto de entrada único |
| **http-proxy-middleware** | Enrutamiento a microservicios |
| **Nginx** (opcional) | Reverse proxy adicional |

---

## 📦 ESTRUCTURA DE PROYECTO

```
hospital-app/
├── frontend/
│   └── vite-project/          # Frontend React + Vite
│       ├── src/
│       │   ├── api/           # Servicios API
│       │   ├── components/    # Componentes React
│       │   ├── pages/         # Páginas
│       │   ├── hooks/         # Custom hooks
│       │   ├── contexts/      # React Context
│       │   ├── layouts/       # Layouts
│       │   ├── routes/        # React Router
│       │   ├── store/         # Zustand store
│       │   └── utils/         # Utilidades
│       ├── Dockerfile         # Containerización
│       └── nginx.conf         # Config Nginx
│
├── microservices/             # Backend microservicios
│   ├── api-gateway/          # API Gateway
│   ├── auth-service/         # Servicio autenticación
│   ├── admin-service/        # Servicio administración
│   ├── consultas-service/    # Servicio consultas
│   ├── users-service/        # Servicio usuarios
│   ├── reports-service/      # Servicio reportes
│   ├── sql/                  # Scripts SQL
│   └── docker-compose.yml    # Orquestación
│
└── package.json              # Config raíz
```

---

## 🔐 SEGURIDAD

### Implementaciones de Seguridad

| Tecnología/Método | Propósito |
|-------------------|-----------|
| **JWT (JSON Web Tokens)** | Autenticación stateless |
| **bcryptjs** | Hash de contraseñas |
| **Helmet.js** | Headers de seguridad HTTP |
| **CORS** | Control de acceso cross-origin |
| **Rate Limiting** | Protección contra DDoS |
| **Express Validator** | Validación y sanitización de inputs |
| **Environment Variables** | Gestión segura de secretos |

---

## 📊 VERSIONES MÍNIMAS REQUERIDAS

### Sistema

- **Node.js**: >= 14.0.0 (recomendado 18+)
- **npm**: >= 6.0.0
- **Docker**: >= 24.0
- **Docker Compose**: >= 2.0
- **MySQL**: >= 8.0

### Navegadores Soportados (Frontend)

- Chrome (últimas 2 versiones)
- Firefox (últimas 2 versiones)
- Safari (últimas 2 versiones)
- Edge (últimas 2 versiones)

---

## 🎨 PATRONES Y ARQUITECTURA

### Patrones de Diseño

- **Microservicios**: Arquitectura distribuida
- **API Gateway**: Patrón Gateway
- **Repository Pattern**: Abstracción de datos
- **Middleware Pattern**: Express middleware
- **Context API**: Estado global React
- **Container Pattern**: Docker containers

### Principios Aplicados

- **Separation of Concerns**: Frontend/Backend/BD separados
- **Single Responsibility**: Cada microservicio una responsabilidad
- **DRY (Don't Repeat Yourself)**: Reutilización de código
- **RESTful API**: APIs REST estándar
- **Responsive Design**: UI adaptable

---

## 📈 RENDIMIENTO Y OPTIMIZACIÓN

### Optimizaciones Frontend

- **Code Splitting**: Automático con Vite
- **Tree Shaking**: Eliminación de código no usado
- **Lazy Loading**: Carga diferida de componentes
- **SWC Compiler**: Compilación ultra rápida
- **Asset Optimization**: Minificación y compresión

### Optimizaciones Backend

- **Connection Pooling**: MySQL2 connection pool
- **Caching**: (potencial Redis)
- **Rate Limiting**: Protección de recursos
- **Logging Asíncrono**: Winston async transports
- **Docker Multi-stage Build**: Imágenes optimizadas

---

## 🧪 TESTING (Potencial)

### Herramientas Recomendadas

| Herramienta | Propósito |
|-------------|-----------|
| **Jest** | Testing unitario |
| **React Testing Library** | Testing componentes React |
| **Supertest** | Testing APIs Express |
| **Vitest** | Testing alternativo (compatible Vite) |

---

## 📚 DOCUMENTACIÓN

### Herramientas de Documentación

- **README.md**: Documentación principal
- **Swagger/OpenAPI**: (potencial) Documentación API
- **TypeScript Types**: Documentación implícita de tipos
- **JSDoc**: Comentarios de código

---

## 🔄 CI/CD (Potencial)

### Herramientas Recomendadas

| Herramienta | Propósito |
|-------------|-----------|
| **GitHub Actions** | CI/CD pipeline |
| **Azure DevOps** | (si usas Azure) |
| **Docker Hub / ACR** | Registry de imágenes |

---

## 📦 GESTIÓN DE DEPENDENCIAS

### Lock Files

- `package-lock.json` (npm)
- Dependencias versionadas exactamente

### Scripts NPM Principales

**Frontend:**
```json
{
  "dev": "vite",              // Servidor desarrollo
  "build": "tsc -b && vite build",  // Build producción
  "preview": "vite preview",  // Preview producción
  "lint": "eslint ."          // Linter
}
```

**Backend:**
```json
{
  "start": "node index.js",   // Producción
  "dev": "nodemon index.js"   // Desarrollo
}
```

---

## 🌐 RED Y COMUNICACIÓN

### Protocolos

- **HTTP/HTTPS**: Comunicación web
- **TCP/IP**: Conexiones MySQL
- **WebSocket**: (potencial) Tiempo real

### Puertos Utilizados

| Puerto | Servicio |
|--------|----------|
| 3000 | API Gateway |
| 3001 | Auth Service |
| 3002 | Admin Service |
| 3003 | Consultas Service |
| 3004 | Users Service |
| 3005 | Reports Service |
| 3307 | MySQL Central |
| 3308 | MySQL Guayaquil |
| 3309 | MySQL Cuenca |
| 5173 | Vite Dev Server (frontend) |

---

## 📝 LENGUAJES Y ESTÁNDARES

### Lenguajes

- **JavaScript** (ES6+): Backend
- **TypeScript**: Frontend
- **SQL**: Bases de datos
- **YAML**: Docker Compose, CI/CD
- **JSON**: Configuraciones
- **CSS**: Estilos (via Tailwind)

### Estándares

- **ES6+**: JavaScript moderno
- **ESLint**: Estándares de código
- **REST API**: Arquitectura API
- **JWT**: Autenticación
- **UTF-8**: Codificación caracteres

---

## ✅ RESUMEN DE STACK

### Frontend Stack
```
React 19 + TypeScript 5.8 + Vite 7
+ Tailwind CSS 4 + Zustand 5
+ React Router 7 + Recharts 3
```

### Backend Stack
```
Node.js 18 + Express 4/5
+ MySQL 8.0 (mysql2)
+ JWT + bcryptjs
+ Winston + Helmet
```

### DevOps Stack
```
Docker 24+ + Docker Compose 3.8
+ Nginx (producción)
+ GitHub (control versión)
```

### Database Stack
```
MySQL 8.0 (distribuida)
UTF8MB4 + Connection Pooling
```

---

**Última actualización**: 2024  
**Versión del proyecto**: 1.0.0
