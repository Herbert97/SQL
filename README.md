
# 2. Análisis SQL de Plataforma de Libros

## Descripción
Análisis de bases de datos relacionales de una plataforma de libros para identificar tendencias de consumo y comportamiento de usuarios.

## Objetivos
- Analizar engagement de usuarios.
- Identificar tendencias de mercado.
- Generar insights para toma de decisiones comerciales.

## Tecnologías utilizadas
- SQL
- Python
- Pandas
- SQLAlchemy
- Matplotlib

# Conclusiones del estudio.
El estudio tiene como objetivo analizar una base de datos de un servicio de libros para generar una propuesta de valor para un nuevo producto. Específicamente, se busca:

### 1. Analizar el mercado de libros post-2000
- Entender cuántos libros se han publicado en la era moderna (después del 1 de enero de 2000), 819 libros fueron publicados luego del 1 de enero del 2000.
- Total de libros: 819
 - Año con más publicaciones: 2006.0 (184 libros)
### 2. Evaluar el engagement de usuarios
- Medir la participación de usuarios a través de reseñas y calificaciones
- Calcular calificaciones promedio por libro
- autores con mejores calificaciones.
    - 0                          J.K. Rowling/Mary GrandPré               4.287097
    - 1                   Markus Zusak/Cao Xuân Việt Khương               4.264151
    - 2                                      J.R.R. Tolkien               4.246914
    - 3                                   Louisa May Alcott               4.192308
    - 4                                        Rick Riordan               4.080645
    - 5                                     William Golding               3.901408
    - 6                                       J.D. Salinger               3.825581
    - 7            Paulo Coelho/Alan R. Clarke/Özdemir İnce               3.789474
    - 8   William Shakespeare/Paul Werstine/Barbara A. M...               3.787879
    - 9                                          Lois Lowry               3.750000
    - 10                                          Dan Brown               3.741259
### 3. Identificar actores clave del mercado
- Encontrar las editoriales más productivas (excluyendo folletos)
- Identificar autores con mejor recepción crítica
  - Editorial líder: Penguin Books con 42 libros
    - Diferencia con el segundo lugar: 11 libros
    - Porcentaje del mercado (top 10): 19.3%
### 4. Entender el comportamiento de usuarios activos
- Analizar patrones de usuarios más comprometidos (que califican 50+ libros)
- Medir su nivel de participación en reseñas escritas
- el promedio de reseñas de texto por usuario realizada en mas de 50 libros es de 24.333333
    - Libro con más reseñas: Twilight (Twilight  #1) (1120 reseñas)
        - Calificación promedio general: 3.90
        - Número promedio de reseñas: 26.2

### Proposito final. 
- Toda esta información servirá para desarrollar estrategias para una nueva aplicación de libros, entendiendo:
- Qué tipo de contenido es más popular
- Quiénes son los actores importantes del mercado
- Cómo se comportan los usuarios más activos
- los libros de fantasia lideran las metricas.

---
