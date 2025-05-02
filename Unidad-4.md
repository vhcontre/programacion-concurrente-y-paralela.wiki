# **📌 Unidad 4: Diseño de Patrones para Programación Concurrente**

## 🔹 **Definición e Introducción a Patrones de Diseño**

En la programación concurrente, los **patrones de diseño** son soluciones reutilizables que nos ayudan a resolver problemas comunes que surgen cuando trabajamos con múltiples hilos o tareas concurrentes. Estos patrones nos permiten estructurar nuestro código de forma más eficiente, reducir el riesgo de errores y mejorar el rendimiento.

Los patrones de diseño proporcionan una guía sobre cómo organizar la interacción entre los diferentes componentes de un sistema concurrente, haciendo que el código sea más claro y fácil de mantener.

----------

## 🔹 **💡 Patrón "Pipeline"**

El **Patrón Pipeline** es utilizado cuando los datos necesitan ser procesados en una serie de etapas. Cada etapa en el pipeline procesa una parte de los datos y pasa el resultado a la siguiente etapa.

Este patrón es especialmente útil cuando tenemos un flujo de trabajo que puede dividirse en varios pasos, y cada paso puede ejecutarse en paralelo, independientemente de los demás.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Paso 1: Generar datos
        var data = new int[] { 1, 2, 3, 4, 5 };

        // Paso 2: Procesar datos en paralelo (Pipeline)
        var processedData = Task.WhenAll(data.Select(d => Task.Run(() => ProcessData(d))));

        // Esperamos que todos los pasos de procesamiento terminen
        processedData.Wait();
        Console.WriteLine("Procesamiento completado.");
    }

    static int ProcessData(int data)
    {
        // Simulación de procesamiento
        Console.WriteLine($"Procesando {data}...");
        return data * 2;
    }
}

```

Este ejemplo demuestra cómo se pueden procesar datos en paralelo usando el patrón Pipeline, donde cada dato se procesa de manera independiente y luego se pasa a la siguiente etapa de procesamiento.

----------

### ¿Qué es el patrón Pipeline?

Es un patrón de diseño que divide el procesamiento de datos en una serie de etapas independientes, donde la salida de una etapa puede ser la entrada de la siguiente. Aunque tradicionalmente estas etapas están encadenadas, aquí usamos tareas paralelas para procesar cada elemento individualmente, lo cual es una **forma concurrente del pipeline**.

----------

### Paso a paso del código

```csharp
var data = new int[] { 1, 2, 3, 4, 5 };

```

🔹 **Paso 1: Fuente de datos**

-   Se declara un arreglo de enteros que actúa como datos de entrada.
    
-   Esto simula, por ejemplo, elementos que deben ser procesados uno a uno.
    

----------

```csharp
var processedData = Task.WhenAll(
    data.Select(d => Task.Run(() => ProcessData(d)))
);

```

🔹 **Paso 2: Lanzar tareas paralelas**

-   `data.Select(...)` transforma cada número en una tarea asíncrona con `Task.Run`.
    
-   `ProcessData(d)` simula el procesamiento de cada elemento.
    
-   `Task.WhenAll(...)` espera que **todas las tareas se completen** y devuelve un arreglo de resultados.
    
-   Aquí estamos aplicando un pipeline _en paralelo_: cada tarea representa una etapa independiente del procesamiento.
    

----------

```csharp
processedData.Wait();

```

🔹 **Paso 3: Esperar el resultado**

-   `Wait()` bloquea el hilo principal hasta que todas las tareas finalicen.
    

----------

```csharp
foreach (var result in processedData.Result)
{
    Console.WriteLine($"Resultado: {result}");
}

```

🔹 **Paso 4: Mostrar los resultados**

-   Se recorren los resultados devueltos por las tareas y se imprime cada uno.
    
-   La propiedad `.Result` accede a los valores retornados por cada tarea.
    

----------

```csharp
static int ProcessData(int data)
{
    Console.WriteLine($"Procesando {data}...");
    return data * 2;
}

