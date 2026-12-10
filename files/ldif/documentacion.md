# Documentación de la práctica LDAP

He montado tres máquinas con Vagrant: dns (192.168.57.5), negocio (192.168.57.7) con Apache y ldap (192.168.57.8) con OpenLDAP. La base del directorio es dc=blas,dc=test.

## LDAP

He creado las unidades Usuarios y Grupos, el usuario jdoe, el grupo webusers (con jdoe como miembro) y la cuenta ldap-reader, que es la que usa Apache para consultar. Los ficheros LDIF están en files/ldif y las contraseñas están cifradas con slappasswd.

## Apache

En negocio he creado /etc/apache2/conf-available/ldap-auth.conf para proteger /privado. No lo he subido al repositorio porque tiene la contraseña de ldap-reader.

La URL LDAP es:

ldap://192.168.57.8:389/ou=Usuarios,dc=blas,dc=test?uid?sub?(objectClass=inetOrgPerson)

Apache se conecta al servidor LDAP, busca dentro de ou=Usuarios por el uid, en todo el subárbol, y solo entre las entradas inetOrgPerson (ese es el filtro).

Para buscar usa la cuenta ldap-reader y no la de admin, porque solo necesita leer. Luego comprueba la contraseña del usuario.

Con memberUid y AuthLDAPGroupAttributeIsDN off se comprueba el grupo por el nombre de usuario, y con Require ldap-group solo pueden entrar los de webusers.

## Pruebas

ldapwhoami con jdoe funciona. Con curl a http://192.168.57.7/privado/ sale 200 OK con la contraseña buena y 401 Unauthorized con una mala.

Esta configuración no usa cifrado, así que es solo para la práctica.


## Hay otro documento pdf llamado Práctica LDAP CAPTURAS donde tengo subidas todas las capturas de pantalla
