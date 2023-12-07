La base de datos seleccionada para este proyecto será PostgreSQL, la misma poseerá una tabla centralizada para el detalle de errores que se generen a través de la app de monitoreo.

Para general la estructura automáticamente al momento de levantar el proyecto se debe setear la propiedad siguiente el archivo “Application.properties”; de la siguiente manera “spring.jpa.hibernate.ddl-auto=create”. Una vez creada la BBDD Setear con Validate.

# Tabla de errores

| id_error | VARCHAR(36) |
|---|---|
| api_name | VARCHAR(255) |
| api_detail | VARCHAR(255) |
| error | VARCHAR(255) |
| error_detail | VARCHAR(255) |
| date_error | Date |