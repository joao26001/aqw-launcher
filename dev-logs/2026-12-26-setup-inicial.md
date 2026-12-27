# 2026-12-26 — Setup inicial do fork, guia e primeiro instalador

## O que foi feito

Preparação do ambiente de desenvolvimento e da infraestrutura de trabalho, antes de
começar a criar plugins. Nenhuma mudança no código do launcher ainda.

- Leitura completa do projeto (core em `src/`, UI em `ui/`, plugins e testes) para
  entender a arquitetura: mirror + bridge + game-state + plugins isolados.
- Ambiente de dev conferido: Node v22.20.0, npm 10.9.3, git 2.50.
- `npm install` rodado (284 pacotes, Electron 45.8.2 + electron-builder).
- Git inicializado e conectado ao repo do autor; depois reorganizado como fork:
  - `origin` = fork pessoal `joao26001/aqw-launcher` (criado com `gh repo fork`).
  - `upstream` = `Eldravan/aqw-launcher`.
  - `main` segue `upstream/main` (espelho do autor, v0.6.0 / commit `fe1c8c9`).
  - `dev` é a branch base de trabalho, segue `origin/dev`.
  - Identidade git LOCAL: João Fellipe / 84152970+joao26001@users.noreply.github.com
    (o git global da máquina é de empresa e não pode ser usado).
- Criado `GUIA-OUTRO-PC.md` (passo a passo para rodar no PC do jogo).
- Criado `CLAUDE.md` com as regras de trabalho e esta rotina de dev-logs.
- Gerado o primeiro instalador de teste.

## Arquivos tocados

- Novos: `GUIA-OUTRO-PC.md`, `CLAUDE.md`, `dev-logs/2026-12-26-setup-inicial.md`.
- Core do launcher: **nada alterado.**

## Testes

- `npm test`: **16/16 passam.**
- `npm run dist:win`: **gerou com sucesso** `dist/AQW-Launcher-0.6.0-instalador.exe`
  (~117 MB, sem assinatura digital). Build funcionou no caminho do Desktop, sem precisar
  de pasta curta.
- Teste no jogo real: **pendente** — o usuário vai testar este instalador no outro PC
  (abrir, apontar o Artix Launcher, logar, conectar).

## Git

- Branch: `dev`. Commits feitos e push para `origin` (fork):
  - guia (`GUIA-OUTRO-PC.md`).
  - (este commit) `CLAUDE.md` + `dev-logs/`.
- `dist/` é ignorado pelo `.gitignore` (o instalador não vai pro repo).

## Pendências / próximos passos

- Usuário testar o instalador `0.6.0` no outro PC e confirmar que abre e conecta.
- Depois disso: escolher a primeira funcionalidade/plugin a desenvolver.
- Lembrete: ao gerar instalador novo, subir a versão em `package.json` conforme o caso.
