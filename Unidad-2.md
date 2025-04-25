# **📌Unidad 2: Primitivas de Sincronización y el Modelo de Programación**

### **🔹 1. Comunicación Síncrona**

**Definición:** La **comunicación síncrona** implica que un hilo debe esperar hasta que otro hilo haya terminado su tarea antes de continuar. En otras palabras, los hilos se sincronizan y se bloquean esperando a que otro hilo termine su ejecución.

**Ejemplo en C#:**

Imagina un escenario donde un hilo necesita recibir datos de otro antes de continuar:

```csharp
// Este programa demuestra el uso de hilos en C#.
// Se crea un hilo secundario que ejecuta la función Tarea1,
// mientras que el hilo principal espera a que termine el hilo secundario
// antes de continuar con su ejecución.

using System;
using System.Threading;

class Program
{
    static void Main()
    {
        // Crear un nuevo hilo que ejecutará el método Tarea1.
        Thread t1 = new(Tarea1);
        t1.Start(); // Iniciar el hilo.
        t1.Join();  // Esperar a que el hilo t1 termine.

        // Mensaje del hilo principal después de que Tarea1 haya finalizado.
        Console.WriteLine("Hilo principal después de Tarea1.");
    }

    static void Tarea1()
    {
        // Código que se ejecuta en el hilo secundario.
        Console.WriteLine("Tarea1 está ejecutándose...");
        Thread.Sleep(1000); // Simular un trabajo con una pausa de 1 segundo.
        Console.WriteLine("Tarea1 terminó.");
    }
}

```

En este caso, el hilo principal espera a que `Tarea1` termine antes de continuar, demostrando una ejecución síncrona.

----------

### **🔹 2. Invocación Remota de Procedimientos**

**Definición:** La **invocación remota de procedimientos** (RPC) es el proceso en el que un programa ejecuta una función o procedimiento en otro espacio de direcciones, típicamente en una máquina diferente, y espera una respuesta.

**Ejemplo en C#:**

Aunque en un entorno real de RPC se utilizan bibliotecas como WCF o gRPC, aquí te doy una idea de cómo funcionaría una invocación remota simplificada:

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        string resultado = await InvocarProcedimientoRemoto();
        Console.WriteLine($"Resultado de invocación remota: {resultado}");
    }

    static async Task<string> InvocarProcedimientoRemoto()
    {
        await Task.Delay(1000);  // Simula tiempo de espera en red
        return "Respuesta del servidor remoto";
    }
}

```

----------

### **🔹 3. Semáforos**

**Definición:** Un **semáforo** es una variable que se utiliza para controlar el acceso a recursos compartidos entre varios hilos. Puede tener un valor binario (0 o 1) o múltiple (cuando varios hilos pueden acceder al recurso al mismo tiempo).

**Ejemplo en C#:**

```csharp
using System;
using System.Threading;

class Program
{
    static Semaphore semaforo = new Semaphore(1, 1);  // Un solo hilo puede acceder al recurso

    static void Main()
    {
        Thread t1 = new Thread(AccederRecurso);
        Thread t2 = new Thread(AccederRecurso);

        t1.Start();
        t2.Start();
    }

    static void AccederRecurso()
    {
        semaforo.WaitOne();  // Adquiere el semáforo
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} accediendo al recurso...");
        Thread.Sleep(1000); // Simula trabajo
        semaforo.Release();  // Libera el semáforo
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} terminó su tarea.");
    }
}

```

En este caso, un semáforo garantiza que solo un hilo pueda acceder al recurso al mismo tiempo.

----------

### **🔹 4. Regiones Críticas**

**Definición:** Las **regiones críticas** son secciones del código donde un solo hilo debe acceder a un recurso compartido para evitar condiciones de carrera. Se deben proteger con mecanismos de sincronización como semáforos o bloqueos.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading;

class Program
{
    static object bloqueo = new object();

    static void Main()
    {
        Thread t1 = new Thread(AccederRecursoCritico);
        Thread t2 = new Thread(AccederRecursoCritico);

        t1.Start();
        t2.Start();
    }

    static void AccederRecursoCritico()
    {
        lock (bloqueo)  // Protege la región crítica
        {
            Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} accediendo a la región crítica...");
            Thread.Sleep(1000);  // Simula trabajo
        }
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} terminó su tarea.");
    }
}

```

