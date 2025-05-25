# **Retrospectiva**

Retrospectiva iteración 2:

Link Miro:   [Retrospectiva Iteracion II.pdf](https://github.com/user-attachments/files/20276029/Retrospectiva.Iteracion.II.pdf)


Link Grabación:  [Link Video](https://drive.google.com/file/d/1_tmwZ85pGwPhy0t2Nv62YGkgxQ7enj2z/view?usp=sharing)

***

# **Evidencia Reuniones**

### Semana 7:   [Link video](https://drive.google.com/file/d/1xDz-f0pbGMCzx79RZd_MDSLKwFvAwDWu/view?usp=sharing)

### Semana 8: [Link video](https://drive.google.com/file/d/150v7spGXkWqA-Hw5gc0-Rpb7vR5cYXpP/view?usp=sharing)

***

# **Historias de usuarios priorizadas**

| Identificador | Nombre                                      | Descripción                                                                                 | Sprint | Puntos de Historia | Responsable |
|--------------|--------------------------------|-------------------------------------------------------------------------------------|--------|-------------------|-------------------|
|  [HU007](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU007) | Crear un álbum| Como coleccionista quiero agregar un álbum al listado. |  3     |         3        |Héctor López|
|  [HU010](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU010) | Agregar artistas favoritos|  Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales|    3   |       3          |Eduard Bernal |
|  [HU011](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU011) | Agregar álbum a coleccionista|  Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo.|    3   |       3          |Daniel Zapata |

***

# **Burndown chart del sprint 2**

### Grafica: 
![image](https://github.com/user-attachments/assets/eabf06ec-4f37-418b-bfe9-a803da29a2d8)

### Análisis: 

Sprint 2: Abr 27 – May 11

Inicio moderado:
Se comenzó con 17 tareas el 27 de abril y se completaron 6 en los primeros dos días.

Nuevas tareas:
Se agregaron tareas de forma significativa entre el 30 de abril y el 1 de mayo, pasando de ~20 a 36 tareas (cambio fuerte en el alcance del sprint).

Trabajo efectivo:
Entre el 6 y el 10 de mayo se cerraron varias tareas. El avance fue notable en esa última semana.

Avance total:
Cierre de aproximadamente 26 tareas de unas 38 (~68% completado).

Riesgos:

Se agregaron muchas tareas después de iniciado el sprint, lo que alteró el plan original.

La primera semana tuvo muy poco avance, lo cual concentró el trabajo en los últimos días.

Recomendaciones:

Estabilizar el backlog antes del inicio del sprint.

Evitar aumentos bruscos de alcance después del día 2.

Reforzar la ejecución desde la primera semana para distribuir mejor el esfuerzo.

Asegurar que cada historia esté bien definida y estimada antes del sprint.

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

# **Estrategia de Pruebas**

| Tipo         | Nivel       | Técnica          | Objetivo |
|--------------|-------------|------------------|----------|
| No funcional | Sistema     | Perfilamiento    | Realizar pruebas puntuales de comportamiento de la app bajo condiciones de uso real (paso a background, múltiples apps abiertas, interacción tras reposo). Estas pruebas se ejecutaron antes de la semana 5 como insumo para ajustes de estabilidad. |
| Funcionales  | Integración | Pruebas E2E      | Ejecutar pruebas automatizadas (E2E) en la interfaz gráfica para validar flujos completos sobre la app móvil en dispositivos Android (API 25, 27 y 35). En la semana 5 se realiza una ejecución inicial, con ajustes de scripts, y en la semana 6 se ejecutan de forma masiva. |
| Funcionales  | Sistema     | Pruebas manuales | Realizar pruebas manuales de regresión y exploración guiadas por el inventario de pruebas. Estas se inician en la PM8 del sprint, continúan en la semana 5 y se refuerzan con pruebas de regresión en la semana 6 . |
| No funcional | Unidad | Análisis estático  | Se ejecuta el análisis con Lint en Android Studio para corregir errores de estilo y asegurar el cumplimiento de las buenas prácticas de programación en Kotlin.  |
| No funcional | Sistema | Exploratorias automatizadas  | Se utiliza Firebase Test Lab para identificar las acciones disponibles en la aplicación y garantizar que todos los flujos de navegación sean válidos y funcionen correctamente.  |
| Funcional | Sistema | Pruebas manuales  | Se verifica la accesibilidad de la aplicación, asegurando que sea usable por personas con las diferentes discapacidades identificadas  |

* Documento de la Estrategias:   [1. Estrategia-app-vinilos-spritn3.pdf](https://github.com/user-attachments/files/20218685/1.Estrategia-app-vinilos-spritn3.pdf)


> > ## 🗣️ Pruebas de Manuales 

[Inventario de pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/s_hernandezr2345_uniandes_edu_co/EU-vXz8qBCtAiK-Lbsu5zQwBIEB4J9zkZT12y0KYlcLF3w?e=JdEaga)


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


__

> > Pruebas de reconocimiento 

Las pruebas de reconocimiento son esenciales en el desarrollo de aplicaciones móviles, ya que permiten evaluar el comportamiento de la aplicación ante situaciones aleatorias y no planificadas. Herramientas como Monkey de Android y Firebase Test Lab Robo generan eventos aleatorios que simulan la interacción del usuario, lo que ayuda a detectar fallos y comportamientos inesperados. Este tipo de pruebas contribuye significativamente a garantizar la robustez y estabilidad de la aplicación, mejorando la experiencia del usuario al asegurar su correcto funcionamiento en una amplia variedad de escenarios.

Pruebas aleatorias con Monkey y ADB
A continuación, se presenta un video demostrativo de una sesión de pruebas de reconocimiento utilizando la herramienta Monkey, junto con el log de ejecución correspondiente. Este material evidencia cómo se inyectan eventos aleatorios en la aplicación y cómo esta responde ante ellos, ofreciendo una visión clara de su rendimiento y comportamiento bajo condiciones impredecibles.


https://github.com/user-attachments/assets/e5f90b71-3624-4173-be4d-8ba8c0b9e16d




> > Firebase TestLab Robo

Creamos un escenario de prueba en Firebase test lab en un dispositivo Pixel 5, nivel de API 30. Se ejecuto una prueba de reconocimiento de 2 minutos, a continuación, se muestra el video de la ejecución y se adjunta el grafico de rastreo:

![image](https://github.com/user-attachments/assets/49ad64df-a1ce-4036-ac06-a4c2b8a0b708)


https://github.com/user-attachments/assets/1030fcd0-d0c7-40d3-b2a2-f87599400fd6

[Grafico de rastreo](https://ff567a491ece46ec1560cc802648f15423c228a55e11372e38f080b-apidata.googleusercontent.com/download/storage/v1/b/test-lab-jziw0n1mmt2xa-w3a354tsiqqsu/o/web-build_20250523_gpxo%2Fredfin-30-en_US-portrait%2Fartifacts%2Foutput%2Fsitemap.png?jk=AVJhS7t5rlHIjP_huhzXoXOQlocHHcPrzwI20BThsXGUU670DH0p2-wTRjLhQoQwjNgnd7LYr8s9GrscGUTOqbkhuftza0133UcfBT0hjo89f-fYpFoidVu46NJda1h5KTyTYaqo4mdBcabX5AR2yCBiA3BWFsOQbr-r7IfuQPe5g2NNpFzPfD_WakcZPX7_ihAWwju6N4UTrfofEvCoXd-Mz0a5EidBXDm1R0RnyR3e70HZonTzYU35SzQOuvjAd0yfOyFuumMnZ9xhIx8n_oJx0dif11A_KX-E9WAAw7Z94OGxsPp_WgljU-GoXueOusFWLnGQB_x63PbnOwhUeAEzifV_koOziAkQgepQjFH49AfZ_vU83EFrC6rjnvlcf0wh4IIKYmoFS1c1X-kkPwvbewmk_oNEbDO9Pzv0lAACoWrNpPF3k7m1_PAGLGsLat1i7PW33DErI-iM8AqLgT73N3yKB0vk_GgjVhkzB4_mY2Q3zujTaTzq0m-rNdvkuEVX1gvtpgjAxdqFBI3Msc1i0NGLsOpriSfdxu9xtYHDQcH2WC13_sG5JKeW_VJU4RUh4ctHYvkqFTePOFoUnBDtIky4B0RPi5rnRM71uoREayz3oPsmDfLjyjtj0e9tSH32stG-3ojiLrwlR-LqkZt9oDSoCU60RFZYbu9NGzVVQ3J7zIRvWNfehC1ko6rKc-1ByCb1n3p1P9SJC8TV4NH6lwffGu88xWwianIGX07v94oA75KSyTxAoNv4wev7T2dt_wBNpPqPgPUgEKvw44HmjG3uiBT-bQF-LYWErPVeab5blyjLDcXnaXtDr0LFxoUnlvTcXNFwpMNgz_9zNZGZGm1DJjCtdG-bTuBnL3plv7czOXdyT9z6ZG4U75qRqxaNS-l_u3EHAtZtWMV48K3RHL8Bgpl5F3UMlSExoe8Ja8IZGUJ3-38J6v2X0nF0Yr0zDK_5ZO51ML2LXD7vBo2plusvARHDJnFIGWJLMH8VpM9RbHKhF1o2BQyXimgPK_GqNU02Wxq2zbAoYYeCMN0Um5WHDz9LXWTPEd3GGesHk2-ETPO0pieJvbkPZVtums3XgT5TLRgrX56ffs1pTeeIfBHhjWVd2hb69rcNmNgOmacKrCwAZYyzNzyHylh7AGYojbARm6fU3X-txAjKDTqfpq9KKhuWettC7ZmNCW669pqdFQv7jMKPttRlAWPGLvJdg3Brdp2QqgvuKkxXZqtrMkeLR_R25WUVU2p36YdvDD0sexn9cNoEvZ-Xzk2cS5b__JwfgMLMyEroppAdv0hb50poiH-T-ssZcsuXTzZU&isca=1)

# **Microoptimizaciones**

Al agregar @Serializable a Album, PerformerPrizes, y otras clases anidadas, el compilador puede generar código especializado para la serialización y deserialización.

Esto permite aprovechar las capacidades de kotlinx.serialization, que es más rápida y ligera que otras alternativas como Gson o Moshi.  Beneficio: Reducción en los tiempos de parseo JSON Objeto, menor uso de memoria y CPU, especialmente en dispositivos móviles con recursos limitados.

![image](https://github.com/user-attachments/assets/dbb0e8e5-2fb0-499f-b3f7-d48df3696168)
![image](https://github.com/user-attachments/assets/390826f5-c17b-4aa1-ac2a-7b80bd72263c)
![image](https://github.com/user-attachments/assets/4e6a9742-f39c-4ced-b14d-0ad006686b4e)



## Buenas prácticas para evitar ANRs (Application Not Responding)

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

***
## 🦾 Buenas Prácticas de Accesibilidad

Este proyecto sigue las mejores prácticas de accesibilidad de Android para asegurar que la app sea usable por todas las personas, incluidas aquellas que utilizan tecnologías de asistencia como lectores de pantalla.

### Accesibilidad para Todos los Contextos y Usuarios

Sabemos que las aplicaciones deben ser accesibles no solo para personas con discapacidades, sino también para cualquier usuario que pueda enfrentar situaciones contextuales que dificulten la interacción. Por eso, nuestra app considera:

- **Visión reducida y daltonismo:**
  - Usamos contrastes adecuados y evitamos depender únicamente del color para transmitir información.
  - Todos los elementos visuales importantes tienen descripciones de contenido (`contentDescription`) para lectores de pantalla.
  - Los textos y botones tienen tamaños adecuados y son fácilmente legibles.

- **Problemas de audición:**
  - No dependemos exclusivamente de sonidos o alertas auditivas para transmitir información importante.
  - Toda la información relevante se presenta visualmente en pantalla.

- **Trastornos de motricidad:**
  - Los elementos interactivos son lo suficientemente grandes y están bien espaciados para facilitar su selección.
  - Se puede navegar por la app usando solo una mano y los controles son accesibles mediante teclado o tecnologías de asistencia.

- **Discapacidades cognitivas:**
  - La interfaz es simple, clara y consistente, evitando sobrecargar al usuario con información innecesaria.
  - Los textos son directos y las acciones están claramente indicadas.

- **Situaciones contextuales (sin discapacidad):**
  - La app sigue siendo usable en condiciones de poca luz, ruido ambiental o cuando el usuario solo puede usar una mano.
  - Los controles y botones son accesibles y visibles en todo momento.

### Ejemplos Concretos

- **Botones grandes y bien espaciados:**
  ```xml
  <Button
      android:layout_width="match_parent"
      android:layout_height="48dp"
      android:text="Guardar"
      android:minHeight="48dp" />
  ```
- **No dependencia exclusiva del color:**
  - Los estados (como éxito o error) se indican con iconos y mensajes, no solo con colores.
- **Descripciones de contenido para imágenes:**
  ```xml
  <ImageView
      android:src="@drawable/album_cover"
      android:contentDescription="Portada del álbum" />
  ```
- **Textos claros y directos:**
  - Usamos frases como "Agregar álbum" en vez de términos ambiguos.
- **Pruebas automatizadas de accesibilidad:**
  - Verificamos que los elementos clave sean accesibles y tengan descripciones adecuadas.

De esta manera, garantizamos que nuestra aplicación sea inclusiva y funcional para todas las personas, sin importar sus capacidades o el contexto en el que la utilicen.

### Prácticas Clave Implementadas

- **Descripciones de contenido para elementos no textuales:**
  - Todas las vistas `ImageView` e `ImageButton` que transmiten información o son interactivas tienen un atributo `android:contentDescription` significativo.
  - Las imágenes decorativas usan `android:contentDescription="@null"` y `android:importantForAccessibility="no"` para evitar anuncios innecesarios.

- **Etiquetas accesibles para campos de entrada:**
  - Para barras de búsqueda y campos simples, usamos solo el atributo `android:hint`. Esto asegura que el campo esté correctamente etiquetado para las herramientas de accesibilidad.
  - Para formularios (por ejemplo, en pantallas de agregar/editar), usamos un `TextView` con `android:labelFor` que referencia el campo de entrada, y no se define un `hint` en el campo. Así evitamos conflictos y garantizamos que el lector de pantalla lea la etiqueta.

- **Navegación y foco consistentes:**
  - Todos los elementos interactivos son enfocables y accesibles mediante teclado y lectores de pantalla.

- **Pruebas de accesibilidad:**
  - Pruebas automatizadas con Espresso verifican la presencia de descripciones de contenido, hints y la posibilidad de enfocar los elementos clave de la UI.

### Ejemplos

#### 1. Barra de búsqueda (solo hint)
```xml
<EditText
    android:id="@+id/searchEditText"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Busca Álbumes"
    ... />
```

#### 2. Campo de formulario (usando labelFor)
```xml
<TextView
    android:id="@+id/nameLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Nombre del Álbum"
    android:labelFor="@id/nameEditText" />

<com.google.android.material.textfield.TextInputEditText
    android:id="@+id/nameEditText"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

#### 3. Imagen decorativa
```xml
<ImageView
    android:id="@+id/albumCoverImageView"
    android:layout_width="100dp"
    android:layout_height="100dp"
    android:contentDescription="@null"
    android:importantForAccessibility="no" />
```

#### 4. Botón de imagen interactivo
```xml
<ImageButton
    android:id="@+id/editButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:src="@android:drawable/ic_menu_edit"
    android:contentDescription="Editar álbum" />
```

#### 5. Ejemplo de prueba de accesibilidad (Espresso)
```kotlin
@Test
fun testSearchBarAccessibility() {
    checkEditTextAccessibility(R.id.searchEditText, "Busca Álbumes")
}
```

Siguiendo estas prácticas, aseguramos que nuestra app sea accesible, inclusiva y brinde una mejor experiencia a todas las personas usuarias.

---

## 🗣️ Pruebas de Accesibilidad con TalkBack

Nuestra aplicación está preparada para ser utilizada y verificada con **TalkBack**, el lector de pantalla integrado en Android. Esto garantiza que las personas con discapacidad visual, o cualquier usuario en un contexto desafiante, puedan navegar y comprender la interfaz de manera efectiva.

### ¿Por qué nuestra app es compatible con TalkBack?
- Todos los elementos interactivos tienen descripciones de contenido (`contentDescription`) claras y útiles.
- Los campos de texto tienen `hint` o están correctamente etiquetados con `labelFor`.
- Las imágenes decorativas no interrumpen la experiencia, ya que usan `contentDescription="@null"` y `importantForAccessibility="no"`.
- Los botones y controles son grandes y fácilmente seleccionables.
- No dependemos solo del color para transmitir información.
- Los textos y mensajes son claros y directos.

### Cómo probar la app con TalkBack

1. **Activa TalkBack en tu dispositivo Android:**
   - Ve a **Ajustes > Accesibilidad > TalkBack** y actívalo.
   - O usa el acceso rápido: mantén presionados ambos botones de volumen durante 3 segundos (en la mayoría de dispositivos).

2. **Navega por la app:**
   - Usa gestos (deslizar, doble toque) para moverte entre los elementos.
   - Escucha cómo TalkBack lee los textos, botones, imágenes y campos de entrada.

3. **Verifica:**
   - Que los nombres y descripciones sean claros y útiles.
   - Que no haya elementos sin etiquetar o con nombres genéricos/confusos.
   - Que puedas navegar y activar todos los controles sin ver la pantalla.

De esta manera, aseguramos que la experiencia de usuario sea realmente inclusiva y usable para todas las personas, en cualquier contexto.

---

## ✅ Verificación con el Inspector de Accesibilidad de Android Studio

Además de las pruebas manuales y automatizadas, nuestra aplicación ha sido verificada utilizando el **Inspector de Accesibilidad** de Android Studio. Esta herramienta permite identificar problemas de accesibilidad en tiempo real mientras se navega por la app en un emulador o dispositivo físico.

### ¿Cómo realizamos la prueba?
1. Ejecutamos la app en un emulador o dispositivo conectado desde Android Studio.
2. Abrimos el **Layout Inspector** y activamos la pestaña de **Accesibilidad**.
3. Navegamos por las diferentes pantallas y flujos principales de la app.
4. El Inspector analiza automáticamente los elementos de la interfaz y reporta advertencias o errores relacionados con:
   - Falta de descripciones de contenido (`contentDescription`)
   - Contraste insuficiente
   - Tamaño de los controles
   - Etiquetas de campos de entrada
   - Navegabilidad y foco

### Resultados
- **No se detectaron errores críticos de accesibilidad.**
- Todos los elementos interactivos y gráficos relevantes tienen descripciones de contenido adecuadas.
- Los campos de texto están correctamente etiquetados o tienen `hint`.
- Los controles cumplen con los requisitos de tamaño y foco.
- El contraste de color es suficiente para usuarios con visión reducida o daltonismo.

![accesability_screen](https://github.com/user-attachments/assets/f8627c05-55e5-44c8-9e91-84e890eb47af)


Esta verificación adicional garantiza que la app cumple con los estándares de accesibilidad recomendados por Google y refuerza nuestro compromiso con la inclusión digital.

---

# **APK de la app**
* Link de descarga:  

[app final.zip](https://github.com/user-attachments/files/20415450/app.final.zip)

* Video de la app ejecutándose:

https://github.com/user-attachments/assets/978ec3bb-66ab-4846-b340-7129e09f4f9f




