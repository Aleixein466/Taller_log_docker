
---

# 🚀 Sistema de Procesamiento de Logs Resiliente

<p align="center">
  <img src="https://img.shields.io/badge/Docker-✔️-blue?style=for-the-badge&logo=docker">
  <img src="https://img.shields.io/badge/Python-3.11-yellow?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Microservices-Architecture-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge">
</p>

---

## 🧩 Descripción

Este proyecto implementa una arquitectura basada en **microservicios desacoplados** utilizando contenedores con **Docker Compose**, orientada a simular un sistema **resiliente de procesamiento de logs**.

💡 El enfoque principal es demostrar:

* Tolerancia a fallos
* Independencia de servicios
* Observabilidad en tiempo real

---

## 🏗️ Arquitectura del Sistema

```
proyecto-final/
├── database/
│   ├── Dockerfile
│   └── db.py
├── backend/
│   ├── Dockerfile
│   └── app.py
├── monitor/
│   ├── Dockerfile
│   └── monitor.py
└── docker-compose.yml
```

---

## ⚙️ Stack Tecnológico

| Tecnología        | Uso                       |
| ----------------- | ------------------------- |
| 🐳 Docker         | Contenerización           |
| 🔗 Docker Compose | Orquestación de servicios |
| 🐍 Python 3.11    | Lógica de negocio         |
| 📦 Alpine Linux   | Imágenes ligeras          |
| 💾 Volúmenes      | Persistencia de datos     |

---

## 🔄 Flujo del Sistema

```mermaid
graph TD
    A[db-mock 🗄️] -->|Escribe logs| B[(shared-data)]
    B --> C[backend-api ⚙️]
    B --> D[health-checker ❤️]
    C --> D
```

---

## 🧠 Componentes del Sistema

### 🗄️ `db-mock`

* Simula una base de datos
* Escribe logs en un archivo compartido

### ⚙️ `backend-api`

* Consume los datos generados
* Depende de la disponibilidad de la “base de datos”

### ❤️ `health-checker`

* Monitoriza el estado del sistema continuamente
* Permite detectar fallos en tiempo real

---

## 🔗 Comunicación entre Servicios

* Se utiliza un volumen compartido: **`shared-data`**
* Archivo clave: `/data/log.db`

📌 Flujo:

* `db-mock` → escribe logs
* `backend-api` → procesa logs
* `health-checker` → supervisa

---

## 🔐 Gestión de Dependencias

```yaml
depends_on:
  - db-mock
```

⚠️ Importante:
`depends_on` **NO garantiza disponibilidad**, solo orden de arranque.

👉 Solución implementada:

* ⏳ **Espera activa (retry logic)** en el backend

---

## 🔁 Estrategias de Resiliencia

| Servicio       | Política de reinicio |
| -------------- | -------------------- |
| backend-api    | 🔁 on-failure        |
| health-checker | ♻️ always            |

💡 Esto permite:

* Recuperación automática
* Continuidad del sistema ante fallos

---

## 🚀 Ejecución del Proyecto

### ▶️ Levantar servicios

```bash
docker compose up --build
```

---

### 📡 Ver logs en tiempo real

```bash
docker compose logs -f
```

---

### 📊 Estado de contenedores

```bash
docker compose ps
```

---

## 💥 Prueba de Resiliencia

Simula una caída del backend:

```bash
docker compose stop backend-api
```

### 🔍 Resultado esperado:

* ❌ `backend-api` se detiene
* ❤️ `health-checker` sigue activo
* 🗄️ `db-mock` continúa escribiendo
* ⚠️ Sistema sigue operando parcialmente

---

## 📈 Observabilidad

✔ Logs en tiempo real
✔ Monitoreo continuo
✔ Detección de fallos

---

## 🧪 Buenas Prácticas Implementadas

* 🔹 Uso de Python en modo **unbuffered (`-u`)**
* 🔹 Imágenes optimizadas con **Alpine Linux**
* 🔹 Arquitectura desacoplada
* 🔹 Manejo de fallos independiente
* 🔹 Persistencia mediante volúmenes

---

## ✅ Conclusión

Este sistema demuestra una arquitectura moderna orientada a resiliencia:

✔ Los servicios fallan de forma independiente
✔ El sistema mantiene operación parcial
✔ Existe monitoreo constante
✔ Se garantiza la continuidad del procesamiento
