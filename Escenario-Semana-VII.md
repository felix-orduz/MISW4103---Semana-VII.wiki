| Estrategia | Descripción estrategias |
|------------|-------------------------|
| Pool de datos a priori | Se generaron archivos .json, cada uno de los cuales contiene los datos específicos para las pruebas que utilizan esta estrategia. Estos archivos están ubicados en la ruta ./cypress/fixtures. |
| Pool de datos (pseudo) aleatorio dinámico | Para esta estrategia, se utiliza una API proporcionada por la herramienta Mockaroo. Durante la ejecución de cada prueba, en la sección beforeEach o en la misma prueba, se realiza un llamado GET a la API, que devuelve un archivo JSON con los datos requeridos. |
| Escenario aleatorio | Se recurre al framework Faker para la generación de datos aleatorios. En las pruebas que implementan esta estrategia, los datos se generan dinámicamente cada vez que son necesarios, garantizando la aleatoriedad. |

| Nombre del Escenario                                     | Herramienta | Tipo de Prueba                             |
|----------------------------------------------------------|-------------|-------------------------------------------|
| E0001 - Crear un post con título                   | Cypress     | A-priori                       |
| E0002 - Crear un post con título                   | Cypress     | Pseudo Aleatorio Mockaroo      |
| E0003 - Crear un post con título                   | Cypress     | Aleatorio Faker                |
| E0004 - Crear un post con contenido                | Cypress     | A-priori                       |
| E0005 - Crear un post con contenido                | Cypress     | Pseudo Aleatorio Mockaroo      |
| E0006 - Crear un post con contenido                | Cypress     | Aleatorio Faker                |
| E0007 - Editar el título de un post previamente creado | Cypress     | A-priori                       |
| E0008 - Editar el título de un post previamente creado | Cypress     | Pseudo Aleatorio Mockaroo      |
| E0009 - Editar el título de un post previamente creado | Cypress     | Aleatorio Faker                |
| E00010 - Editar el contenido de un post previamente creado | Cypress     | A-priori                       |
| E00011 - Editar el contenido de un post previamente creado | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00012 - Editar el contenido de un post previamente creado | Cypress     | Aleatorio Faker                |
| E00013 - Eliminar un post previamente creado       | Cypress     | A-priori                       |
| E00014 - Eliminar un post previamente creado       | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00015 - Eliminar un post previamente creado       | Cypress     | Aleatorio Faker                |
| E00016 - Editar el título con caracteres especiales | Cypress     | A-priori                       |
| E00017 - Editar el título con caracteres especiales | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00018 - Editar el título con caracteres especiales | Cypress     | Aleatorio Faker                |
| E00019 - Crear un post vacío                       | Cypress     | A-priori                       |
| E00020 - Crear un post vacío                       | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00021 - Crear un post vacío                       | Cypress     | Aleatorio Faker                |
| E00022 - Editar título del sitio                                 | Cypress     | A-priori                       |
| E00023 - Editar título del sitio                                 | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00024 - Editar título del sitio                                 | Cypress     | Aleatorio Faker                |
| E00025 - Editar la descripción del sitio                        | Cypress     | A-priori                       |
| E00026 - Editar la descripción del sitio                        | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00027 - Editar la descripción del sitio                        | Cypress     | Aleatorio Faker                |
| E00028 - Editar el lenguaje del sitio con números               | Cypress     | A-priori                       |
| E00029 - Editar el lenguaje del sitio con números               | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00030 - Editar el lenguaje del sitio con números               | Cypress     | Aleatorio Faker                |
| E00031 - Editar red social del sitio X(Twitter) caracteres inválidos | Cypress     | A-priori                       |
| E00032 - Editar red social del sitio X(Twitter) caracteres inválidos | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00033 - Editar red social del sitio X(Twitter) caracteres inválidos | Cypress     | Aleatorio Faker                |
| E00034 - Crear un tag con nombre y descripción                          | Cypress     | A-priori                       |
| E00035 - Crear un tag con nombre y descripción                          | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00036 - Crear un tag con nombre y descripción                          | Cypress     | Aleatorio Faker                |
| E00037 - Editar un tag con su descripción                               | Cypress     | A-priori                       |
| E00038 - Editar un tag con su descripción                               | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00039 - Editar un tag con su descripción                               | Cypress     | Aleatorio Faker                |
| E00040 - Editar un tag con título y descripción                         | Cypress     | A-priori                       |
| E00041 - Editar un tag con título y descripción                         | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00042 - Editar un tag con título y descripción                         | Cypress     | Aleatorio Faker                |
| E00043 - Crear un tag duplicado con nombre y descripción                | Cypress     | A-priori                       |
| E00044 - Crear un tag duplicado con nombre y descripción                | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00045 - Crear un tag duplicado con nombre y descripción                | Cypress     | Aleatorio Faker                |
| E00046 - Eliminar un tag con título y descripción                       | Cypress     | A-priori                       |
| E00047 - Eliminar un tag con título y descripción                       | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00048 - Eliminar un tag con título y descripción                       | Cypress     | Aleatorio Faker                |
| E00049 - Crear un tag con caracteres especiales                         | Cypress     | A-priori                       |
| E00050 - Crear un tag con caracteres especiales                         | Cypress     | Pseudo Aleatorio Mockaroo      |
| E00051 - Crear un tag con caracteres especiales                         | Cypress     | Aleatorio Faker                |
| E00052 - Crear Member                        | Kraken     | A-priori                |
| E00053 - Invalid Email Validation                          | Kraken     | A-priori                |
| E00054 - Validación de Email Inválido y Longitud de Nota                         | Kraken     |A-priori                |
| E00055 - Edit Member                         | Kraken     | A-priori               |
| E00056 - Delete Member                         | Kraken     | A-priori               |
| E00057 - Crear Member                        | Kraken     |Faker                |
| E00058 - Invalid Email Validation                          | Kraken     | Faker                |
| E00059 - Validación de Email Inválido y Longitud de Nota                         | Kraken     |Faker                |
| E00060 - Edit Member                         | Kraken     | Faker               |
| E00061 - Crear Member - datos a-priori                  | Cypress     | Apriori                                   |
| E00062 - Crear Member - datos seudo aleatorios Mockaroo | Cypress     | Seudo Aleatorio Mockaroo                  |
| E00063 - Crear Member - datos aleatorios con Faker      | Cypress     | Aleatorio Faker                           |
| E00064 - Invalid Email Validation - datos a-priori      | Cypress     | Apriori                                   |
| E00065 - Invalid Email Validation - datos seudo aleatorios Mockaroo | Cypress     | Seudo Aleatorio Mockaroo                  |
| E00066 - Invalid Email Validation - Aleatorio Faker     | Cypress     | Aleatorio Faker                           |
| E00067 - Validación de Email Inválido y Longitud de Nota - datos a-priori | Cypress | Apriori                                   |
| E00068 - Validación de Email Inválido y Longitud de Nota - datos seudo aleatorios Mockaroo | Cypress | Seudo Aleatorio Mockaroo                  |
| E00069 - Validación de Email Inválido y Longitud de Nota - Aleatorio Faker | Cypress | Aleatorio Faker                           |
| E00070 - Edit Member - datos a-priori                   | Cypress     | Apriori                                   |
| E00071 - Edit Member - datos seudo aleatorios Mockaroo  | Cypress     | Seudo Aleatorio Mockaroo                  |
| E00072 - Edit Member - Aleatorio Faker                  | Cypress     | Aleatorio Faker                           |
| E00073 - Delete Member - datos a-priori                 | Cypress     | Apriori                                   |
| E00074 - Delete Member - datos seudo aleatorios Mockaroo | Cypress     | Seudo Aleatorio Mockaroo                  |
| E00075 - Delete Member - Aleatorio Faker                | Cypress     | Aleatorio Faker                           |
| E00076 - Invalid Email Validation Retry - datos a-priori | Cypress    | Apriori                                   |
| E00077 - Invalid Email Validation Retry - datos seudo aleatorios Mockaroo | Cypress | Seudo Aleatorio Mockaroo                  |
| E00078 - Invalid Email Validation Retry - datos aleatorios con Faker | Cypress | Aleatorio Faker                           |
| E00079 - Invalid Email Validation Retry Color Red Input - datos a-priori | Cypress | Apriori                                   |
| E00080 - Invalid Email Validation Retry Color Red Input - datos seudo aleatorios Mockaroo | Cypress | Seudo Aleatorio Mockaroo                  |
| E00081 - Invalid Email Validation Retry Color Red Input - datos aleatorios con Faker | Cypress | Aleatorio Faker                           |
| E00082 - Delete Member - datos a-priori                 | Cypress     | Apriori                                   |
| E00083 - Delete Member - datos seudo aleatorios Mockaroo | Cypress     | Seudo Aleatorio Mockaroo                  |
| E00084 - Delete Member - datos aleatorios con Faker     | Cypress     | Aleatorio Faker                           |
| E00085 - Buscar Member by email - datos a-priori        | Cypress     | Apriori                                   |
| E00086 - Buscar Member by email - datos seudo aleatorios Mockaroo | Cypress | Seudo Aleatorio Mockaroo                  |
| E00087 - Buscar Member by email - datos aleatorios con Faker | Cypress | Aleatorio Faker                           |
| E00088 - Buscar Member by Name - datos a-priori         | Cypress     | Apriori                                   |
| E00089 - Buscar Member by Name - datos seudo aleatorios Mockaroo | Cypress | Seudo Aleatorio Mockaroo                  |
| E00090 - Buscar Member by Name - datos aleatorios con Faker | Cypress | Aleatorio Faker                           |
| E00091: Crear nueva Page con datos a-priori generados con Mockaroo                   | Cypress     | A-priori                         |
| E00092: Crear nueva Page con datos online generados pseudo aleatorios               | Cypress     | Pseudo Aleatorio Mockaroo        |
| E00093: Crear nueva Page con datos online generados aleatorios                      | Cypress     | Aleatorio Faker                  |
| E00094: Crear Page vacía. [BUG]                                                     | Cypress     | A-priori                         |
| E00095: Crear Page con un título mayor a 255 caracteres generado online aleatorio   | Cypress     | Aleatorio Faker                  |
| E00096: Crear Page con contenido HTML generado aleatorio online                     | Cypress     | Aleatorio Faker                  |
| E00097: Crear Page con contenido HTML corrupto generado aleatorio online            | Cypress     | Aleatorio Faker                  |
| E00098: Editar Page con datos a-priori generados con Mockaroo                        | Cypress     | A-priori                         |
| E00099: Editar Page con datos generados aleatoriamente con FakeJS                   | Cypress     | Aleatorio Faker                  |
| E000100: Editar Page con datos online generados pseudo aleatorios                   | Cypress     | Pseudo Aleatorio Mockaroo        |
| E000101: Unpublish page creada con contenido aleatorio                   | Cypress     | Aleatorio Faker        |
| E000102: Delete Page con data generada aleatoria         | Cypress     | Aleatorio Faker|
| E000103: Editar subheader con datos a-priori generados con Mockaroo           | Cypress     | A-priori Mockaroo   |
| E000104: Editar subheader con datos a-priori generados con Mockaroo y largo >200 | Cypress     | A-priori Mockaroo   |
| E000105: Editar subheader con datos pseudo aleatorios generados online        | Cypress     | Pseudo-aleatorio    |
| E000107: Editar subheader con datos aleatorios generados online               | Cypress     | Aleatorio Faker     |
| E000108: Duplicar una Página con contenido aleatorio         | Cypress     | Aleatorio Faker        |
| E000109: Agregar Tag a una Página con contenido aleatorio    | Cypress     | Aleatorio Faker        |
| E000110: Agregar Feature a una Página con contenido aleatorio| Cypress     | Aleatorio Faker        |
| E000111: Editar meta Title y meta Description con datos a-priori | Cypress     | A-priori Mockaroo       |
| E000112: Editar subheader con datos pseudo aleatorios            | Cypress     | Pseudo-aleatorio Mockaroo |
| E000113: Editar meta Title y meta Description con datos aleatorios| Cypress    | Aleatorio Faker         |
| E000114: Editar meta Title con longitud superior a 70 caracteres | Cypress     | A-priori Mockaroo       |
| E000115: Editar subheader con datos a-priori generados con Mockaroo | Cypress     | A-priori Mockaroo       |
| E000116: Editar announcement con texto superior a 200 caracteres | Cypress     | Generación aleatoria Faker |
| E000117: Editar announcement con datos pseudo aleatorios generados online | Cypress | Pseudo-aleatorio Mockaroo |
| E000118: Editar announcement con datos aleatorios generados online | Cypress | Aleatorio Faker         |
| E000119: Crear un page | Kraken | A-priori         |
| E000120: Crear una page vacia. sin contenido. | Kraken |  A-priori           |
| E000121: Eliminamos una Page previamente creada | Kraken | A-priori         |
| E000122: Delete Member Aletorio | Kraken |  Faker        |
