# MHL Sentinel

Servicio en contenedor Docker con GUI web mínima que vigila un directorio de archivo montado desde un NAS, detecta los proyectos terminados por reglas de carpeta, mantiene un historial **ASC MHL** por proyecto (crear, actualizar al cambiar, verificar periódicamente) y un manifiesto en la raíz que agrupa todos los proyectos, respetando un horario de inactividad para no cargar el servidor. No es una herramienta de offload ni de copia; la implementación de referencia `ascmhl` es el oráculo de conformidad.

**Este archivo es el router: lo único que un agente necesita leer para arrancar.** Sin conocimiento de dominio aquí; todo vive en el archivo al que apunta. Se actualiza en cada commit que cambie estructura, estado o comandos. El orden es el de lectura: primero cómo se trabaja (mapa, normas, skills, docs, comandos), y al final el estado, el siguiente paso y lo pendiente del owner, que cambian cada sesión.

## Mapa del repo
```
CLAUDE.md              este router
.claude/rules/         normas (una por archivo)        .claude/skills/   obsidian-vault · release
.claude/settings.json  hooks: pull + issues al arrancar · bloqueo de rutas/IPs al escribir · veto de atribuciones en commits y PR (D64) · push al cerrar (no-op sin remoto)
docs/decisiones.md     ADRs D1–Dn                      docs/bitacora/    una entrada por sesión (NN-slug.md); 02 cubre el MVP
docs/roadmap.md        hitos → tags v0.N.0              docs/contexto-archivo.md  el archivo real, anonimizado
docs/research/         informes de subagentes (inglés, TL;DR en español): spec ASC MHL · arquitectura del watcher
src/mhl_sentinel/      código (mhlwriter desde hito 0; history_mirror = espejo de ascmhl/ en /config, D59)  tests/  pytest; fixtures sintéticos en tests/fixtures/archive (make fixtures, gitignored)
.github/workflows/     ci.yml (push/PR); release.yml en hito 2    pyproject.toml · uv.lock · .python-version
deploy/                Dockerfile, compose, plantillas NAS (hito 2)
scripts/leak-check.sh  nada del estudio en el repo · attribution-check.sh  sin atribuciones (D64)     samples/          material local, gitignored
scripts/leak-patterns.local.txt  patrones privados del leak-check (gitignored, D40)
scripts/make_fixtures.py  generador del archivo sintético
Makefile · CHANGELOG.md · README.md · .env.example
```

## Normas (`.claude/rules/`)
| Archivo | Qué manda |
|---|---|
| `entrevista.md` | Preguntar al owner antes de suponer (producto, alcance, UX, workflow); recomendación primero; bocetos en texto para la GUI (D4) |
| `repo-publico.md` | Nada del estudio ni de clientes entra en el repo; nomenclatura de plantilla; fixtures sintéticos; `make leak-check` antes de push (D3) |
| `conformidad-mhl.md` | Todo manifiesto valida con `ascmhl`/`ascmhl-debug`; versión de `ascmhl` fijada; nunca una generación parcial (D1) |
| `decisiones-y-bitacora.md` | ADR por decisión, bitácora por sesión, `Hn` citados desde el código, `CLAUDE.md` y `CHANGELOG` al día (D4) |
| `prediccion-antes-de-medir.md` | Predicción escrita antes de cada medida sobre el NAS; las cifras del research son hipótesis (D4) |
| `subagentes.md` | Orquestar y delegar; Opus para research/diseño/revisión, Sonnet para implementación, Haiku para inventarios (D4) |
| `git.md` | Conventional Commits, SemVer, Keep a Changelog, ramas `feat/<issue#>-slug`, sin trailers de atribución (D5, D37) |
| `rama-main-protegida.md` | Nada entra en `main` sin PR y CI verde; protección activa en GitHub, también para releases (D55) |
| `pull-y-push.md` | Pull al abrir, push al cerrar; qué hacer si `main` divergió (D5) |
| `issues-abiertos.md` | Leer `gh issue list` antes de cualquier tarea (D5) |
| `problemas-al-issue.md` | Lo que se encuentra y no se arregla, a issue (sin datos del estudio) (D5) |
| `sin-rutas-absolutas.md` | Sin `/Users/...`, shares ni IPs; hook que bloquea (D5) |
| `ci.md` | Gate local `make ci`; Actions en Linux en push/PR y tags (D5, D38) |
| `obsidian.md` | El vault es la base de conocimiento: conceptos nuevos → nota `#concepto #archivo` antes de cerrar sesión; citar notas por título; una sola nota de proyecto, sin estado (D27) |
| `vault-accesible.md` | Sin vault que responda no arranca una tarea de dominio; lotes de 3–6 lecturas (D27) |

