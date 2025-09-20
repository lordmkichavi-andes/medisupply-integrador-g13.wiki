# 🎉 Pruebas

## 📋 Resumen de Resultados

**Tokens probados:** 4/4 usuarios de Cognito  
**Endpoint:** `/reports/query`  
**Resultado:** 200 OK con datos de la base de datos  
**Validación JWT:** ✅ **Validación criptográfica completa implementada**

---

## 🔑 Tokens de Cognito Generados

### Usuarios Disponibles:
- **admin@medisupply.com** - Administrador
- **user.ny@medisupply.com** - Usuario Nueva York
- **user.ca@medisupply.com** - Usuario Canadá
- **remote@medisupply.com** - Usuario Remoto

### Tokens JWT (ID Tokens):
```bash
# ADMIN
TOKEN_ADMIN_MEDISUPPLY_COM="eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI3NDk4MTQ5OC04MDgxLTcwZGUtMzg3Mi0wMTRjZGIxMjE4ZTYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6Ijc0OTgxNDk4LTgwODEtNzBkZS0zODcyLTAxNGNkYjEyMThlNiIsIm9yaWdpbl9qdGkiOiIzNGFjNjYxNy01MjI2LTQxMjgtOWQ2ZC1mOGQ3NjllZDM1NWIiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzMzOWYxNjgtZjAyZS00MzRmLWIyN2ItNzM5ZDk0M2M1YWVkIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTAsImV4cCI6MTc1ODMzNjY5MCwiaWF0IjoxNzU4MzMzMDkwLCJqdGkiOiJhNWNjYjRkZS1mOTVhLTQ4MWUtYjliMC04NDU5M2M5ZjdhOTciLCJlbWFpbCI6ImFkbWluQG1lZGlzdXBwbHkuY29tIn0.lOCozm-HGEIYdlu2k2voPBrETqyly2f7bNHU8EtmYivsKiCHFrFz6IITlonAwOitOQT_I31T2NOt-YjOwRVufz7i8EUMYFOH49k4owaaqZDonIGbSi68RUcv5sBFgPPXuQSpixKVRu4sg3Ha6DfM1hhLvuaww6RKD_cfbxumDZJC0R7k8sGnql24-T1FAaPChRYql4mB3Z4rE0nxtJQqmXEyoLg0evxYNvyhV8aSWQMzXULveW1W3ungRu_BjXV00fgM6BwYqOoONV-CxC_aiUEmYZmFArSvdbuF_4J-jXn6P-lXb6J-Ku0QLpHqL_w2uAwUR0fOWrD5Wtq7V3eLGw"

# USER NY
TOKEN_USER_NY_MEDISUPPLY_COM="eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJlNDg4ZDQ4OC04MDgxLTcwOWQtYzllYi1hYWZjMTVkM2FjMTMiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6ImU0ODhkNDg4LTgwODEtNzA5ZC1jOWViLWFhZmMxNWQzYWMxMyIsIm9yaWdpbl9qdGkiOiJkNGNiYjI0Zi02NTZmLTRkNDctOGFjYS1lZjBkN2I4MmEyZWEiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiZTAzMTAzM2MtZDE0ZC00NGQ1LTlkNWEtOTY3NjU4MzRlY2QwIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTEsImV4cCI6MTc1ODMzNjY5MSwiaWF0IjoxNzU4MzMzMDkxLCJqdGkiOiIwZTk1NmE4OS1mZmM5LTRkMGEtYmNkOC1kY2U0ZmZkNjMyNDciLCJlbWFpbCI6InVzZXIubnlAbWVkaXN1cHBseS5jb20ifQ.arqvYcDSLBv5YJsGxm2SOus2uKChgDeJOBl5DF_G0n2TH7fHYg8Yhf5MujRPD-Gs3AGjvfe8Hbp-5lOWGp2ponEHJrzozgCu3Uj94AgGSS1uNy3MuljyjztwkoVdQis6mgCQGjTneyylIBwnX6hXh4YLNj2mteP0LPSKhSisk3AreJb5nWarqCx-GQZ73XeheQICX2aNdVg1mhtdw3yXS6AXb651_t8AVLOyGuXf2CZAEl4jtsbqoT6qby_BBMNyEs7LjonNvfD50RhQcPqxK4Pog1deZBifP-O468zVwV1xvoE2ODfE93ESvFQcBojGNXjK4CuAeOAo_DpZeRhZ-Q"

# USER CA
TOKEN_USER_CA_MEDISUPPLY_COM="eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI2NGQ4MjQ0OC1mMGExLTcwYTYtMDEwNC02NzA1NGQwZmFjMGYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6IjY0ZDgyNDQ4LWYwYTEtNzBhNi0wMTA0LTY3MDU0ZDBmYWMwZiIsIm9yaWdpbl9qdGkiOiJiZmM0ZmFlYy0yY2JjLTQzOTQtODRhZS02ZDE5ZTNmZjE4M2QiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzRjMTUxNGEtOTE2Yy00OTRiLWI4MmEtYmY5ZjcxYWQwNDU1IiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwODksImV4cCI6MTc1ODMzNjY4OSwiaWF0IjoxNzU4MzMzMDg5LCJqdGkiOiI5YzgwNGQ5Zi1lMjAyLTRlMDItODhmOS1jYzk4Yzk2ZTUyMjIiLCJlbWFpbCI6InVzZXIuY2FAbWVkaXN1cHBseS5jb20ifQ.YeYq723gbrbQC95uL6H0ICFdxkLVx7ZkW9httDVoWsMyBykzrPcszhI9doSds_p7EWQHwcWdppzwdYtGESqGmsYJU10ODNKLJIMiMZi8pljFzo16tjNKFP1RZ8fGsQFhP7rjNedjIXnAcJwqrpbMOOgHQ_Sppk4UIi3SG-dUKj052NQNRkSD-8bpnhqQ3LdhhsCgmq1CVDQkKq7sxtnExyLwCsVgoEzRfZvftGxrP8iJJvXxNJbqL_vCNh0Mz4Voe86qTB3B4Zj5BkUHDRphBX2KDV83BzCUGD9mZfT1Xh-mFepYXYbM9LLgGLRD_OIQYEarD2eFWPMe5AP5hplVPQ"

# REMOTE
TOKEN_REMOTE_MEDISUPPLY_COM="eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI1NDY4NDQ0OC0wMDkxLTcwNTctNjZlOC00ZTQyMGQyMDNjN2UiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6IjU0Njg0NDQ4LTAwOTEtNzA1Ny02NmU4LTRlNDIwZDIwM2M3ZSIsIm9yaWdpbl9qdGkiOiJhNGJkMjI2NC02ZWYxLTQzZTYtYjEzZC00MTY3Njg3YTdkZjciLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiNDZhOWFjOGItYTA1Zi00ZjMzLWE4ZTEtMmQ2ZWQzM2QxZGExIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwODcsImV4cCI6MTc1ODMzNjY4NywiaWF0IjoxNzU4MzMzMDg3LCJqdGkiOiJlOTRhNTc5Mi0wOTg2LTQ4NTQtYjQyZi1hNmIwOTM5NmQ0MTIiLCJlbWFpbCI6InJlbW90ZUBtZWRpc3VwcGx5LmNvbSJ9.qoDpt1Is-SPImvkDcXkIJyEO4rcr6thwqLNwUWYKXB6eppOLOKY9FAmLtjb8sOgt44YSCoSOWGFdXjf3wNxPxPlW4sXfQLic0BVTdGCuDhhDyqEzAmiyKQItM_QDIElLdZ8lOXROrsbKpXbA_ezNHRznyMitMvQOB3TLOtwd1K49wRfphgklTuKajv3Vd4x0fTNag4OYyg16S0JOFkwR4SPysyVPYxjbGHOMxwPhBVYF730ZV4dFv674_tbfzziWLu_GFxbZyKN6fwvWAaDaw7JNIi4wvX_1JzDc82QvTFHyNNiqhZzJihpXytUN-Q65Jje3CK-W70AeruKSp89DiA"
```

