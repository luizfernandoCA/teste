# Checklist — Aniversário da IMW 2026 🎉

Aplicativo web **colaborativo** para organizar o aniversário da Igreja Metodista
Wesleyana (26 de julho de 2026, 19h). Todas as pessoas com o link veem e editam
**a mesma lista**, em qualquer aparelho — **sem login e sem senha**.

## 🔗 Acesso

- **Link para compartilhar (estável):**
  `https://yicembynuhdhtmhjpahd.supabase.co/functions/v1/checklist-imw`
  — redireciona sempre para a versão publicada mais recente.
- Link direto (CDN, acompanha esta branch):
  `https://raw.githack.com/luizfernandoCA/teste/claude/church-birthday-checklist-xr9whg/aniversario-imw/index.html`
- Melhor opção definitiva: publicar na **Vercel** (instruções abaixo).

> Nota técnica: o Supabase não permite servir HTML diretamente do domínio
> `*.supabase.co` (medida anti-phishing — força `text/plain` + CSP sandbox).
> Por isso a Edge Function `checklist-imw` responde com redirecionamento 302
> para o CDN em vez de entregar a página ela mesma.

## ✨ Funcionalidades

- Lista compartilhada em tempo real (sincroniza sozinha a cada poucos segundos)
- Marcar/desmarcar conclusão, editar título, observações, responsável e prazo
- Adicionar e excluir itens (com confirmação)
- Painel de progresso: anel de porcentagem, pendentes, concluídos e **em atraso**
- Contagem regressiva para o dia da festa
- Identificação leve por nome (aparece "atualizado por Fulano" para a equipe)
- Avisos quando outra pessoa conclui ou adiciona um item
- Filtros (todos/pendentes/concluídos) e busca
- Backup em JSON com um clique
- E-mail automático para `webcamargo@gmail.com` a cada item concluído (FormSubmit)
- Confete quando a lista chega a 100% 🎊

## 🧱 Arquitetura

| Camada | Tecnologia |
| --- | --- |
| Frontend | `index.html` único, sem dependências (HTML + CSS + JS puro) |
| Banco de dados | Supabase Postgres — tabela `imw_checklist_items` |
| Acesso | Chave publicável + políticas RLS abertas (leitura/escrita anônimas, como solicitado) |
| Sincronização | Polling leve (4 s) + escrita otimista com proteção contra conflitos |
| E-mail | FormSubmit (no primeiro envio, confirme o e-mail quando o FormSubmit pedir) |

## 🚀 Publicar na Vercel

O app é 100% estático — não precisa de build.

1. Acesse [vercel.com/new](https://vercel.com/new) e importe o repositório `luizfernandoCA/teste`.
2. Em **Root Directory**, selecione `aniversario-imw`.
3. Framework Preset: **Other** — clique em **Deploy**.

Pronto: o checklist ficará em `https://SEU-PROJETO.vercel.app/`.
(Se preferir usar um projeto Vercel já existente apontando para a raiz do
repositório, o app ficará disponível em `/aniversario-imw/`.)

## 🔧 Manutenção

- A configuração (URL do Supabase, chave publicável, e-mail de destino e data do
  evento) fica no bloco `CONFIG` no início do `<script>` do `index.html`.
- A tabela vive no projeto Supabase **agendador-campanha**
  (`yicembynuhdhtmhjpahd`), isolada com o prefixo `imw_`.
