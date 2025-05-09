# **Retrospectiva**

Retrospectiva iteración 1:

Link Miro:  [Retrospectiva Sprint 2.pdf](https://github.com/user-attachments/files/20024086/Retrospectiva.Sprint.2.pdf)


Link Grabación:   [Link Grabación](https://drive.google.com/file/d/1IjHBa0uH8kZU-PZotOTfi3UUobSKN3_A/view?usp=sharing)

***

# **Evidencia Reuniones**

### Semana 5:   [Link Grabación](https://drive.google.com/file/d/13pEwkIVrXL6tscpeIlehuI-AvVAHyVUo/view?usp=sharing)

### Semana 6: 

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
| Funcionales  | Integración | Pruebas E2E      | Ejecutar pruebas automatizadas (E2E) en la interfaz gráfica para validar flujos completos sobre la app móvil en dispositivos Android (API 21, 22 y 34). En la semana 5 se realiza una ejecución inicial, con ajustes de scripts, y en la semana 6 se ejecutan de forma masiva. |
| Funcionales  | Sistema     | Pruebas manuales | Realizar pruebas manuales de regresión y exploración guiadas por el inventario de pruebas. Estas se inician en la PM8 del sprint, continúan en la semana 5 y se refuerzan con pruebas de regresión en la semana 6 . |

> > > [1. Estrategia-app-vinilos-Sprint-2.pdf](https://github.com/user-attachments/files/20031280/1.Estrategia-app-vinilos-Sprint-2.pdf)


* Resultados de la Estrategia 

> > Manuales

[Inventario de pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/s_hernandezr2345_uniandes_edu_co/EU-vXz8qBCtAiK-Lbsu5zQwBIEB4J9zkZT12y0KYlcLF3w?e=JdEaga)

> > > Bugs encontrados en las pruebas manuales y documentados como Issue:

> > E2E

***


# **Buenas practicas para evitar los ANRs**

 Implementamos las corrutinas para evitar bloqueos en el hilo principal en su mayoría con un alcance _**viewModelScope **_ y para construir al corrutina el constructor _**launch**_: 

![image](https://github.com/user-attachments/assets/b229a316-d01d-4655-a787-949fbe6d1f3b)

En los repositorios estamos utilizando funciones suspend:

![image](https://github.com/user-attachments/assets/3f4453e0-720f-43ea-9f18-ecc5e5d414fc)


***

# **Microoptimizaciones**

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

***

# **APK de la app**
* Link de descarga:

* Video de la app ejecutándose:

https://github.com/user-attachments/assets/a1efd705-6b74-454c-9aa7-771ad62cf730