```

🔹 **Paso 5: Función de procesamiento**

-   Simula una operación sobre los datos (multiplicación por 2).
    
-   Imprime por consola qué dato está siendo procesado.
    

----------

### ¿Qué logramos con esto?

-   **Paralelismo**: Cada elemento del array se procesa en su propia tarea.
    
-   **Escalabilidad**: Aprovecha varios núcleos del CPU si están disponibles.
    
-   **Simplicidad**: Aunque no hay múltiples etapas, cada tarea actúa como una "etapa" autónoma del pipeline.
    

----------

### ¿Podría mejorarse?

Un pipeline más realista podrías tener:

-   Múltiples etapas encadenadas (por ejemplo, map → filter → reduce).
    
-   Uso de `TPL Dataflow` o `Channels` en lugar de solo `Task.WhenAll`.
    

Perfecto. Vamos a llevar el ejemplo anterior a un **pipeline encadenado más realista**, simulando **múltiples etapas de procesamiento** (como las que podrías encontrar en procesamiento de datos, imágenes, o flujo de eventos). Luego, más adelante, podemos profundizar en el patrón **Dataflow**.

----------

### 🏗️ Pipeline Realista con Tareas Encadenadas en C#

Cada dato pasará por **tres etapas secuenciales**, pero cada dato se procesa en paralelo con respecto a los demás.

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        var datos = new int[] { 1, 2, 3, 4, 5 };

        // Ejecutar el pipeline para cada dato en paralelo
        var resultados = await Task.WhenAll(
            datos.Select(async dato =>
            {
                var etapa1 = await Etapa1Async(dato);
                Console.WriteLine($"Dato {dato} → Etapa 1: {etapa1}");

                var etapa2 = await Etapa2Async(etapa1);
                Console.WriteLine($"Dato {dato} → Etapa 2: {etapa2}");

                var etapa3 = await Etapa3Async(etapa2);
                Console.WriteLine($"Dato {dato} → Etapa 3 (resultado final): {etapa3}");

                return etapa3;
            })
        );

        Console.WriteLine("\n=== Resultados finales ===");
        foreach (var resultado in resultados)
        {
            Console.WriteLine($"Resultado: {resultado}");
        }
    }

    static Task<int> Etapa1Async(int valor)
    {
        // Suma 1 al valor
        return Task.FromResult(valor + 1);
    }

    static Task<int> Etapa2Async(int valor)
    {
        // Multiplica por 2
        return Task.FromResult(valor * 2);
    }

    static Task<int> Etapa3Async(int valor)
    {
        // Resta 3
        return Task.FromResult(valor - 3);
    }
}


```

----------

### Detalle de la operación concurrente

1.  **Paralelismo entre datos**: Cada dato se procesa en su propia cadena de tareas.
    
2.  **Secuencia dentro del pipeline**: Las etapas se ejecutan en orden para cada dato (Etapa 1 → Etapa 2 → Etapa 3).
    
3.  **Task.WhenAll(...)** espera que todos los flujos de datos finalicen.
    

----------

### Ejemplo visual del flujo:

```
2 --> Etapa1 (2+1 = 3)
   --> Etapa2 (3*2 = 6)
   --> Etapa3 (6-3 = 3)

```

Esto se hace para todos los datos al mismo tiempo, pero cada uno sigue esa misma cadena.






## 🔹 **🔄 Patrón "Dataflow"**

El **Patrón Dataflow** es similar al patrón Pipeline, pero más general. Aquí, los datos fluyen a través de varios nodos (procesos o tareas) y son procesados de forma independiente. Este patrón es útil cuando necesitamos que varias tareas puedan consumir los mismos datos, pero a la vez, puedan ejecutarse de forma independiente.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Crear una colección de datos
        var data = new int[] { 1, 2, 3, 4, 5 };

        // Tareas paralelas para procesar los datos con Dataflow
        var tasks = data.Select(d => Task.Run(() => ProcessData(d)));

        // Esperar que todas las tareas se completen
        Task.WhenAll(tasks).Wait();

        Console.WriteLine("Procesamiento completo.");
    }

    static void ProcessData(int data)
    {
        Console.WriteLine($"Procesando {data}...");
    }
}

