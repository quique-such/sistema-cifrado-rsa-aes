# Sistema cliente-servidor cifrado

[![Tecnologías](https://skillicons.dev/icons?i=py)](https://skillicons.dev)

Distribución segura de contenidos con tres piezas: un servidor de contenidos, un servidor de licencias y un cliente, con firma digital RSA y cifrado simétrico AES.

![Sistema cliente-servidor cifrado](docs/preview.jpg)

## Qué hace

- El servidor de contenidos lista los ficheros disponibles y los envía cifrados con AES.
- El cliente firma su petición con RSA y el servidor de licencias le entrega la clave para descifrar.
- Las imágenes descargadas llevan una marca de agua con el usuario.

## Cómo funciona

El cliente nunca recibe la clave de un fichero en claro: se la da el servidor de licencias cifrada con una clave de sesión que solo conocen los dos.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant SC as Servidor de contenidos
    participant SL as Servidor de licencias
    C->>SC: Usuario y DESCARGAR dragon_cifrado.png
    SC->>SC: Descifra, pone la marca de agua con el usuario y vuelve a cifrar con AES-256
    SC->>C: Fichero cifrado
    C->>SL: Conecta
    SL->>C: Clave pública RSA-2048
    C->>SL: Clave de sesión AES-256, cifrada con RSA-OAEP
    C->>SL: Nombre del fichero cifrado con la clave de sesión, firmado con RSA-PSS
    SL->>SL: Verifica la firma y busca la clave del fichero
    SL->>C: Clave del fichero, cifrada con la clave de sesión
    C->>C: Descifra la clave y después el fichero
```

## Ejemplo

A la izquierda, la imagen tal como está en el servidor. A la derecha, la que obtiene el cliente al descargarla y descifrarla, con su nombre de usuario como marca de agua.

<p><img src="archivos/dragon.png" width="49%" alt="Imagen original en el servidor"> <img src="descargas/dragon_descifrado.png" width="49%" alt="Imagen descifrada por el cliente, con la marca de agua del usuario"></p>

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
| `claves.txt` | Clave de ejemplo de los contenidos de prueba |

---

Proyecto del Grado en Tecnología Digital y Multimedia (UPV). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
