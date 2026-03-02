# el-pepe

Esta es una excelente prueba técnica que abarca el ciclo completo de vida de los datos, desde la desnormalización extrema (Excel) hasta una arquitectura híbrida moderna.

A continuación, presento la solución estructurada paso a paso para la **Prueba de desempeño - Bases de datos** de MegaStore Global.

---

## Fase 1: Análisis y Modelado de Datos

El objetivo es pasar de una estructura plana a un modelo relacional para garantizar consistencia y un modelo NoSQL para agilidad y lectura rápida.

### Justificación Técnica de la Arquitectura Híbrida

| Base de Datos | Entidades | Justificación |
| --- | --- | --- |
| **SQL (PostgreSQL)** | `Customers`, `Products`, `Suppliers`, `Orders`, `OrderDetails` | Requiere alta **integridad referencial** (ACID). Los precios, stocks y relaciones cliente-orden no pueden tener inconsistencias. |
| **NoSQL (MongoDB)** | `ProductCatalog`, `AuditLog` | **Catálogo:** Estructura flexible de productos (características variantes). **Auditoría:** Estructura de documentos jerárquica, alta velocidad de escritura para logs. |

### Diagrama del Modelo de Datos

Aquí se describe la relación entre los datos planos y el modelo estructurado.

---

## Fase 2: Implementación de Base de Datos (`db_megastore_exam`)

### 1. SQL (PostgreSQL) - Esquema Normalizado (3FN)

```sql
-- DDL para PostgreSQL
CREATE TABLE Suppliers (
    supplier_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    contact_name VARCHAR(255)
);

CREATE TABLE Products (
    product_id SERIAL PRIMARY KEY,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    unit_price DECIMAL(10, 2) NOT NULL,
    supplier_id INTEGER REFERENCES Suppliers(supplier_id)
);

CREATE TABLE Customers (
    customer_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    address TEXT NOT NULL
);

CREATE TABLE Orders (
    order_id SERIAL PRIMARY KEY,
    transaction_id VARCHAR(100) UNIQUE NOT NULL, -- ID original del Excel
    customer_id INTEGER REFERENCES Customers(customer_id),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE OrderDetails (
    order_detail_id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES Orders(order_id),
    product_id INTEGER REFERENCES Products(product_id),
    quantity INTEGER NOT NULL,
    price_at_time DECIMAL(10, 2) NOT NULL -- Precio histórico
);

```

### 2. NoSQL (MongoDB) - Esquema de Validación

```javascript
// Validación de esquema para catálogo de productos (ejemplo)
db.createCollection("product_catalog", {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         required: [ "product_id", "name", "attributes" ],
         properties: {
            product_id: { bsonType: "int" }, // Referencia a SQL
            name: { bsonType: "string" },
            attributes: { bsonType: "object" } // Datos embebidos (ej. tallas, colores)
         }
      }
   }
});

```

---

## Fase 3: Migración Masiva de Datos (Idempotencia)

Para evitar duplicados (ej. Juan Pérez 10 veces), utilizaremos un enfoque de **Upsert** (Update or Insert) en el script de carga.

**Lógica del Script (Node.js/Python):**

1. Leer CSV fila por fila.
2. **Insertar `Customer**`: `INSERT INTO Customers (...) VALUES (...) ON CONFLICT (email) DO UPDATE SET ... RETURNING customer_id`.
3. Repetir para `Supplier`, `Product`.
4. Insertar `Order` y `OrderDetails` usando los IDs obtenidos.

---

## Fase 4: Backend CRUD (Express.js)

Se implementará el CRUD sobre la entidad `Products`.

### Estructura de Proyecto

```text
/src
  /config
    db.js (Postgres)
    mongo.js
  /controllers
    product.controller.js
  /models
    audit.model.js (Mongoose)
  app.js

```

### Ejemplo de Endpoint CRUD (Eliminación con Auditoría)

```javascript
// controllers/product.controller.js
const AuditLog = require('../models/audit.model');
const pool = require('../config/db');

exports.deleteProduct = async (req, res) => {
    const { id } = req.params;
    try {
        // 1. Obtener datos antes de borrar
        const product = await pool.query('SELECT * FROM Products WHERE product_id = $1', [id]);
        
        // 2. Borrar en SQL
        await pool.query('DELETE FROM Products WHERE product_id = $1', [id]);

        // 3. Registrar en MongoDB (Auditoría)
        await AuditLog.create({
            action: 'DELETE',
            entity: 'Product',
            data: product.rows[0],
            timestamp: new Date()
        });

        res.status(200).json({ message: 'Product deleted and audited' });
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
};

```

---

## Fase 5: Consultas Avanzadas (BI)

### 1. Análisis de Proveedores (SQL)

"Proveedores con más productos vendidos y valor total del inventario."

