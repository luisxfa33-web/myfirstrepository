# my-first-deploy

Aplicación Java de consola que imprime "Hola Mundo".

## Requisitos
- Java 11 o superior
- Maven (opcional)

## Compilar y ejecutar

### Con Maven:
```powershell
cd C:\Users\luisf\OneDrive\Documentos\Practicas\despliegues\my-first-deploy
mvn package
mvn exec:java
```

### Con Java (sin Maven):
```powershell
cd C:\Users\luisf\OneDrive\Documentos\Practicas\despliegues\my-first-deploy
javac -d out src\main\java\com\example\myfirstdeploy\App.java
java -cp out com.example.myfirstdeploy.App
```

## Abrir en VS Code
```powershell
code C:\Users\luisf\OneDrive\Documentos\Practicas\despliegues\my-first-deploy
```