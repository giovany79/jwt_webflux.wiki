
Estándar de la industria (RFC7519). Propone utilizar tokens cifrados con las credenciales de autenticación de los usuarios de forma segura en vez de guardar estados con cookies en los servidores. Esta información puede ser verificada y confiable porque está firmada digitalmente.

Los JWT son simplemente una cadena de texto que contiene tres partes codificadas en base 64 separadas por un punto la cual se entrega a los clientes consumidores de nuestras APIs:
```
Header.Payload.Firma
```
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

## Header
Indica el algoritmo y el tipo de token
```json
{
    "typ": "JWT",
    "alg": "H256"
}
```
Header codificado en base 64
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```
## Payload
Datos de usuario y claims. Se pueden adicionar los atributos que se quieran
- Fecha caducidad token
- Fecha creación
- Identificador de la entidad

Los claims privados los definimos nosotros
```
{
  "iss": "http://myissuer",
  "exp": "1340819380",
  "aud": "http://myresource",
  "sub": "alice",
  "client": "xyz",
}
```
Payload codificado en base 64
```
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9
```
## Firma (JWS)
Se usa para verificar que el token es válido. Aquí lo importante es el **secret** el cual es el token con el cual firmamos. La firma asegura que el remitente es quién dice ser y que el mensaje no haya sido modificado en el camino

La aplicación debe garantizar que el token es correcto con la secret key con el fin de denegar o dejar continuar la transacción
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload)+ "." +
  tu-secreto-256
)
```

Firma codificada en base 64
```
TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```
## Ciclo de vida

![https://enmilocalfunciona.io/content/images/2018/01/jwt-workflow.png](https://github.com/giovany79/images/blob/master/ciclovidajwt.png)

imagen tomada de https://enmilocalfunciona.io/content/images/2018/01/jwt-workflow.png

### Pasos
1. El usuario de una aplicación web/móvil/desktop hace login con sus credenciales en el servidor donde esta publicada el API.
2. El usuario es validado en el servidor y se crea un nuevo Token JWT (usando nuestro "secret-key") para entregárselo al usuario.
3. El servidor retorna el JWT firmado que contiene los datos/claims referentes al usuario y caducidad del Token.
4. El cliente/browser almacena el JWT para su uso y lo envia en cada petición mediante "Authorization: Bearer ".
5. El servidor verifica la firma del Token, su caducidad y comprueba si usuario tiene permisos al recurso leyendo los datos del payload.
6. El servidor responde al cliente la petición una vez ha confirmado el Token y los permisos del usuario son correctos.

### Notas
- Se usa "Authorization: Bearer " como la forma más común de enviar el token JWT.
- JWT es muy ligero: podemos codificar gran cantidad de datos sensibles en el payload y pasarlo como una cadena.
- De esta manera ahorramos mantener el estado del usuario en el servidor y lo delegamos al cliente.
- Siempre se debe usar https entre el cliente y el servidor
- Evitamos el uso de las cookies
- Evita almacenar información sensible del cliente en el servidor. Solo se almacena el secreto

## Librerías JWT
![](https://github.com/giovany79/images/blob/master/libreriasJWT.png)

## Métodos principales JWT

- Generate JWT: Genera un código JWT
- Validate JWT: Válida un código JWT

# Glosario

**JWS(Json Web Signature - RFC7515):** Es una forma de autenticar basado en firma. Esto garantiza que la información no ha cambiado

**JWE(Json Web Encryption - RFC7516):** Es una de las dos posibles formas de los JWT. Es un estandar para intercambio de información encriptada. JWE encripta el contenido  para asegurar la confidencialidad.


**Claims:** Es información adicional que nos dice:
- Quien es la persona y la URI a los recursos del usuario
- Si la persona puede acceder con este token
- Cuando expira el token

# Referencias
- https://tools.ietf.org/html/rfc7519
- https://jwt.io/
- https://keygen.io/ (Pagina para generar números aleatorios y secretos)