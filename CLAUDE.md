# Instruções do projeto (nosso fork do AQW Launcher)

Leia este arquivo no início de cada conversa. Ele define como trabalhamos **neste
fork**. Para entender o launcher por dentro, leia também `AGENTS.md` (guia do autor)
e `README.md`. Para o passo a passo do PC do jogo, veja `GUIA-OUTRO-PC.md`.

## Contexto

Este é um **fork pessoal** de `Eldravan/aqw-launcher` (o repo não é nosso). O objetivo
é **criar plugins** conforme a vontade do usuário, mantendo a versão básica do launcher
sem puxar as novidades do autor. Regra de ouro do projeto: tudo que é extra vira plugin
isolado; o core só oferece eventos, funções e permissões.

## Fluxo de trabalho (obrigatório)

- **Remotes:** `origin` = fork pessoal `joao26001/aqw-launcher` (onde damos push);
  `upstream` = `Eldravan/aqw-launcher` (só referência). Para ver o que o autor fez:
  `git fetch upstream` + `git log dev..upstream/main`.
- **Identidade git é LOCAL neste repo:** `João Fellipe` /
  `84152970+joao26001@users.noreply.github.com`. **Nunca** usar o git global da máquina
  (é de empresa). Se clonar num PC novo, configure a identidade local antes de commitar.
- **Sempre trabalhar em branch separada** criada a partir de `dev`
  (`git checkout -b nome`). **Nunca** commitar direto na `main` — ela é o espelho de
  `upstream/main`.
- **Nunca dar push sem o usuário pedir.**
- **Teste no jogo não acontece no PC de desenvolvimento** (ele não tem o AQW/Artix
  Launcher). Aqui: `npm test` (servidor simulado) e, quando pedido, `npm run dist:win`.
  O teste real é feito pelo usuário no outro PC.
- **Distribuição por instalador:** o usuário prefere levar o `.exe` gerado por
  `npm run dist:win` (fica em `dist/`) para o outro PC, em vez de instalar o kit de dev
  lá. Plugins novos são só pastas: copiar para a pasta de plugins, sem reinstalar.

## Registro de desenvolvimento (SEMPRE)

**No início de cada conversa:** leia os arquivos mais recentes de `dev-logs/` para saber
onde paramos.

**Ao final de cada desenvolvimento:** crie um arquivo `dev-logs/AAAA-MM-DD-assunto.md`
(se já houver um do mesmo dia/assunto, atualize-o) contendo:

1. **O que foi feito** e por quê.
2. **Arquivos tocados** (e se mexeu no core, qual evento/função/permissão).
3. **Testes:** o que passou em `npm test` vs. o que ainda falta testar no jogo real.
4. **Git:** branch usada, se foi feito push, se gerou instalador (`dist/`).
5. **Pendências / próximos passos.**

Mantenha os registros curtos e objetivos — são handoff entre conversas, não documentação
formal. O índice abaixo lista os registros em ordem (mais recente no topo).

### Índice de dev-logs

- `dev-logs/2026-12-26-setup-inicial.md` — setup do ambiente, fork, guia e primeiro instalador.
