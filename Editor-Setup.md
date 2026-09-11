# Editor setup

## Neovim

### Using nvim-lspconfig

```lua
vim.lsp.config('taskfile', {
  cmd = { 'taskfile-lsp' },
  filetypes = { 'yaml.taskfile', 'taskfile' },
  root_markers = { 'Taskfile.yaml', 'Taskfile.yml' },
})

vim.lsp.enable('taskfile')
```

## VSCode

TBD

## Zed

TBD
