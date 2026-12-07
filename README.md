# VF Investimentos

Painel pessoal para acompanhar uma carteira de investimentos. Substitui uma planilha Excel por uma página web que roda de graça no GitHub Pages, com login Google e banco de dados no Firebase.

**Página:** https://vitorffonseca.github.io/vf-investimentos/

> Este repositório é público e contém só o código da interface e do robô de cotações. Nenhum dado da carteira fica aqui. Os dados entram na página depois do login, pelo botão **Importar arquivo**, e ficam guardados no Firebase.

## Objetivo

Ter num só lugar a visão da carteira inteira, com custo zero de hospedagem:

- Saber quanto vale cada classe de ativo e cada posição, com cotações atualizadas.
- Fechar cada mês a partir dos arquivos das corretoras, sem digitar tudo à mão.
- Acompanhar rentabilidade, proventos, fluxo de dinheiro e histórico mensal.
- Analisar as empresas da carteira com múltiplos, notas e preços-teto.

## O que a página faz

| Aba | Para que serve |
|---|---|
| Visão geral | Resumo da carteira por classe, gráficos e rentabilidade |
| Posições | Lista de ativos abertos, com preço atual, preço-teto e anotações |
| Fundamentos | Resultados trimestrais das empresas, múltiplos (P/L, EV/EBITDA, P/VP e outros), beta e nota do trimestre |
| Histórico | Evolução mês a mês |
| Encerradas | Posições já vendidas ou vencidas |
| Extrato | Movimentações lançadas |
| Fechamento | Fechamento do mês a partir dos arquivos das corretoras |

Outras funções: backup completo em arquivo, importação de ajustes, atualização dos preços do Tesouro Direto e aviso quando há cotações novas.

## Como funciona

Quatro peças, todas gratuitas:

1. **Página (GitHub Pages).** Arquivos `index.html`, `estilo.css`, `app.js` e `boot.js`. Não há etapa de build: o que está no repositório é o que roda.
2. **Banco (Firebase).** Login com Google (Firebase Auth) e dados no Firestore. As regras do banco só permitem leitura e gravação pela conta Google do dono.
3. **Robô de cotações (`robo.mjs`, GitHub Actions).** Busca preços e índices e grava `dados/cotacoes.json`, fazendo commit sozinho. Fontes: planilha Google (Google Finance), Banco Central, CVM e brapi.
4. **Planilha Google.** Lista os ativos e traz preços e betas. Um script (`ferramentas/gatilho-planilha.gs`) dispara o robô de hora em hora nos dias úteis. A planilha só tem dados públicos de mercado, nunca dados da carteira.

O detalhe de cada peça está em [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

## Como usar

1. Abra a página e entre com a conta Google autorizada.
2. Para carregar ou restaurar dados, use **Importar arquivo** na barra do topo. Ele aceita um backup completo ou um arquivo de ajuste (formato `{"patch":{...}}`).
3. No fim de cada mês, vá na aba **Fechamento**, carregue os arquivos das corretoras (movimentação da B3, extratos da XP, do BTG e da Nomad, posição detalhada da XP) e feche o mês.
4. Use **Baixar backup** com frequência. O botão **Atualizar Tesouro** busca os preços do Tesouro Direto pelo navegador.
5. Depois de uma atualização do código, recarregue com Ctrl+F5 e confira a versão na barra do topo.

## Como instalar a sua própria cópia

A página foi feita para uma única pessoa. Quem quiser rodar uma cópia precisa montar a própria infraestrutura, porque o login e o banco deste projeto não aceitam outras contas.

1. Faça um fork ou clone do repositório.
2. **Firebase:** crie um projeto, ative o login com Google e o Firestore. Escreva regras que liberem leitura e gravação só para a sua conta, e troque a configuração (`CFG`) no início do `boot.js` pela do seu projeto.
3. **Planilha Google:** crie a planilha com as abas `Cotações`, `Hist` e `Beta`, deixe-a legível por link e troque o endereço dela no `boot.js` (objeto `GS`) e no `robo.mjs` (constante `PLANILHA`). Veja a estrutura em [docs/ARQUITETURA.md](docs/ARQUITETURA.md).
4. **GitHub Pages:** em Settings, Pages, publique a branch `main` na pasta raiz.
5. **Robô:** em Settings, Secrets and variables, Actions, crie o segredo `BRAPI_TOKEN`. Depois cole `ferramentas/gatilho-planilha.gs` em Extensões, Apps Script da planilha, guarde um token do GitHub (com permissão só de Actions neste repositório) na propriedade `GH_TOKEN` do script e crie um acionador de hora em hora para a função `rodarRobo`.
6. Ajuste as listas do `robo.mjs` (fundos por CNPJ e ativos externos) para a sua carteira.

Chaves e tokens nunca entram em arquivo do repositório.

## Teste local

```
node --check app.js
node --check boot.js
node ferramentas/teste.js
```

O último comando monta cada aba com uma tela simulada e serve para achar erro de código. Ele precisa de dados de teste na pasta `privado/`, que não vai para o GitHub. Ele não mostra a aparência da página.

## Cuidados com dados pessoais

- A pasta `privado/`, planilhas, PDFs, extratos e backups estão no `.gitignore`.
- Não escreva valores de carteira, saldos, quantidades nem identificadores pessoais no código, nos comentários, na documentação ou nas mensagens de commit.
- Antes de cada `git push`, confira `git status` e `git diff --cached --stat`.

## Documentação

- [docs/ARQUITETURA.md](docs/ARQUITETURA.md): como cada peça funciona.
- [docs/REGRAS.md](docs/REGRAS.md): regras de negócio combinadas.
- [docs/PENDENCIAS.md](docs/PENDENCIAS.md): o que falta fazer.
- [docs/HISTORICO.md](docs/HISTORICO.md): o que já foi feito e os erros que já apareceram.
