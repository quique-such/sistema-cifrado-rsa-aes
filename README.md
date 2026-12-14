# Sistema cliente-servidor cifrado

[![Tecnologías](https://skillicons.dev/icons?i=py)](https://skillicons.dev)

Distribución segura de contenidos con tres piezas: un servidor de contenidos, un servidor de licencias y un cliente, con firma digital RSA y cifrado simétrico AES.

![Sistema cliente-servidor cifrado](docs/preview.jpg)

## Qué hace

- El servidor de contenidos lista los ficheros disponibles y los envía cifrados con AES.
- El cliente firma su petición con RSA y el servidor de licencias le entrega la clave para descifrar.
- Las imágenes descargadas llevan una marca de agua con el usuario.

## Cómo funciona

El cliente nunca recibe la clave de un fichero en claro.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant SC as Servidor de contenidos
    participant SL as Servidor de licencias
    C->>SC: Usuario y DESCARGAR dragon_cifrado.png
    SC->>SC: Descifra, pone la marca de agua con el usuario y vuelve a cifrar con AES-256
    SC->>C: Fichero cifrado
    SL->>C: Al conectar, clave pública RSA-2048
    C->>SL: Clave de sesión AES-256, cifrada con RSA-OAEP
    C->>SL: Nombre del fichero cifrado con la clave de sesión, firmado con RSA-PSS, junto con su clave pública
    SL->>SL: Verifica la firma y busca la clave del fichero
    SL->>C: Clave del fichero, cifrada con la clave de sesión
    C->>C: Descifra la clave y después el fichero
```

## Ejemplo

A la izquierda, la imagen sin marca. A la derecha, así queda la que descarga el usuario Quique.

<p><img src="docs/sin-marca.jpg" width="49%" alt="Imagen original, sin marca de agua"> <img src="docs/con-marca.jpg" width="49%" alt="Imagen descifrada por el cliente, con la marca de agua del usuario"></p>

## Limitaciones

Es un proyecto de clase y no está pensado para un uso real:

- Nada autentica a nadie. La firma se comprueba con una clave que viaja con el propio mensaje, así que no demuestra nada, y el cliente acepta cualquier clave pública que le llegue. Cualquiera puede pedir la clave de un fichero, y alguien en medio podría hacerse pasar por cualquiera de las partes.
- El servidor de contenidos entrega cualquier fichero que se le pida: los originales sin cifrar de `archivos/` y, con una ruta como `../claves.txt`, cualquier fichero del equipo, y a las imágenes que alcance les pone la marca de agua. El cliente, a su vez, guarda lo que recibe con el nombre que le diga el servidor.
- El servidor trabaja sobre los ficheros originales: cada descarga deja una copia descifrada en `archivos/`, reescribe `claves.txt` y la marca de agua se suma a las anteriores.
- Los servidores imprimen las claves en la terminal, y `claves.txt` está en el repo para que la demo funcione.

## Cómo ejecutarlo

```bash
pip install cryptography pillow

# Cada uno en una terminal
python servidor_licencias.py
python servidor_contenidos_simple.py
python cliente.py
```

## Contenido

| Fichero | Qué es |
|---|---|
| `servidor_contenidos_simple.py` | Servidor de contenidos |
| `servidor_licencias.py` | Servidor de licencias |
| `cliente.py` | Cliente |
| `cifrador.py` | Cifrado y descifrado de ficheros con AES |
| `archivos/, descargas/` | Contenidos de ejemplo y descargas del cliente |
| `claves.txt` | Almacén de claves del servidor, incluido para que funcione la demo |
| `docs/` | Imágenes del README, sacadas de los contenidos de ejemplo |

---

Proyecto del Grado en Tecnología Digital y Multimedia (UPV). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