## Skills (`.claude/skills/`)
| Voy a… | Skill |
|---|---|
| cerrar un hito y cortar versión | `release` |
| leer el vault o escribir notas de concepto | `obsidian-vault` |

## Docs
| Archivo | Leer cuando… |
|---|---|
| `docs/decisiones.md` | Antes de tocar arquitectura, alcance, herramientas o workflow (D1–D74; entrevistas de producto y técnica cerradas) |
| `docs/contexto-archivo.md` | Vas a tocar detección de proyectos, exclusiones, política ante cambios, o necesitas saber qué exige el estudio |
| `docs/research/asc-mhl-spec-y-referencia.md` | Vas a escribir o leer manifiestos, usar `mhllib`, elegir hash, o dudas de qué hace `ascmhl` ante un cambio |
| `docs/research/arquitectura-watcher.md` | Vas a tocar scan, scheduler, hasher, GUI, Docker o la DB |
| `docs/arquitectura.md` | Vas a implementar o tocar cualquier módulo: contrato de módulos, estados, tablas, configuración |
| `docs/roadmap.md` | Dudas de secuencia o de qué entra en cada hito |
| `docs/bitacora/` | Quieres saber qué pasó en cada sesión y qué se midió (`Hn`) |

## Notas de Obsidian clave (vault `my-vault`, citar por título)
- Contrato y mapas: `Claude`, `Inicio`, `Archivo`.
- Proyecto: `MHL Sentinel` (qué es y en qué conceptos se apoya; sin estado).
- Manifiestos: `MHL (Media Hash List)`, `Historial ASC MHL anidado`, `Hash de directorio en ASC MHL`, `Hash no criptográfico para integridad (xxHash)`.
- Detección y operación: `Detección de cambios en un volumen de red`, `Quiescencia de ficheros (settle time)`, `Distinguir corrupción de modificación por mtime`, `Ventana de inactividad (quiet hours)`, `SQLite sobre un volumen de red`.
- Vecinas: `Limpieza de RAID (RAID scrubbing)` (homelab), `Entrega de spots: color y formato` y `QC técnico de un máster` (color).
- Por hito: hito 0 y 4 (spike `mhllib`, manifiesto raíz, verify) leen las de manifiestos; hito 1 (scan, hasher, MHL 1.x de origen) lee las de detección y operación más `MHL (Media Hash List)`.

## Comandos
```sh
make ci           # leak-check + attribution-check + lint + typecheck + test (cobertura 100 %, D66) — el gate de cada commit
make leak-check   # nada del estudio en el árbol (rutas, IPs, patrones privados en scripts/leak-patterns.local.txt)
make fixtures     # archivo sintético en tests/fixtures/archive (determinista, gitignored)
make run          # app en local sobre fixtures (hito 1)
make docker-build # imagen local (hito 2)
git tag -a vX.Y.Z # release: ver skill `release`
```
Requisitos: Python 3.12 (`uv` lo instala), `uv`, Docker (hito 2). `make setup` instala todo; `ascmhl` 1.2 fijado como dependencia y oráculo. Configuración local en `.env` (plantilla `.env.example`).

## Referencia anclada (D1)
ASC MHL Specification v1.0 (2022-03-15) y Implementation Guidelines v1.0 (2023-03-29), `ascmitc/mhl-specification` · `ascmhl` **1.2** (PyPI 2025-07-04, Python ≥ 3.11, MIT). Subir versión es decisión del owner.

