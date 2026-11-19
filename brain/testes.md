---
titulo: Testes
tipo: nota-permanente
tags: [testes, qualidade]
atualizado: 2026-11-05
---

# Testes

Duas suítes com naturezas diferentes, de propósito.

## Aplicação — 78 testes, 7 arquivos

`npm test` (Vitest + Testing Library + jsdom).

| Arquivo | Cobre |
| --- | --- |
| `src/App.test.tsx` | navegação, fluxo de agendamento, telas principais |
| `src/state/AppState.test.tsx` | sessão, cadastro, login, permissões, ações da gestão |
| `src/lib/availability.test.ts` | grade, almoço, domingo, conflito, fim de expediente |
| `src/lib/agenda.test.ts` | calendário mês/semana/dia, contagem de vagas |
| `src/lib/noShow.test.ts` | janela de falta, liberação e reversão da vaga |
| `src/lib/agendaDoc.test.ts` | documento do dia, merge de blocos, backfill |
| `src/lib/notifications.test.ts` | avisos por e-mail, janela do lembrete e formato do documento `mail` |

A maior parte testa **função pura**, não pixel: é o que mantém a suíte rápida e o motivo de a
regra de negócio não morar em componente. Ver [[arquitetura-frontend]].

## Regras — 28 testes, no emulador

`npm run test:rules` sobe o emulador do Firestore (`--project elegance-rules-test`) e usa
`@firebase/rules-unit-testing`. Cobre: dono lendo o próprio atendimento, convidada,cliente tentando se promover a gestão, leitura cruzada de `users/`, catálogo restrito à gestão e
pedidos de e-mail válidos (inclusive de convidada) contra pedido malformado.

Esses testes são os únicos que provam que `firestore.rules` faz o que promete — ver
[[regras-de-seguranca]].

## O que os testes não provam

- **Duas pessoas reais em dois aparelhos** reservando o mesmo horário: a transação é testada em
  lógica, mas a corrida real só aparece em produção. É o primeiro item do checklist de
  [[publicacao-firebase]].
- **Interface no celular**: responsividade foi decidida por código e conferida a olho; não há
  teste visual automatizado.
- **Login real no Firebase**: o fluxo de Auth não é exercitado pelos testes; o emulador é usado
  para dados e regras.

Estado na última execução: `npm test` 78/78, `npm run test:rules` 28/28, `typecheck` e `lint`
limpos.

## Carga, stress, segurança e smoke — 19/11/2026

Rodada de testes de sistema, além das suítes acima.

**Carga (local, `vite preview` do build):** 10, 50 e 100 conexões simultâneas por 10 s cada.
Nenhum erro, nenhum timeout; p99 de 2 ms, 8 ms e 15 ms; a entrega ficou entre 9.500 e 12.200
respostas por segundo.

**Stress (local):** 500, 1.000, 2.000 e 4.000 conexões simultâneas. Zero erro em todos os
níveis; o p99 subiu de 90 ms para 1.025 ms e a vazão se manteve perto de 9.400/s. O que quebra
primeiro não é o servidor: é a fila de espera — a latência cresce linear com a concorrência.
Depois da carga, a primeira resposta voltou em 49 ms e as seguintes em menos de 1 ms: recupera
sozinho.

**Segurança (contra o publicado):** leitura anônima das coleções pela API REST do Firestore —
negada em `users`, `appointments`, `serviceOverrides`, `mail` e no catálogo; liberada em `agenda`,
que só tem id, horário e status. Cadastro anônimo de Auth recusado; cadastro por e-mail aberto
(por desenho). Nenhum arquivo sensível servido: `/.env`, `/firebase.json` e `/.git/config`
caem na reescrita da SPA e devolvem o HTML. Faltavam cabeçalhos de segurança no Hosting e duas
brechas nas regras — corrigidas na mesma rodada (ver [[regras-de-seguranca]]).

**Smoke (no publicado):** início, catálogo (39 serviços, nenhum preço), etapa 1 a 3 do
agendamento com Simone na podologia, disponibilidade real do Firestore, `/painel` sem sessão
redirecionando para `/entrar` e nenhum erro de console. Não foi concluído um agendamento de
teste, para não gravar dado falso no banco do estúdio.
