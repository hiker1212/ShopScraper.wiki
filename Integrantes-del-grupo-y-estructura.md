* **Integrantes del grupo:** Daniel Santos Rivilla y Xián Pérez Pérez
* **Descripción de ficheros:**
* * **devices.csv**: se trata del fichero de salida que genera la aplicación, donde se muestra la información recolectada por el scraper.
* * **src/shopscraper/devices/Phone.py**: fichero que define un objeto que tiene como contenido la información básica de un smartphone (nombre, color, capacidad de almacenamiento, memoria, pantalla, procesador, capacidad de la batería, sistema operativo, velocidad del procesador y precio).
* * **src/shopscraper/scrapers/scraper.py**: fichero que contiene el script que lleva a cabo el scraping, lleva a cabo la traducción de los datos de la web a un objeto tipo "Phone" y devuelve un array de dichos objetos con la totalidad de los productos ofrecidos de este tipo.
* * **src/shopscraper/write_to_csv/write_to_csv.py**: fichero que lleva a cabo la traducción de la salida del scraper a un documento con formato csv.
* * **src/shopscraper/main.py**: script de lanzamiento de la aplicación.

