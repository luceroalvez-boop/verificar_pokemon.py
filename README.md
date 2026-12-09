# verificar_pokemon.py
# Conectividad y Protocolo HTTP con PokéAPI

## Descripción

Este proyecto fue desarrollado como parte del reto semanal sobre conectividad y protocolo HTTP. El objetivo es realizar peticiones a una API externa utilizando Python y la librería `requests`, verificando la existencia de un Pokémon mediante los códigos de estado HTTP.

## Objetivo

Construir una aplicación capaz de conectarse a la PokéAPI y validar si un Pokémon existe antes de procesar sus datos.

## Tecnologías utilizadas

- Python 3
- Librería Requests
- PokéAPI (https://pokeapi.co)

## Funcionamiento

El programa:

1. Solicita el nombre de un Pokémon.
2. Construye dinámicamente la URL de consulta.
3. Realiza una petición HTTP GET a la PokéAPI.
4. Evalúa el código de estado de la respuesta.
5. Muestra un mensaje según el resultado:
   - **200:** Pokémon encontrado.
   - **404:** Pokémon no encontrado.
6. Maneja tiempos de espera para evitar bloqueos.

## Estructura del proyecto

```
pokemon_api/
│
├── main.py
└── README.md
```

## Ejecución

1. Instalar la librería requests:

```bash
pip install requests
```

2. Ejecutar el programa:

```bash
python main.py
```

3. Ingresar el nombre de un Pokémon cuando el sistema lo solicite.

## Ejemplo de salida

### Pokémon existente

```
Ingresa el nombre del Pokémon: pikachu
Pokémon encontrado
```

### Pokémon inexistente

```
Ingresa el nombre del Pokémon: pokemon123
Pokémon no encontrado
```

## Criterios cumplidos

✅ Realización de peticiones exitosas a la PokéAPI.

✅ Validación correcta de los códigos HTTP 200 y 404.

✅ Manejo de timeout para evitar bloqueos en la conexión.

Proyecto desarrollado con fines educativos.
