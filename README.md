# Launch Arcade

Physics launcher arcade mobile. Lanza personajes sobre ciudades y destrui todo.

## Probar ahora (navegador)

```bash
cd launch-arcade
npx serve www -p 8081
```

Abrir http://localhost:8081 (o desde el celu en la misma WiFi).

## Controles

- **Arrastra hacia atras** desde el personaje = apuntar (como tirachinas)
- **Solta** = lanzar
- El angulo y fuerza dependen de cuanto arrastres
- La linea punteada muestra la trayectoria estimada
- La barra de color muestra la potencia (verde → amarillo → rojo)

## Compilar APK Android

### Requisitos
- Node.js 18+
- Android Studio (SDK 33+)
- Java 17+

### Pasos

```bash
npm install
npx cap add android
npx cap sync
npx cap open android   # compilar desde Android Studio
# o desde terminal:
cd android && ./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

### Instalar en celular
1. Copiar APK al celu (cable, Drive, Telegram, etc.)
2. Ajustes > Seguridad > Fuentes desconocidas = ON
3. Abrir el APK e instalar

## Gameplay

### Puntuacion
| Objeto | Puntos base |
|--------|------------|
| Edificio (por piso) | 100-500 |
| Auto | 200 |
| Arbol | 50 |
| Poste | 30 |

Los puntos se multiplican por velocidad de impacto y combos.

### Personajes
| Personaje | Habilidad | Costo |
|-----------|-----------|-------|
| Don T. | Rebote extra | Gratis |
| El Gordo | Mas peso/destruccion | 800 |
| El Bomba | Explota al impactar | 1500 |
| El Pinball | Super rebote x5 | 2500 |

### Combos
Destruir cosas rapido encadena combos que multiplican puntos.

### Efectos
- Slow motion en impactos fuertes
- Camera shake
- Particulas de escombros y humo
- Trail visual durante el vuelo
- Explosion (personaje Bomba)

## Stack
- Phaser 3 + Matter.js (fisica real con rigidbodies)
- Web Audio API (sonidos procedurales)
- Assets 100% procedurales (cero archivos externos)
- Capacitor para APK Android
