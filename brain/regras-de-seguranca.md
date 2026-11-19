---
titulo: Regras de segurança
tipo: nota-permanente
tags: [firestore, regras, seguranca]
atualizado: 2026-11-05
---

# Regras de segurança

`firestore.rules` segue um princípio só: **negar por padrão** e abrir o mínimo por coleção.

## Funções base

```
signedIn()      request.auth != null
isAdmin()       lê users/{uid}.role == 'admin'   (nunca do navegador)
ownsAppointment(data)  data.clientUserId == uid
```

## O que cada coleção permite

| Coleção | Ler | Escrever |
| --- | --- | --- |
| `users/{uid}` | a própria pessoa **ou** gestão | criar só a si, sempre `cliente`; update não muda `role`; delete negado |
| `appointments` | gestão ou dono do atendimento | criar: gestão, convidada (sem conta) ou a própria pessoa; update: gestão ou dono; delete: gestão |
| `agenda` | todos | criar com formato válido e id casando com profissional+data; update só se o dia **não perder** blocos; delete só gestão |
| `serviceOverrides` | todos | só gestão |
| `mail` | só gestão | criar com formato válido, tipo conhecido e `appointmentId` de origem |

## As três decisões que explicam o resto

1. **Agendamento sem conta continua permitido.** O protótipo permitia agendar deslogado; a regra
   aceita `clientUserId == null`. A consequência é dita na tela de revisão: um agendamento feito
   sem login não aparece em "Meus Agendamentos".
2. **`agenda` aberta para escrita.** Consequência de fazer a transação no cliente — ver
   [[documento-de-agenda]]. O documento é deliberadamente sem dados pessoais.
   Em 2026-11-19 o teste de segurança mostrou o que isso custava: qualquer pessoa, sem login,
   podia apagar os blocos de um dia cheio e reservar por cima do horário de outra cliente. A
   regra agora exige que `dayId` seja `profissional__data` e que a lista de blocos **nunca
   diminua** num update. Continua sem provar sobreposição (as regras não conseguem ler listas),
   mas o ataque trivial de "limpar o dia" está fechado.
3. **`users` fechado para leitura cruzada.** A gestão vê contatos; uma cliente não vê o cadastro
   de outra. Efeito visível: lista de clientes vazia para quem não é gestão.
   Ver [[autenticacao-e-papeis]].

## O que ficou aberto (risco aceito, com remédio fora do código)

- **`mail` é um pedido de envio em nome do estúdio.** Exigir `appointmentId` e um tipo conhecido
  impede pedido avulso, mas quem cria um agendamento de convidada ainda consegue mirar um e-mail
  qualquer. O remédio de verdade é App Check (reCAPTCHA) no projeto — feito no console.
- **Agendamento de convidada é aberto por desenho.** Sem conta, qualquer pessoa registra horário.
  O limite por IP/sessão não existe nas regras; App Check também é a resposta aqui.
- **Cadastro aberto com senha mínima de 6 caracteres** — política do Firebase Auth, ajustável
  apenas no console.

## Como isso é provado

28 testes rodando as regras no emulador (`npm run test:rules`), cobrindo dono, convidada,
autopromoção a gestão, catálogo restrito, pedidos de e-mail válidos contra malformados, dia que
não pode perder blocos, id de dia inconsistente e pedido de e-mail sem atendimento de origem. Ver
[[testes]].

Publicar: `npm run deploy:rules` — e, antes, `--dry-run` para validar sem enviar. Ver
[[publicacao-firebase]].
