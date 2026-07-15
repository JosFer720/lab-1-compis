# Notas para el video (no es parte del repo, es guion de apoyo)

Guion corto para grabar el video no listado de YouTube. El código (`MiniLang.g4`,
`Driver.py`) se dejó tal cual estaba en el repo original, sin comentarios extra:
toda la explicación del entregable se dice en voz alta durante el video, apoyada
en este guion.

## 1. Análisis de la gramática (`program/MiniLang.g4`)

Decir en voz alta, mostrando el archivo:

- "Un archivo `.g4` declara una gramática ANTLR con `grammar NombreGramatica;`. El nombre
  debe coincidir con el nombre del archivo (`MiniLang.g4` -> `grammar MiniLang;`). De ahí
  ANTLR genera las clases `MiniLangLexer` y `MiniLangParser`."
- "Tiene dos tipos de reglas: las reglas del parser, en minúscula (`prog`, `stat`, `expr`),
  que definen la sintaxis, es decir cómo se combinan los tokens; y las reglas léxicas, en
  mayúscula (`ID`, `INT`, `NEWLINE`, `MUL`...), que definen el vocabulario, o sea qué
  secuencias de caracteres forman un token."
- "`prog` es la regla de inicio: un programa es una o más `stat` (statements)."
- "Cada `stat` puede ser una expresión que se imprime, una asignación, o una línea vacía."
- "El símbolo `#` después de cada alternativa (ej. `# assign`, `# MulDiv`) le pone una
  ETIQUETA a esa alternativa. ANTLR usa esa etiqueta para generar un contexto propio
  (ej. `AssignContext`, en vez de un solo `StatContext` genérico), lo que facilita
  distinguir cada caso al usar Visitors o Listeners más adelante."
- "El ORDEN de las alternativas en `expr` define la precedencia: ANTLR resuelve la
  ambigüedad dando prioridad a la alternativa que aparece primero, por eso `MulDiv`
  (`*`, `/`) va antes que `AddSub` (`+`, `-`), igual que en matemáticas."
- "Las reglas léxicas se procesan en orden y el lexer se queda con la que matchee más
  texto (o la primera declarada en caso de empate) antes de pasarle los tokens al parser."
- "`WS : [ \\t]+ -> skip ;` es una ACCIÓN LÉXICA: le dice al lexer que reconozca espacios
  y tabs pero los descarte, sin generar token ni pasarlo al parser."

## 2. Análisis del Driver (`program/Driver.py`)

- "`MiniLangLexer` y `MiniLangParser` no existen hasta correr
  `antlr -Dlanguage=Python3 MiniLang.g4`, que lee la gramática y genera esas clases
  en Python."
- "`FileStream` lee el archivo de entrada (pasado como argumento) como stream de
  caracteres."
- "`MiniLangLexer` convierte ese stream de caracteres en tokens."
- "`CommonTokenStream` es el buffer de tokens que el parser va consumiendo."
- "`MiniLangParser` arma el árbol sintáctico empezando en la regla `prog`, la regla
  de inicio de la gramática."
- "Si el input es sintácticamente válido, `parser.prog()` no imprime nada. Si hay
  errores de sintaxis, el ErrorListener por defecto de ANTLR los imprime a consola,
  pero no detiene el programa con una excepción ni cambia el exit code."

## 3. Generar Lexer/Parser y correr el caso VÁLIDO

Comandos (dentro del contenedor Docker, carpeta `/program`):

```bash
antlr -Dlanguage=Python3 MiniLang.g4
python3 Driver.py program_test.txt
```

Contenido de `program_test.txt`:

```
5 * 5
a = 4
b = 6
c = a + b
```

**Qué mostrar:** el comando no imprime nada y el programa termina con exit code 0.

**Qué decir:** "No hay salida porque el archivo es sintácticamente correcto: cada línea es
una expresión válida (`5 * 5`) o una asignación válida (`ID = expr`), terminada en salto
de línea, tal como lo pide la regla `stat`."

## 4. Correr el caso INVÁLIDO

```bash
python3 Driver.py program_test_invalid.txt
```

Contenido de `program_test_invalid.txt`:

```
5 * 5
a = 4 +
b = 6
c = a + + b
```

Salida esperada:

```
line 2:7 extraneous input '\n' expecting {'(', ID, INT}
line 3:2 mismatched input '=' expecting NEWLINE
line 4:8 extraneous input '+' expecting {'(', ID, INT}
```

**Qué decir de cada error:**

- **Línea 2** (`a = 4 +`): después del `+` la gramática espera otro operando (`(`, `ID` o
  `INT`), pero lo que sigue es el salto de línea. Por eso "extraneous input '\n'".
- **Línea 3** (`b = 6`): sola sería válida, pero como la línea 2 quedó incompleta, ANTLR
  intenta recuperarse del error anterior y arrastra `b` como si fuera el operando que
  faltaba. Al llegar al `=` no lo esperaba (esperaba fin de línea), de ahí
  "mismatched input '='".
- **Línea 4** (`c = a + + b`): hay dos `+` seguidos; después del primero se espera un
  operando, no otro operador. Por eso "extraneous input '+'".

**Cierre:** "Todos son errores sintácticos: la gramática detecta que falta un operando o
que aparece un token donde no lo esperaba, según las reglas definidas en `MiniLang.g4`."
