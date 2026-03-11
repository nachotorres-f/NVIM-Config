# Análisis del repositorio NVIM-Config

## ¿De qué trata?
Este repositorio contiene una configuración personalizada de **Neovim** escrita en **Lua**, orientada a desarrollo web y multipropósito.

## Funcionalidades principales

1. **Gestión de plugins con vim-plug**
   - Usa `plug#begin` / `plug#end` para cargar plugins.
   - Incluye themes, explorador de archivos, autocompletado LSP, búsqueda, Git, statusline y más.

2. **Experiencia tipo IDE con CoC**
   - Integra `coc.nvim` y extensiones para HTML, CSS, TypeScript, JSON, Python, PHP, Shell, Vue, ESLint, Prettier, etc.
   - Soporte de formateo y diagnósticos.

3. **Resaltado y parsing avanzado con Treesitter**
   - Instala parsers para múltiples lenguajes.
   - Habilita `highlight` e indentación basada en árbol sintáctico.

4. **Búsqueda y navegación rápida**
   - `fzf` + `fzf.vim` para búsqueda interactiva.
   - `telescope.nvim` para `find_files` y `live_grep`.

5. **Atajos de teclado productivos**
   - Mapeos para guardar/salir, buffers, pestañas, terminal flotante, árbol de archivos, búsqueda y navegación entre splits.

6. **UI y personalización visual**
   - Tema principal Dracula.
   - Statusline con vim-airline.
   - Números relativos, línea/columna actual, colorcolumn y true color.

7. **Configuración de formato y diagnósticos en CoC**
   - Prettier requiere `.prettierrc`.
   - TSLint con autofix al guardar.
   - Diagnósticos en ventana flotante y virtual text.

## Estructura del proyecto

- `init.lua`: punto de entrada que carga los módulos.
- `lua/user/plugins.lua`: catálogo de plugins.
- `lua/user/options.lua`: opciones generales de Neovim.
- `lua/user/keybins.lua`: keymaps personalizados.
- `lua/user/treesiter.lua`: configuración Treesitter.
- `lua/user/fzf.lua`: opciones de FZF.
- `lua/user/airline.lua`: tema de airline.
- `coc-settings.json`: configuración de CoC.
- `README.md`: prerequisitos e instalación.
