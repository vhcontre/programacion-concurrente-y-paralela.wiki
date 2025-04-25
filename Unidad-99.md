# **📌Unidad 2: Primitivas de Sincronización y el Modelo de Programación**

### **🔹 1. Comunicación Síncrona**

**Definición:** La **comunicación síncrona** implica que un hilo debe esperar hasta que otro hilo haya terminado su tarea antes de continuar. En otras palabras, los hilos se sincronizan y se bloquean esperando a que otro hilo termine su ejecución.

**Ejemplo en C#:**

Imagina un escenario donde un hilo necesita recibir datos de otro antes de continuar:

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        Thread t1 = new Thread(Tarea1);
        t1.Start();
        t1.Join();  // Espera que t1 termine antes de continuar

        Console.WriteLine("Hilo principal después de Tarea1.");
    }

    static void Tarea1()
    {
        Console.WriteLine("Tarea1 está ejecutándose...");
        Thread.Sleep(1000); // Simula trabajo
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

### 🔹 ¿Qué hace el programa en general?

Este programa simula una **invocación a un procedimiento remoto**, como si estuviera llamando a un servidor a través de la red. Lo hace de forma **asíncrona**, utilizando `async` y `await`, y luego muestra la respuesta en la consola.

----------

### 🔹 Análisis línea por línea

```csharp
using System;
using System.Threading.Tasks;

```

-   **`using System;`** importa funcionalidades básicas como entrada/salida (por ejemplo, `Console.WriteLine`).
    
-   **`using System.Threading.Tasks;`** permite usar **tareas asíncronas**, como `Task`, `async`, y `await`.
    

----------

```csharp
class Program
{

```

Define una clase llamada `Program`, que es la entrada principal del programa.

----------

```csharp
    static async Task Main()

```

-   Este es el **punto de entrada** del programa.
    
-   La palabra clave `async` indica que este método ejecuta **código asíncrono**.
    
-   `Task` es el tipo de retorno usado para métodos asíncronos que no devuelven un valor específico (a diferencia de `Task<T>`).
    
-   Desde C# 7.1, se permite que `Main` sea `async`.
    

----------

```csharp
        string resultado = await InvocarProcedimientoRemoto();

```

-   Llama al método `InvocarProcedimientoRemoto()` y **espera su resultado** (usa `await`).
    
-   La ejecución del método `Main` se **suspende** hasta que la tarea finaliza.
    
-   El valor de retorno (un string) se guarda en la variable `resultado`.
    

----------

```csharp
        Console.WriteLine($"Resultado de invocación remota: {resultado}");

```

-   Imprime el resultado en consola, usando **interpolación de cadenas** (`$""`).
    

----------

```csharp
    static async Task<string> InvocarProcedimientoRemoto()

```

-   Define un método asíncrono que retorna un `Task<string>` (una tarea que eventualmente entrega un `string`).
    
-   Simula un llamado a un servidor remoto.
    

----------

```csharp
        await Task.Delay(1000);  // Simula tiempo de espera en red

```

-   Espera 1 segundo (1000 ms) de manera **no bloqueante**.
    
-   Esto representa un **tiempo de respuesta de red simulado** (como si esperara una respuesta del servidor).
    

----------

```csharp
        return "Respuesta del servidor remoto";

```

-   Devuelve una cadena fija, simulando una respuesta desde el servidor.
    

----------

### 🧠 ¿Qué aprendimos?

-   Cómo usar `async` y `await` en C#.
    
-   Cómo simular operaciones asíncronas como llamadas a servidores.
    
-   Cómo escribir un método `Main` asíncrono en una aplicación de consola.
    

----------

### 🧪 Resultado en consola

Después de 1 segundo de espera, el programa imprime:

```
Resultado de invocación remota: Respuesta del servidor remoto

```
----------
>Varios procedimientos remotos en paralelo y simulamos un error del servidor. Procedemos a detallar el programa a continuación:

----------

### ✅ 1. **Varios procedimientos remotos en paralelo**

Usaremos `Task.WhenAll` para lanzar varias tareas al mismo tiempo y esperar sus respuestas.

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        // Lanzar 3 invocaciones remotas en paralelo
        Task<string> t1 = InvocarProcedimientoRemoto("Servidor A", 1000);
        Task<string> t2 = InvocarProcedimientoRemoto("Servidor B", 1500);
        Task<string> t3 = InvocarProcedimientoRemoto("Servidor C", 500);

        string[] resultados = await Task.WhenAll(t1, t2, t3);

        for (int i = 0; i < resultados.Length; i++)
        {
            Console.WriteLine($"Resultado {i + 1}: {resultados[i]}");
        }
    }

    static async Task<string> InvocarProcedimientoRemoto(string nombreServidor, int delay)
    {
        await Task.Delay(delay);
        return $"Respuesta de {nombreServidor} después de {delay} ms";
    }
}

