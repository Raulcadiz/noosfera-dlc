# noosfera-dlc

Tienda de **DLC de saber** de Noosfera TAO: leyes causales comprobadas por el juez, agrupadas por temas.

Todo lo que hay aquí va **cifrado**. Solo lo abren los nodos que el guardián ha autorizado.

- `manifiesto.json`: la época y la huella (sha256) de cada archivo, firmado con ed25519 por la clave de la tienda.
- `paquetes/<época>/<id>.bin`: los archivos de la tienda, comprimidos y cifrados con AES-256-GCM. Cada uno tiene su propia clave y un nombre al azar.
- `llaves/<época>/<id>.json`: el llavero de la época, cifrado para cada nodo autorizado con X25519, HKDF-SHA256 y AES-256-GCM.

Cada semana empieza una época nueva con claves nuevas.

Para leer la tienda se necesita la app de escritorio de Noosfera (pestaña «Saberes (DLC)») y que el guardián haya autorizado tu clave de lectura. La app comprueba la firma del manifiesto y la del índice que va dentro, además de la huella de cada archivo. Un DLC es solo información: la app nunca ejecuta nada de lo que baja.
