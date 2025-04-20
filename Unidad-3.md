# **📌 Unidad 3: Estructuras Paralelas y Paralelismo de Datos**

**Introducción:** En esta unidad vamos a explorar cómo optimizar las tareas paralelas mediante el uso de estructuras especializadas, bucles paralelos y cómo manejar de forma eficiente los datos en entornos concurrentes. Aprenderemos a manejar tareas paralelas con ciclos paralelos, cómo interrumpirlos de manera controlada, gestionar excepciones, y cómo lidiar con problemas de dependencias y reducción. Finalmente, profundizaremos en las colecciones concurrentes, vitales para manipular datos en aplicaciones multihilo.

----------

### **1. 🌀 Bucles Secuenciales en Tareas Paralelas**

**Explicación:** Un **bucle secuencial** ejecuta cada iteración uno tras otro. Sin embargo, al aplicar tareas paralelas, podemos dividir un bucle en varias tareas independientes que se ejecuten al mismo tiempo, mejorando así el rendimiento general.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        // Secuencial: Imprime los números del 1 al 5
        for (int i = 1; i <= 5; i++)
        {
            Console.WriteLine($"Número secuencial: {i}");
        }

        Console.WriteLine("------------");

        // Paralelo: Ejecuta el mismo bucle en paralelo
        Parallel.For(1, 6, i =>
        {
            Console.WriteLine($"Número paralelo: {i}");
        });
    }
}

```

**Explicación del Código:**

-   **Secuencial:** El primer bucle `for` imprime los números del 1 al 5 uno tras otro.
    
-   **Paralelo:** El bucle `Parallel.For` ejecuta el mismo ciclo de manera paralela, con cada iteración corriendo en un hilo separado.
    

----------

### **2. ⚙️ Evaluación de Performance**

**Explicación:** Evaluar el rendimiento es fundamental para determinar si la programación paralela realmente está proporcionando beneficios. En general, la programación paralela debería hacer que la tarea se ejecute más rápido. Sin embargo, también hay que tener en cuenta el costo de crear y manejar hilos.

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

        // Evaluación de performance secuencial
        stopwatch.Start();
        for (int i = 0; i < 1000000; i++) { }
        stopwatch.Stop();
        Console.WriteLine($"Tiempo secuencial: {stopwatch.ElapsedMilliseconds} ms");

        // Evaluación de performance paralelo
        stopwatch.Restart();
        Parallel.For(0, 1000000, i => { });
        stopwatch.Stop();
        Console.WriteLine($"Tiempo paralelo: {stopwatch.ElapsedMilliseconds} ms");
    }
}

```

**Explicación del Código:**

-   Utilizamos un `Stopwatch` para medir el tiempo de ejecución tanto de un bucle secuencial como paralelo.
    
-   Los resultados nos permitirán comparar los tiempos de ejecución.
    

----------

### **3. 🔄 Ciclo `FOR` Paralelo**

**Explicación:** El ciclo `Parallel.For` permite ejecutar iteraciones de un bucle de forma paralela, donde cada iteración se ejecuta en un hilo diferente. Esto es útil para mejorar el rendimiento en tareas que no dependen entre sí.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Parallel.For(1, 6, i =>
        {
            Console.WriteLine($"Iteración {i} en el hilo {Task.CurrentId}");
        });
    }
}

```

**Explicación del Código:**

-   Cada iteración del ciclo `Parallel.For` se ejecuta de manera independiente en un hilo distinto, lo que permite mayor paralelismo y eficiencia.
    

----------

### **4. ⏸️ Interrupción de `FOR` Paralelo. Manejo de Excepciones**

**Explicación:** Cuando trabajamos con ciclos paralelos, puede surgir la necesidad de interrumpir la ejecución si se cumplen ciertas condiciones, o manejar excepciones para evitar fallos en el programa.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        try
        {
            Parallel.For(1, 6, (i, state) =>
            {
                if (i == 3)
                {
                    Console.WriteLine("Interrumpiendo el ciclo en la iteración 3.");
                    state.Stop(); // Interrumpe el ciclo
                }
                Console.WriteLine($"Iteración {i}");
            });
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}

```

**Explicación del Código:**

-   El ciclo `Parallel.For` se interrumpe en la tercera iteración mediante el uso de `state.Stop()`.
    
-   También se incluye un bloque `try-catch` para manejar cualquier excepción que pueda ocurrir durante la ejecución paralela.
    

----------

### **5. 🔗 Dependencias**

**Explicación:** Las **dependencias** ocurren cuando una tarea depende de los resultados de otra tarea. En programación paralela, debemos gestionar estas dependencias para evitar que un hilo intente acceder a datos que aún no han sido calculados.

**Ejemplo en C#:**

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        int result = 0;

        Parallel.Invoke(
            () => { result += 5; },    // Tarea 1
            () => { result *= 2; }     // Tarea 2, depende de que la tarea 1 termine primero
        );

        Console.WriteLine($"Resultado final: {result}");
    }
}