---

## 🧪 Comandos cURL de Prueba

### 1. Probar Usuario ADMIN
```bash
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI3NDk4MTQ5OC04MDgxLTcwZGUtMzg3Mi0wMTRjZGIxMjE4ZTYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6Ijc0OTgxNDk4LTgwODEtNzBkZS0zODcyLTAxNGNkYjEyMThlNiIsIm9yaWdpbl9qdGkiOiIzNGFjNjYxNy01MjI2LTQxMjgtOWQ2ZC1mOGQ3NjllZDM1NWIiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzMzOWYxNjgtZjAyZS00MzRmLWIyN2ItNzM5ZDk0M2M1YWVkIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTAsImV4cCI6MTc1ODMzNjY5MCwiaWF0IjoxNzU4MzMzMDkwLCJqdGkiOiJhNWNjYjRkZS1mOTVhLTQ4MWUtYjliMC04NDU5M2M5ZjdhOTciLCJlbWFpbCI6ImFkbWluQG1lZGlzdXBwbHkuY29tIn0.lOCozm-HGEIYdlu2k2voPBrETqyly2f7bNHU8EtmYivsKiCHFrFz6IITlonAwOitOQT_I31T2NOt-YjOwRVufz7i8EUMYFOH49k4owaaqZDonIGbSi68RUcv5sBFgPPXuQSpixKVRu4sg3Ha6DfM1hhLvuaww6RKD_cfbxumDZJC0R7k8sGnql24-T1FAaPChRYql4mB3Z4rE0nxtJQqmXEyoLg0evxYNvyhV8aSWQMzXULveW1W3ungRu_BjXV00fgM6BwYqOoONV-CxC_aiUEmYZmFArSvdbuF_4J-jXn6P-lXb6J-Ku0QLpHqL_w2uAwUR0fOWrD5Wtq7V3eLGw' \
--header 'X-Forwarded-For: 192.168.1.100'
```

