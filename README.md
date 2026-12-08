# Kata 4 - Servicio Web REST con Javalin y Cliente HTTP

Implementación de un servicio web ligero en Java 21 con **Javalin** y un cliente HTTP desacoplado siguiendo **Arquitectura Hexagonal (Puertos y Adaptadores)** y serialización JSON con **Gson**.

## Arquitectura del Proyecto

```text
src/main/java/software/ulpgc/katas/
├── application/
│   ├── domain/       # Modelos inmutables (FibonacciSeries)
│   ├── ports/        # Contratos de entrada/salida y excepciones de dominio
│   └── usecases/     # Lógica de negocio pura (FibonacciCalculationUseCase)
├── infrastructure/
│   ├── adapters/http/# Cliente HTTP Java 11+, parser JSON y manejo de errores
│   ├── config/       # Configuración centralizada de URL base (ServiceConfig)
│   └── server/       # Endpoints REST Javalin (/hola, /fibonacci)
├── ServerMain.java   # Punto de entrada del servidor (puerto 8080)
└── ClientMain.java   # Punto de entrada del cliente consumidor



Endpoints Disponibles
GET /hola?name=<nombre> — Devuelve un saludo en texto plano.

GET /fibonacci?count=<n> — Devuelve en formato JSON los primeros n términos de la serie de Fibonacci (0 <= n <= 50).

Cómo Ejecutar
Arrancar el servidor ejecutando software.ulpgc.katas.ServerMain.

Ejecutar el cliente software.ulpgc.katas.ClientMain (opcionalmente configurando la variable de entorno SERVICE_BASE_URL).

Vídeo de Presentación
Ver demostración y explicación de la Kata 4
https://drive.google.com/file/d/1hS1tMpvVqI-GhdeasROEJRTXHKdjFVrN/view?usp=sharing
