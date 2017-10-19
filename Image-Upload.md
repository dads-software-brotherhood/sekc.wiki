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

#### Entidad Usuario
Contenido de la entidad `src/main/java/mx/infotec/dads/rsr/domain/Usuario.java`

```java
/*
 *  
 * The MIT License (MIT)
 * Copyright (c) 2017 KUKULKAN
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 */
package mx.infotec.dads.rsr.domain;

import java.lang.Long;
import javax.persistence.*;
import javax.validation.constraints.*;
import java.io.Serializable;
/**
 * The Usuario
 * 
 * @author KUKULKAN
 *
 */
@Entity
@Table(name = "USUARIO")
public class Usuario implements Serializable {
    private static final long serialVersionUID = 1L;

    /**
     * Este campo fue generado automaticamente por KUKULKAN 
     * Este campo corresponde a la llave primaria id
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    @Id
    @SequenceGenerator(name = "SEQ_USUARIO", sequenceName = "SEQ_USUARIO", allocationSize=100)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "SEQ_USUARIO")
    @Column(name = "id", unique = true, nullable = false)
    private Long id;
	
    /**
     * Este campo fue generado automaticamente por KUKULKAN 
     * Este campo corresponde a la tabla USUARIO
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    @Column(name = "IMAGEN")
    @Basic(fetch = FetchType.LAZY)
    @Lob
    private byte[] imagen;
	
    /**
     * Este campo fue generado automaticamente por KUKULKAN 
     * Este campo corresponde a la tabla USUARIO
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    @Column(name = "IMAGEN_CONTENT_TYPE")
    private String imagenContentType;
	
    /**
     * Este campo fue generado automaticamente por KUKULKAN 
     * Este campo corresponde a la tabla USUARIO
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    @NotNull
    @Column(name = "NOMBRE", nullable = false)
    private String nombre;
	
    /**
     * Este constructor fue generado automáticamente por KUKULKAN
     * 
     */
    public Usuario() {

    }
    
    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método GETTER fue generado para la llave primaria USUARIO.id
     *
     * @return el valor de id
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public Long getId() {
        return id;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método SETTER fue generado para la llave primaria. USUARIO.id
     *
     * @return el valor de area_conocimiento.id
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public void setId(Long id) {
        this.id = id;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método GETTER fue generado para la propiedad USUARIO.IMAGEN
     *
     * @return el valor de imagen
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public byte[] getImagen() {
        return imagen;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método SETTER fue generado para la propiedad. USUARIO.imagen
     *
     * @return el valor de Imagen
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public void setImagen(byte[] imagen) {
        this.imagen = imagen;
    }
    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método GETTER fue generado para la propiedad USUARIO.IMAGEN_CONTENT_TYPE
     *
     * @return el valor de imagenContentType
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public String getImagenContentType() {
        return imagenContentType;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método SETTER fue generado para la propiedad. USUARIO.imagenContentType
     *
     * @return el valor de ImagenContentType
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public void setImagenContentType(String imagenContentType) {
        this.imagenContentType = imagenContentType;
    }
    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método GETTER fue generado para la propiedad USUARIO.NOMBRE
     *
     * @return el valor de nombre
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public String getNombre() {
        return nombre;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN 
     * Este método SETTER fue generado para la propiedad. USUARIO.nombre
     *
     * @return el valor de Nombre
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    /**
     * Este método fue generado automaticamente por KUKULKAN
     *
     * @return el valor de representado por la entidad Usuario
     *
     * @kukulkanGenerated 2017-10-19T16:48:30Z
     */
    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append(getClass().getSimpleName());
        sb.append(" [");
        sb.append("Hash = ").append(hashCode());
        sb.append(", imagen=").append(imagen);
        sb.append(", imagenContentType=").append(imagenContentType);
        sb.append(", nombre=").append(nombre);
        sb.append("]");
        return sb.toString();
    }
}
```