```

**Explicación del Código:**

-   En este ejemplo, el segundo cálculo depende del resultado del primero, por lo que el orden de ejecución puede afectar el resultado final.
    

----------

### **6. ➗ Reducción**

**Explicación:** La **reducción** es el proceso de combinar los resultados de las tareas paralelas en un único valor. Un ejemplo común es calcular la suma de un conjunto de números.

**Ejemplo en C#:**

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
        int sum = 0;

        Parallel.ForEach(numbers, number =>
        {
            sum += number; // Operación de reducción
        });

        Console.WriteLine($"Suma de los números: {sum}");
    }
}

```

**Explicación del Código:**

-   En este ejemplo, usamos un ciclo `Parallel.ForEach` para sumar los elementos del array de manera paralela.
    

----------

### **7. 🗂️ Colecciones Concurrentes: Utilización y Manejo**

**Explicación:** Las **colecciones concurrentes** son estructuras de datos diseñadas para ser utilizadas por múltiples hilos simultáneamente sin que se presenten problemas de consistencia. Son esenciales para evitar condiciones de carrera al manipular datos compartidos entre hilos.

**Ejemplo en C#:**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        var concurrentQueue = new ConcurrentQueue<int>();

        Parallel.For(0, 10, i =>
        {
            concurrentQueue.Enqueue(i); // Inserta elementos de manera segura
        });

        while (!concurrentQueue.IsEmpty)
        {
            if (concurrentQueue.TryDequeue(out int item))
            {
                Console.WriteLine($"Elemento extraído: {item}");
            }
        }
    }
}

```

**Explicación del Código:**

-   En este ejemplo, usamos `ConcurrentQueue` para almacenar elementos de manera segura en un entorno paralelo.
    
-   `TryDequeue` es utilizado para extraer elementos de la cola sin riesgo de inconsistencias.
    

----------

## **🔚 Cierre y Resumen**

En esta unidad, hemos aprendido sobre los bucles paralelos, cómo medir y evaluar el rendimiento, la interrupción de ciclos paralelos, el manejo de excepciones, dependencias, reducción, y el uso de colecciones concurrentes. Todos estos conceptos son esenciales para escribir programas paralelos que sean eficientes, seguros y escalables.

¡Ahora es el momento de practicar! Con los ejemplos proporcionados y las explicaciones, tienes una base sólida para empezar a implementar programación paralela en tus proyectos.

----------

### **🌐 Mapa Conceptual de la Unidad 3: Estructuras Paralelas y Paralelismo de Datos**

```
                   +-------------------------------+
                   |     Estructuras Paralelas      |
                   |              🌍               |
                   +-------------------------------+
                            |
        +-------------------+-------------------+
        |                                       |
  +-------------+                         +-----------------+
  | Bucles      |                         | Evaluación de   |
  | Secuenciales|                         | Performance      |
  | en Tareas   |                         |   📊            |
  | Paralelas   |                         +-----------------+
  +-------------+                                 |
        |                                       |
  +-------------+                         +-----------------+
  | Ciclo `FOR` |                         | Interrupción de  |
  | Paralelo    |                         | `FOR` Paralelo   |
  | 🔄          |                         | ⏹️              |
  +-------------+                         +-----------------+
        |                                       |
  +-------------+                         +-----------------+
  | Dependencias |                         | Reducción       |
  | 🔗           |                         | ➕               |
  +-------------+                         +-----------------+
                            |
        +-------------------+-------------------+
        |                                       |
  +--------------------+                +------------------------+
  | Colecciones        |                | Mecanismos de          |
  | Concurrentes       |                | Sincronización        |
  | 📚                 |                | entre Hilos           |
  +--------------------+                +------------------------+

```

----------

### **Explicación del Mapa Conceptual con Emoticones:**

1.  **Estructuras Paralelas 🌍**: Aquí se encuentra el concepto central, que abarca todos los temas relacionados con las estructuras que permiten ejecutar tareas de manera paralela y concurrente.
    
2.  **Bucles Secuenciales en Tareas Paralelas 🔄**: Compara cómo se ejecutan los bucles de manera secuencial versus de forma paralela.
    
3.  **Evaluación de Performance 📊**: Este concepto aborda cómo medir el rendimiento de las tareas paralelas en comparación con las secuenciales.
    
4.  **Ciclo `FOR` Paralelo 🔄**: Aprende cómo utilizar el ciclo `Parallel.For` para ejecutar las iteraciones de manera paralela.
    
5.  **Interrupción de `FOR` Paralelo ⏹️**: Controla la ejecución de ciclos paralelos, permitiendo interrumpir o manejar excepciones dentro de un ciclo paralelo.
    
6.  **Dependencias 🔗**: Analiza cómo las tareas paralelas pueden depender unas de otras para poder ejecutarse correctamente.
    
7.  **Reducción ➕**: Trata de cómo combinar los resultados de varias tareas paralelas en un solo valor, como la suma de un conjunto de elementos.
    
8.  **Colecciones Concurrentes 📚**: Son estructuras de datos diseñadas para ser manipuladas de manera segura y eficiente por múltiples hilos en paralelo.
    
9.  **Mecanismos de Sincronización entre Hilos 🔒**: Aborda cómo controlar el acceso a recursos compartidos cuando se ejecutan múltiples hilos concurrentemente.
    
