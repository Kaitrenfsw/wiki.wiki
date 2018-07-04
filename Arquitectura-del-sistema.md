## Orientada a **Microservicios**:
**Kompaz** estará formado por una serie de servicios independientes con el fin de crear un sistema modular y con piezas reutilizables, escalables y adaptables. Esta arquitectura será establecida utilizando containers de **Docker**.
Constará de 5 tipos de servicios:
* **Servicios sin base de datos:** Son aquellos que reciben, analizan, transforman y/o generan información sin almacenarla. 
* **Servicios con base de datos:** Son aquellos que reciben información y la almacenan. Estos servicios reciben consultas.
* **Servicios de comunicación directa:** Estos servicios se comunican directamente con otros **servicios con base de datos** mediante consultas, a diferencia de otros servicios, que se comunican mediante una **cola de mensajes**.
* **Cola de mensajes:** Con la finalidad de generar un flujo de comunicación expedito y asíncrono, se plantea incorporar una **cola de mensajes** que recibirá y dirigirá consultas e información a aquellos servicios que lo requieran. 
* **_Backend for Frontend_ (BFF):** Este servicio se encargará de controlar y centralizar el flujo de consultas desde el **frontend** hacia los servicios del **backend**. Cumple las funciones de intermediario y permite además que la implementación del **frontend** sea más sencilla.


 ![](https://docs.google.com/drawings/d/e/2PACX-1vQVozHIRborYF3SvlcTyWhRfqZ839Z8Sja6xP1mNxLk0RoQHOHZnbZ1wPuahPKKGvcjEnS3gHnvvk0i/pub?w=1764&h=1404)

## Cola de mensajes (RabbitMQ):

### Mensajes desde servicios de **Recolección** hacia servicios de **Preprocesamiento**:

``` 
{
    "date": <date>,
    "doc_count": <number of documents>,
    "documents": [
        {
            "title": <document title>,
            "url": <document url>,
            "site": <site url>,
            "site_name": <site name>,
            "published": <date>,
            "main_image": <image url>,
            "text": "Lorem ipsum..."
        },
        ...
    ]
} 
```

