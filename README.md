<h1 align="center">Felipe Alves</h1>

<p align="center">
  Desenvolvedor back-end · Ruby on Rails · Mogi das Cruzes, SP
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/felipe-alves-2696421a7/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:felipealvesdasilva552@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

## Sobre

Desenvolvedor back-end com Ruby on Rails, formado em Análise e Desenvolvimento de Sistemas. Trabalho em um SaaS B2B de govtech, com microsserviços Rails que conversam por filas, integrações com órgãos públicos e documentos fiscais eletrônicos (NF-e, CT-e, NFS-e).

No dia a dia:

- **APIs REST** públicas e internas, com autenticação por token e acesso restrito aos dados de cada conta.
- **Processamento em background**: jobs agendados, reprocessamento e filas de mensagens com falha (DLQ).
- **Integrações** com serviços de terceiros e órgãos públicos, incluindo certificado digital e mTLS.
- **Sistemas legados**: manutenção com a menor mudança possível, ao lado de serviços em Rails 8.

## Como eu trabalho

- Acho a causa raiz antes de mexer no código.
- Escrevo testes que falham sem a correção e cobrem os casos de borda.
- Faço commits pequenos e code review.
- Cuido de performance de queries e jobs: processamento em lotes, timeouts e índices.

## IA no meu fluxo

Uso o **Claude Code** todo dia, no terminal e no app desktop, rodando direto nos repositórios. Montei o ambiente para ele seguir as regras de cada projeto e para nada sair sem a minha revisão.

**Como está montado**

- `CLAUDE.md` global e um por repositório, com regras de branch, commit, testes e estilo.
- Memória do agente, procedimentos e uma base de conhecimento por área do sistema ficam no **Obsidian**. O agente lê o procedimento antes de executar a tarefa e atualiza a base ao fim de cada investigação.
- Plugins de TDD, debugging, code review, segurança, Ruby LSP e documentação de bibliotecas (context7).
- Subagentes para buscas amplas no código e statusline própria (modelo, branch, custo, linhas alteradas).
- Skills que eu escrevi: triagem diária dos erros de produção cruzando cada erro com o código e as tarefas abertas, abertura de tarefa de análise a partir de um erro novo e rotina semanal de acompanhamento da sprint.

**Onde mais uso**

Implementar tarefas no padrão do repositório, scripts de diagnóstico e análise de dados, investigação de bugs, specs que falham sem a correção, resumos para PO e suporte, triagem de erros de produção, roteiros de validação para QA e code review.

**O que não delego**

- O diagnóstico é validado antes de qualquer mudança. Hipótese fica marcada como ponto em aberto.
- Toda correção vem com teste e a suíte inteira roda antes da entrega.
- Commits: a IA monta, eu reviso e commito.
- Staging e produção: a IA não acessa nem para leitura. Ela entrega o script (somente leitura, com timeout e limite de memória) e eu rodo.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=ruby,rails,postgres,redis,aws,docker,kubernetes,githubactions,git,linux&theme=dark" alt="Ruby, Rails, PostgreSQL, Redis, AWS, Docker, Kubernetes, GitHub Actions, Git, Linux">
</p>

**Back-end:** Ruby 4 e Rails 8 (e legado em Rails 6), PostgreSQL, Redis, ActiveJob e Solid Queue<br>
**Testes e qualidade:** RSpec, FactoryBot, VCR, WebMock, SimpleCov, RuboCop, Brakeman<br>
**Infra:** AWS (SQS, Lambda, S3), Docker, Kubernetes, Helm, ArgoCD, KEDA, GitHub Actions<br>
**Front-end quando preciso:** React, Next.js, TypeScript

## Atividade

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/alvfelipe/alvfelipe/output/github-contribution-grid-snake-dark.svg">
    <img alt="Animação da grade de contribuições" src="https://raw.githubusercontent.com/alvfelipe/alvfelipe/output/github-contribution-grid-snake.svg">
  </picture>
</p>