## Estado y siguiente paso
- **Estado (2026-10-06, bitácora 12, `v0.10.0`)**: portada pulida según maqueta: estado en la barra superior fija (en todas las páginas), título «Projects» con frase de recuento, buscador con botón, pastillas por grupo y filas en columnas (D77). 493 tests. D1–D77.
- **Estado (2026-10-06, bitácora 12, `v0.9.0`)**: ficha de proyecto con «What's archived» y cambios por generación (D75); portada con buscador y sellados por fecha (D76). 492 tests. D1–D76.
- **Estado (2026-10-06, bitácora 11, `v0.8.0`)**: `Seal now` / `Accept now` / `Update now` arrancan ya, con confirmación, un trabajo que espera al fin de la jornada, también los automáticos (D73, D74); `Update now` y `Verify now` en proyectos `changed` (D74). 482 tests. D1–D74.
- **Estado (2026-10-06, bitácora 10, `v0.7.2`)**: con `finder_tags` encendido la app es dueña de las etiquetas de Finder de cada carpeta de proyecto: borra las demás y corrige las cambiadas a mano fuera del horario laboral; apagado no toca nada (D72). Base `v0.7.0`: etiquetas por estado, opt-in (D70), formato pendiente de medir en el NAS (#24). 461 tests. D1–D72.
- **Estado (2026-10-05, bitácora 09, `v0.7.1`)**: mismo código que `v0.7.0`; deja verde la CI de `main` tras el trailer de atribución que entró con el merge del #27 (no se reescribe `main`).
- **Estado (2026-10-05, bitácora 09, `v0.7.0`)**: etiquetas de Finder por estado en las carpetas de proyecto, opt-in en Ajustes (D70); formato supuesto, pendiente de medir en el NAS (#24). 460 tests. D1–D70. PR #25. Tag `v0.7.0` movido al commit de release por excepción del owner (D71).
- **Estado (2026-10-03, bitácora 08, `v0.6.4`)**: la imagen escribe con `UMASK 000` y `PGID 100` por defecto: lo que la app crea en el archivo queda 777/666 y el equipo lo puede borrar por SMB (D69). 442 tests. D1–D69.
- **Estado (2026-10-03, bitácora 07, `v0.6.2`)**: una carpeta sin ficheros (p. ej. un proyecto borrado del que el NAS dejó `ascmhl/`) cuenta como proyecto borrado (`missing`) y ya no entra en el bucle revisión → Accept → `PermissionError` (D67); `Retire` pasa a `Forget permanently` (D68). 440 tests. D1–D68. PR #19.
- **Estado (2026-10-03, bitácora 06, `v0.6.1`)**: `Accept as new version` ya no vuelve a revisión por ficheros borrados o modificados que lista un MHL 1.x de origen (D65); tests al 100 % de líneas y ramas con umbral en `make ci` (D66). 435 tests. D1–D66. PR #16.
- **Estado (2026-10-02, bitácora 04, `v0.6.0`)**: proyectos desaparecidos (D58–D63): estado `missing` al primer scan, `Retire`/`Retry` en la Bandeja, espejo del historial en `/config/history/`, carpetas movidas reconocidas por la cadena, `Verify now` por proyecto saltando el horario con aviso. DB `user_version` 2. 225 tests. PR #13. Mismo día, bitácora 05: atribuciones quitadas de `main`, del tag `v0.6.0` y de los PR #13–#14 (historial reescrito por decisión del owner) y vetadas en `make ci` y por hook (D64).
- **Estado anterior (2026-10-01, bitácora 03, `v0.5.1`)**: **MVP completo (D44)** más la GUI «Bandeja» (D54, #5): portada con frase de estado honesta, solo lo que pide decisión, `Seal`/`Cancel` de un clic, log de actividad, tema auto/claro/oscuro en Ajustes (D56); hoja y JS propios sin Pico. `main` protegida: todo por PR (D55). Base: núcleo, daemon con horario laboral y SIGTERM limpio, GUI de una pantalla, raíz de solo referencias, verificación escalonada de 90 días; imagen multi-arch en GHCR con prueba de humo en el pipeline. 182 tests, todos los manifiestos validados por la referencia. D1–D57, H1–H19. `v0.5.1`: `Cancel` también aborta un Seal/Accept manual en marcha (D57, #10). Patch `v0.4.3`: botón `Cancel` para un Seal/Accept en cola (D53, #4). Auto-actualizable con Watchtower (`latest` siempre, recreación a lo bruto probada). **Instalado en el NAS del estudio** (2026-10-01): 95 proyectos, 32 050 ficheros, 11,8 TB detectados en ~34 s (H19); nada sellado aún. Issues: #2 (upstream, aplazado), #3 (`roothash` raíz; MediaVerify pendiente del owner).
- **Después**: comprobar que Watchtower sube `v0.10.0` y mirar la portada con el archivo real; comprobar que Watchtower sube `v0.8.0` y probar un `Seal now` de un proyecto pequeño en horario laboral (sirve para medir MB/s del hasher); medir en el NAS el formato de las etiquetas de Finder y el respaldo de color de una carpeta sin etiquetas (#24) antes de activarlas; comprobar que Watchtower sube `v0.7.2`; en el NAS, abrir una vez a 777/666 las `ascmhl/` creadas con UMASK 022 (bitácora 08); en el NAS, el proyecto del limbo debe salir `missing` y darse de baja con `Forget permanently`; comprobar por SSH qué deja el NAS al borrar (issue); primer `Seal` de un proyecto pequeño en el NAS y medir MB/s del hasher (predicción en bitácora 02); luego el backlog de 95 proyectos a ritmo de ventanas; MediaVerify sobre la raíz (#3). Luego: plantilla Container Station probada, Apprise (D22), issue #2.

## Pendiente del owner (2026-10-01)
- Fuera del repo: actualizar el protocolo del estudio (`ascmhl/` en vez de `00_MANIFEST.mhl`; xxh128; `ascmhl-debug verify`; verificación trimestral por la app; `Seal` al terminar de archivar).
- Mantener `scripts/leak-patterns.local.txt` con nombres de clientes y hosts (hoy solo el estudio).
- Hacer público el paquete `ghcr.io/maxlainz/mhl-sentinel` (nace privado; el token local de `gh` no tiene permisos de paquetes).
- Abrir la raíz del archivo con Pomfort MediaVerify (issue #3).

## Política de actualizaciones (global, v1 2026-12-03)

Regla de Max para todo repo, contenedor y servicio: **mejor pecar de paranoico y arreglar lo que rompa una actualización que dejarla desatendida.**

- **Siempre a la última versión estable.** Nada de fijar versiones: ni `==`/`=` exactos en dependencias, ni tags de imagen concretos, ni versiones congeladas de herramientas. Usa rangos abiertos (`>=`) con lockfile, y deja que el bot mueva el lockfile. Una Action fijada por SHA solo vale si Dependabot la mueve.
- **Excepciones solo temporales y escritas** en la sección «Excepciones» de este archivo, con motivo y fecha de fin. Al vencer, se quitan o se renuevan con un motivo nuevo.
- **Todo entra con actualización automática:** dependencias, librerías, GitHub Actions, imágenes base de Docker y servicios de compose. Dependabot (`.github/dependabot.yml`) revisa a diario y `dependabot-automerge.yml` fusiona cuando el resto de la CI pasa. Si añades un ecosistema nuevo (npm, cargo, uv, Docker…), añádelo también a `dependabot.yml` en el mismo commit.
- **Si una actualización rompe algo, se arregla hacia delante** (adaptar el código o los tests). Volver a la versión anterior solo como excepción con fecha.
- **Plazos cuando algo no tenga bot:** 48 h si es un fallo explotado o un aviso criptográfico, 7 días si está expuesto a internet y 30 días para el resto.
- **Criptografía post-cuántica:** usa PQ o híbrido (ML-KEM, ML-DSA, TLS 1.3 con X25519MLKEM768) donde exista, y no añadas RSA/ECC nuevos si hay alternativa.
- **Vigilancia:** todo servicio desplegado tiene un monitor en Uptime Kuma, para enterarse de lo que rompa una actualización.
