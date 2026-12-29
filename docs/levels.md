# Progresión de niveles

## Nivel 1 — `basic` (actual, ambas jugadoras)
Sumas de un dígito: `a + b` donde `a, b ∈ [1, 9]`
- Rango de respuestas: 2–18
- Paula y Lucía están aquí ahora

## Nivel 2 — `carry` (próximo para Lucía)
Sumas con llevada: `a + b` donde `a ∈ [31–59]`, `b ∈ [1–9]`, y `(a % 10) + b > 9`
- Ejemplos: 37+8=45, 45+6=51, 59+4=63
- Fuerza el concepto de llevada en unidades
- Rango de respuestas: 32–68
- Implementación: en `generateQuestions()` filtrar por `(a % 10) + b > 9`

## Nivel 3 — `subtraction` (futuro)
Restas de un dígito: `a - b` donde `a ∈ [2–18]`, `b ∈ [1–9]`, resultado ≥ 0
- Variante básica: `a, b ∈ [1–9]`, `a ≥ b`
- Variante avanzada: incluir minuendos de 2 dígitos (complementa nivel 2)

## Nivel 4 — `multiplication` (futuro)
Tablas de multiplicar: `a × b` donde `a, b ∈ [1–10]`
- Empezar por tablas del 2, 5, 10 (las más fáciles)
- Luego 3, 4, 6, 7, 8, 9
- Repetición espaciada especialmente útil aquí

## Nivel 5 — `mixed` (futuro)
Mezcla de operaciones según nivel alcanzado por la jugadora.

---

## Cambios de código necesarios para nivel 2

1. Añadir `level: 'basic'` al `DEFAULT_PLAYER` en `server.js` y en el JS de `kumon.html`
2. En `generateQuestions(pd)`, ramificar según `pd.level`:
   ```js
   if (pd.level === 'carry') {
     // generar a ∈ [11-29], b ∈ [1-9], (a%10)+b > 9
   } else {
     // lógica actual: a,b ∈ [1-9]
   }
   ```
3. Mostrar el nivel en la pantalla de perfil/estadísticas
4. Añadir opción al admin (o manual vía Firebase) para cambiar el nivel de una jugadora

## Notas pedagógicas
- No mezclar niveles dentro de una misma sesión (confunde más que ayuda)
- El repaso (últimas 10 preguntas) debe usar el mismo nivel que la sesión
- La repetición espaciada (`mistakes`, `slow`) funciona igual en todos los niveles
