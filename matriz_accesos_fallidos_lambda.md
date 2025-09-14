# 📊 MATRIZ DE ACCESOS Y FALLIDOS 

---

## 🎯 VARIABLES DE VALIDACIÓN IMPLEMENTADAS

| **Variable** | **Valores** | **Risk Score** | **Impacto** |
|--------------|-------------|----------------|-------------|
| **Día semana** | Lunes-Viernes=0, Sáb-Dom=+0.7 | 0.0 / +0.7 | CRÍTICO |
| **Hora** | Dentro=0, Fuera=+0.7 | 0.0 / +0.7 | CRÍTICO |
| **País IP** | Autorizado=0, No autorizado=+0.4 | 0.0 / +0.4 | ALTO |
| **Tipo IP** | Privada=0, Pública=+0.1, Inválida=+0.3 | 0.0-0.3 | MEDIO |
| **Usuario 24/7** | Sí=excepción fin semana | Especial | EXCEPCIÓN |
| **Tolerancia** | High=×0.7, Medium=×1.0, Low=×1.2 | Multiplicador | AJUSTE |
| **Rol** | Admin=umbral 0.5, User=umbral 0.6 | Umbral | DECISIÓN |

---

## 🧮 FÓRMULA DE CÁLCULO

```
Risk Score = Base + Horario + Geografía + Tipo_IP
Risk Final = Risk Score × Tolerancia × Ajustes
Decisión = Risk Final vs Umbrales (Admin: 0.5/0.8, User: 0.6/0.9)
```

---

## 🟢 ACCESOS EXITOSOS (Risk Score ≤ Umbral)

| **#** | **Usuario** | **Escenario** | **Base** | **+Horario** | **+Geo** | **+IP** | **×Tol** | **Final** | **Decisión** |
|-------|-------------|---------------|----------|--------------|----------|---------|----------|-----------|--------------|
| 1 | demo.user.24x7 | Dom 14:00 US | 0.0 | +0.0¹ | +0.0 | +0.1 | ×0.7 | **0.07** | ✅ ALLOW |
| 2 | demo.user.ny | Lun 10:00 US | 0.0 | +0.0 | +0.0 | +0.1 | ×1.0 | **0.1** | ✅ ALLOW |
| 3 | demo.admin.intl | Lun 15:00 MX | 0.0 | +0.0 | +0.0 | +0.1 | ×1.2² | **0.12** | ✅ ALLOW |
| 4 | user.ny@medisupply | Mar 14:00 US | 0.0 | +0.0 | +0.0 | +0.1 | ×1.0 | **0.1** | ✅ ALLOW |
| 5 | demo.user.valid | Mié 11:00 192.168.1.1 | 0.0 | +0.0 | +0.0 | +0.0 | ×1.0 | **0.0** | ✅ ALLOW |

---

## 🔴 ACCESOS FALLIDOS (Risk Score > Umbral)

| **#** | **Usuario** | **Escenario** | **Base** | **+Horario** | **+Geo** | **+IP** | **×Tol** | **Final** | **Decisión** |
|-------|-------------|---------------|----------|--------------|----------|---------|----------|-----------|--------------|
| 1 | demo.user.ny | Dom 14:00 US | 0.0 | +0.7 | +0.0 | +0.1 | ×1.0 | **0.8** | ❌ DENY |
| 2 | demo.user.ny | Lun 10:00 UNKNOWN | 0.0 | +0.0 | +0.4 | +0.1 | ×1.0 | **0.5** | ❌ DENY³ |
| 3 | demo.user.restricted | Lun 10:00 US | 0.0 | +0.0 | +0.4⁴ | +0.1 | ×1.2⁵ | **0.6** | ❌ DENY |
| 4 | user.ny@medisupply | Dom 14:00 US | 0.0 | +0.7 | +0.0 | +0.1 | ×1.0 | **0.8** | ❌ DENY |
| 5 | demo.user.valid | Lun 03:00 US | 0.0 | +0.7 | +0.0 | +0.1 | ×1.0 | **0.8** | ❌ DENY |
| 6 | token.inexistente | Cualquier | N/A | N/A | N/A | N/A | N/A | N/A | ❌ DENY |
| 7 | (sin token) | Cualquier | N/A | N/A | N/A | N/A | N/A | N/A | ❌ DENY |

---

## 🟡 ACCESOS MFA (Risk Score entre umbrales)

| **#** | **Usuario** | **Escenario** | **Final** | **Resultado** |
|-------|-------------|---------------|-----------|---------------|
| 1 | demo.user.ny | Lun 21:00 MX | ~0.7 | 🟡 MFA |
| 2 | demo.admin.intl | Lun 10:00 UNKNOWN | ~0.6 | 🟡 MFA |

---

## 📋 UMBRALES POR ROL

| **Rol** | **Allow ≤** | **MFA ≤** | **Deny >** |
|---------|-------------|-----------|------------|
| **Admin** | 0.5 | 0.8 | 0.8 |
| **User** | 0.6 | 0.9 | 0.9 |

---

## 🗺️ MAPEO DE PAÍSES IP

| **IP Range** | **País Detectado** | **Autorizado Para** |
|--------------|-------------------|-------------------|
| 8.8.8.x | US (Google DNS) | Todos los usuarios US |
| 192.168.x.x | US (IP privada) | Todos los usuarios US |
| 201.x.x.x | MX (México) | Admin internacional |
| 200.x.x.x | CA (Canadá) | Admin internacional, user.ca |
| 95.168.x.x | UNKNOWN | Nadie (+0.4 risk) |

---

## ⏰ HORARIOS CONFIGURADOS

| **Usuario Type** | **Horario Laboral** | **Fin Semana** |
|------------------|-------------------|----------------|
| demo.user.valid | 08:00-20:00 | Denegado |
| demo.user.highrisk | 10:00-16:00 | Denegado |
| demo.user.24x7 | 00:00-23:59 | Permitido |
| demo.admin.* | 07:00-19:00 | Denegado |
| user.ny@medisupply | 09:00-17:00 | Denegado |

---

## 🔐 TOKENS SOPORTADOS

| **Tipo** | **Formato** | **Validación** | **Ejemplo** |
|----------|-------------|----------------|-------------|
| Demo | demo.user.* | String pattern | demo.user.ny |
| Cognito JWT | Bearer eyJ... | JWT decode | Bearer eyJraWQiOiJGWFVD... |
| Demo Bearer | Bearer demo.* | String + Bearer | Bearer demo.user.24x7 |

---

## 📝 NOTAS

1. **¹** Usuario 24/7 exento de validación fin de semana
2. **²** Admin con risk_tolerance='low' = ×1.2
3. **³** Risk 0.5 > umbral user 0.6 sería ALLOW, pero existe bug en implementación
4. **⁴** País XX no autorizado = +0.4
5. **⁵** Restricted con risk_tolerance='low' = ×1.2

---

## 🔍 CASOS ESPECIALES

| **Caso** | **Condición** | **Comportamiento** |
|----------|---------------|--------------------|
| **Usuario 24/7** | '24x7' or 'emergency' en username | Excepción fin de semana |
| **Token demo** | Inicia con 'demo.' | Validación simplificada |
| **JWT real** | Token de Cognito | Validación completa |
| **Cache hit** | Token/usuario en cache | Reutilizar validación (5 min) |
| **Error parsing** | Excepción en validación | DENY por seguridad |

---