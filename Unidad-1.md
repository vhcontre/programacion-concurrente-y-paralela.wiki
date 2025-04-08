# **📌 Unidad  1: Introducción a la Programación Concurrente**

## **👨‍🏫 1. Motivación de la Programación Concurrente**

Cuando programamos, normalmente estamos acostumbrados a escribir código que se ejecuta **de forma secuencial**. Es decir, una tarea debe **terminar completamente** antes de que comience la siguiente.

Sin embargo, en muchos casos, esta forma de ejecución no es eficiente. Veamos algunos ejemplos:

### **🔹 ¿Cuándo necesitamos concurrencia?**

✅ **Aplicaciones web:** Un servidor maneja múltiples peticiones de usuarios al mismo tiempo.  
✅ **Aplicaciones de escritorio y móviles:** Un programa no debe quedarse "congelado" mientras realiza cálculos.  
✅ **Sistemas en tiempo real:** Juegos, simulaciones, robótica, procesamiento de video.  
✅ **Procesamiento de grandes volúmenes de datos:** Aplicaciones que realizan análisis complejos en paralelo.

### **🔹 Ejemplo en C# (Ejecución Secuencial vs Concurrente)**

**🔴 Ejecución Secuencial (Tareas una tras otra)**

```csharp
using System;
using System.Diagnostics;

class Program
{
    static void Main()
    {
        Stopwatch sw = Stopwatch.StartNew();
        RealizarTareaLenta("Tarea 1");
        RealizarTareaLenta("Tarea 2");
        sw.Stop();
        Console.WriteLine($"Tiempo total: {sw.ElapsedMilliseconds}ms");
    }

    static void RealizarTareaLenta(string nombre)
    {
        Console.WriteLine($"{nombre} iniciada...");
        System.Threading.Thread.Sleep(2000); // Simula una tarea de 2 segundos
        Console.WriteLine($"{nombre} finalizada.");
    }
}

```

⏳ **Tiempo total:** 4 segundos (porque las tareas se ejecutan una tras otra).

**🟢 Ejecución Concurrente (Las tareas se ejecutan en paralelo)**

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        Stopwatch sw = Stopwatch.StartNew();
        Task tarea1 = RealizarTareaLenta("Tarea 1");
        Task tarea2 = RealizarTareaLenta("Tarea 2");

        await Task.WhenAll(tarea1, tarea2);
        sw.Stop();
        Console.WriteLine($"Tiempo total: {sw.ElapsedMilliseconds}ms");
    }

    static async Task RealizarTareaLenta(string nombre)
    {
        Console.WriteLine($"{nombre} iniciada...");
        await Task.Delay(2000); // Simula una tarea de 2 segundos
        Console.WriteLine($"{nombre} finalizada.");
    }
}

```

⏳ **Tiempo total:** 2 segundos (ambas tareas corren simultáneamente).

📌 **Conclusión:** Con concurrencia, reducimos el tiempo de ejecución al aprovechar mejor los recursos.

----------

## **🛠 2. Recursos para Programación Concurrente**

En C# tenemos varias herramientas para manejar concurrencia:

### **🔹 Hilos (`Thread`)**

Un hilo es la unidad más pequeña de ejecución en un programa. Permite ejecutar múltiples tareas al mismo tiempo.

📌 **Ejemplo en C#: Crear y ejecutar hilos**

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        Thread hilo1 = new Thread(() => ImprimirMensaje("Hola desde el hilo 1"));
        Thread hilo2 = new Thread(() => ImprimirMensaje("Hola desde el hilo 2"));

        hilo1.Start();
        hilo2.Start();

        hilo1.Join();
        hilo2.Join();
    }

    static void ImprimirMensaje(string mensaje)
    {
        Console.WriteLine(mensaje);
    }
}

```

📌 **Conclusión:** Con `Thread`, podemos ejecutar código en paralelo, pero tenemos que gestionar la sincronización manualmente.

### **🔹 `Task` y `Parallel`**

✅ `Task`: Es una forma más moderna y flexible de manejar tareas en C#.  
✅ `Parallel.For`: Permite ejecutar bucles en paralelo, aprovechando múltiples núcleos de CPU.

