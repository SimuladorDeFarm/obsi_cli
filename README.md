# obsi

Abre notas de Obsidian desde la terminal usando rutas normales del sistema.

El comando `obsidian open` necesita la ruta exacta relativa a la raíz del vault
(`path=Universidad/2do_semestre_2026/tarea.md`), lo que obliga a escribirla
completa y a mano porque TAB no autocompleta. `obsi` recibe la ruta tal como la
escribirías para `nano` o `code`, calcula sola la parte relativa al vault y
llama por dentro a `obsidian open`, descartando su salida.

```bash
obsi tarea.md
```

## Requisitos

- Bash
- Obsidian con el CLI habilitado (el comando `obsidian` disponible en el `PATH`)
- `realpath` (coreutils) y `setsid` (util-linux), presentes por defecto en la
  mayoría de las distros

## Instalación

Clona el repo y enlaza el script en un directorio del `PATH`:

```bash
chmod +x obsi
ln -s "$PWD/obsi" ~/.local/bin/obsi
```

El symlink hace que los cambios en el repo se reflejen al instante; si prefieres
una copia independiente, usa `cp obsi ~/.local/bin/obsi`.

Por defecto el vault es `/home/simuladordefarm/Documentos/ObsidianVault`. Para
usar otro, define la variable de entorno `OBSIDIAN_VAULT` (por ejemplo en tu
`~/.bashrc`):

```bash
export OBSIDIAN_VAULT="$HOME/Documentos/MiVault"
```

## Uso

```bash
obsi <archivo>
```

La ruta puede ser relativa al directorio actual o absoluta, y al ser una ruta
normal del sistema **TAB autocompleta** los nombres.

```bash
obsi tarea.md                      # ./tarea.md
obsi tarea                         # agrega .md si hace falta
obsi "2do sem/Tarea Koda.md"       # subcarpetas y nombres con espacios
obsi ~/Documentos/ObsidianVault/Notas/idea.md
```

Obsidian se abre en segundo plano y desconectado de la terminal, así que no
imprime los mensajes de libva/wayland ni deja la sesión ocupada mientras carga.

En caso de éxito no imprime nada. Los errores van a stderr y devuelven código 1:

| Situación | Mensaje |
| --- | --- |
| Sin argumento | `uso: obsi <archivo>` |
| El archivo no existe | `obsi: no existe el archivo '...'` |
| Es un directorio | `obsi: '...' es un directorio, no un archivo` |
| Fuera del vault | `obsi: '...' esta fuera del vault (...)` |

`obsi -h` muestra la ayuda, incluida la ruta del vault en uso.

Para crear o borrar notas usa los comandos normales del sistema (`touch`, `rm`,
`mkdir`); `obsi` solo se encarga de abrirlas.
