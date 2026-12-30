# Local Quality Gate — v0.1
Validaciones de código para repositorios privados, compatibles con codeindex.
Diseñado para copiar a cualquier repositorio, sin servicio SaaS, cuenta de Semgrep,
GitHub Action ni servidor nuevo. El kit no instala dependencias ni modifica
el contenido analizado. Los comandos de proyecto que configures pueden tener
efectos propios (por ejemplo, una compilación genera archivos).

## Qué hace

| Comprobación | Alcance | Cuándo |
|---|---|---|
| codeindex | Índice actualizado, opcional | Pre-commit / auditoría |
| Gitleaks CLI | Secretos en cambios staged | Pre-commit |
| Gitleaks CLI | Historial alcanzable desde referencias locales, incluyendo ramas | Auditoría |
| Semgrep CE | Patrones de seguridad con reglas locales | Pre-commit / auditoría |
| Larastan, ESLint, TypeScript, .NET, etc. | Calidad según el lenguaje y configuración | Pre-commit / auditoría |

Un fallo de una comprobación habilitada, una dependencia ausente o una
configuración inválida detiene el proceso; no da un falso resultado exitoso.
Las comprobaciones se ejecutan secuencialmente y se detienen en el primer fallo.

## 1. Prerrequisitos

- Git, Node.js >= 22 (igual que codeindex).
- [Gitleaks CLI](https://github.com/gitleaks/gitleaks#installing), versión que admita `git --staged`.
  No instalar la GitHub Action.
- [Semgrep CE](https://semgrep.dev/docs/getting-started/quickstart), CLI con motor OSS.
- Dependencias del proyecto ya instaladas, si configuras análisis propios.

Comprueba `git --version`, `node --version`, `gitleaks version` y `semgrep --version`.
En Windows recomiendo WSL2 para que Git, Node y los analizadores estén en el
mismo entorno. El flujo se verificó en Linux; Windows/macOS no se han probado.

## 2. Preparación

Extrae el ZIP. Copia la carpeta oculta `.quality-gate/` en la raíz de tu
repositorio (junto a `.git`). No copies la carpeta `tests/` si solo quieres usar
el kit. No hace falta subir el kit a GitHub, aunque puedes versionarlo en
tu repo privado para que esté disponible en todos los clones.

Ajusta `.quality-gate/config.json`. Puedes usar los ejemplos en `profiles/`:

- Laravel: copia `profiles/laravel.json` a `config.json` y usa PHPStan/Larastan
  ya configurado en el proyecto (`phpstan.neon` y dependencias en `vendor/`).
- TypeScript: copia `profiles/typescript.json` y comprueba que el proyecto
  tenga un tsconfig y ESLint configurado.
- .NET: `profiles/dotnet.json` ejecuta una compilación sin restaurar paquetes.
  Si es Unity, configura en su lugar el comando de pruebas/compilación de
  tu proyecto; no presupongas que un build .NET genérico sirve.

Por ejemplo, para habilitar codeindex directamente:

```json
{
  "requireCleanTracked": true,
  "codeindex": ".claude/skills/codeindex/scripts/codeindex.mjs",
  "gitleaks": true,
  "semgrepRules": [".quality-gate/rules.yml"],
  "commands": [
    {"name": "Larastan", "exe": "php", "args": ["vendor/bin/phpstan", "analyse", "--no-progress"]}
  ]
}
```

Usa la ruta relativa real de codeindex (la del ejemplo corresponde a una
instalación por proyecto). Si el hook anterior de codeindex ya se encargará
de validar el índice, deja `"codeindex": null`; si quieres que también se
ejecute de forma independiente con `check` o `audit`, indica la ruta.

`commands` acepta cualquier lista de ejecutables locales y sus argumentos.
No se usa un shell, no hay ejecución automática de comandos generados.
Agrega tests si quieres que el gate los ejecute; se recomienda que los tests
sean locales, sin usar credenciales o servicios de producción.

Reglas Semgrep: el archivo incluido tiene **solo tres reglas didácticas**
(JS/TS eval, Python eval y PHP unserialize), que señalan situaciones para
revisión. No constituyen un escáner completo de seguridad ni cubren todos
los lenguajes. Incorpora reglas comunitarias apropiadas, revisadas y guardadas
en archivos locales dentro del repo. Puedes usar el [repositorio de reglas
comunitarias](https://github.com/semgrep/semgrep-rules) como referencia; revisa
las licencias de las reglas antes de redistribuirlas. No uses URLs ni
`--config auto` para un escaneo estrictamente local. El kit solo acepta rutas
locales a reglas. Si no deseas utilizar Semgrep en un proyecto, configura
`"semgrepRules": []` (no equivale a pasar un análisis de seguridad).

## 3. Prueba manual (sin instalar hooks)

Desde la raíz del repo:

```bash
git add .quality-gate
node .quality-gate/gate.mjs audit
node .quality-gate/gate.mjs check
```

- `audit`: Gitleaks revisa los commits alcanzables desde las referencias
  que ya están en el clon (`--log-opts=--all`); Semgrep y los comandos
  configurados revisan el árbol de trabajo actual. No hace fetch.
- `check`: Gitleaks examina el diff que va al commit. Semgrep y los
  analizadores ven el árbol de trabajo, no una instantánea aislada del index.
  Por eso el gate, por defecto, exige que no haya cambios rastreados sin
  stage. Los archivos no rastreados aún pueden influir en los resultados.
- Si quieres revisar secretos en archivos actuales, incluidos los que todavía
  no están preparados para commit, ejecuta además `gitleaks dir --redact .`.
  El comando puede detectar credenciales legítimas en archivos locales:
  examínalas en tu terminal, no las pegues en un chat.
- Las alertas pueden ser falsos positivos. No desactives una validación
  completa solo para evitar resolver un hallazgo concreto.

## 4. Activar el pre-commit

Si no había un hook anterior:

```bash
node .quality-gate/gate.mjs install
```

Si ya existe el hook de codeindex (u otro hook conocido), **no lo sobrescribe
por defecto**. Revisa el hook y, si aceptas que se encadene:

```bash
node .quality-gate/gate.mjs install --chain-existing
```

El instalador mueve el hook anterior a un archivo de respaldo en el mismo
directorio. El nuevo despachador ejecuta primero ese hook; si falla, el commit
se bloquea. A continuación llama al gate. Otros tipos de hooks no se tocan.
En el caso de un gestor de hooks personalizado que dependa del nombre del
archivo o de `core.hooksPath`, integra manualmente la línea siguiente en el
pre-commit de ese gestor (el instalador rechaza un `core.hooksPath` existente
y repos con múltiples worktrees):

```sh
node .quality-gate/gate.mjs check || exit 1
```

**Compatibilidad con codeindex:** en la versión pública inspeccionada
(0.2.0), `install-hook` reemplaza un hook si reconoce la palabra
`codeindex`. Este despachador no contiene esa palabra y el instalador de
codeindex, en esa versión, se niega a sobrescribirlo. No necesitas volver a
ejecutar el instalador de codeindex después de instalar el gate; si cambia
su lógica en futuras versiones, verifica el hook. El archivo del gate es
versionable, pero Git no versiona ni clona automáticamente los hooks de
`.git/hooks`; instala cada clon explícitamente.

Para desinstalar, desde la raíz:

```bash
node .quality-gate/gate.mjs uninstall
```

El desinstalador solo actúa cuando el despachador instalado coincide byte a
byte con el de esta versión del kit. Si fue modificado, se detiene para
no destruir cambios. Restaura el hook previo si existía. Desinstala antes
de sustituir el kit por una versión que cambie el despachador.

## 5. Privacidad, cobertura y límites

- No usa servicios de revisión externos. No hay llamadas de red en el
  despachador ni en el runner. El escaneo de Gitleaks imprime hallazgos
  con los secretos redactados (`--redact=100 --verbose`).
- Semgrep se ejecuta con `scan`, no `ci`; reglas locales, motor OSS,
  métricas y comprobación de versión desactivadas, sin validación de secretos
  ni token de plataforma. La salida solo va al terminal.
- Esto no implementa una barrera de red a nivel del sistema. Instalar
  dependencias, usar reglas remotas, ejecutar comandos propios o
  configurar programas con telemetría podría generar tráfico. Para
  exclusión verificable de tráfico, instala antes las herramientas y
  reglas, después ejecuta el análisis en un entorno sin salida a Internet.
- No es equivalente a un análisis de dependencias (SCA), un análisis
  de imágenes Docker, pruebas de integración ni a una revisión humana.
  Semgrep CE tiene limitaciones de análisis entre archivos. Gitleaks
  tampoco detecta todos los secretos.
- Los hooks locales pueden omitirse con `git commit --no-verify`. Para
  exigir validaciones a todo un equipo necesitarás un control adicional
  en CI/servidor. Un runner autoalojado de GitHub sigue publicando logs
  de ejecución en GitHub; no subas fragmentos o artefactos confidenciales.
- Consulta [Gitleaks CLI](https://github.com/gitleaks/gitleaks),
  [CLI de Semgrep](https://docs.semgrep.dev/cli-reference),
  [métricas de Semgrep](https://docs.semgrep.dev/metrics)
  y [código del instalador de codeindex](https://github.com/Samleinav/codeindex/blob/main/scripts/codeindex.mjs).

## Verificación del kit

```bash
python3 tests/test_gate.py
```

En Linux, se ejecutaron 10 pruebas con Git y Node reales, repositorios temporales y
dobles de los analizadores: commits bloqueados/aprobados, ejecución de
reglas locales y flags, preservación/restauración del hook, rechazo de
hooksPath personalizado, herramientas ausentes, cambios sin stage, rutas
no locales y propagación de fallos.

También se ejecutaron estas pruebas reales (repositorios temporales, sin
código privado):

- Gitleaks 8.30.1 y Semgrep CE 1.190.0: análisis limpio aprobado,
  commit aprobado, detección de una credencial sintética redactada, y
  detección individual de los tres patrones de ejemplo; revisión del historial.
- codeindex 0.2.0 (commit público f888a8b740014d94eb6b2e9c1284159097b99ef3):
  se instaló el hook real, se encadenó, se verificó que reinstalar codeindex
  rechazara la sobrescritura y se restauró el hook original byte por byte.

Para reproducir las pruebas de integración (Linux/WSL, con las herramientas
instaladas):

```bash
sh tests/test_real.sh
sh tests/test_codeindex.sh /ruta/absoluta/codeindex/scripts/codeindex.mjs
```

No se probaron Larastan, ESLint, TypeScript ni .NET con un proyecto real:
sus perfiles son ejemplos configurables. No se abrieron ni modificaron tus
repositorios privados.
