# CLAUDE.md · <Proyecto>

Contexto permanente para Claude Code. Léelo antes de escribir código.

## Convenciones de la organización

@../../playbook/CONVENCIONES.md

Si esa importación no se cargó, lee `CONVENCIONES.md` del repo `playbook` antes de empezar. Los issues se crean con `crear-repo.sh issue` en el repo de issues del proyecto. Nunca fusiones un PR: lo aprueba y fusiona una persona.

Si el stack de este repo tiene lecciones en `playbook/lecciones/`, impórtalas aquí con una línea `@../../playbook/lecciones/<tecnología>.md`; si no tiene, borra este párrafo.

## Fuentes de verdad (en este orden)
1. <prototipo o diseño aprobado>
2. <especificación técnica>
3. <pendientes: datos sin confirmar. Nunca inventarlos; dejar placeholder>

## Cómo se construye
- Antes de tocar la estructura, lee `docs/ARCHITECTURE.md`. Cada decisión técnica nueva va en `docs/DECISIONS.md` en el mismo PR.
- <stack y reglas técnicas propias del proyecto>

## Antes de dar algo por terminado
- Pruebas unitarias, build y e2e en verde.
- <criterios de calidad: accesibilidad, rendimiento, responsive…>

## Flujo de trabajo
- Una rama por fase (`feat/fase-N`) y un PR pequeño hacia la rama principal. La rama principal siempre estable.
- Plan aprobado antes de implementar cada fase. Al empezar cada fase, `git pull` en este repo y en `~/dev/playbook`, y lee `LECCIONES.md` del playbook antes de proponer el plan (las de la tecnología ya están importadas arriba). Si la fase toca datos personales, dinero, usuarios o publicación, revisa también `GUIA-INGENIERIA.md` §4 (seguridad por capas).
- **Estado del proyecto:** al empezar un objetivo, lee `docs/ESTADO.md` del repo de issues (sin importarlo con `@`: una foto vieja no debe entrar como regla); al cerrarlo, actualízalo en el mismo PR o di «estado sin cambios».
- **Riesgos en cada fase:** al proponer el plan, revisa `docs/RIESGOS.md` con las categorías de la plantilla y lo que cambia la fase: agrega los nuevos, cierra los que ya no aplican y que el plan incluya la mitigación de los de impacto alto. Al cerrar la fase, actualízalo en el mismo PR.
- Commits en español, en imperativo, con un único cambio lógico. Commit solo con las pruebas en verde. Revisa `git diff --cached --stat` antes de cada commit.
- Al cerrar cada fase, `/retro` y luego compactar o abrir sesión nueva.

## Reglas de ejecución
- Ejecuta `git status` antes de modificar archivos y no descartes cambios que yo tenga pendientes.
- No ejecutes comandos destructivos (`git reset --hard`, `git clean`, `rm -rf`, rebase, force-push). Puedes hacer `push` de las ramas de trabajo; nunca a la rama principal, donde todo entra por un PR que fusiona una persona.
- No agregues dependencias sin mi autorización explícita.
- No inventes valores, rutas, configuraciones ni licencias. Si algo no se puede verificar en las fuentes, detente y pregúntame.
- Verifica en el código antes de citar un texto o un archivo.
- Sin secretos en el repo ni en el front.
- Si cambio una regla de este archivo durante el trabajo, actualízalo en el mismo PR.