----------

### **🔹 5. Monitores**

**Definición:** Un **monitor** es un mecanismo de sincronización que permite que un hilo acceda a una región crítica de manera exclusiva. En C#, el `lock` es una forma de monitor, ya que asegura que solo un hilo pueda ejecutar una sección crítica a la vez.

**Ejemplo en C#:**

Ya vimos el uso de `lock` en el ejemplo anterior, el cual actúa como un monitor.

----------

### **🔹 6. Invocación de Servicios, Eventos y Notificaciones**

**Definición:** Los **eventos** y las **notificaciones** se utilizan para la comunicación entre hilos, donde un hilo notifica a otro cuando un evento ha ocurrido.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading;

class Program
{
    static AutoResetEvent evento = new AutoResetEvent(false);  // Evento de notificación

    static void Main()
    {
        Thread t1 = new Thread(EsperarEvento);
        t1.Start();

        // Simula trabajo en el hilo principal
        Thread.Sleep(2000);  
        evento.Set();  // Notifica que el evento ha ocurrido

        t1.Join();
    }

    static void EsperarEvento()
    {
        Console.WriteLine("Esperando evento...");
        evento.WaitOne();  // Espera a que se dispare el evento
        Console.WriteLine("Evento recibido, hilo despertado.");
    }
}

```

---------

### **🔹 7. Introducción a la Programación Paralela y Paralelismo**

**Definición:** El **paralelismo** es el enfoque que permite la ejecución simultánea de varias tareas, aprovechando múltiples núcleos de la CPU. Mientras que la **programación concurrente** permite que varias tareas se intercalen, el paralelismo las ejecuta simultáneamente.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Ejecutando dos tareas de manera paralela
        Task t1 = Task.Run(() => RealizarTrabajo("Tarea 1"));
        Task t2 = Task.Run(() => RealizarTrabajo("Tarea 2"));

        Task.WhenAll(t1, t2).Wait(); // Espera a que ambas tareas finalicen

        Console.WriteLine("Ambas tareas finalizaron.");
    }

    static void RealizarTrabajo(string tarea)
    {
        Console.WriteLine($"{tarea} está comenzando.");
        System.Threading.Thread.Sleep(1000); // Simula trabajo
        Console.WriteLine($"{tarea} terminó.");
    }
}

```

En este ejemplo, las tareas `Tarea 1` y `Tarea 2` se ejecutan **paralelamente**, ya que se aprovechan varios núcleos de la CPU para ejecutarse al mismo tiempo.

----------

### **🔹 8. Objetivos del Procesamiento Paralelo: Speedup y Eficiencia**

**Definición:**

-   **Speedup** es el incremento en la velocidad de ejecución al usar procesamiento paralelo comparado con el secuencial.
    
-   **Eficiencia** es cómo de bien se utilizan los recursos disponibles.
    

**Ejemplo en C#:**

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Stopwatch stopwatch = new Stopwatch();

        // Medir tiempo de ejecución secuencial
        stopwatch.Start();
        EjecutarTrabajoSecuencial();
        stopwatch.Stop();
        long tiempoSecuencial = stopwatch.ElapsedMilliseconds;
        Console.WriteLine($"Tiempo de ejecución secuencial: {tiempoSecuencial} ms");

        // Medir tiempo de ejecución paralelo
        stopwatch.Restart();
        EjecutarTrabajoParalelo().Wait();
        stopwatch.Stop();
        long tiempoParalelo = stopwatch.ElapsedMilliseconds;
        Console.WriteLine($"Tiempo de ejecución paralelo: {tiempoParalelo} ms");

        // Calcular Speedup
        double speedup = (double)tiempoSecuencial / tiempoParalelo;
        Console.WriteLine($"Speedup: {speedup}");
    }

    static void EjecutarTrabajoSecuencial()
    {
        RealizarTrabajo("Trabajo secuencial 1");
        RealizarTrabajo("Trabajo secuencial 2");
    }

    static async Task EjecutarTrabajoParalelo()
    {
        Task t1 = Task.Run(() => RealizarTrabajo("Trabajo paralelo 1"));
        Task t2 = Task.Run(() => RealizarTrabajo("Trabajo paralelo 2"));
        await Task.WhenAll(t1, t2);  // Espera a que ambas tareas finalicen
    }

    static void RealizarTrabajo(string trabajo)
    {
        Console.WriteLine($"{trabajo} está comenzando.");
        System.Threading.Thread.Sleep(1000); // Simula trabajo
        Console.WriteLine($"{trabajo} terminó.");
    }
}