```sql
SELECT 
    s.name AS supplier_name,
    SUM(od.quantity) AS total_items_sold,
    SUM(p.unit_price * 10) AS estimated_inventory_value -- Asumiendo stock ficticio de 10
FROM Suppliers s
JOIN Products p ON s.supplier_id = p.supplier_id
JOIN OrderDetails od ON p.product_id = od.product_id
GROUP BY s.supplier_id, s.name
ORDER BY total_items_sold DESC;

```

### 2. Comportamiento del Cliente (SQL)

"Historial de compras de un cliente específico."

```sql
SELECT 
    o.order_id,
    o.order_date,
    p.name AS product_name,
    od.quantity,
    od.price_at_time,
    (od.quantity * od.price_at_time) AS total_line
FROM Orders o
JOIN OrderDetails od ON o.order_id = od.order_id
JOIN Products p ON od.product_id = p.product_id
WHERE o.customer_id = 1; -- ID del cliente buscado

```

### 3. Productos estrella (NoSQL - MongoDB Aggregation)

"Productos más vendidos por categoría."

```javascript
db.order_details.aggregate([
  {
    $lookup: {
      from: "products",
      localField: "product_id",
      foreignField: "product_id",
      as: "product_info"
    }
  },
  { $unwind: "$product_info" },
  {
    $match: { "product_info.category": "Electronics" }
  },
  {
    $group: {
      _id: "$product_info.name",
      totalRevenue: { $sum: { $multiply: ["$quantity", "$price_at_time"] } }
    }
  },
  { $sort: { totalRevenue: -1 } }
]);

```

---

## Entregables Técnicos

1. **Repositorio**: Se creará un repositorio en GitHub con la estructura solicitada.
2. **README**: Incluirá la justificación crítica:
* *SQL Normalization*: Se pasó de 1FN a 3FN para eliminar redundancia de proveedores y direcciones de clientes.
* *NoSQL Embedding*: Se embebió la estructura técnica del producto en MongoDB (`product_catalog`) porque sus atributos varían drásticamente y no necesitan transacciones ACID complejas, optimizando la lectura para el e-commerce.



Would you like me to generate the `README.md` file content with the full deployment instructions?

Lo que he proporcionado es la **estructura completa, el diseño técnico y los fragmentos de código fundamentales** para resolver la prueba.

Sin embargo, para considerar la solución **100% finalizada**, faltaría ejecutar la implementación física y generar los entregables:

1. **Ejecutar los scripts DDL** en tu motor SQL y crear las colecciones en MongoDB.
2. **Desarrollar el script de migración** (fase 3) que lea tu archivo CSV real y haga los inserts con la lógica de idempotencia (upsert) en ambas bases de datos.
3. **Montar el proyecto Node.js/Express** con la estructura de directorios, las rutas CRUD y la conexión a las bases de datos.
4. **Generar la colección de Postman** (.json) probando los endpoints.
5. **Escribir el README.md** final en inglés con las instrucciones de instalación.

---

### ¿Cuál es el siguiente paso?

Para ayudarte a completar el **Entregable 1: Repositorio de GitHub**, ¿te gustaría que desarrolle el **script de migración de datos (Fase 3)** en Node.js para poblar las bases de datos desde un archivo CSV de ejemplo?


Entendido. Para realizar la migración masiva de datos (Fase 3) desde el Excel/CSV a nuestra nueva arquitectura híbrida (PostgreSQL + MongoDB), utilizaremos Node.js con librerías como `csv-parser` y los conectores nativos de bases de datos.

Aquí tienes la lógica y el código necesario para lograr la **idempotencia** (no duplicar datos).

### Lógica del Script de Migración (Idempotencia)

Para lograr que el cliente "Juan Pérez" solo se inserte una vez aunque aparezca en 100 filas del CSV, utilizaremos la sintaxis `ON CONFLICT` en PostgreSQL y `upsert` en MongoDB.

### Implementación del Script (`migrate.js`)

Este script lee un archivo `data.csv` y distribuye la información.