```

En este ejemplo, cada elemento de la colección es procesado de manera independiente utilizando el patrón Dataflow. Las tareas se ejecutan en paralelo y permiten un flujo eficiente de datos.

----------

## 🔹 **🚀 Incrementando el Paralelismo Utilizando el Patrón Pipeline y Dataflow**

Al aplicar los patrones Pipeline y Dataflow, podemos incrementar el paralelismo al dividir las tareas en unidades más pequeñas y ejecutarlas de manera concurrente. Al incrementar el paralelismo, podemos mejorar el rendimiento y reducir el tiempo de procesamiento.

En el caso del patrón **Pipeline**, cada etapa puede ser ejecutada en paralelo, lo que nos permite aumentar la eficiencia del procesamiento de datos. En el caso del patrón **Dataflow**, podemos realizar tareas independientes y concurrentes en diferentes nodos.

----------

## 🔹 **👥 Uso de Estructuras de Datos Concurrentes**

Cuando trabajamos con programación concurrente, es esencial usar **estructuras de datos concurrentes** que permitan el acceso seguro desde múltiples hilos. Ejemplos comunes de estas estructuras son las **colas concurrentes** (como `ConcurrentQueue`) y los **diccionarios concurrentes** (`ConcurrentDictionary`).

Estas estructuras nos permiten manejar la sincronización de manera eficiente, sin tener que preocuparnos por los bloqueos manuales.

**Ejemplo de uso de `ConcurrentQueue`:**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        var queue = new ConcurrentQueue<int>();
        
        // Insertar elementos en la cola concurrente
        for (int i = 0; i < 10; i++)
        {
            queue.Enqueue(i);
        }

        // Procesar elementos en paralelo
        var tasks = new Task[10];
        for (int i = 0; i < 10; i++)
        {
            tasks[i] = Task.Run(() => ProcessQueue(queue));
        }

        Task.WhenAll(tasks).Wait();
        Console.WriteLine("Procesamiento completado.");
    }

    static void ProcessQueue(ConcurrentQueue<int> queue)
    {
        if (queue.TryDequeue(out var item))
        {
            Console.WriteLine($"Procesando {item}...");
        }
    }
}

```

En este ejemplo, estamos utilizando una `ConcurrentQueue` para almacenar y procesar elementos de forma segura desde múltiples hilos.

----------

## 🔹 **📦 Patrón Productor-Consumidor**

El **Patrón Productor-Consumidor** es un patrón clásico en la programación concurrente donde hay un productor que genera datos y un consumidor que los procesa. Entre el productor y el consumidor hay una **cola** (o buffer), que almacena los elementos hasta que el consumidor pueda procesarlos.

Este patrón es útil cuando hay una desaceleración en el procesamiento y el productor sigue generando datos a un ritmo más rápido que el consumidor.

**Ejemplo en C#:**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        var queue = new BlockingCollection<int>();
        
        // Crear y ejecutar el productor
        var producer = Task.Run(() => Produce(queue));
        
        // Crear y ejecutar el consumidor
        var consumer = Task.Run(() => Consume(queue));

        await Task.WhenAll(producer, consumer);
    }

    static void Produce(BlockingCollection<int> queue)
    {
        for (int i = 0; i < 10; i++)
        {
            queue.Add(i);
            Console.WriteLine($"Productor ha agregado {i}.");
            Thread.Sleep(500);
        }
        queue.CompleteAdding();
    }

    static void Consume(BlockingCollection<int> queue)
    {
        foreach (var item in queue.GetConsumingEnumerable())
        {
            Console.WriteLine($"Consumidor está procesando {item}.");
            Thread.Sleep(1000);
        }
    }
}

```

En este ejemplo, el **Productor** agrega elementos a la **BlockingCollection** y el **Consumidor** los procesa, uno a uno. La **BlockingCollection** garantiza que los elementos sean manejados de manera segura.

----------

## 🔹 **🧩 Patrón "Map-Reduce"**

El **Patrón Map-Reduce** es utilizado para dividir tareas grandes en subtareas pequeñas que pueden ser procesadas en paralelo. Una vez procesadas las subtareas, los resultados se combinan (reduce) para obtener el resultado final. Es ideal para procesamiento de grandes volúmenes de datos, como análisis de datos y procesamiento de texto.

**Ejemplo en C#:**

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        var data = new int[] { 1, 2, 3, 4, 5 };

        // Paso 1: Mapeo (cada número se multiplica por 2)
        var mappedData = data.AsParallel().Select(x => x * 2);

        // Paso 2: Reducción (sumar todos los resultados)
        var result = mappedData.Sum();

        Console.WriteLine($"Resultado final de Map-Reduce: {result}");
    }
}

```

En este ejemplo, aplicamos el patrón Map-Reduce en dos pasos: **Map** (multiplicamos los elementos por 2) y **Reduce** (sumamos los resultados).

----------

## **🗺️ Mapa Conceptual de la Unidad 4: Diseño de Patrones para Programación Concurrente**

