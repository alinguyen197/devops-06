FROM eclipse-temurin:25-jdk AS builder

WORKDIR /app

# Tải thư viện bên java
# ./ copy cả folder
# . thì là file
COPY .mvn ./.mvn
COPY mvnw .
COPY pom.xml .

# Tải thư viện
RUN ./mvnw dependency:go-offline

# build source ngôn ngữ
# build ra folder target
COPY . .
RUN ./mvnw package -DsTests 

FROM eclipse-temurin:25-jdk AS runner

WORKDIR /app

# Copy file *.jar => copy qua đổi tên app.jar
COPY --from=builder /app/target/*.jar app.jar

CMD ["java", "-jar", "app.jar"]

# docker build -t java-image .
# docker run --name java-container -d -p 8003:8080 --env-file=.env java-image