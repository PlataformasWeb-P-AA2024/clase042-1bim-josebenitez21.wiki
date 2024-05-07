Fauxton es la interfaz web de couchdb en donde podremos visualizar nuestros documentos y podremos crear nuevos si lo deseamos.
![imagen](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-josebenitez21/assets/92813843/f039dfb8-f5af-4255-b322-34ecbb9a2f5c)

## Recordatotio
Si has realizado una instalación con docker u otro servicio que tenga levantado CouchDB, asegúrate de detenerlo para poder levantar CouchDB en tu sistema. 

Para evitar otras configuraciones debemos de quitar los roles de admin en esta pestaña:
![imagen](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-josebenitez21/assets/92813843/b68a72b5-c635-4aba-b3fc-c6035947ed82)

## Subir data de documentos en la app.
Podemos hacer la carga de data desde nuestro computador ya que refrenciara desde nuestro directorio a el puerto del sistema:
### Ejemplo de comando a usar
curl -d @datos.json -H "Content-type: application/json" -X POST http://127.0.0.1:5984/demo001/_bulk_docs
![imagen](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-josebenitez21/assets/92813843/49bd55ed-a5d2-4606-8193-00bb803c2bc0)
### Resultado 
![imagen](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-josebenitez21/assets/92813843/86b0ae29-ccba-4db8-a2cb-c21bfeae7f25)

