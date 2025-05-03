# **Retrospectiva**

Retrospectiva iteración 1:

Link Miro: [Tablero](https://miro.com/welcomeonboard/cDY4QW9wZVk4a0Zhai9oc2hKRmI1cmZvZTZnaUtXRmtyWGJLbUFWWm55RUxPM0dvc3lQUzBxcjJrZkQxT2JLTkNoZW1sakpZMFFHQ29DdXhhWVRGcTUwRFVpRXlkS3dXU1psVkR5alYrWmx0TnZCbmJEZmdjSTdXLzErWkd2UGNnbHpza3F6REdEcmNpNEFOMmJXWXBBPT0hdjE=?share_link_id=313379457102) 

Link Grabación: [Link Reunión](https://drive.google.com/file/d/1-A_q8xfFmHpRYymHv280It4O-FVeDwey/view?usp=sharing)

***

# **Evidencia Reuniones**

### Semana 3: [Link Reunión](https://drive.google.com/file/d/1aIg5n_k5lJ6mpKhv95-jRh8kvThHFuxE/view?usp=sharing) 

### Semana 4: [Link Reunión](https://drive.google.com/file/d/1nBAIgRj3yyIWNTxyhPdyBY5ol7KQvxb5/view?usp=sharing)


***

# **Historias de usuarios priorizadas**

| Identificador | Nombre                                      | Descripción                                                                                 | Sprint | Puntos de Historia | Responsable |
|--------------|--------------------------------|-------------------------------------------------------------------------------------|--------|-------------------|-------------------|
| [HU001](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU001) | Consultar catálogo de álbumes |  Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan |   1  |      3          | Steven Hernandez Rios|
|  [HU003](https://github.com/shernandezr2345/miso-vinilos-appsmoviles/wiki/HU003) |Consultar el listado de artistas |Como usuario visitante,quiero ver el listado de artistas,para escoger los que más me interesan.  |   1    |        2         | Eduard  Bernal|


***

# **Diseño Arquitectónico del Sistema**
### Diagramas: 
* Diagramas de contexto

![Diagrama App Vinilos Contexto](https://github.com/user-attachments/assets/55417d52-3e45-451c-a083-81320934bbf7)

* Diagramas de clases

![Diagrama App Vinilos  Clases](https://github.com/user-attachments/assets/0662fbf2-b276-431f-bf61-7aeed3167a05)

* Diagramas de paquetes 

![Diagrama App Vinilos  Paquetes](https://github.com/user-attachments/assets/c541540b-d3a5-456a-b3bf-c98ed6ef11a0)

* Diagramas de componentes
<img width="638" alt="image" src="https://github.com/user-attachments/assets/1af071d8-f3ef-444f-b592-283aa1ea478c" />



***
# **Estrategia de Pruebas**

* Documento de la Estrategias:  

> > > [Link Documento](https://github.com/user-attachments/files/19933206/1.Estrategia-app-vinilos.pdf)

* Resultados de la Estrategia 

> > Manuales
> > > [Documento consolidado pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/s_hernandezr2345_uniandes_edu_co/EU-vXz8qBCtAiK-Lbsu5zQwBIEB4J9zkZT12y0KYlcLF3w?e=lkXYBu)

> > > Bugs encontrados en las pruebas manuales y documentados como Issue:

![image](https://github.com/user-attachments/assets/f8a3b72b-c17c-41a3-8e7a-cd62a22d2b02)
 

> > E2E
> > > AlbumListFragmentTest: 
Define pruebas para validar la vista de lista de álbumes. Utilizando Espresso, las pruebas simulan la selección del rol de visitante y la navegación a la sección de álbumes. Se verifican tres aspectos: que la barra de progreso desaparezca y la lista se muestre (testAlbumListFragment_UIElements), que haya al menos un álbum en la lista (testAlbumListFragment_AlbumList), y que al hacer clic en un álbum se navegue al detalle (testAlbumListFragment_ItemClick).  OK 

> > > AlbumDetailFragmentTest : 
El archivo AlbumDetailFragmentTest contiene pruebas para validar la vista de detalle de un álbum. Utilizando Espresso, las pruebas simulan la navegación como visitante hasta seleccionar un álbum. Se evalúan varios aspectos: que el indicador de carga desaparezca y el contenido se muestre (testAlbumDetailFragment_LoadingState), que los datos básicos del álbum estén visibles (testAlbumDetailFragment_BasicInfo), y que las listas de pistas (testAlbumDetailFragment_TracksList) se desplieguen correctamente. OK

> > > ArtistListFragmentTest: 
El archivo ArtistListFragmentTest contiene pruebas para validar la vista de lista de artistas en la aplicación. Usando Espresso, las pruebas simulan la navegación como visitante hacia la sección de artistas. Se verifica que, la barra de progreso desaparezca y se muestre la lista (testArtistListFragment_UIElements), que haya al menos un artista en el listado (testArtistListFragment_AlbumList), y que al seleccionar un artista se navegue correctamente a su pantalla de detalle (testArtistListFragment_ItemClick).  OK


***
# **APK de la app**
* Link de descarga:
> [app.zip](https://github.com/user-attachments/files/19933157/app.zip)

* Video de la app ejecutándose:
> https://github.com/user-attachments/assets/d6eab99c-8993-4450-b1d6-e5c02acfed4f

* Burndown Chart:
![image](https://github.com/user-attachments/assets/62082fda-fe65-42b3-bee0-5443916545ed)

