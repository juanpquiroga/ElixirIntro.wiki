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