```

En este caso, calculamos el **speedup** comparando el tiempo de ejecución de una versión secuencial y paralela del mismo trabajo.

----------

### **🔹 9. Concepto de Escalabilidad**

**Definición:** La **escalabilidad** es la capacidad de un sistema de manejar el aumento de carga (más tareas o más datos) al agregar más recursos (por ejemplo, más núcleos de CPU). En programación paralela, un sistema escalable debería ser capaz de aumentar su rendimiento conforme aumentan los recursos.

**Ejemplo en C#:**

Aquí no hay un ejemplo directo, pero puedes usar el ejemplo anterior para mostrar cómo el tiempo de ejecución se reduce al utilizar más recursos de CPU (núcleos) al ejecutar tareas en paralelo.

----------

### **🔹 10. Creación, Propiedades y Ciclo de Vida de los Hilos de Concurrencia**

**Definición:** Los **hilos de concurrencia** son unidades de ejecución que se ejecutan de manera independiente. Cada hilo tiene propiedades como su estado, prioridad y ciclo de vida.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        Thread hilo = new Thread(Trabajar);
        hilo.Start();
        Console.WriteLine($"Estado inicial del hilo: {hilo.ThreadState}");
        hilo.Join();  // Espera a que el hilo termine
        Console.WriteLine($"Estado final del hilo: {hilo.ThreadState}");
    }

    static void Trabajar()
    {
        Console.WriteLine("Hilo está trabajando...");
        Thread.Sleep(1000);  // Simula trabajo
    }
}

```

Este ejemplo muestra cómo se crea un hilo, se obtiene su estado, y cómo cambia el estado durante su ciclo de vida. El estado del hilo cambia de **Unstarted** a **Running** y finalmente a **Stopped**.

----------

### **🔹 11. Mecanismos de Sincronización entre Hilos Concurrentes**

**Definición:** Los mecanismos de sincronización son herramientas que permiten coordinar la ejecución de varios hilos para evitar condiciones de carrera al acceder a recursos compartidos.

**Ejemplo en C#:**

Usamos un **Mutex** para sincronizar el acceso entre hilos a una región crítica.

```csharp
using System;
using System.Threading;

class Program
{
    static Mutex mutex = new Mutex();

    static void Main()
    {
        Thread t1 = new Thread(AccederRecurso);
        Thread t2 = new Thread(AccederRecurso);

        t1.Start();
        t2.Start();

        t1.Join();
        t2.Join();
    }

    static void AccederRecurso()
    {
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} esperando para acceder al recurso...");
        mutex.WaitOne();  // Adquiere el mutex
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} accediendo al recurso...");
        Thread.Sleep(1000);  // Simula trabajo
        mutex.ReleaseMutex();  // Libera el mutex
        Console.WriteLine($"{Thread.CurrentThread.ManagedThreadId} terminó su tarea.");
    }
}

```

Aquí usamos un **Mutex** para asegurar que solo un hilo pueda acceder a la región crítica a la vez.

----------

### **🔹 12. Jerarquía de Hilos**