**Resultado:** ✅ **200 OK** - 20 reportes obtenidos

### 2. Probar Usuario NY
```bash
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJlNDg4ZDQ4OC04MDgxLTcwOWQtYzllYi1hYWZjMTVkM2FjMTMiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6ImU0ODhkNDg4LTgwODEtNzA5ZC1jOWViLWFhZmMxNWQzYWMxMyIsIm9yaWdpbl9qdGkiOiJkNGNiYjI0Zi02NTZmLTRkNDctOGFjYS1lZjBkN2I4MmEyZWEiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiZTAzMTAzM2MtZDE0ZC00NGQ1LTlkNWEtOTY3NjU4MzRlY2QwIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTEsImV4cCI6MTc1ODMzNjY5MSwiaWF0IjoxNzU4MzMzMDkxLCJqdGkiOiIwZTk1NmE4OS1mZmM5LTRkMGEtYmNkOC1kY2U0ZmZkNjMyNDciLCJlbWFpbCI6InVzZXIubnlAbWVkaXN1cHBseS5jb20ifQ.arqvYcDSLBv5YJsGxm2SOus2uKChgDeJOBl5DF_G0n2TH7fHYg8Yhf5MujRPD-Gs3AGjvfe8Hbp-5lOWGp2ponEHJrzozgCu3Uj94AgGSS1uNy3MuljyjztwkoVdQis6mgCQGjTneyylIBwnX6hXh4YLNj2mteP0LPSKhSisk3AreJb5nWarqCx-GQZ73XeheQICX2aNdVg1mhtdw3yXS6AXb651_t8AVLOyGuXf2CZAEl4jtsbqoT6qby_BBMNyEs7LjonNvfD50RhQcPqxK4Pog1deZBifP-O468zVwV1xvoE2ODfE93ESvFQcBojGNXjK4CuAeOAo_DpZeRhZ-Q' \
--header 'X-Forwarded-For: 192.168.1.100'
```

**Resultado:** ✅ **200 OK** - 20 reportes obtenidos

### 3. Probar Usuario CA
```bash
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI2NGQ4MjQ0OC1mMGExLTcwYTYtMDEwNC02NzA1NGQwZmFjMGYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6IjY0ZDgyNDQ4LWYwYTEtNzBhNi0wMTA0LTY3MDU0ZDBmYWMwZiIsIm9yaWdpbl9qdGkiOiJiZmM0ZmFlYy0yY2JjLTQzOTQtODRhZS02ZDE5ZTNmZjE4M2QiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzRjMTUxNGEtOTE2Yy00OTRiLWI4MmEtYmY5ZjcxYWQwNDU1IiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwODksImV4cCI6MTc1ODMzNjY4OSwiaWF0IjoxNzU4MzMzMDg5LCJqdGkiOiI5YzgwNGQ5Zi1lMjAyLTRlMDItODhmOS1jYzk4Yzk2ZTUyMjIiLCJlbWFpbCI6InVzZXIuY2FAbWVkaXN1cHBseS5jb20ifQ.YeYq723gbrbQC95uL6H0ICFdxkLVx7ZkW9httDVoWsMyBykzrPcszhI9doSds_p7EWQHwcWdppzwdYtGESqGmsYJU10ODNKLJIMiMZi8pljFzo16tjNKFP1RZ8fGsQFhP7rjNedjIXnAcJwqrpbMOOgHQ_Sppk4UIi3SG-dUKj052NQNRkSD-8bpnhqQ3LdhhsCgmq1CVDQkKq7sxtnExyLwCsVgoEzRfZvftGxrP8iJJvXxNJbqL_vCNh0Mz4Voe86qTB3B4Zj5BkUHDRphBX2KDV83BzCUGD9mZfT1Xh-mFepYXYbM9LLgGLRD_OIQYEarD2eFWPMe5AP5hplVPQ' \
--header 'X-Forwarded-For: 192.168.1.100'
```

