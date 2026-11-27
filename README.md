# Instalación Abandonada - Evaluación Sumativa N°3

Desarrollo de Video Juegos (TILE22) - Profesor: José Ramírez Gutiérrez

Autor/a: [ESCRIBE AQUÍ TU NOMBRE COMPLETO]

Prototipo 3D en primera persona hecho en Unity 6.3 LTS (6000.3.22f1), plantilla URP.
Estás en una instalación de investigación abandonada: recoge los módulos de energía,
esquiva (o destruye) a los robots de seguridad y escapa por la puerta verde de emergencia.

## Cómo jugar
1. Abrir el proyecto con Unity 6000.3.22f1.
2. Abrir la escena `Assets/Scenes/MenuPrincipal.unity` y presionar Play.

Controles: WASD mover, mouse mirar, Espacio saltar, clic izquierdo disparar,
E recoger módulo, Esc o P pausa, R reiniciar al terminar.

## Técnica de detección elegida
Raycast (`Assets/Scripts/InteractuarRaycast.cs`): recoger módulos y disparar a los robots.
Los robots también usan Raycast para ver al jugador (`Robot.cs`).

## Scripts (Assets/Scripts)
- `ControlJuego`: energía, módulos, interfaz, audio, pausa, victoria y derrota.
- `JugadorMovimiento`, `CamaraPrimeraPersona`, `InteractuarRaycast`
- `Robot`, `BalaRobot`, `Modulo`, `Celda`, `Puerta`
- `MenuPrincipal`, `MirarCamara`
