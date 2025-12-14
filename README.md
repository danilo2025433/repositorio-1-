# repositorio-1-
Tarea Práctica: Evolución de Mini-Turtle
Versión Funcional (Modularidad)
estructura del paquete


mini_turtle/
│
├── __init__.py
├── movimiento.py
└── tablero.py


- __init__.py → expone la interfaz pública (adelante, abajo, reiniciar).
- movimiento.py → contiene la lógica de movimiento horizontal y vertical.
- tablero.py → contiene la lógica del tablero y la barra vertical.

 Paso 2: Definir las funciones
movimiento.py
# mini_turtle/movimiento.py

posicion_x = 0  # posición horizontal global

def adelante(pasos: int):
    """Avanza la tortuga en el eje X."""
    global posicion_x
    posicion_x += pasos
    return posicion_x

def reiniciar():
    """Reinicia la posición horizontal a 0."""
    global posicion_x
    posicion_x = 0
    return posicion_x



tablero.py
# mini_turtle/tablero.py

def abajo(meta: int):
    """Dibuja una barra vertical hasta la meta."""
    posicion = 0
    while posicion < meta:
        pasos = int(input("¿Cuántas posiciones quieres que baje la barra? "))
        posicion += pasos
        if posicion > meta:
            posicion = meta
        
        # Dibujar todas las casillas desde arriba hasta la posición actual
        for i in range(posicion):
            print("|")



 Paso 3: Exponer la interfaz limpia
__init__.py
# mini_turtle/__init__.py

from .movimiento import adelante, reiniciar
from .tablero import abajo

__all__ = ["adelante", "abajo", "reiniciar"]



 Paso 4: Usar el paquete


# Ejemplo de uso
print("Posición inicial:", adelante(0))
print("Avanzando 3 casillas:", adelante(3))
print("Reiniciando posición:", reiniciar())

# Dibujar barra vertical hasta meta
abajo(10)



 Resultado
- Los usuarios solo necesitan importar desde mini_turtle.
- La lógica está separada en módulos (movimiento y tablero).
- La función nueva reiniciar() ya está incluida

- # mini_turtle/main.py

from mini_turtle import adelante, abajo, reiniciar

# Dibujar una escalera horizontal
print("=== Dibujando escalera horizontal ===")
casillas = int(input("¿Cuántas casillas quieres avanzar? "))
tablero = ["_"] * (casillas + 1)

for i in range(casillas + 1):
    tablero[i] = "-"
print("".join(tablero))

# Dibujar barra vertical
print("\n=== Dibujando barra vertical ===")
abajo(10)

# Reiniciar posición
print("\nReiniciando posición...")
reiniciar()
print("Posición reiniciada a 0")

# Dibujar algo nuevo (otra escalera)
print("\n=== Dibujando nueva escalera ===")
casillas = int(input("¿Cuántas casillas quieres avanzar ahora? "))
tablero = ["_"] * (casillas + 1)

for i in range(casillas + 1):
    tablero[i] = "-"
print("".join(tablero))

Resultado
- drawer_logic.py contiene toda la lógica y la variable global.
- __init__.py expone una interfaz limpia (adelante, abajo, reiniciar).
- main.py prueba las funciones: dibuja una escalera, una barra vertical, reinicia y dibuja otra escalera.



