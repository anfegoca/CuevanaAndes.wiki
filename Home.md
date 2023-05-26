# Diagrama de clases

![Diagrama del proyecto](https://app.genmymodel.com/api/projects/_wdML0PpoEe2JlLbgf0QSMg/diagrams/_wdML0_poEe2JlLbgf0QSMg/jpeg)

# Glosario de Términos

| Término       | Descripción                                                                                                          |
|---------------|----------------------------------------------------------------------------------------------------------------------|
| Platform      | El servicio en línea donde se pueden ver y transmitir series de TV. Ejemplos: Netflix, Amazon Prime Video, Hulu.      |
| Plan          | La suscripción o membresía que un usuario elige en una plataforma para acceder a su contenido.                        |
| Category      | La clasificación o etiqueta asignada a una serie de TV para organizar y agrupar contenido similar.                   |
| Episodio      | Una parte individual de una serie de TV que se emite o se puede ver por separado.                                    |
| Serie         | Un conjunto de episodios relacionados que cuentan una historia continua o presentan un tema común.                   |
| Collaborator  | Una persona que participa en la creación de una serie de TV. Puede ser un actor o un director.                       |
| Actor         | Un profesional que interpreta un papel en una serie de TV y da vida a los personajes.                                |
| Director      | La persona encargada de dirigir y supervisar la producción de una serie de TV.                                      |

# Relaciones entre los objetos

1. Una **Platform** puede tener varios **Plan** de suscripción disponibles para los usuarios.

2. Una **Platform** tiene varias **Category** asociadas.

3. Cada **Serie** pertenece a una **Category** específica.

4. Una **Serie** puede tener múltiples **Episode**.

5. Un **Collaborator** puede participar en la creación de varias **Serie**. Un **Collaborator** puede ser un **Actor** o un **Director**.

6. Un **Episodio** puede tener múltiples **Collaborator**, como **Actor** y **Director**.