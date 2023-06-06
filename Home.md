# Tecnicatura Universitaria en Programación 2023 - Los Chiperos

## *Wiki de GitHub del Equipo Los Chiperos*

### **¡Bienvenidos a la Wiki de la Tecnicatura Universitaria en Programación 2023!**

*En esta wiki encontrarás información detallada sobre el equipo "Los Chiperos" y nuestro recorrido en la Tecnicatura Universitaria en Programación de la Universidad Tecnológica Nacional.*

*Aquí podrás explorar diversos temas relacionados con nuestra formación, proyectos, tecnologías aprendidas y experiencias compartidas. Desde el desarrollo de software hasta las últimas tendencias en programación, esta wiki es una fuente de conocimiento para estudiantes, profesores y entusiastas de la programación.*

*Descubre más sobre nuestro equipo, las materias cursadas, los proyectos destacados y nuestras metas profesionales. Además, encontrarás recursos útiles, enlaces a repositorios de GitHub y documentación relevante para apoyar tus estudios y proyectos personales.*

*¡Explora, aprende y únete a la comunidad de programadores con Los Chiperos en la Tecnicatura Universitaria en Programación 2023!*

#### **¡Diviértete explorando nuestra wiki y aprovecha al máximo tu experiencia en la Tecnicatura Universitaria en Programación!**

```java
public class WikiPortadaGenerator {
    public static void main(String[] args) {
        String equipo = "Los Chiperos";
        String carrera = "Tecnicatura Universitaria en Programación";
        String universidad = "Universidad Tecnológica Nacional";
        int anio = 2023;

        String titulo = carrera + " " + anio + " - " + equipo;
        String subtitulo = "Wiki de GitHub";
        String bienvenida = "¡Bienvenidos a la Wiki de la " + carrera + " " + anio + "!";
        String contenido = "En esta wiki encontrarás información detallada sobre el equipo \"" + equipo + "\" y nuestro recorrido en la " + carrera + " de la " + universidad + ".\n\n"
                + "Aquí podrás explorar diversos temas relacionados con nuestra formación, proyectos, tecnologías aprendidas y experiencias compartidas. Desde el desarrollo de software hasta las últimas tendencias en programación, esta wiki es una fuente de conocimiento para estudiantes, profesores y entusiastas de la programación.\n\n"
                + "Descubre más sobre nuestro equipo, las materias cursadas, los proyectos destacados y nuestras metas profesionales. Además, encontrarás recursos útiles, enlaces a repositorios de GitHub y documentación relevante para apoyar tus estudios y proyectos personales.\n\n"
                + "¡Explora, aprende y únete a la comunidad de programadores con " + equipo + " en la " + carrera + " " + anio + "!\n\n"
                + "¡Diviértete explorando nuestra wiki y aprovecha al máximo tu experiencia en la " + carrera + "!";

        String portada = generateWikiPortada(titulo, subtitulo, bienvenida, contenido);
        System.out.println(portada);
    }

    public static String generateWikiPortada(String titulo, String subtitulo, String bienvenida, String contenido) {
        StringBuilder portadaBuilder = new StringBuilder();
        portadaBuilder.append("== ").append(titulo).append(" ==\n\n");
        portadaBuilder.append("=== ").append(subtitulo).append(" ===\n\n");
        portadaBuilder.append(bienvenida).append("\n\n");
        portadaBuilder.append(contenido);
        return portadaBuilder.toString();
    }
}

```

![cursos](https://github.com/CodeSystem2022/2023-los_chiperos/assets/92276879/6ca222f2-0225-40a3-9195-aa3e0bcb7290)