```

### 🔍 ¿Qué hace este código?

-   Lanza 3 tareas **en paralelo**.
    
-   Cada tarea espera un tiempo distinto (simulando servidores con diferentes velocidades).
    
-   Usa `Task.WhenAll` para esperar a que **todas terminen**.
    
-   Luego imprime los resultados.
    

----------

### ❌ 2. **Simular un error del servidor**

Usamos `try-catch` para manejar errores simulados. Aquí una de las tareas lanza una excepción.

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        try
        {
            string resultado = await InvocarProcedimientoRemoto("Servidor X", 1000, true);
            Console.WriteLine($"Resultado exitoso: {resultado}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"¡Error durante la invocación remota! Detalles: {ex.Message}");
        }
    }

    static async Task<string> InvocarProcedimientoRemoto(string nombreServidor, int delay, bool lanzarError)
    {
        await Task.Delay(delay);

        if (lanzarError)
        {
            throw new Exception($"Error al contactar a {nombreServidor}");
        }

        return $"Respuesta de {nombreServidor}";
    }
}

```

### 🔍 ¿Qué pasa aquí?

-   Simula un servidor que **lanza un error** después de un delay.
    
-   El `try-catch` en `Main` captura la excepción y muestra un mensaje de error.
    

----------

>Lanzar **múltiples invocaciones remotas en paralelo**, manejar **errores individualmente**, y cómo mostrar los resultados de cada una, ya sea éxito o fallo.

----------

### 🎓 Explicación paso a paso

### 🧩 ¿Qué aprenderemos aquí?

1.  Cómo **ejecutar múltiples tareas asíncronas en paralelo**.
    
2.  Cómo **manejar errores en tareas individuales sin detener todo el programa**.
    
3.  Cómo mostrar los **resultados exitosos** y los **errores capturados** uno por uno.
    

----------

### 💻 Código explicado

```csharp
using System;
using System.Threading.Tasks;
using System.Collections.Generic;

class Program
{
    // Punto de entrada del programa
    static async Task Main()
    {
        // Lista de nombres de servidores para simular múltiples llamadas
        var servidores = new List<(string nombre, int delay, bool falla)>
        {
            ("Servidor A", 1000, false), // Este responde bien
            ("Servidor B", 1500, true),  // Este lanza un error
            ("Servidor C", 700, false),  // Este responde bien
            ("Servidor D", 1200, true),  // Este lanza un error
            ("Servidor E", 900, false),  // Este responde bien
        };

        // Lista para guardar todas las tareas en paralelo
        var tareas = new List<Task<ResultadoRemoto>>();

        // Iniciar cada tarea asincrónica
        foreach (var servidor in servidores)
        {
            tareas.Add(InvocarProcedimientoRemotoSeguro(servidor.nombre, servidor.delay, servidor.falla));
        }

        // Esperamos a que todas las tareas finalicen
        ResultadoRemoto[] resultados = await Task.WhenAll(tareas);

        // Mostramos los resultados, diferenciando éxito y error
        Console.WriteLine("\n=== RESULTADOS ===");
        foreach (var resultado in resultados)
        {
            if (resultado.Exitoso)
            {
                Console.WriteLine($"✅ {resultado.Servidor}: {resultado.Mensaje}");
            }
            else
            {
                Console.WriteLine($"❌ {resultado.Servidor}: Error -> {resultado.Mensaje}");
            }
        }
    }

    /// <summary>
    /// Estructura que representa el resultado de una invocación remota.
    /// Puede ser exitoso o contener un error.
    /// </summary>
    class ResultadoRemoto
    {
        public string Servidor { get; set; }
        public bool Exitoso { get; set; }
        public string Mensaje { get; set; }
    }

    /// <summary>
    /// Invoca un procedimiento remoto simulado, y captura errores si ocurren.
    /// Siempre devuelve un ResultadoRemoto, exitoso o no.
    /// </summary>
    static async Task<ResultadoRemoto> InvocarProcedimientoRemotoSeguro(string nombreServidor, int delay, bool debeFallar)
    {
        try
        {
            // Simula un retardo (como tiempo de red)
            await Task.Delay(delay);

            // Si debe fallar, lanzamos una excepción
            if (debeFallar)
                throw new Exception("No se pudo establecer conexión");

            // Si no falla, se devuelve una respuesta exitosa
            return new ResultadoRemoto
            {
                Servidor = nombreServidor,
                Exitoso = true,
                Mensaje = $"Respuesta recibida después de {delay} ms"
            };
        }
        catch (Exception ex)
        {
            // En caso de error, devolvemos un resultado con la información del fallo
            return new ResultadoRemoto
            {
                Servidor = nombreServidor,
                Exitoso = false,
                Mensaje = ex.Message
            };
        }
    }
}

```

----------

### 📌 Resultado esperado en consola

```text
=== RESULTADOS ===
✅ Servidor A: Respuesta recibida después de 1000 ms
❌ Servidor B: Error -> No se pudo establecer conexión
✅ Servidor C: Respuesta recibida después de 700 ms
❌ Servidor D: Error -> No se pudo establecer conexión
✅ Servidor E: Respuesta recibida después de 900 ms

```