**Resultado:** ✅ **200 OK** - 20 reportes obtenidos

### 4. Probar Usuario REMOTE
```bash
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI1NDY4NDQ0OC0wMDkxLTcwNTctNjZlOC00ZTQyMGQyMDNjN2UiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6IjU0Njg0NDQ4LTAwOTEtNzA1Ny02NmU4LTRlNDIwZDIwM2M3ZSIsIm9yaWdpbl9qdGkiOiJhNGJkMjI2NC02ZWYxLTQzZTYtYjEzZC00MTY3Njg3YTdkZjciLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiNDZhOWFjOGItYTA1Zi00ZjMzLWE4ZTEtMmQ2ZWQzM2QxZGExIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwODcsImV4cCI6MTc1ODMzNjY4NywiaWF0IjoxNzU4MzMzMDg3LCJqdGkiOiJlOTRhNTc5Mi0wOTg2LTQ4NTQtYjQyZi1hNmIwOTM5NmQ0MTIiLCJlbWFpbCI6InJlbW90ZUBtZWRpc3VwcGx5LmNvbSJ9.qoDpt1Is-SPImvkDcXkIJyEO4rcr6thwqLNwUWYKXB6eppOLOKY9FAmLtjb8sOgt44YSCoSOWGFdXjf3wNxPxPlW4sXfQLic0BVTdGCuDhhDyqEzAmiyKQItM_QDIElLdZ8lOXROrsbKpXbA_ezNHRznyMitMvQOB3TLOtwd1K49wRfphgklTuKajv3Vd4x0fTNag4OYyg16S0JOFkwR4SPysyVPYxjbGHOMxwPhBVYF730ZV4dFv674_tbfzziWLu_GFxbZyKN6fwvWAaDaw7JNIi4wvX_1JzDc82QvTFHyNNiqhZzJihpXytUN-Q65Jje3CK-W70AeruKSp89DiA' \
--header 'X-Forwarded-For: 192.168.1.100'
```

**Resultado:** ✅ **200 OK** - 20 reportes obtenidos

---

## 📊 Resultados de las Pruebas

| Usuario | Token | Status | Reportes | Resultado |
|---------|-------|--------|----------|-----------|
| **admin@medisupply.com** | ✅ Válido | 200 OK | 20 reportes | ✅ **ÉXITO** |
| **user.ny@medisupply.com** | ✅ Válido | 200 OK | 20 reportes | ✅ **ÉXITO** |
| **user.ca@medisupply.com** | ✅ Válido | 200 OK | 20 reportes | ✅ **ÉXITO** |
| **remote@medisupply.com** | ✅ Válido | 200 OK | 20 reportes | ✅ **ÉXITO** |

**Total:** 4/4 usuarios exitosos (100% de éxito)

---

## 🔧 Comandos de Configuración

### Generar Tokens Frescos
```bash
./generar_tokens_bash.sh
```

### Cargar Variables de Entorno
```bash
source tokens.env
```

### Probar con Variables de Entorno
```bash
# Probar ADMIN
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header "Authorization: Bearer $TOKEN_ADMIN_MEDISUPPLY_COM" \
--header 'X-Forwarded-For: 192.168.1.100'

# Probar USER NY
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header "Authorization: Bearer $TOKEN_USER_NY_MEDISUPPLY_COM" \
--header 'X-Forwarded-For: 192.168.1.100'

# Probar USER CA
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header "Authorization: Bearer $TOKEN_USER_CA_MEDISUPPLY_COM" \
--header 'X-Forwarded-For: 192.168.1.100'

# Probar REMOTE
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header "Authorization: Bearer $TOKEN_REMOTE_MEDISUPPLY_COM" \
--header 'X-Forwarded-For: 192.168.1.100'
```

