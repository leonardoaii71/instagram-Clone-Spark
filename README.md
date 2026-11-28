# Instagram Clone Spark

## What this is

**Instagram Clone Spark** is a Java-based photo-sharing social network inspired by Instagram. It supports user accounts, profiles, photo posts, timelines, followers, comments, likes, tags, and image uploads.

### Stack

- **Language:** Java 8
- **Framework / runtime:** Spark Java 2.3
- **Template engine:** FreeMarker
- **Data:** Hibernate 5 JPA with H2 Database
- **Frontend:** HTML, CSS, JavaScript, and Bootstrap 3
- **Notable libraries:** Gson, Jersey 2.22, SLF4J

## How it's organized

```text
src/main/java/com/parcial2_grupo7/
  main/       Spark routes, application entry point, JSON utilities
  Clases/     JPA entities for users, posts, comments, and tags
  Servicios/  Database operations and entity maintenance classes

src/main/resources/
  META-INF/   JPA persistence configuration
  template/   FreeMarker pages for profiles, timelines, and posts
  Recursos/   Bootstrap, CSS, JavaScript, fonts, and images
  timeline.html  Static timeline placeholder

web/WEB-INF/
  web.xml     Servlet 3.1 configuration for the REST endpoint
```

**How it fits together:** `Main.java` initializes the H2 database and registers Spark routes for authentication, profiles, timelines, posts, comments, follows, and likes. JPA entities in `Clases` are persisted through `GestionDB.java` and maintenance services, while FreeMarker templates render the web interface.

## How to run it

This project uses Gradle and the Java 8 toolchain.

```bash
git clone https://github.com/leonardoaii71/instagram-Clone-Spark.git
cd instagram-Clone-Spark
./gradlew run
```

The persistence unit connects to an H2 TCP database at:

```text
jdbc:h2:tcp://localhost/~/pruebaImg
```

Start H2 in TCP mode before launching the application, and ensure Java 8 is available.

## Try asking

- How can I replace the H2 configuration in `persistence.xml` with an embedded database?
- What routes in `Main.java` implement posts, comments, followers, and likes?
- Which features listed in the README are not yet implemented?