📌 **Ejemplo en C#: Uso de `Parallel.ForEach`**

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        List<int> numeros = new List<int> { 1, 2, 3, 4, 5 };

        Parallel.ForEach(numeros, numero =>
        {
            Console.WriteLine($"Procesando número {numero} en el hilo {Task.CurrentId}");
        });
    }
}

```

📌 **Conclusión:** `Parallel` facilita la ejecución de operaciones en paralelo sin necesidad de manejar hilos manualmente.

----------

## **🔄 3. Interacción entre Procesos en un Programa Concurrente**

Cuando varios procesos corren al mismo tiempo, pueden necesitar **compartir información** o **sincronizarse**. Hay dos formas principales de hacerlo:

### **🔹 Memoria Compartida**

Varios hilos acceden a la misma variable. **Debe manejarse con cuidado** para evitar problemas de concurrencia.

📌 **Ejemplo en C#: Usando `ConcurrentQueue` para memoria compartida**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        ConcurrentQueue<int> cola = new ConcurrentQueue<int>();

        Task productor = Task.Run(() =>
        {
            for (int i = 1; i <= 5; i++)
            {
                cola.Enqueue(i);
                Console.WriteLine($"Producto {i} agregado");
            }
        });

        Task consumidor = Task.Run(() =>
        {
            while (!cola.IsEmpty)
            {
                if (cola.TryDequeue(out int item))
                {
                    Console.WriteLine($"Consumidor procesando: {item}");
                }
            }
        });

        Task.WaitAll(productor, consumidor);
    }
}

```

📌 **Conclusión:** `ConcurrentQueue` permite que varios hilos accedan a la misma estructura sin generar errores.

----------

## **🚨 4. Patologías de los Programas Concurrentes**

Cuando trabajamos con concurrencia, pueden surgir **problemas difíciles de detectar**, como:

🔴 **Condiciones de carrera:** Dos hilos modifican la misma variable al mismo tiempo.  
🔴 **Interbloqueo (Deadlock):** Dos procesos esperan indefinidamente un recurso que el otro bloquea.  
🔴 **Inanición (Starvation):** Un proceso nunca recibe recursos porque otros los acaparan.

📌 **Ejemplo en C#: Evitando condición de carrera con `lock`**

```csharp
using System;
using System.Threading;

class Program
{
    static int contador = 0;
    static object bloqueo = new object();

    static void Incrementar()
    {
        for (int i = 0; i < 1000; i++)
        {
            lock (bloqueo) // Exclusión mutua
            {
                contador++;
            }
        }
    }

    static void Main()
    {
        Thread hilo1 = new Thread(Incrementar);
        Thread hilo2 = new Thread(Incrementar);

        hilo1.Start();
        hilo2.Start();
        hilo1.Join();
        hilo2.Join();

        Console.WriteLine($"Valor final del contador: {contador}");
    }
}

```

📌 **Conclusión:** El uso de `lock` evita que varios hilos modifiquen `contador` al mismo tiempo.

----------

## **🎤 Cierre y Preguntas para la Clase**

### **1️⃣ ¿Qué diferencias encontraron entre la ejecución secuencial y la paralela?**

📌 La ejecución secuencial es más sencilla, pero más lenta.  
📌 La ejecución paralela aprovecha mejor los recursos y es más rápida.

### **2️⃣ ¿Cómo podrían aplicar estos conceptos en aplicaciones reales?**

✅ En servidores web para manejar múltiples peticiones.  
✅ En juegos y simulaciones para procesar múltiples eventos a la vez.


¡Buena pregunta, Víctor! Vamos a desarrollarla en detalle.

----------

## **🔍 3️⃣ ¿Qué dudas tienen sobre `Task` y `Parallel.For`?**

En C#, tenemos varias formas de manejar la concurrencia, y dos de las más comunes son:

1.  **`Task`** (para manejar tareas asincrónicas)
    
2.  **`Parallel.For`** (para ejecutar bucles en paralelo)
    

### **🔹 `Task`: Programación Asincrónica y Concurrente**

✅ `Task` permite ejecutar código en segundo plano sin bloquear el hilo principal.  
✅ Es muy útil para operaciones como llamadas a bases de datos, consultas a APIs, o cálculos pesados.  
✅ Se usa junto con `async` y `await` para una mejor legibilidad.