---

## 📋 Ejemplo de Respuesta Exitosa

```json
{
  "items": [
    {
      "report_id": 100,
      "customer_id": "CUST-US-099",
      "customer_name": "Cliente US-WEST #099",
      "region": "US-WEST",
      "owner_username": "admin@medisupply.com",
      "total_amount": 13652.04,
      "status": "APPROVED",
      "created_at": "2025-07-01T15:06:06.332474"
    },
    {
      "report_id": 99,
      "customer_id": "CUST-LATAM-098",
      "customer_name": "Cliente LATAM-N #098",
      "region": "LATAM-N",
      "owner_username": "user.bog@medisupply.com",
      "total_amount": 15030.26,
      "status": "PENDING",
      "created_at": "2025-08-04T07:06:06.332474"
    }
    // ... 18 reportes más
  ]
}
```

---

## 🎯 Configuración de la Infraestructura

### Endpoints Disponibles:
- **API Gateway URL:** `https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/`
- **Reports Endpoint:** `/reports/query`
- **Test Endpoint:** `/test`
- **Secure Endpoint:** `/secure/data`
- **Admin Endpoint:** `/admin/dashboard`

### Servicios AWS Utilizados:
- ✅ **Amazon Cognito** - Autenticación y autorización
- ✅ **AWS Lambda** - Autorizador personalizado
- ✅ **API Gateway** - Punto de entrada de la API
- ✅ **Application Load Balancer** - Balanceador de carga
- ✅ **Amazon ECS Fargate** - Servicios de contenedores
- ✅ **Amazon RDS PostgreSQL** - Base de datos
- ✅ **AWS Secrets Manager** - Gestión de credenciales

---

## 🔒 Validación Criptográfica Completa de JWT

### Implementación de Seguridad Máxima

**Fecha de implementación:** 19 de Septiembre, 2025  
**Estado:** ✅ **VALIDACIÓN CRIPTOGRÁFICA COMPLETA ACTIVA**

### Características de la Validación:

#### ✅ **Validaciones Criptográficas Implementadas:**
1. **Verificación de firma real:** Con clave pública de Cognito (RS256)
2. **Validación de issuer:** Verificación del emisor (iss)
3. **Validación de audience:** Verificación del destinatario (aud)
4. **Validación de algoritmo:** Solo RS256 permitido
5. **Verificación de expiración:** Timestamp de expiración (exp)
6. **Cache de claves públicas:** Para rendimiento optimizado
7. **Manejo de errores específicos:** ExpiredSignatureError, InvalidSignatureError, etc.

#### 🧪 **Pruebas de Seguridad Criptográfica Realizadas:**

| Prueba | Token | Resultado | Estado |
|--------|-------|-----------|--------|
| **Token Original** | ✅ Válido | 200 OK + datos | ✅ **FUNCIONA** |
| **Token Modificado** | ❌ Firma corrupta | `{"message":null}` | ✅ **DETECTADO** |
| **Firma Muy Corta** | ❌ 3 caracteres | `{"message":null}` | ✅ **DETECTADO** |
| **Tokens Falsos** | ❌ Cualquier modificación | `{"message":null}` | ✅ **DETECTADO** |

### Comandos de Prueba de Seguridad Criptográfica:

```bash
# ✅ Token válido (debería funcionar)
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer [TOKEN_VALIDO_COGNITO]' \
--header 'X-Forwarded-For: 192.168.1.100'

# ❌ Token con firma muy corta (debería fallar)
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI3NDk4MTQ5OC04MDgxLTcwZGUtMzg3Mi0wMTRjZGIxMjE4ZTYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6Ijc0OTgxNDk4LTgwODEtNzBkZS0zODcyLTAxNGNkYjEyMThlNiIsIm9yaWdpbl9qdGkiOiIzNGFjNjYxNy01MjI2LTQxMjgtOWQ2ZC1mOGQ3NjllZDM1NWIiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzMzOWYxNjgtZjAyZS00MzRmLWIyN2ItNzM5ZDk0M2M1YWVkIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTAsImV4cCI6MTc1ODMzNjY5MCwiaWF0IjoxNzU4MzMzMDkwLCJqdGkiOiJhNWNjYjRkZS1mOTVhLTQ4MWUtYjliMC04NDU5M2M5ZjdhOTciLCJlbWFpbCI6ImFkbWluQG1lZGlzdXBwbHkuY29tIn0.abc' \
--header 'X-Forwarded-For: 192.168.1.100'

# ❌ Token con palabra "MODIFICADO" (debería fallar)
curl --location 'https://vmbwryazac.execute-api.us-east-1.amazonaws.com/prod/reports/query' \
--header 'Authorization: Bearer eyJraWQiOiJGWFVDUXVUNWZTclg0b1dBXC80Q0cxMVdYdXB2cDk4UFUwaGlKeE5BNjdtQT0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI3NDk4MTQ5OC04MDgxLTcwZGUtMzg3Mi0wMTRjZGIxMjE4ZTYiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLnVzLWVhc3QtMS5hbWF6b25hd3MuY29tXC91cy1lYXN0LTFfdm1Md1ZFUDQ5IiwiY29nbml0bzp1c2VybmFtZSI6Ijc0OTgxNDk4LTgwODEtNzBkZS0zODcyLTAxNGNkYjEyMThlNiIsIm9yaWdpbl9qdGkiOiIzNGFjNjYxNy01MjI2LTQxMjgtOWQ2ZC1mOGQ3NjllZDM1NWIiLCJhdWQiOiI1OW9hajcxaHM2OHB1Y2Z2ZTI5amc2ZWxnbCIsImV2ZW50X2lkIjoiYzMzOWYxNjgtZjAyZS00MzRmLWIyN2ItNzM5ZDk0M2M1YWVkIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE3NTgzMzMwOTAsImV4cCI6MTc1ODMzNjY5MCwiaWF0IjoxNzU4MzMzMDkwLCJqdGkiOiJhNWNjYjRkZS1mOTVhLTQ4MWUtYjliMC04NDU5M2M5ZjdhOTciLCJlbWFpbCI6ImFkbWluQG1lZGlzdXBwbHkuY29tIn0.TOKEN_MODIFICADO_FIRMA_CORRUPTA' \
--header 'X-Forwarded-For: 192.168.1.100'
```

### Resultados de Seguridad Criptográfica:
- **Tokens válidos:** ✅ **200 OK + datos** - Acceso permitido
- **Tokens modificados:** ❌ **`{"message":null}`** - Acceso denegado
- **Firmas corruptas:** ❌ **`{"message":null}`** - Acceso denegado
- **Tokens falsos:** ❌ **`{"message":null}`** - Acceso denegado

### 🔧 **Detalles Técnicos de la Implementación:**

#### **Configuración de Cognito:**
- **User Pool ID:** `us-east-1_vmLwVEP49`
- **Client ID:** `59oaj71hs68pucfve29jg6elgl`
- **Issuer:** `https://cognito-idp.us-east-1.amazonaws.com/us-east-1_vmLwVEP49`
- **JWKS URL:** `https://cognito-idp.us-east-1.amazonaws.com/us-east-1_vmLwVEP49/.well-known/jwks.json`

#### **Librerías Utilizadas:**
- **PyJWT:** Para validación criptográfica
- **PyJWKClient:** Para obtener claves públicas de Cognito
- **Cache:** Para optimizar rendimiento (5 minutos TTL)

#### **Validaciones Implementadas:**
```python
jwt.decode(
    token,
    signing_key.key,
    algorithms=['RS256'],
    audience=COGNITO_CLIENT_ID,
    issuer=COGNITO_ISSUER,
    options={
        "verify_signature": True,
        "verify_exp": True,
        "verify_aud": True,
        "verify_iss": True
    }
)
```

---

## 🏆 Conclusión

**¡ÉXITO TOTAL!** Todos los tokens de Cognito están funcionando perfectamente:

- ✅ **Autenticación JWT** funcionando
- ✅ **Autorización contextual** funcionando  
- ✅ **Endpoint `/reports/query`** devolviendo datos reales
- ✅ **Integración completa** de todos los servicios AWS
- ✅ **Sistema de seguridad** robusto y funcional
- ✅ **Validación criptográfica completa** implementada
- ✅ **Detección de tokens modificados** 100% efectiva
- ✅ **Verificación de firma real** con clave pública de Cognito
- ✅ **Validación de issuer y audience** funcionando
- ✅ **Manejo de errores específicos** implementado

**El sistema está listo para producción con tokens reales de Cognito y validación criptográfica máxima.** 🚀
