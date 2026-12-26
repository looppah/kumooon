# Kumon App — Paula y Lucía

App de práctica matemática con gamificación (ruleta de premios) para las hijas del usuario.

## Stack
- **Frontend**: HTML + JS vanilla, sin frameworks — todo en `kumon.html`
- **Backend**: Firebase Realtime Database (REST API directa, sin SDK)
- **Hosting**: GitHub Pages → https://looppah.github.io/kumooon/kumon.html
- **Repo**: https://github.com/looppah/kumooon

## Archivos clave
| Archivo | Descripción |
|---------|-------------|
| `kumon.html` | App completa (único archivo de producción) |
| `server.js` | Servidor local Express (solo desarrollo, no usado en prod) |
| `kumon_data.json` | Copia local de datos (referencia; prod usa Firebase) |

## Firebase
- URL: `https://kumon-35df7-default-rtdb.europe-west1.firebasedatabase.app/kumon.json`
- Método: PUT para guardar todo el objeto, GET para leer
- **Ojo**: Firebase elimina objetos vacíos `{}` → siempre normalizar `mistakes` y `slow` a `{}` al cargar

## Jugadoras
| Jugadora | Color | Estado |
|----------|-------|--------|
| Paula    | `#FF6B9D` | Nivel básico (sumas 1 dígito) |
| Lucía    | `#A78BFA` | Nivel básico → próximo: llevada |

## Estructura de datos por jugadora
```json
{
  "money": 0.00,
  "sessions": 0,
  "total_correct": 0,
  "total_wrong": 0,
  "mistakes": {},
  "slow": {},
  "sessions_log": [],
  "prizes_log": [],
  "streak": 0,
  "last_played": null,
  "level": "basic"
}
```

## Sesión
- 50 preguntas: 40 normales + 10 de repaso (errores + lentas)
- Penalización: −10c al empezar, +10c devueltos al terminar
- Repetición espaciada: `mistakes` (peso 3×) y `slow` (peso 2×) para priorizar en futuras sesiones
- Umbral de lentitud: media + 1 desviación estándar de la sesión (cap 20s)

## Ruleta de premios
| Premio | Prob | EV aportado |
|--------|------|-------------|
| 10c | 60% | 0.06€ |
| 20c | 25% | 0.05€ |
| 50c | 10% | 0.05€ |
| 1€  | 3.5% | 0.035€ |
| 5€  | 1% | 0.05€ |
| 10€ | 0.5% | 0.05€ |
| **EV total** | | **~0.15€/sesión** |

## Progresión de niveles
Ver `docs/levels.md` para el plan completo.

### Cambiar el nivel de una jugadora (manual vía Firebase)
```bash
curl -X PATCH \
  "https://kumon-35df7-default-rtdb.europe-west1.firebasedatabase.app/kumon/lucia.json" \
  -H "Content-Type: application/json" \
  -d '{"level":"carry","mistakes":{},"slow":{}}'
```
El PATCH actualiza solo esos campos. Resetear `mistakes` y `slow` al subir de nivel — son específicos de cada nivel.

## Notas técnicas importantes
- AudioContext se inicializa dentro de un gesto del usuario (iOS lo requiere)
- `input.focus()` debe llamarse síncronamente en el handler del botón para mantener el teclado en iOS
- El campo `sessions_log` viene de Firebase como objeto `{0:{},1:{}}` → convertir con `Object.values()`
- `prizes_log` ídem — mismo fix al cargar
- El wheel angle se normaliza a `[0, 2π)` antes de calcular la rotación para evitar que gire hacia atrás