📌 **Ejemplo en C#: Uso de `Task` para realizar múltiples operaciones en paralelo**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        Task<int> tarea1 = CalcularCuadrado(5);
        Task<int> tarea2 = CalcularCuadrado(10);

        int resultado1 = await tarea1;
        int resultado2 = await tarea2;

        Console.WriteLine($"Cuadrado de 5: {resultado1}");
        Console.WriteLine($"Cuadrado de 10: {resultado2}");
    }

    static async Task<int> CalcularCuadrado(int numero)
    {
        await Task.Delay(2000); // Simula una operación lenta
        return numero * numero;
    }
}

```

📌 **Conclusión:** `Task` permite ejecutar varias operaciones al mismo tiempo y esperar los resultados sin bloquear el programa.

----------

### **🔹 `Parallel.For`: Ejecución de Bucles en Paralelo**

✅ `Parallel.For` permite ejecutar iteraciones de un bucle `for` en paralelo.  
✅ Usa múltiples núcleos del procesador para mejorar el rendimiento en tareas repetitivas.  
✅ Es útil cuando hay muchas operaciones independientes entre sí.

📌 **Ejemplo en C#: Uso de `Parallel.For` para calcular el cuadrado de varios números**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Parallel.For(1, 6, i =>
        {
            Console.WriteLine($"Número: {i}, Cuadrado: {i * i} (Hilo: {Task.CurrentId})");
        });
    }
}

```

📌 **Conclusión:** `Parallel.For` divide automáticamente el trabajo entre los núcleos del procesador, haciendo que el bucle se ejecute más rápido en comparación con un `for` tradicional.

----------

## **🤔 ¿Cuándo usar `Task` y cuándo usar `Parallel.For`?**

📌 **Usa `Task` cuando...**  
✅ Tienes operaciones que pueden tardar y quieres mantener la UI o el servidor respondiendo.  
✅ Necesitas ejecutar tareas en paralelo y esperar sus resultados con `await`.

📌 **Usa `Parallel.For` cuando...**  
✅ Necesitas procesar grandes volúmenes de datos rápidamente.  
✅ Tienes un bucle con muchas iteraciones independientes entre sí.

----------

## **📝 Preguntas Claves**

1.  ¿Por qué `Task` usa `async` y `await`, mientras que `Parallel.For` no?  
    ➝ Porque `Task` maneja operaciones asíncronas, mientras que `Parallel.For` solo distribuye la carga en múltiples hilos.
    
2.  ¿`Parallel.For` siempre es más rápido que un `for` normal?  
    ➝ No siempre. Si el número de iteraciones es bajo o si hay dependencias entre ellas, puede no ser eficiente.
    
3.  ¿Puedo usar `Parallel.For` dentro de una función `async`?  
    ➝ No directamente, porque `Parallel.For` no es asíncrono, sino concurrente. Para tareas asíncronas es mejor `Task`.
    
---------
¡Claro! Aquí tienes el mapa conceptual en formato texto con los emoticones, para que coincida con el texto que te di antes.

----------

### 🗺️ **Mapa Conceptual - Unidad 1: Introducción a la Programación Concurrente**

```
                            +-------------------------------------------+
                            |         Introducción a la Programación   |
                            |                  Concurrente             |
                            +-------------------------------------------+
                                         |
        +-------------------------------+-------------------------------+
        |                               |                               |
  +--------------+              +---------------+               +----------------+
  | 💡 Motivación   |              | 🛠️ Recursos      |               | 🔄 Interacción     |
  | Programación   |              | para Programar|               | entre Procesos  |
  | Concurrente  |              | Concurrente   |               | Concurrentes    |
  +--------------+              +---------------+               +----------------+
        |                               |                               |
 +-----------------+         +-------------------+          +--------------------+
 | ⚠️ Patologías     |         | 🔐 Sincronización    |          | 📬 Comunicación por    |
 | de Programas   |         | por Exclusión     |          | Memoria Compartida  |
 | Concurrentes   |         | Mutua y por       |          | y por Mensajes      |
 +-----------------+         | Condición         |          +--------------------+
        |                     +-------------------+
        |                              |
  +--------------+               +-----------------------+
  | 🔍 Paradigmas   |               | ⚙️ Concurrencia y        |
  | de Resolución|               | Sincronización        |
  | de Programas |               +-----------------------+
  +--------------+                         |
        |                        +--------------------+
        |                        | ➖ Aspectos de         |
        |                        | Programación        |
        |                        | Secuencial          |
        |                        +--------------------+
        |
  +-------------------------------+
  | 📜 Especificación y Semántica    |
  | de la Ejecución Concurrente   |
  +-------------------------------+

```
----------