----------

### ✅ Ventajas de este enfoque

-   **No se cae todo el sistema si un servidor falla**: cada error es controlado.
    
-   **Resultados parciales útiles**: aunque algunas tareas fallen, seguimos obteniendo lo que sí funcionó.
    
-   **Escalabilidad**: puedes agregar más servidores o llamadas sin cambiar la estructura.
    

----------

>Vamos a implementar una mejora realista y muy útil: **reintentar automáticamente** cuando un servidor falla. Esto es algo común en redes inestables o APIs poco confiables.


### 🎯 Objetivo

-   Si una llamada remota falla, **reintentar hasta 3 veces** (con un pequeño retraso entre intentos).
    
-   Si falla las 3 veces, se considera error definitivo.
    
-   Todo debe seguir siendo **asíncrono, limpio y claro**.
    

----------

### 🧑‍🏫 Explicación de la lógica de reintentos

### 🔁 ¿Cómo funciona un reintento?

1.  Se intenta ejecutar una acción.
    
2.  Si falla (lanza excepción), se espera un poco y se intenta de nuevo.
    
3.  Esto se repite hasta que se logre o se alcance el **número máximo de intentos**.
    

----------

### 💻 Código completo con reintentos automáticos

```csharp
using System;
using System.Threading.Tasks;
using System.Collections.Generic;

class Program
{
    static async Task Main()
    {
        var servidores = new List<(string nombre, int delay, bool falla)>
        {
            ("Servidor A", 1000, false),
            ("Servidor B", 1500, true),
            ("Servidor C", 700, false),
            ("Servidor D", 1200, true),
            ("Servidor E", 900, false),
        };

        var tareas = new List<Task<ResultadoRemoto>>();

        foreach (var servidor in servidores)
        {
            // Se intenta con 3 reintentos (máx)
            tareas.Add(InvocarConReintentos(servidor.nombre, servidor.delay, servidor.falla, maxIntentos: 3));
        }

        ResultadoRemoto[] resultados = await Task.WhenAll(tareas);

        Console.WriteLine("\n=== RESULTADOS ===");
        foreach (var resultado in resultados)
        {
            if (resultado.Exitoso)
                Console.WriteLine($"✅ {resultado.Servidor}: {resultado.Mensaje}");
            else
                Console.WriteLine($"❌ {resultado.Servidor}: Error tras {resultado.Intentos} intentos -> {resultado.Mensaje}");
        }
    }

    /// <summary>
    /// Resultado de una invocación remota, exitosa o fallida.
    /// </summary>
    class ResultadoRemoto
    {
        public string Servidor { get; set; }
        public bool Exitoso { get; set; }
        public int Intentos { get; set; }
        public string Mensaje { get; set; }
    }

    /// <summary>
    /// Invoca un procedimiento remoto con lógica de reintentos en caso de fallo.
    /// </summary>
    static async Task<ResultadoRemoto> InvocarConReintentos(string nombreServidor, int delay, bool debeFallar, int maxIntentos)
    {
        int intento = 0;

        while (intento < maxIntentos)
        {
            intento++;

            try
            {
                await Task.Delay(delay);

                if (debeFallar && intento < maxIntentos)
                    throw new Exception("Simulando fallo");  // Falla solo si no es el último intento

                return new ResultadoRemoto
                {
                    Servidor = nombreServidor,
                    Exitoso = true,
                    Intentos = intento,
                    Mensaje = $"Respuesta exitosa después de {delay} ms (intento {intento})"
                };
            }
            catch (Exception ex)
            {
                // Si es el último intento, devolvemos el error
                if (intento == maxIntentos)
                {
                    return new ResultadoRemoto
                    {
                        Servidor = nombreServidor,
                        Exitoso = false,
                        Intentos = intento,
                        Mensaje = ex.Message
                    };
                }

                // Pequeño retraso antes de reintentar
                await Task.Delay(500);
            }
        }

        // Esta parte nunca debería alcanzarse, pero es un fallback por seguridad
        return new ResultadoRemoto
        {
            Servidor = nombreServidor,
            Exitoso = false,
            Intentos = intento,
            Mensaje = "Error desconocido"
        };
    }
}

```

----------

### 🧪 Ejemplo de salida

```text
=== RESULTADOS ===
✅ Servidor A: Respuesta exitosa después de 1000 ms (intento 1)
❌ Servidor B: Error tras 3 intentos -> Simulando fallo
✅ Servidor C: Respuesta exitosa después de 700 ms (intento 1)
❌ Servidor D: Error tras 3 intentos -> Simulando fallo
✅ Servidor E: Respuesta exitosa después de 900 ms (intento 1)

```

----------

### 🧠 ¿Qué aprendimos?

-   Cómo manejar **reintentos automáticos** en llamadas remotas.
    
-   Cómo controlar los **intentos fallidos sin frenar toda la ejecución**.
    
-   Cómo aplicar **patrones robustos y tolerantes a fallos** en sistemas distribuidos.
    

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