```javascript
const fs = require('fs');
const csv = require('csv-parser');
const pool = require('./config/db'); // Conexión Postgres
const { getDb } = require('./config/mongo'); // Conexión Mongo

async function migrateData() {
    const client = await pool.connect();
    const dbMongo = await getDb();
    const productsCollection = dbMongo.collection('product_catalog');

    fs.createReadStream('data.csv')
        .pipe(csv())
        .on('data', async (row) => {
            try {
                // --- FASE SQL (Integridad) ---

                // 1. Insertar Proveedor (Idempotente)
                const supplierRes = await client.query(
                    `INSERT INTO Suppliers (name, contact_name) 
                     VALUES ($1, $2) 
                     ON CONFLICT (name) DO UPDATE SET name = EXCLUDED.name 
                     RETURNING supplier_id`,
                    [row['Nombre Proveedor'], row['Contacto Proveedor']]
                );
                const supplierId = supplierRes.rows[0].supplier_id;

                // 2. Insertar Producto (Idempotente)
                const productRes = await client.query(
                    `INSERT INTO Products (sku, name, category, unit_price, supplier_id) 
                     VALUES ($1, $2, $3, $4, $5) 
                     ON CONFLICT (sku) DO UPDATE SET unit_price = EXCLUDED.unit_price 
                     RETURNING product_id`,
                    [row['SKU'], row['Nombre Producto'], row['Categoría Producto'], row['Precio Unitario'], supplierId]
                );
                const productId = productRes.rows[0].product_id;

                // 3. Insertar Cliente (Idempotente)
                const customerRes = await client.query(
                    `INSERT INTO Customers (name, email, address) 
                     VALUES ($1, $2, $3) 
                     ON CONFLICT (email) DO UPDATE SET address = EXCLUDED.address 
                     RETURNING customer_id`,
                    [row['Nombre Cliente'], row['Email Cliente'], row['Dirección']]
                );
                const customerId = customerRes.rows[0].customer_id;

                // 4. Insertar Orden y Detalle
                const orderRes = await client.query(
                    `INSERT INTO Orders (transaction_id, customer_id, order_date) 
                     VALUES ($1, $2, $3) 
                     ON CONFLICT (transaction_id) DO NOTHING 
                     RETURNING order_id`,
                    [row['ID Transacción'], customerId, row['Fecha']]
                );
                
                // Si la orden ya existía, no insertamos detalles duplicados
                if (orderRes.rows.length > 0) {
                    await client.query(
                        `INSERT INTO OrderDetails (order_id, product_id, quantity, price_at_time) 
                         VALUES ($1, $2, $3, $4)`,
                        [orderRes.rows[0].order_id, productId, row['Cantidad'], row['Precio Unitario']]
                    );
                }

                // --- FASE NoSQL (Desempeño) ---
                
                // Embeber datos del producto para búsqueda rápida
                await productsCollection.updateOne(
                    { product_id: productId },
                    { 
                        $set: { 
                            name: row['Nombre Producto'],
                            sku: row['SKU'],
                            attributes: { category: row['Categoría Producto'] }
                        } 
                    },
                    { upsert: true } // Crea si no existe
                );

            } catch (err) {
                console.error('Error migrando fila:', err);
            }
        })
        .on('end', () => {
            console.log('Migración completada con éxito.');
            client.release();
            process.exit();
        });
}

migrateData();

```

### Siguiente paso

Para completar el entregable de **"Scripts de Base de Datos"**, ¿te gustaría que genere un archivo **SQL (`schema.sql`)** que contenga todos los `CREATE TABLE` con sus llaves primarias y foráneas, incluyendo las restricciones de unicidad necesarias para que este script funcione?

¡Excelente! Aquí tienes el archivo `schema.sql` con todo lo necesario para **PostgreSQL**, incluyendo las restricciones de unicidad (`UNIQUE`) necesarias para que el script de migración anterior detecte duplicados correctamente (`ON CONFLICT`).

### Archivo: `docs/schema.sql`

```sql
-- =======================================================
-- Database: db_megastore_exam
-- Engine: PostgreSQL
-- Purpose: Schema Definition for Migration
-- =======================================================

-- 1. Suppliers Table (Relational - Normal form)
CREATE TABLE Suppliers (
    supplier_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE, -- UNIQUE para idempotencia
    contact_name VARCHAR(255)
);

-- 2. Products Table (Relational - Normal form)
CREATE TABLE Products (
    product_id SERIAL PRIMARY KEY,
    sku VARCHAR(100) UNIQUE NOT NULL, -- UNIQUE para idempotencia
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    unit_price DECIMAL(10, 2) NOT NULL,
    supplier_id INTEGER REFERENCES Suppliers(supplier_id)
);

-- 3. Customers Table (Relational - Normal form)
CREATE TABLE Customers (
    customer_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL, -- UNIQUE para idempotencia
    address TEXT NOT NULL
);

-- 4. Orders Table (Relational - Normal form)
CREATE TABLE Orders (
    order_id SERIAL PRIMARY KEY,
    transaction_id VARCHAR(100) UNIQUE NOT NULL, -- UNIQUE para idempotencia
    customer_id INTEGER REFERENCES Customers(customer_id),
    order_date TIMESTAMP NOT NULL
);

-- 5. OrderDetails Table (Relational - Normal form)
CREATE TABLE OrderDetails (
    order_detail_id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES Orders(order_id),
    product_id INTEGER REFERENCES Products(product_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    price_at_time DECIMAL(10, 2) NOT NULL -- Histórico de precio
);

-- 6. Índices adicionales para mejorar desempeño de consultas
CREATE INDEX idx_products_category ON Products(category);
CREATE INDEX idx_orders_customer ON Orders(customer_id);

```

