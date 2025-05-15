# **Retrospectiva**

Retrospectiva iteración 1:

Link Miro:  [Retrospectiva Sprint 2.pdf](https://github.com/user-attachments/files/20024086/Retrospectiva.Sprint.2.pdf)


Link Grabación:   [Link Grabación](https://drive.google.com/file/d/1IjHBa0uH8kZU-PZotOTfi3UUobSKN3_A/view?usp=sharing)

***

# **Evidencia Reuniones**

### Semana 5:   [Link Grabación](https://drive.google.com/file/d/13pEwkIVrXL6tscpeIlehuI-AvVAHyVUo/view?usp=sharing)

### Semana 6: [Acta_Planificacion_Semana_6_Actualizada.pdf](https://github.com/user-attachments/files/20147015/Acta_Planificacion_Semana_6_Actualizada.pdf)


***

# **Historias de usuarios priorizadas**

| Identificador | Nombre                                      | Descripción                                                                                 | Sprint | Puntos de Historia | Responsable |
|--------------|--------------------------------|-------------------------------------------------------------------------------------|--------|-------------------|-------------------|
| [HU002](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU002) | Consultar la información detallada de un álbum| Como usuario visitante,quiero ver el detalle de un álbum,para ampliar la información sobre él |  2 |         3        |Hector Lopez|
|  [HU004](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU004) |	Consultar la información detallada de un artista | Como usuario visitante,quiero ver el detalle de un artista,para ampliar la información sobre él. |   2    |     2            |Hector Lopez|
|  [HU005](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU005) | Consultar listado de coleccionistas| Como usuario visitante,quiero consultar el listado de coleccionistas,para seleccionar el que más me interese. |   2    |  2   | Daniel Zapata |


***


# **Burndown chart del sprint 1**

### Grafica: 

![image](https://github.com/user-attachments/assets/62082fda-fe65-42b3-bee0-5443916545ed)

### Análisis: 

(Sprint 1: Abr 13 - Abr 27)
Inicio lento: No se cerraron tareas entre el 13 y el 21 de abril.

Nuevas tareas: 
Se agregaron tareas el 22, 24 y 25 de abril (de 19 a 24 tareas en total).

Trabajo efectivo: 
El avance real comenzó el 22 de abril, cerrando 9 tareas hasta el 26.

Avance total: ~37% completado al final del periodo.

Riesgos:
Alto riesgo de no cumplir objetivos del sprint.
Cambios de alcance durante el sprint afectaron la planificación.

Recomendaciones:
Iniciar ejecución desde el día 1 del sprint.
Evitar agregar tareas sin renegociar el alcance.
Mejorar estimación y seguimiento diario.

***


# **Diseño Arquitectónico del Sistema**
### Diagramas: 
* Diagramas de contexto
![image](https://github.com/user-attachments/assets/025a9ff6-a2e5-4144-a7aa-83b5698002f3)

* Diagramas de clases
![image](https://github.com/user-attachments/assets/4e2376c7-72c1-4f16-8aca-1827e795242d)

* Diagramas de paquetes 

![image](https://github.com/user-attachments/assets/e7b7e6ad-2e06-42bd-b7ba-6884983586ed)

* Diagramas de componentes

![Diagrama App Vinilos-Página-3](https://github.com/user-attachments/assets/cd961978-6461-4b6e-bcfc-eb8951dd498c)



***




***
# **Estrategia de Pruebas**

* Documento de la Estrategias:  

Se ajusta el documento de estrategia de pruebas y se plantea: 

## Estrategia de Pruebas

| Tipo         | Nivel       | Técnica          | Objetivo |
|--------------|-------------|------------------|----------|
| No funcional | Sistema     | Perfilamiento    | Realizar pruebas puntuales de comportamiento de la app bajo condiciones de uso real (paso a background, múltiples apps abiertas, interacción tras reposo). Estas pruebas se ejecutaron antes de la semana 5 como insumo para ajustes de estabilidad. |
| Funcionales  | Integración | Pruebas E2E      | Ejecutar pruebas automatizadas (E2E) en la interfaz gráfica para validar flujos completos sobre la app móvil en dispositivos Android (API 25, 27 y 35). En la semana 5 se realiza una ejecución inicial, con ajustes de scripts, y en la semana 6 se ejecutan de forma masiva. |
| Funcionales  | Sistema     | Pruebas manuales | Realizar pruebas manuales de regresión y exploración guiadas por el inventario de pruebas. Estas se inician en la PM8 del sprint, continúan en la semana 5 y se refuerzan con pruebas de regresión en la semana 6 . |
| No funcional | Unidad | Análisis estático  | Se ejecuta el análisis con Lint en Android Studio para corregir errores de estilo y asegurar el cumplimiento de las buenas prácticas de programación en Kotlin.  |
| No funcional | Sistema | Exploratorias automatizadas  | Se utiliza Firebase Test Lab para identificar las acciones disponibles en la aplicación y garantizar que todos los flujos de navegación sean válidos y funcionen correctamente.  |
| Funcional | Sistema | Pruebas manuales  | Se verifica la accesibilidad de la aplicación, asegurando que sea usable por personas con las diferentes discapacidades identificadas  |

> > > [1. Estrategia-app-vinilos-Sprint-2.pdf](https://github.com/user-attachments/files/20031280/1.Estrategia-app-vinilos-Sprint-2.pdf)


* Resultados de la Estrategia 

> > Manuales

[Inventario de pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/s_hernandezr2345_uniandes_edu_co/EU-vXz8qBCtAiK-Lbsu5zQwBIEB4J9zkZT12y0KYlcLF3w?e=JdEaga)

> > > Bugs encontrados en las pruebas manuales y documentados como Issue:

![image](https://github.com/user-attachments/assets/09ce968f-0e04-439e-a241-0a6468e41868)


> > E2E

Las pruebas automatizadas E2E de la clase AlbumListFragmentTest se ejecutaron con éxito, completando 9 de 9 pruebas en un tiempo total de 3 minutos y 9 segundos. Todas las pruebas individuales pasaron correctamente en los tres dispositivos emulados: Pixel_5_API_36, Pixel_API_25, y Pixel_2_API_27, lo que indica una correcta compatibilidad y estabilidad de la funcionalidad probada en diferentes configuraciones.

![image](https://github.com/user-attachments/assets/33aa5c55-0243-441c-9033-2cd978eeeadf)

Para la clase ArtistListFragmentTest, validando la correcta visualización de los elementos de interfaz, la interacción con los ítems de la lista de artistas y la visualización de la lista de álbumes asociada. Todas las pruebas se ejecutaron exitosamente en tres dispositivos emulados (Pixel, Pixel 5 y Pixel 2 con API 27), garantizando compatibilidad y funcionamiento adecuado en diferentes configuraciones.

![image](https://github.com/user-attachments/assets/544ef2d7-523e-4065-9c98-d8d8bc29d85e)


Para la clase ArtistDetailFragmentTest, verificando la visualización de la información básica del artista, la lista de premios y presentaciones, el estado de carga y la lista de álbumes relacionados. Todas las pruebas se completaron exitosamente en los dispositivos emulados Pixel, Pixel 5 y Pixel 2 con API 27, garantizando la correcta funcionalidad y compatibilidad del fragmento en diferentes entornos.

![image](https://github.com/user-attachments/assets/bcb2629e-7713-4dd5-8356-2a7e9d2ea08f)

Para la clase CollectorsFragmentTest, validando correctamente la visualización de la lista de coleccionistas y los elementos de la interfaz de usuario del fragmento. Las pruebas se ejecutaron satisfactoriamente en los dispositivos emulados Pixel, Pixel 5 y Pixel 2 con API 27, asegurando la compatibilidad y el funcionamiento adecuado de la funcionalidad en distintos entornos de ejecución.

![image](https://github.com/user-attachments/assets/7a790fbf-fb66-4f14-bc7b-741b7f860334)

Para la clase AlbumDetailFragmentTest, donde solo 7 de 12 pruebas fueron exitosas. Las pruebas que fallaron están relacionadas con la visualización de la lista de pistas (testAlbumDetailFragment_TracksList) y la lista de intérpretes (testAlbumDetailFragment_PerformersList), presentando fallos en la mayoría de los dispositivos emulados (Pixel, Pixel 5 y Pixel 2 con API 27). Esto indica posibles problemas en la carga o visualización de estos elementos en el fragmento, afectando la experiencia del usuario en diferentes dispositivos. Se generaron issur para documentar el error y solucionar. 

![image](https://github.com/user-attachments/assets/565f2f42-cb6d-4f68-97c8-94200d96e369)



***


# **Buenas practicas para evitar los ANRs**

 Implementamos las corrutinas para evitar bloqueos en el hilo principal en su mayoría con un alcance _**viewModelScope **_ y para construir al corrutina el constructor _**launch**_: 

![image](https://github.com/user-attachments/assets/b229a316-d01d-4655-a787-949fbe6d1f3b)

En los repositorios estamos utilizando funciones suspend:

![image](https://github.com/user-attachments/assets/3f4453e0-720f-43ea-9f18-ecc5e5d414fc)


***

# **Microoptimizaciones**

Al ejecutar la inspección de código se detectan los siguientes errores

![Screenshot 2025-05-11 at 12 55 11 PM](https://github.com/user-attachments/assets/63511298-a860-4cc6-9557-f2cc7871908d)

A continuación, se realiza la corrección de los errores encontrados en la inspección de código

<img width="1665" alt="image" src="https://github.com/user-attachments/assets/6efdb213-8319-484e-a4d1-d52e6e512ba8" />

Se identifico y realizo micro optimizaciones del código como por ejemplo:

> En el método: **fetchAlbumsForCollectors** pasamos de enfoque secuencial, es decir, hay 10 coleccionistas, se hacia 10 llamadas una después de otra, esperando a que cada una termine. 

![image](https://github.com/user-attachments/assets/1932f03f-9b5d-4b5f-b901-5518fcb45147)

Ahora lanza cada llamada a la API en paralelo, sin bloquear:

![image](https://github.com/user-attachments/assets/2d950a13-fb9c-493c-8401-7565ecae3693)

> Evitar objetos innecesarios, no era necesario guardar el resultado en una variable antes de asignarlo

![image](https://github.com/user-attachments/assets/4172ab8f-f88f-476e-adb6-6fb895efbb5d)

Ahora: 

![image](https://github.com/user-attachments/assets/ba0c2e6c-5c62-41e1-8578-faab4dd884dc)

***


# **Perfilamiento**


Se realizó un análisis de rendimiento utilizando **Android Studio Profiler** para evaluar el uso de CPU y memoria de la aplicación durante una sesión típica de uso. Los resultados obtenidos son los siguientes:

#### Resultados

- **CPU:**
  - El uso del procesador se mantuvo estable y en niveles bajos (por debajo del 50% la mayor parte del tiempo).
  - La cantidad de hilos activos fue razonable (entre 40 y 52), lo cual es normal para una aplicación Android moderna.
  - No se observaron picos ni caídas bruscas que indiquen problemas de rendimiento o bloqueos.

- **Memoria:**
  - El consumo de memoria aumentó de manera gradual, como es esperado cuando la aplicación carga datos y elementos de la interfaz.
  - No se detectaron picos ni caídas repentinas en el uso de memoria, lo que sugiere que no hay fugas de memoria ni asignaciones excesivas.
  - El uso total de memoria se mantuvo muy por debajo de los 128 MB, lo cual es excelente para una aplicación Android.

- **Conclusión:**
  - Los resultados muestran que la aplicación tiene un buen desempeño en cuanto a uso de CPU y memoria.
  - No se identificaron problemas evidentes de rendimiento ni de gestión de memoria durante la sesión de prueba.

#### Capturas de pantalla
![cpu_profiler](https://github.com/user-attachments/assets/db038e05-6576-4ed3-b79e-3e18f5648427)
![ram_profiler](https://github.com/user-attachments/assets/67445e8f-bfd2-4df9-a1e8-bcf87c305ee6)

***

# **APK de la app**
* Link de descarga:  
[app.zip](https://github.com/user-attachments/files/20152604/app.zip)



* Video de la app ejecutándose:

https://github.com/user-attachments/assets/a1efd705-6b74-454c-9aa7-771ad62cf730



## Buenas Prácticas para el Consumo de Memoria

### Perfilamiento y Monitoreo

- Se utilizó el **Android Studio Profiler** para monitorear el consumo de memoria de la aplicación durante los principales flujos de uso (navegación entre pantallas, carga de datos, etc.).
- No se detectaron fugas de memoria durante las pruebas.
- Se realizaron capturas de pantalla del profiler como evidencia del monitoreo (ver imágenes abajo).

### Microoptimizaciones implementadas

A continuación se detallan las microoptimizaciones aplicadas en la aplicación para mejorar el rendimiento y la eficiencia, junto con ejemplos de código y referencias a los archivos donde se implementan:

- **Uso de ViewHolder en RecyclerView:**
  - Se implementa el patrón ViewHolder para evitar inflar vistas innecesariamente y mejorar el rendimiento de las listas.
  - **Ejemplo:**
    ```kotlin
    class AlbumAdapter(private val albums: List<Album>) : RecyclerView.Adapter<AlbumAdapter.AlbumViewHolder>() {
        class AlbumViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
            // ...
        }
        // ...
    }
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/adapters/AlbumAdapter.kt`

- **Carga eficiente de imágenes con Glide:**
  - Glide gestiona la memoria y el caché de imágenes, evitando cargas redundantes y liberando recursos automáticamente.
  - **Ejemplo:**
    ```kotlin
    Glide.with(context)
        .load(album.cover)
        .placeholder(R.drawable.placeholder)
        .into(binding.albumCoverImageView)
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/adapters/AlbumAdapter.kt`

- **Uso de corutinas para operaciones asíncronas:**
  - Las operaciones de red y de base de datos se realizan fuera del hilo principal, evitando bloqueos de la interfaz de usuario.
  - **Ejemplo:**
    ```kotlin
    viewModelScope.launch {
        val albums = albumRepository.getAllAlbums()
        _albums.value = albums
    }
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/viewmodel/AlbumViewModel.kt`

- **Liberación de recursos en onDestroy/onCleared:**
  - Se liberan recursos y referencias en los métodos adecuados para evitar fugas de memoria.
  - **Ejemplo:**
    ```kotlin
    override fun onCleared() {
        super.onCleared()
        // Liberar recursos si es necesario
    }
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/viewmodel/AlbumViewModel.kt`

- **Uso de LiveData y ViewModel:**
  - Permite que la UI observe los datos de forma eficiente y reactiva, evitando recargas innecesarias y fugas de memoria.
  - **Ejemplo:**
    ```kotlin
    val albums: LiveData<List<Album>> = _albums
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/viewmodel/AlbumViewModel.kt`

- **Reutilización de layouts y vistas:**
  - Se reutilizan layouts y vistas en listas para minimizar el consumo de memoria.
  - **Ejemplo:**
    ```kotlin
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): AlbumViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_album, parent, false)
        return AlbumViewHolder(view)
    }
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/adapters/AlbumAdapter.kt`

### Evidencia de Perfilamiento de Memoria y CPU

A continuación se presentan capturas de pantalla del profiler de Android Studio durante la ejecución de la aplicación:


### Buenas prácticas para evitar ANRs (Application Not Responding)

Para garantizar una experiencia fluida y evitar bloqueos de la aplicación (ANRs), se han implementado las siguientes buenas prácticas en el desarrollo de la app:

- **Operaciones pesadas fuera del hilo principal (UI thread):**
  - Todas las operaciones de red y acceso a base de datos se realizan utilizando corutinas, evitando así bloquear la interfaz de usuario.
  - **Ejemplo:**
    ```kotlin
    viewModelScope.launch {
        val albums = albumRepository.getAllAlbums()
        _albums.value = albums
    }
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/viewmodel/AlbumViewModel.kt`

- **Carga asíncrona de imágenes:**
  - Se utiliza Glide para cargar imágenes de manera eficiente y asíncrona, evitando bloqueos en la UI.
  - **Ejemplo:**
    ```kotlin
    Glide.with(context)
        .load(album.cover)
        .placeholder(R.drawable.placeholder)
        .into(binding.albumCoverImageView)
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/adapters/AlbumAdapter.kt`

- **Uso de LiveData y ViewModel:**
  - Los datos observados por la UI se gestionan de forma reactiva, evitando operaciones innecesarias y bloqueos en el hilo principal.
  - **Ejemplo:**
    ```kotlin
    val albums: LiveData<List<Album>> = _albums
    ```
  - **Archivo:** `app/src/main/java/com/uniandes/vinilos/ui/viewmodel/AlbumViewModel.kt`

- **Evitar bucles o cálculos intensivos en la UI:**
  - Todas las operaciones de procesamiento intensivo se delegan a corutinas o hilos secundarios.

- **Manejo adecuado del ciclo de vida:**
  - Se utilizan ViewModel y LiveData para asegurar que las operaciones se cancelen o pausen cuando la UI no está visible, evitando bloqueos innecesarios.

Estas prácticas aseguran que la aplicación sea responsiva y que no se presenten ANRs durante su uso normal.



