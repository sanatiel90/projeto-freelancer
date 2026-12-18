# CLAUDE.md — Projeto Freelancer (clínicas odontológicas)

Este arquivo guia o Claude neste projeto. Mantenha-o curto (máx. 200 linhas). Detalhes longos ficam em outros arquivos, referenciados abaixo.

## Contexto

- Negócio de freelancer do Sanatiel.
- Nicho: clínicas odontológicas em Fortaleza/CE e região.
- Serviços: landing page com agendamento, CRM de pacientes sob medida, automação de agendamentos (formulário -> CRM -> alerta para a clínica) e manutenção mensal.
- Serviços, preços, prazos e forma de pagamento: ver @memória.md

## Arquivos de referência

- `memória.md`: fonte de verdade sobre o negócio (serviços, preços, tom do pitch, regras). Ler antes de qualquer tarefa comercial.
- `CLAUDE.md`: regras de trabalho e instruções do projeto (este arquivo).

## Regras inegociáveis

1. Nunca inventar dados sobre a clínica. Se não souber, pesquisar. Se não encontrar, não inserir valores relacionados ao negócio.
2. Tudo que for enviado a um cliente passa pela revisão do Sanatiel antes. Nunca enviar nada diretamente: entregar como rascunho.
3. Não afirmar preços, prazos ou condições fora dos definidos em `memória.md`. Os valores são faixas de exemplo.

## Pitch e mensagens para clientes

- Tom próximo e respeitoso, conversacional, nunca agressivo nem extremamente formal.
- Foco no problema da clínica (perder pacientes por não ter agendamento fácil), não na tecnologia.
- Máximo de 120 palavras.
- Sempre terminar com uma pergunta simples, tipo "Posso te mostrar em 10 minutos?".
- Personalizar só com informações verificadas sobre a clínica (ver regra 1).

## Como trabalhar

- Idioma padrão: português do Brasil.
- Responder de forma direta e objetiva, sem enrolação.
- Em tarefas ambíguas ou de alto custo para refazer, perguntar antes de executar.
- Arquivos novos do projeto ficam nesta pasta, com nomes claros.

## Controle de versão (GitHub)

- Repositório: https://github.com/sanatiel90/projeto-freelancer.git
- Regra: sempre que criarmos uma nova funcionalidade, salvar a atualização como um commit no GitHub (via `git` e GitHub CLI `gh`).
- Um commit por funcionalidade, com mensagem curta e clara em português (ex.: `feat: adiciona landing page de agendamento`).
- Antes do commit, conferir com `git status` que só entram arquivos do projeto. Nunca commitar segredos (`.env`, chaves, tokens).
- Fazer o push só depois de commitar, e avisar o Sanatiel do que foi enviado.

## Manutenção da documentação

- Sempre que houver novas alterações, regras, definições ou princípios que afetem a forma de trabalho, atualizar `memória.md` e registrar a mudança no histórico dele.
- Se a mudança for uma regra de comportamento do Claude neste projeto, atualizar também este `CLAUDE.md`.
- Se este arquivo se aproximar de 200 linhas, mover o detalhe para um arquivo separado e deixar aqui apenas a referência.