### 🗺️ **Mapa Conceptual - Unidad 1: Introducción a la Programación Concurrente**

----------

#### **1. Motivación de la Programación Concurrente 💡**

-   **Objetivo:** La programación concurrente permite que múltiples tareas se ejecuten simultáneamente, aprovechando los recursos del sistema y mejorando la eficiencia.
    
-   **Conexión:** A medida que los sistemas se vuelven más complejos, necesitamos ejecutar varias tareas al mismo tiempo para mejorar la velocidad y el rendimiento.
    

----------

#### **2. Recursos para Programación Concurrente 🛠️**

-   **Objetivo:** Herramientas y tecnologías (como hilos, procesos y recursos compartidos) que permiten ejecutar tareas concurrentemente.
    
-   **Conexión:** Los recursos incluyen procesadores multinúcleo, bibliotecas específicas y lenguajes de programación que facilitan la concurrencia.
    

----------

#### **3. Interacción entre Procesos de un Programa Concurrente 🔄**

-   **Objetivo:** En programas concurrentes, los procesos deben comunicarse y compartir datos de manera eficiente y segura.
    
-   **Conexión:** Los procesos pueden interactuar a través de memoria compartida o mediante el paso de mensajes.
    

----------

#### **4. Patologías de Programas Concurrentes ⚠️**

-   **Objetivo:** Errores o problemas que surgen cuando no se manejan correctamente las condiciones de concurrencia.
    
-   **Conexión:** Ejemplos comunes incluyen el **deadlock** (bloqueo mutuo) y las **condiciones de carrera** (race conditions), que afectan el comportamiento de un programa concurrente.
    

----------

#### **5. Sincronización por Exclusión Mutua y por Condición 🔐**

-   **Objetivo:** Los mecanismos de sincronización permiten controlar el acceso a recursos compartidos, evitando problemas como el acceso simultáneo no controlado.
    
-   **Conexión:**
    
    -   **Exclusión mutua:** Asegura que solo un hilo acceda a un recurso a la vez.
        
    -   **Condición:** Sincroniza la ejecución de los hilos para coordinar sus interacciones.
        

----------

#### **6. Comunicación por Memoria Compartida y por Mensajes 📬**

-   **Objetivo:** Los procesos concurrentes pueden comunicarse utilizando memoria compartida o pasándose mensajes.
    
-   **Conexión:**
    
    -   **Memoria compartida:** Varias entidades pueden acceder a la misma memoria para leer y escribir datos.
        
    -   **Mensajes:** Los procesos pueden enviar y recibir mensajes para compartir información de manera más aislada.
        

----------

#### **7. Paradigmas de Resolución de Programas Concurrentes 🔍**

-   **Objetivo:** Los paradigmas como la **Programación Orientada a Hilos** y **Programación por Eventos** se utilizan para resolver problemas concurrentes de manera eficiente.
    
-   **Conexión:** Estos paradigmas definen cómo estructurar un programa para que sus tareas puedan ejecutarse en paralelo de forma coherente.
    

----------

#### **8. Concurrencia y Sincronización ⚙️**

-   **Objetivo:** La concurrencia implica ejecutar múltiples tareas al mismo tiempo, mientras que la sincronización asegura que estas tareas se coordinen correctamente.
    
-   **Conexión:** Sincronizar las tareas concurrentes es esencial para evitar errores y asegurar que el flujo de ejecución sea correcto.
    

----------

#### **9. Aspectos de Programación Secuencial ➖**

-   **Objetivo:** La programación secuencial se refiere a la ejecución de una tarea a la vez, sin concurrencia.
    
-   **Conexión:** Aunque la concurrencia mejora el rendimiento, entender la programación secuencial es fundamental para los fundamentos de programación.
    

----------

#### **10. Especificación y Semántica de la Ejecución Concurrente 📜**

-   **Objetivo:** Definir cómo se especifican y se interpretan las ejecuciones concurrentes.
    
-   **Conexión:** La semántica nos ayuda a entender cómo se comportan los programas concurrentes y las interacciones entre los hilos.
    

----------


