# **Programación Concurrente y Paralela en .NET**  

## **1. Dominio del Proyecto: Sistema de Gestión para Concesionarias de Autos 🚗 (SSR Motors)**  
El sistema permitirá administrar la venta y posventa de vehículos en concesionarias, abordando distintos aspectos clave:  

🔹 **ABM de Clientes** (gestión de datos personales, historial de compras).  
🔹 **ABM de Vehículos** (stock, características, precios).  
🔹 **ABM de Ventas** (facturación, métodos de pago, seguimiento).  
🔹 **Gestión de Servicios de Posventa** (mantenimiento, garantías, reclamos).  
🔹 **Reportes y Estadísticas** (rendimiento de ventas, vehículos más vendidos).  

---

## **2. Justificación de Programación Concurrente y Paralela**  
El sistema incluirá procesos intensivos que beneficiarán de la concurrencia y el paralelismo:  

### **📌 Procesos concurrentes y paralelos en el backend**  

1. **Generación de reportes históricos de ventas y servicios**  
   - Procesamiento de grandes volúmenes de datos.  
   - Uso de **Tareas en segundo plano** (Background Services con `Task.Run` y `Parallel.ForEach`).  

2. **Optimización de tiempos de respuesta en consultas complejas**  
   - Uso de **Consultas Asíncronas** con `async/await` en Entity Framework Core.  
   - Reducción del tiempo de carga en listados grandes.  

3. **Simulación de disponibilidad de vehículos en múltiples concesionarias**  
   - Paralelización de consultas a diferentes fuentes de datos.  
   - Uso de **Parallel LINQ (PLINQ)** para filtrar y analizar información.  

4. **Notificaciones automáticas a clientes** (recordatorios de mantenimiento, promociones)  - ** Opcional **
   - Uso de **colas de mensajes (RabbitMQ o Redis)** para evitar bloqueos en la aplicación.  
   - Implementación de **Jobs asíncronos** con `IHostedService`.  

5. **Procesamiento de pagos y verificación de stock en paralelo**  
   - Uso de **Tareas en Paralelo** (`Task.WhenAll`) para ejecutar validaciones simultáneamente.  
   - Asegurar **consistencia de datos** evitando bloqueos en la base de datos.  

---

## **3. Modelo de Datos Inicial**  

### **📌 Entidades principales**  

- **Cliente** (`Id`, `Nombre`, `Apellido`, `Email`, `Teléfono`).  
- **Vehículo** (`Id`, `Marca`, `Modelo`, `Año`, `Precio`, `Stock`).  
- **Venta** (`Id`, `ClienteId`, `VehiculoId`, `Fecha`, `Total`).  
- **ServicioPosventa** (`Id`, `ClienteId`, `TipoServicio`, `Fecha`, `Estado`).  

### **📌 Relaciones**  

- Un **Cliente** puede realizar múltiples **Compras** y solicitar **Servicios de Posventa**.  
- Un **Vehículo** puede ser vendido múltiples veces.  
- Un **Servicio de Posventa** pertenece a un único Cliente.  

---

## **4. Tecnologías Utilizadas**  

### **Frontend (Angular 13+)**  
✅ PrimeNG  
✅ Formularios Reactivos  
✅ Tabla con filtros  
✅ Redux ( https://ngrx.io/)  

### **Backend (.NET 6+)**  
✅ Patrón Repository  
✅ Patrón Service  
✅ AutoMapper  
✅ Entity Framework Core (MySQL)  
✅ Inyección de Dependencias  
✅ **Programación Concurrente y Paralela**  

### **Requerimientos extras**  
Se considerará un plus la implementación de las siguientes tecnologías:  

✅ **Frontend:** Uso de **ngrx-form** para la gestión de formularios. (https://ngrx-forms.readthedocs.io/en/master/)   
✅ **Backend:** Implementación de **Fluent Validation** y **Fluent API** para la validación y configuración de entidades. 

---

## **5. Entregables y Evaluación**  
📌 **Fecha de Entrega:** 📅 *13/06/2025*  
📌 **Modalidad de Entrega:** 📩 *Repositorio en GitHub*  

🔎 **Se evaluará:**  
✔ Correcta implementación de los **ABM**.  
✔ Uso adecuado de **Redux (NGRX)**.  
✔ Implementación de **patrones de diseño** en el backend.  
✔ Uso eficiente de **programación concurrente y paralela**.  
✔ Organización del código y buenas prácticas.  

