# Listas de revocación

Las CRL - Certificate revocation List, son certificados que han sido revocados por diferentes motivos entre ellos compromiso, perdida, etc.

Cuando se tienen en cuenta, se debe revisar si un certificado se es válido todavía a través de listas que son actualizadas a diario por cada uno de las entidades certificadoras, para ello es importante asegurarse de ver la entidad certificadora asociada al certificado.

A continuación se muestra como recuperar la lista de los CRLs a través del sitio que dispone la entidad certificadora, en este caso se toma como base digicert.

```
http = urllib3.PoolManager()
r = http.request('GET', 'http://crl3.digicert.com/sha2-ha-server-g5.crl')
crl_object = OpenSSL.crypto.load_crl( OpenSSL.crypto.FILETYPE_ASN1, fileContent)
revoked_objects = crl_object.get_revoked()

sn = x509.get_serial_number()
for rvk in revoked_objects:
  if sn == rvk :
    print("Error ha sido revocado")
```

# Ver información del certificado

## Common name

En ocasiones se solicita validar el common name del certificado, para un certificado de servidor seguro normalmente se relaciona con el nombre del dominio que certifica.

A continuación se muestra como recuperar la información de un certificado:

```
# Se supone en que en x509_binary se encuentra el archivo cargado
x509 = OpenSSL.crypto.load_certificate( OpenSSL.crypto.FILETYPE_ASN1, x509_binary )
if x509.get_subject().CN != "www.eltiempo.com":
  print("Error")
```

## Verificar que el certificado no se ha vencido

En ocasiones se solicita validar que el certificado no se ha vencido, todos los certificados disponen de una información que indica si ya se ha vencido.

A continuación se muestra como validar si un certificado no se encuentra vencido:

```
# Se supone en que en x509_binary se encuentra el archivo cargado
x509 = OpenSSL.crypto.load_certificate( OpenSSL.crypto.FILETYPE_ASN1, x509_binary )
if datetime.strptime(x509.get_notAfter().decode('ascii'), '%Y%m%d%H%M%SZ') < datetime.now():
  print("Error")
```

# Mutual authentication TLS

El Mutual authentication o Two way authentication es un mecanismo mediante el cual tanto el cliente como el servidor deben autenticarse mediante certificados digitales de manera que se genere el handshake SS.

Los certificados contienen tanto la llave pública como la privada, la privada nunca debe salir del control de la persona dueña, la llave pública generalmente en formato X.509 se debe enviar de forma recíproca entre las partes.

Para el ejemplo de acuerdo con lo indicado anteriormente es importante que se generen los dos certificados, el del cliente como el del servidor, en este caso sin passphrase (aunque se puede):

openssl req -new -x509 -days 365 -nodes -out server.pem -keyout server.key
openssl req -new -x509 -days 365 -nodes -out client.pem -keyout client.key

En este caso la llave pem, se genera en x509 como se ve en el comando que corresponde a la llave pública, el key corresponde a la llave privada.

En python observé este ejemplo que implementa adecuadamente del lado del servidor mediante OpenSSL, simplemente se deben cambiar los archivos por los generados en el punto anterior, esto a través de un request handler:

[Implementación de Mutual TLS en Python](https://www.ajg.id.au/2018/01/01/mutual-tls-with-python-flask-and-werkzeug/)

```
from flask import Flask, render_template, request
import werkzeug.serving
import ssl
import OpenSSL
import os

class PeerCertWSGIRequestHandler( werkzeug.serving.WSGIRequestHandler ):
    """
    Recupera el certificado x509 cuando se conecta el cliente
    Este código es necesario si se quiere utilizar el certificado cargado posteriormente para
    hacer una validación ya sea del common name o de la validez
    """
    def make_environ(self):
        environ = super(PeerCertWSGIRequestHandler, self).make_environ()
        x509_binary = self.connection.getpeercert(True)
        x509 = OpenSSL.crypto.load_certificate( OpenSSL.crypto.FILETYPE_ASN1, x509_binary )
        environ['peercert'] = x509
        return environ

app = Flask(__name__)

# Corresponde a los certificados del servidor
app_key = './server.key'
app_key_password = None
app_cert = './server.pem'

# Corresponde al certificado de la(s) entidad(es) que emitieron los certificados en formato x509
ca_cert = './client.pem'

# Crear el contexto SSL utilizando autenticación de cliente
ssl_context = ssl.create_default_context( purpose=ssl.Purpose.CLIENT_AUTH,
                                          cafile=ca_cert )

# Carga la cadena de certificados asociados al servidor
ssl_context.load_cert_chain( certfile=app_cert, 
    keyfile=app_key, 
    password=app_key_password )
# Asegura que el cliente para autenticarse debe utilizar un certificado digital 
ssl_context.verify_mode = ssl.CERT_REQUIRED

@app.route('/')
def hello_world():
    # este endpoint se encuentra protegido por Mutual Authentication TLS
    return "<html><body>Hola mundo</body></html>"
```

Importante tener en cuenta que cacerts corresponde a los certificados reconocidos como válidos, contiene llaves públicas de las entidades certificadoras, puede ser la raíz o la subordinada.

