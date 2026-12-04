# Estudos com revisão

Plataforma pessoal de estudo com repetição espaçada. Você cria um assunto (SQL, Docker, system design…) descrevendo o objetivo, a IA monta um roadmap de itens e combinações, gera exercícios, corrige e agenda as revisões.

Roda como um artefato do Claude: uma única página (`index.html`) com banco de dados próprio e acesso ao Claude, sem servidor e sem chave de API.

## Ambientes

| Ambiente | Para quê | Artefato |
|---|---|---|
| Produção | Uso real, com o progresso de verdade | `230d1b97-6f2b-44e6-aead-053855330cfc` · https://claude.ai/artifact/5L3JnVe8ZFdALcyKaA9tyq |
| Teste | Validar mudanças antes de publicar em produção. Banco separado, pode ser apagado à vontade | ver `ENVIRONMENTS.md` |

Cada artefato tem o **próprio banco**. Publicar código não mexe nos dados.

## Fluxo de trabalho

1. Ideia ou bug vira uma Issue no GitHub (ou uma linha em `BACKLOG.md`).
2. Uma branch por mudança: `feat/nome-curto` ou `fix/nome-curto`.
3. Publicar a branch no artefato de **teste** e validar.
4. Se a mudança altera a estrutura dos dados: exportar backup de produção para `backups/` e escrever a migração em `docs/migracoes.md`.
5. Merge na `main`, atualizar `CHANGELOG.md`, criar a tag (`vX.Y.Z`) e publicar em **produção**.

Versões seguem [SemVer](https://semver.org/lang/pt-BR/): MAJOR quando os dados precisam de migração, MINOR para funcionalidade nova, PATCH para correções.

## Voltar uma versão

```bash
git checkout v1.0.0 -- index.html   # pega o código daquela versão
```

Depois é só publicar esse `index.html` no artefato. Os dados não mudam; se a versão antiga não entender os dados novos, restaure o backup correspondente.

## Estrutura

```
index.html          a página inteira (HTML, CSS e JS)
docs/dados.md       modelo de dados e regras do algoritmo
docs/migracoes.md   registro de mudanças na estrutura dos dados
backups/            exportações do banco de produção (JSON)
CHANGELOG.md        o que mudou em cada versão
BACKLOG.md          ideias e pedidos ainda não feitos
ENVIRONMENTS.md     ids e links dos artefatos
```
