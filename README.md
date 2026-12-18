# Fila de atendimento com WhatsApp

Sistema de fila digital que substituiu a ficha de papel no atendimento presencial de uma conferência da Link Church. Foi usado de verdade: **101 inscritos, 85 presentes (84% de comparecimento) e 97% de avaliações positivas** em dois dias de evento.

> Projeto real, em produção, construído do zero por [Diogo Henrique](https://github.com/dhdiogoh).

## O problema

A fila do atendimento era feita em papel: sem ordem confiável, sem aviso para quem estava esperando e sem dados para a equipe. A meta era entrar na fila em segundos, ser avisado quando chegasse a vez e dar à coordenação uma visão em tempo real.

## Como funciona

1. A pessoa lê um **QR Code** no evento e abre o formulário no celular.
2. Preenche nome, WhatsApp e e-mail e entra na **fila do dia**.
3. Recebe na hora uma **confirmação no WhatsApp**.
4. A coordenação opera a fila por um **painel em tempo real**: inicia a sessão, faz check-in e check-out e marca ausências.
5. Quando chega a vez, a pessoa recebe a mensagem de chamada, sem depender de ninguém digitar nada.
6. Depois do atendimento, uma página pública coleta a **avaliação**.

## Arquitetura

```
QR Code -> Formulário (React + Vite, Vercel)
              |
              |  RPC única (security definer)
              v
        Supabase Postgres (RLS em todas as tabelas)
              |
              |  Database Webhook (INSERT / UPDATE na fila)
              v
     Edge Function: envia o template
              |
              v
     WhatsApp Cloud API (Meta) ---- status (sent, delivered, read, failed)
                                          |
                                          v
                              Edge Function: recebe e grava o status

Painel do coordenador (autenticado) <-- Supabase Realtime --> fila
```

### Decisões que importam

- **Sem back-end dedicado.** A primeira ideia, inclusive a sugerida pela IA, era um servidor próprio com fila e workers. Troquei por Supabase Realtime, Database Webhooks e Edge Functions: menos peças, custo próximo de zero e nada para manter no dia do evento.
- **O front nunca chama o WhatsApp.** O disparo nasce de uma mudança no banco, então a regra é a mesma para qualquer cliente e não existe token no navegador.
- **Uma única porta de entrada pública.** O público não tem `INSERT` em tabela nenhuma. O cadastro passa só por uma função SQL (`security definer`) que valida, normaliza o telefone, trava a contagem de vagas e devolve sempre `{ ok, motivo }`. Regra de negócio nunca vira erro de servidor.
- **Regras no banco, não no formulário.** Vagas por dia, horário de abertura, uma participação por conferência e bloqueio de duplicidade vivem em SQL, validadas por testes dentro de transações com `rollback`.
- **Concorrência tratada.** O limite de vagas usa trava no banco para que dois cadastros simultâneos não estourem a fila.
- **Respeito ao limite da API do WhatsApp.** O painel chama a fila em lote inicial e repõe as vagas uma a uma, evitando rajadas de envio.
- **Falha de envio visível.** Eventos de status da Meta voltam por webhook com **assinatura HMAC verificada**. Falha na chamada marca `falha_envio` e guarda o motivo para a equipe agir; falha na confirmação não derruba a inscrição.
- **LGPD.** Opt-in desmarcado por padrão, política de privacidade publicada e dados usados só para o atendimento, a menos que a pessoa aceite receber comunicações.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Front-end | React, TypeScript, Vite (build multipágina) |
| Back-end | Supabase: Postgres, RLS, RPCs em SQL, Realtime, Database Webhooks, Edge Functions (Deno) |
| Mensageria | WhatsApp Cloud API oficial (templates aprovados pt-BR) |
| Auth do painel | Supabase Auth com papéis (`coordenador` e `admin`) |
| Deploy | Vercel, com CSP restrita, HSTS e `noindex` no painel |

## Estrutura

```
src/            formulário público, painel e avaliação
painel/         entrada do painel do coordenador
avaliacao/      página pública de avaliação pós-atendimento
privacidade/    política de privacidade
supabase/
  migrations/   schema, policies e funções SQL
  functions/    Edge Functions (envio de templates e webhook de status)
```

## Rodando localmente

```bash
npm install
cp .env.example .env.local   # preencha URL e chave publishable do seu projeto Supabase
npm run dev
```

Só a chave **publishable** vai para o front. Tokens do WhatsApp e segredos ficam nos Secrets das Edge Functions, nunca em variável `VITE_*`.

> Atenção: com os webhooks ligados, cada cadastro real dispara um WhatsApp de verdade. Para testar regras sem enviar nada, rode as consultas dentro de uma transação que termina em `rollback`.

## Resultados

- 101 inscritos e 85 presentes em 2 dias (84% de comparecimento)
- 97% de avaliações positivas
- Fila, avisos e painel operando sem servidor próprio

## Autor

**Diogo Henrique**, desenvolvedor Full Stack e IA. [Portfólio](https://diogohenrique-dev.vercel.app/portfolio) · [GitHub](https://github.com/dhdiogoh)