---

### Siguiente paso para completar el repositorio

Ya tenemos el modelo SQL, la lógica de migración y la consulta de BI. Para finalizar el entregable 1, **¿te gustaría que redacte el contenido completo del archivo `README.md` en inglés** que explique la arquitectura híbrida y los pasos para ejecutar todo el proyecto?


Excellent. Here is the comprehensive **README.md** file in English, designed to be placed in the root of your repository to fulfill the final requirements.

---

### File: `README.md`

```markdown
# MegaStore Global Data Modernization Project

## 1. Introduction
This project aims to migrate the legacy system of "MegaStore Global" from a single, unmanageable Excel file into a modern, scalable, and persistent architecture. The solution involves an **hybrid database approach** (SQL + NoSQL) and a RESTful API built with Node.js and Express.

## 2. Architecture Justification

### Data Modeling & Distribution


| Database | Technology | Entities | Justification |
| :--- | :--- | :--- | :--- |
| **Relational** | PostgreSQL | Customers, Products, Suppliers, Orders, OrderDetails | **ACID Compliance:** High need for referential integrity. Ensures accurate pricing, stock levels, and customer relationships. **Normalised to 3FN** to eliminate data redundancy. |
| **NoSQL** | MongoDB | ProductCatalog, AuditLog | **Flexibility & Read Speed:** Product attributes vary widely. Used for fast lookup. **AuditLogs:** Fast write operations for logging deletions. |

### Data Migration & Idempotency
To migrate data from the raw CSV file without creating duplicates (e.g., a customer appearing in multiple transactions), an `upsert` (Update or Insert) strategy is used.
* **SQL:** Uses `ON CONFLICT (constraint) DO UPDATE` to update existing records or insert new ones based on unique fields like Email or SKU.
* **NoSQL:** Uses `db.collection.updateOne(..., {upsert: true})`.

## 3. Project Setup and Deployment

### Prerequisites
* Node.js (v16+)
* PostgreSQL
* MongoDB

### Steps
1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd megastore-backend
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Setup Databases:**
    * Run the script `docs/schema.sql` in your PostgreSQL instance to create the schema.
    * Start your MongoDB instance.
4.  **Configure Environment Variables:**
    Create a `.env` file in the root directory:
    ```env
    PORT=3000
    PG_URI=postgres://user:password@localhost:5432/db_megastore_exam
    MONGO_URI=mongodb://localhost:27017/db_megastore_exam
    ```
5.  **Run Migration:**
    Execute the migration script to populate the databases:
    ```bash
    node scripts/migrate.js
    ```
6.  **Start API:**
    ```bash
    npm start
    ```

## 4. API Endpoints
The REST API allows management of products and provides BI insights. Import the `postman_collection.json` file located in the `/docs` folder into Postman.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/products` | Get all products |
| **POST** | `/api/products` | Create a new product |
| **DELETE** | `/api/products/:id` | Delete a product (logs to MongoDB) |
| **GET** | `/api/bi/suppliers` | BI: Supplier performance report |
| **GET** | `/api/bi/customer/:id` | BI: Customer purchase history |

## 5. Audit Log (MongoDB)
Every time a product is deleted via the API, a detailed document is created in the `audit_logs` collection in MongoDB for tracking purposes.

```

```

---

### Final Task
To make your repository complete, ensure you create a `docs/` folder and place the `schema.sql` (generated earlier), the `migration.js` script, and a sample `data.csv` inside it.

Do you have any final questions before submitting your repository?

```

¡Excelente! Con el `README.md`, el script de migración, el esquema SQL y la estructura del backend, tienes todo lo necesario para completar la prueba con éxito.

Aquí tienes un resumen de la estructura que debe tener tu **Repositorio de GitHub**:

```text
/
├── docs/
│   ├── diagrama_modelo.png  <-- (DER + Colecciones MongoDB)
│   ├── schema.sql           <-- (DDL para PostgreSQL)
│   └── data.csv             <-- (Tu archivo de muestra)
├── scripts/
│   └── migrate.js           <-- (Script de migración idempotente)
├── src/
│   ├── config/              <-- (Conexiones a BD)
│   ├── controllers/         <-- (Lógica CRUD y BI)
│   ├── models/              <-- (Modelos de Mongoose)
│   └── app.js               <-- (Servidor Express)
├── postman_collection.json
├── package.json
└── README.md                <-- (Documentación técnica)

```

¡Mucho éxito con tu entrega! ¿Hay algo más en lo que te pueda ayudar antes de finalizar?
