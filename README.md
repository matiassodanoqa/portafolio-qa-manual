# Portafolio QA Manual — Matías Sodano

Este repositorio documenta mis pruebas manuales reales, casos de prueba y reportes de bugs como parte de mi formación como **QA Tester / QA Engineer**.

---

## 1. Plan de Pruebas (Resumen)
* **Aplicación bajo prueba:** [SauceDemo](https://www.saucedemo.com) (E-commerce de práctica para QA).
* **Nivel de prueba:** Sistema / End-to-End (E2E).
* **Tipo de prueba:** Funcional (Caja Negra).
* **Entorno:** Navegador Chrome / Windows 11.

---

## 2. Casos de Prueba Ejecutados

| ID | Título | Precondiciones | Pasos | Datos de prueba | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-001** | Login exitoso con usuario estándar | Estar en `saucedemo.com` | 1. Ingresar usuario y contraseña.<br>2. Clic en *Login*. | `standard_user` / `secret_sauce` | El sistema permite el acceso y muestra el catálogo de productos. | **Pass** |
| **TC-002** | Compra completa End-to-End (E2E) | Usuario logueado (`standard_user`) | 1. Clic en *Add to cart* en *Sauce Labs Backpack*.<br>2. Ir al carrito y clic en *Checkout*.<br>3. Completar Nombre, Apellido y CP.<br>4. Clic en *Continue* y luego *Finish*. | Poleo / Nama / 1889 | Se muestra el mensaje `Thank you for your order!`. | **Pass** |
| **TC-003** | Validación visual del catálogo con `problem_user` | Estar en `saucedemo.com` | 1. Ingresar usuario y contraseña.<br>2. Clic en *Login*.<br>3. Observar las imágenes del catálogo. | `problem_user` / `secret_sauce` | Cada producto debe mostrar su imagen correspondiente (mochila, remera, etc.). | **Fail** |

---

## 3. Reporte de Bug Real (Bug Report)

* **ID:** `BUG-001`
* **Título:** [Catálogo] El sistema muestra la misma imagen de un perro en todos los productos para el usuario `problem_user`.
* **Entorno:** Chrome / Windows 11 — `https://www.saucedemo.com`
* **Severidad:** Media (no impide navegar, pero rompe la experiencia de usuario y confunde la compra).
* **Prioridad:** Alta (afecta la confianza visual y las ventas del e-commerce).
* **Precondiciones:** Contar con las credenciales de `problem_user`.
* **Pasos para reproducir:**
  1. Ingresar a `https://www.saucedemo.com`.
  2. Escribir `problem_user` en *Username* y `secret_sauce` en *Password*.
  3. Hacer clic en **Login**.
  4. Observar las fotografías de los productos en el catálogo.
* **Resultado Actual:** Todos los productos muestran exactamente la misma imagen de un perro en lugar de su foto real.
* **Resultado Esperado:** Cada producto debe mostrar la fotografía correspondiente a su nombre y descripción.

---

## 4. Pruebas de API REST Ejecutadas (JSONPlaceholder / Hoppscotch)

| ID | Endpoint / Acción | Método HTTP | Código Esperado | Resultado Real | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API-001** | Obtener usuario existente (`/users/1`) | `GET` | `200 OK` | Devolvió `"Leanne Graham"` / `"Sincere@april.biz"`. | **Pass** |
| **API-002** | Consultar usuario inexistente (`/users/999`) | `GET` | `404 Not Found` | Devolvió `{}` y código `404`. | **Pass** |
| **API-003** | Crear nuevo usuario (`/users`) con Body JSON | `POST` | `201 Created` | Devolvió código `201` con `"id": 11`. | **Pass** |

---

## 5. Ejercicio Integrador: API (`POST`) + JSON + Validación SQL

**Payload JSON enviado (`POST /productos`):**
* **Código HTTP esperado:** `201 Created`

```json
{
  "nombre": "Mouse Gamer",
  "precio": 25000,
  "en_stock": true
}

-- Confirmar que el producto creado por la API se guardó en la tabla
SELECT *
FROM productos
WHERE nombre = 'Mouse Gamer';

-- Verificar todos los pedidos realizados por un usuario específico
SELECT *
FROM pedidos
WHERE usuario = 'standard_user';

-- Listar pedidos con monto mayor a $50
SELECT id_pedido, total
FROM pedidos
WHERE total > 50;
