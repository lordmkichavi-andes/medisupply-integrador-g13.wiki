# Pruebas End-to-End (E2E) - MediSupply

---

## 📖 Descripción General

Las pruebas End-to-End (E2E) verifican el flujo completo de la aplicación desde la perspectiva del usuario. Utilizamos **Cypress** como framework de pruebas.

### Tecnologías
- **Cypress**: 15.6.0
- **Node.js**: v20.19.5 (requerido)
- **Browser**: Electron 138 (headless)

---

## ⚙️ Configuración

### Requisitos Previos
1. **Node.js v20.19.5** (usar `nvm use 20` si tienes múltiples versiones)
2. **Dependencias instaladas**: `npm ci`
3. **Variables de entorno** configuradas en `cypress.env.json`:
   ```json
   {
     "TEST_EMAIL": "tu-email@ejemplo.com",
     "TEST_PASSWORD": "tu-contraseña"
   }
   ```

### URL Base
Las pruebas se ejecutan contra: `https://dl8uc6ciglyo6.cloudfront.net`

---

## 🚀 Ejecución de Pruebas

### Comando Principal
```bash
npm run e2e
```

Este comando ejecuta todas las pruebas en modo headless y genera:
- Videos de cada prueba en `cypress/videos/`
- Screenshots de fallos en `cypress/screenshots/`

### Otros Comandos Disponibles
```bash
# Abrir interfaz interactiva de Cypress
npm run e2e:open

# Ejecutar en modo headless
npm run e2e:headless

# Ejecutar en navegadores específicos
npm run e2e:chrome
npm run e2e:firefox
npm run e2e:edge
```

---

## 📝 Especificaciones de Pruebas

### 1. Login Page (`login.cy.ts`)
**7 pruebas** - Duración: ~22 segundos

#### Pruebas Incluidas:
1. ✅ **should display the login form**
   - Verifica que el formulario de login sea visible
   - Valida campos: correo, contraseña, botón de envío

2. ✅ **should show validation errors for empty fields**
   - Verifica que el botón esté deshabilitado cuando el formulario es inválido
   - Valida mensajes de error para campos vacíos

3. ✅ **should show error for invalid email format**
   - Valida formato de email incorrecto
   - Verifica que el botón permanezca deshabilitado

4. ✅ **should show error for invalid credentials**
   - Prueba login con credenciales inválidas
   - Verifica mensaje de error apropiado

5. ✅ **should successfully login with valid credentials**
   - Prueba login exitoso
   - Verifica redirección al dashboard

6. ✅ **should toggle password visibility**
   - Verifica funcionalidad de mostrar/ocultar contraseña

7. ✅ **should disable submit button when form is invalid**
   - Valida estado del botón según validación del formulario

---

### 2. Sales Plan Creation (`sales-plan.cy.ts`)
**4 pruebas** - Duración: ~51 segundos

#### Pruebas Incluidas:
1. ✅ **should display the sales plan form**
   - Verifica visibilidad del formulario de plan de ventas
   - Valida campos: región, trimestre, meta total

2. ✅ **should show validation errors for empty required fields**
   - Verifica validación de campos requeridos
   - Valida estado del botón de envío

3. ✅ **should select a product and set a goal quantity**
   - Prueba selección de producto
   - Establece meta de cantidad
   - Verifica creación del plan con confirmación
   - Genera screenshot del modal de confirmación

4. ✅ **should navigate back from sales plan page**
   - Verifica navegación desde la página de plan de ventas

---

### 3. Sales Report Generation (`sales-report.cy.ts`)
**2 pruebas** - Duración: ~13 segundos

#### Pruebas Incluidas:
1. ✅ **should display the sales report form**
   - Verifica visibilidad del formulario de reporte
   - Valida selectores de vendedor y período

2. ✅ **should select Pedro Ramirez from vendor list and semestral period**
   - Selecciona vendedor específico (Pedro Ramirez)
   - Selecciona período semestral
   - Genera reporte y verifica resultado

---

## 📊 Resultados

### Última Ejecución Exitosa

```
================================================================================
  (Run Finished)

       Spec                                              Tests  Passing  Failing  Pending  Skipped  
  ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ ✔  login.cy.ts                              00:22        7        7        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  sales-plan.cy.ts                         00:51        4        4        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  sales-report.cy.ts                       00:13        2        2        -        -        - │
  └────────────────────────────────────────────────────────────────────────────────────────────────┘
    ✔  All specs passed!                        01:26       13       13        -        -        -  
```

### Resumen
- **Total de Pruebas**: 13
- **Pruebas Pasando**: 13 ✅
- **Pruebas Fallando**: 0
- **Duración Total**: 1 minuto 26 segundos
- **Tasa de Éxito**: 100%

---

## 🎥 Videos y Screenshots

### Ubicación de Archivos

#### Videos
Los videos de cada prueba se guardan en:
```
cypress/videos/
├── login.cy.ts.mp4
├── sales-plan.cy.ts.mp4
└── sales-report.cy.ts.mp4
```

#### Screenshots
Los screenshots de fallos se guardan en:
```
cypress/screenshots/
└── [nombre-prueba]/
    └── [nombre-screenshot].png
```

**Nota**: Los screenshots solo se generan cuando una prueba falla. Actualmente hay un screenshot de confirmación del modal en `sales-plan.cy.ts`.

---

## 🔧 Comandos Disponibles

### Ejecución Básica
```bash
# Ejecutar todas las pruebas
npm run e2e

# Abrir interfaz interactiva
npm run e2e:open
```

### Ejecución por Navegador
```bash
# Chrome
npm run e2e:chrome

# Firefox
npm run e2e:firefox

# Edge
npm run e2e:edge
```

### Ejecución Headless
```bash
npm run e2e:headless
```

---

## 📁 Estructura de Archivos

```
cypress/
├── e2e/
│   ├── login.cy.ts              # Pruebas de login
│   ├── sales-plan.cy.ts         # Pruebas de plan de ventas
│   └── sales-report.cy.ts       # Pruebas de reportes
├── fixtures/
│   └── example.json             # Datos de prueba
├── support/
│   ├── commands.ts              # Comandos personalizados
│   └── e2e.ts                   # Configuración de soporte
├── videos/                      # Videos de ejecución
└── screenshots/                 # Screenshots de fallos
```

---

#### 📹 Videos Disponibles

1. **Login Page** (`login.cy.ts`)
   - 🎬 [Ver video en Google Drive](https://drive.google.com/file/d/1I4ukFQQZsR0-ERcDeO6p-lqBzpgnd2gX/view?usp=sharing)
   - Duración: ~22 segundos
   - 7 pruebas ejecutadas

2. **Sales Plan Creation** (`sales-plan.cy.ts`)
   - 🎬 [Ver video en Google Drive](https://drive.google.com/file/d/1aYtOU6wQTygVw1sONJ9X_hSSjYtvGSIN/view?usp=sharing)
   - Duración: ~51 segundos
   - 4 pruebas ejecutadas

3. **Sales Report Generation** (`sales-report.cy.ts`)
   - 🎬 [Ver video en Google Drive](https://drive.google.com/file/d/1BqnMicMS9hE1QrvAiDnWnl2MvvvXZY4i/view?usp=sharing)
   - Duración: ~13 segundos
   - 2 pruebas ejecutadas
