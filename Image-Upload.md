## Ejemplo de CRUD para guardar imagenes

#### Tabla Usuario
```sql
CREATE TABLE IF NOT EXISTS usuario(
    id BIGINT DEFAULT nextval('seq_usuario'),
    nombre VARCHAR(255) NOT NULL,
    imagen BLOB,
    imagen_content_type VARCHAR(255),
    constraint pk_usuario primary key (id)
);
```
Los archivos que implementan el CRUD para la tabla anterior son:

	new file:   src/main/java/mx/infotec/dads/rsr/domain/Usuario.java
	new file:   src/main/java/mx/infotec/dads/rsr/repository/UsuarioRepository.java
	new file:   src/main/java/mx/infotec/dads/rsr/service/UsuarioService.java
	new file:   src/main/java/mx/infotec/dads/rsr/service/impl/UsuarioServiceImpl.java
	new file:   src/main/java/mx/infotec/dads/rsr/web/rest/UsuarioResource.java
	new file:   src/main/webapp/app/entities/usuario/usuario-delete-dialog.controller.js
	new file:   src/main/webapp/app/entities/usuario/usuario-delete-dialog.html
	new file:   src/main/webapp/app/entities/usuario/usuario-detail.controller.js
	new file:   src/main/webapp/app/entities/usuario/usuario-detail.html
	new file:   src/main/webapp/app/entities/usuario/usuario-dialog.controller.js
	new file:   src/main/webapp/app/entities/usuario/usuario-dialog.html
	new file:   src/main/webapp/app/entities/usuario/usuario.controller.js
	new file:   src/main/webapp/app/entities/usuario/usuario.search.service.js
	new file:   src/main/webapp/app/entities/usuario/usuario.service.js
	new file:   src/main/webapp/app/entities/usuario/usuario.state.js
	new file:   src/main/webapp/app/entities/usuario/usuarios.html
	new file:   src/main/webapp/i18n/en/usuario.json
	new file:   src/main/webapp/i18n/es/usuario.json

A continuación se muestra el detalle de cada uno


## Back-End (Java)

#### Usuario.java

archivo **src/main/java/mx/infotec/dads/rsr/domain/Usuario.java**

```java

```

#### UsuarioRepository.java
 
archivo **src/main/java/mx/infotec/dads/rsr/repository/UsuarioRepository.java**

```java

```

#### UsuarioService.java

archivo **src/main/java/mx/infotec/dads/rsr/service/UsuarioService.java**

```java

```

#### UsuarioServiceImpl.java

archivo **src/main/java/mx/infotec/dads/rsr/service/impl/UsuarioServiceImpl.java**

```java

```

#### UsuarioResource.java

archivo **src/main/java/mx/infotec/dads/rsr/web/rest/UsuarioResource.java**

```java

```

## Front-End (Angular 1.5.8)

#### usuario-delete-dialog.controller.js

archivo **src/main/webapp/app/entities/usuario/usuario-delete-dialog.controller.js**

```javascript

```

#### usuario-delete-dialog.html

archivo **src/main/webapp/app/entities/usuario/usuario-delete-dialog.html**

```javascript

```

#### usuario-detail.controller.js

archivo **src/main/webapp/app/entities/usuario/usuario-detail.controller.js**

```javascript

```

#### usuario-detail.html

archivo **src/main/webapp/app/entities/usuario/usuario-detail.html**

```javascript

```

#### usuario-dialog.controller.js

archivo **src/main/webapp/app/entities/usuario/usuario-dialog.controller.js**

```javascript

```

#### usuario-dialog.html

archivo **src/main/webapp/app/entities/usuario/usuario-dialog.html**

```javascript

```

#### usuario.controller.js

archivo **src/main/webapp/app/entities/usuario/usuario.controller.js**

```javascript

```

#### usuario.search.service.js

archivo **src/main/webapp/app/entities/usuario/usuario.search.service.js**

```javascript

```

#### usuario.service.js

archivo **src/main/webapp/app/entities/usuario/usuario.service.js**

```javascript

```

#### usuario.state.js

archivo **src/main/webapp/app/entities/usuario/usuario.state.js**

```javascript

```

#### usuarios.html

archivo **src/main/webapp/app/entities/usuario/usuarios.html**

```javascript

```

#### usuaro.json

archivo **src/main/webapp/i18n/en/usuario.json**

```javascript

```

#### usuario.json

archivo **src/main/webapp/i18n/es/usuario.json**

```javascript

```