```
                     +---------------------------------------+
                     |   Diseño de Patrones para Programación|
                     |            Concurrente               |
                     +---------------------------------------+
                                   |
             +---------------------+---------------------+
             |                                           |
   +-----------------+                          +----------------+
   |  Patrón Pipeline|                          |   Patrón Dataflow|
   |       ⏳         |                          |      🔄          |
   +-----------------+                          +----------------+
             |                                           |
   +------------------+                          +----------------+
   | Incrementando el |                          | Uso de Estructuras|
   | Paralelismo      |                          | Concurrentes      |
   |   🚀             |                          |    📚            |
   +------------------+                          +----------------+
                                   |
                   +-------------------------------+
                   | Patrón Productor-Consumidor    |
                   |            👥                   |
                   +-------------------------------+
                                   |
                  +----------------------------------+
                  |       Patrón Map-Reduce         |
                  |              🧩                 |
                  +----------------------------------+

```

----------

### **🗺️ Mapa Conceptual Detallado**

**Diseño de Patrones para Programación Concurrente**  
Este es el concepto principal de la unidad, que cubre la utilización de patrones específicos para gestionar la programación concurrente de manera más eficiente y organizada.

----------

#### **1. Patrón "Pipeline" ⏳**

-   **Objetivo:** Este patrón ayuda a organizar las tareas de procesamiento en etapas que pueden ejecutarse en paralelo.
    
-   **Conexión con la unidad:** Ayuda a mejorar la eficiencia del procesamiento de datos cuando el flujo de trabajo puede dividirse en pasos independientes.
    

----------

#### **2. Patrón "Dataflow" 🔄**

-   **Objetivo:** Similar al patrón "Pipeline", pero más flexible. Aquí, los datos fluyen a través de múltiples nodos que realizan tareas independientes en paralelo.
    
-   **Conexión con la unidad:** Facilita el diseño de sistemas donde varias tareas concurrentes consumen y producen datos sin depender unas de otras.
    

----------

#### **3. Incrementando el Paralelismo 🚀**

-   **Objetivo:** El paralelismo se incrementa utilizando los patrones mencionados ("Pipeline" y "Dataflow"), ya que al dividir las tareas en pasos o nodos más pequeños, podemos ejecutar más operaciones de manera concurrente.
    
-   **Conexión con la unidad:** Cuando incrementamos el paralelismo, aprovechamos mejor los recursos del sistema y reducimos el tiempo de ejecución al realizar tareas simultáneamente.
    

----------

#### **4. Uso de Estructuras Concurrentes 📚**

-   **Objetivo:** Las estructuras de datos concurrentes como `ConcurrentQueue`, `BlockingCollection` y `ConcurrentDictionary` permiten un acceso seguro desde múltiples hilos sin necesidad de bloqueos manuales.
    
-   **Conexión con la unidad:** Permite manejar los datos de manera eficiente cuando estamos trabajando con múltiples hilos y tareas paralelas, ayudando a evitar errores de concurrencia.
    

----------

#### **5. Patrón Productor-Consumidor 👥**

-   **Objetivo:** Separa las responsabilidades de generar datos (productor) y procesarlos (consumidor). Utiliza una cola para almacenar datos que el consumidor procesará.
    
-   **Conexión con la unidad:** Este patrón permite gestionar el flujo de datos de manera concurrente, manteniendo el sistema eficiente cuando la producción y el consumo de datos ocurren a diferentes ritmos.
    

----------

#### **6. Patrón "Map-Reduce" 🧩**

-   **Objetivo:** Divide una tarea en subtareas pequeñas que se ejecutan en paralelo (Map) y luego combina los resultados (Reduce) para obtener el resultado final.
    
-   **Conexión con la unidad:** Es muy útil cuando necesitamos procesar grandes volúmenes de datos y queremos distribuir ese trabajo de manera paralela, aprovechando al máximo los recursos del sistema.
    

----------

### **Conexión General entre los Conceptos:**

1.  **Patrones de Diseño Concurrentes**  
    Los patrones "Pipeline", "Dataflow", "Productor-Consumidor" y "Map-Reduce" están relacionados entre sí porque todos abordan cómo organizar y manejar tareas concurrentes para aprovechar mejor el paralelismo en la programación.
    
2.  **Incremento del Paralelismo y Estructuras Concurrentes**  
    Incrementar el paralelismo con los patrones mencionados también va de la mano con el uso de estructuras de datos concurrentes, como las colas concurrentes, que permiten un acceso eficiente a los datos de manera segura entre los hilos.
    
3.  **Reducción de Complejidad**  
    Usar estos patrones ayuda a reducir la complejidad del código y hace que el procesamiento concurrente sea más fácil de gestionar y escalar, especialmente cuando se trata de manejar grandes volúmenes de datos o realizar tareas simultáneas.