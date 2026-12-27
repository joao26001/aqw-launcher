# Guia: rodar o AQW Launcher no PC do jogo (Windows)

Este guia é pra configurar, do zero, o PC que tem o jogo — aquele onde a gente
testa de verdade. Editar o código é feito no outro notebook; aqui você só **roda**.
Não precisa de VS Code nem de nenhum editor.

> ⚠️ As regras do AQW proíbem programas de terceiros e automação. Usar pode levar
> a banimento. Teste com uma conta que você possa perder.

## 1. Instalar o Node.js (obrigatório)

1. Baixe em https://nodejs.org (versão **LTS**).
2. Instale com as opções padrão.
3. Confira abrindo o **PowerShell** (tecla Windows → digite "powershell") e rodando:
   ```
   node --version
   npm --version
   ```
   Se aparecerem números de versão, está ok.

## 2. Instalar o Git (recomendado)

Serve pra pegar as atualizações com um comando só. Se não quiser, veja a opção
"sem git" no passo 4.

1. Baixe em https://git-scm.com/download/win e instale com as opções padrão.
2. Confira: `git --version`

## 3. Instalar o Artix Games Launcher (obrigatório)

É ele que abre e desenha o jogo — o nosso launcher só o controla.

1. Baixe no site da Artix: https://www.artix.com/experiments/artixexperimentallauncher/
2. Instale/extraia. (Testado com a versão 9.3.0.)
3. Anote onde ficou o executável — você vai apontar pra ele na primeira vez.

## 4. Pegar o código do nosso launcher

**Com Git (recomendado):**
```
git clone https://github.com/joao26001/aqw-launcher.git
cd aqw-launcher
git checkout dev
```
Na primeira vez o Git pode pedir login no GitHub — faça o login na conta `joao26001`.

**Sem Git (alternativa manual):**
1. Abra https://github.com/joao26001/aqw-launcher no navegador.
2. Botão verde **Code** → **Download ZIP**.
3. Extraia a pasta e entre nela pelo PowerShell (`cd caminho\da\pasta`).
   (Pra pegar atualizações depois, baixe o ZIP de novo.)

## 5. Instalar as dependências

Dentro da pasta do projeto, no PowerShell:
```
npm install
```
Baixa o Electron e o resto (uns 280 pacotes). Demora um pouco na primeira vez.

## 6. Rodar o launcher

```
npm start -- --plugins=plugins
```
Isso abre o nosso launcher já com os plugins da pasta `plugins/` do projeto.
O Windows pode avisar que não conhece o programa (ele não tem assinatura) — pode seguir.

## 7. Primeira vez dentro do launcher

1. Clique em **"Escolher o launcher da Artix"** e aponte pro executável do Artix
   Games Launcher (o `.exe` do passo 3). **Só precisa fazer isso uma vez.**
2. O jogo abre preso dentro da janela do nosso launcher. Faça login normalmente.
3. Para plugins: clique na **setinha à esquerda** → ligue os que quiser →
   clique na setinha de novo pra recolher.
   (Pra instalar um plugin que não vem junto: **Abrir pasta de plugins**, copie a
   pasta do plugin pra lá e clique em **Procurar plugins**.)

## 8. Pegar as atualizações que a gente fizer

Sempre que criarmos ou mudarmos algo no outro notebook:

**Com Git:**
```
git fetch origin
git checkout dev
git pull
```
Se a mudança estiver numa branch com outro nome, troque `dev` pelo nome da branch
(a gente te avisa qual é). Se o `package.json` mudou, rode `npm install` de novo.

**Sem Git:** baixe o ZIP de novo (passo 4) e refaça o `npm install`.

## 9. Comandos úteis (opcional)

| Comando | Pra quê |
| --- | --- |
| `npm start -- --plugins=plugins` | abre o launcher com os plugins do projeto |
| `npm test` | roda os testes (não precisa do jogo) |
| `npm run dist:win` | gera o instalador `.exe` (use numa pasta de caminho curto) |
| `npm start -- --profile=teste` | usa um perfil separado, bom pra testar |
| `npm start -- --quest-log` | grava quests/itens em `quests.log` no perfil, pra depurar |

## 10. Se der problema

- **"node não é reconhecido"** → o Node não foi instalado ou o PowerShell precisa
  ser reaberto depois da instalação.
- **Jogo abre em janela separada (não preso no launcher)** → acontece se o encaixe
  de janelas falhar; o jogo ainda funciona, a conexão passa pelo launcher do mesmo
  jeito. Deixe o nosso launcher aberto.
- **Instalador falha com "could not open file"** → o caminho da pasta é longo demais;
  rode o `npm run dist:win` numa pasta curta, tipo `C:\aqw`.
- **Não consegue clonar/puxar** → confira o login do GitHub (`gh auth login` ou o
  prompt de credencial do Git) com a conta `joao26001`.