**Definición:** La jerarquía de hilos describe cómo se organizan los hilos en un programa. Un hilo principal puede crear hilos secundarios para realizar tareas paralelas. Estos hilos secundarios pueden ser gestionados de manera independiente.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hilo principal comenzando.");

        Thread t1 = new Thread(TareaSecundaria);
        Thread t2 = new Thread(TareaSecundaria);

        t1.Start();
        t2.Start();

        // Espera que los hilos secundarios terminen antes de continuar
        t1.Join();
        t2.Join();

        Console.WriteLine("Hilo principal terminó.");
    }

    static void TareaSecundaria()
    {
        Console.WriteLine($"Hilo {Thread.CurrentThread.ManagedThreadId} ejecutando tarea secundaria.");
        Thread.Sleep(1000);  // Simula trabajo
    }
}

```

Este ejemplo muestra la **jerarquía de hilos** donde el hilo principal crea dos hilos secundarios (`t1` y `t2`) que realizan tareas paralelas. El hilo principal espera a que ambos hilos terminen antes de finalizar.

----------

## **Cierre y Preguntas**

### ¿Cómo diferencian las primitivas de sincronización como los semáforos y los monitores?

-   **Semáforos** permiten un control de acceso más flexible, permitiendo que varios hilos accedan a recursos al mismo tiempo, mientras que los **monitores** permiten que solo un hilo acceda a la sección crítica a la vez.
    

### ¿Por qué es importante la programación paralela y qué objetivos tiene?

-   La programación paralela busca mejorar la eficiencia y el **speedup**, aprovechando múltiples núcleos de CPU para ejecutar tareas simultáneamente, lo cual es clave en el procesamiento de grandes volúmenes de datos.
    

----------

### **🧠 Mapa Conceptual: Unidad 2 - Primitivas de Sincronización y Modelo de Programación**

```plaintext
                   🧑‍💻 Programación Paralela 🧑‍💻
                           |
        -----------------------------------------
        |                                       |
      🕹️ Procesamiento Paralelo               🚦 Sincronización entre Hilos
        |                                       |
   ⏩ Speedup y Eficiencia                      🔒 Semáforos
        |                                       |
   📈 Escalabilidad                            🔐 Regiones Críticas
        |                                       |
   🧑‍🏭 Creación y Ciclo de Hilos                👨‍🔬 Monitores
        |                                       |
   🏃‍♂️ Propiedades de Hilos                    📲 Eventos y Notificaciones
        |
     🔄 Mecanismos de Sincronización 

```

----------

### **Explicación**

-   **🧑‍💻 Programación Paralela:** Concepto central que aborda la ejecución simultánea de tareas. El paralelismo mejora la eficiencia y el rendimiento al aprovechar múltiples núcleos de la CPU.
    
-   **🕹️ Procesamiento Paralelo:** El uso de procesamiento simultáneo para tareas que pueden ejecutarse en paralelo, maximizando la capacidad de los recursos.
    
-   **🚦 Sincronización entre Hilos:** Coordina la ejecución de los hilos para evitar conflictos de acceso a recursos compartidos, garantizando que los datos no se corrompan.
    
-   **🔒 Semáforos:** Herramientas para controlar el acceso a recursos compartidos, permitiendo que varios hilos interactúen sin interferencias.
    
-   **🔐 Regiones Críticas:** Sección de código donde se deben controlar los accesos concurrentes a recursos compartidos para evitar condiciones de carrera.
    
-   **👨‍🔬 Monitores:** Estructuras que combinan semáforos y regiones críticas para gestionar el acceso a los recursos de manera más fácil y eficiente.
    
-   **📲 Eventos y Notificaciones:** Se utilizan para notificar a los hilos cuando ocurren ciertos eventos, permitiendo la comunicación efectiva entre ellos.
    
-   **📈 Escalabilidad:** La capacidad de un sistema de manejar un aumento en la carga de trabajo agregando más recursos.
    
-   **🏃‍♂️ Creación y Ciclo de Hilos:** Cómo se crean, inician y gestionan los hilos dentro del programa para realizar tareas concurrentes.
    
-   **🔄 Mecanismos de Sincronización:** Herramientas y técnicas utilizadas para coordinar y controlar la ejecución de múltiples hilos concurrentes.
    

----------

