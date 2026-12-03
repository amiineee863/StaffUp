# syntax=docker/dockerfile:1

# ============ Étape 1 : compilation (image avec JDK + Maven wrapper) ============
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /workspace

# 1) D'abord le pom et le wrapper seuls : les dépendances sont téléchargées dans une
#    couche Docker séparée, réutilisée tant que le pom.xml ne change pas.
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN chmod +x mvnw && ./mvnw -B -q dependency:go-offline

# 2) Ensuite le code source (change souvent -> seule cette partie est refaite).
COPY src/ src/
RUN ./mvnw -B -q package -DskipTests

# 3) Découpage du jar en couches (dépendances / code) pour une image plus efficace.
RUN cp target/*.jar application.jar \
 && java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# ============ Étape 2 : exécution (image avec JRE uniquement) ============
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Ne jamais faire tourner une application en root dans un conteneur.
RUN addgroup -S spring && adduser -S spring -G spring

COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./

USER spring

ENV SPRING_PROFILES_ACTIVE=prod \
    JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "application.jar"]