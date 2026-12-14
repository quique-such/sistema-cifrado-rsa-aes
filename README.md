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

A la izquierda, la imagen sin marca. A la derecha, la que recibe el cliente al descargarla y descifrarla.

<p><img src="docs/sin-marca.jpg" width="49%" alt="Imagen original, sin marca de agua"> <img src="docs/con-marca.jpg" width="49%" alt="Imagen descifrada por el cliente, con la marca de agua del usuario"></p>

## Limitaciones

Es un proyecto de clase y tiene huecos que un sistema real tendría que cerrar:

- La firma solo demuestra que el mensaje llega intacto. El cliente crea una clave nueva en cada petición, así que no identifica a nadie y cualquiera puede pedir la clave de un fichero.
- El cliente acepta cualquier clave pública que le llegue, así que alguien en medio podría hacerse pasar por el servidor de licencias.
- El servidor de contenidos no comprueba el nombre que se pide, y con `DESCARGAR ../claves.txt` se podría bajar el almacén de claves.
- `claves.txt` está en el repo para que la demo funcione, y con él se puede descifrar el ejemplo sin pasar por el servidor de licencias.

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
