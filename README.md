# quezada.com.br — site novo (v5, ajustes do Artur sobre a v4)

> **10/12/2026 — v5 (atual).** Ajustes pedidos pelo Artur, seção por seção, sobre a v4 (backup em
> `../quezada.com.br-backup-v4-a3-2026-12-10/`). Topo: sobretítulo oficial "Consultoria estratégica + jurídico
> empresarial · 100% online"; título "Advocacia e consultoria para donos e gestores de empresa."; botão
> **"Quero organizar minha empresa"** (também na ponte da seção 2); micro "Conversa inicial pelo WhatsApp · sem
> compromisso"; faixa com "2 frentes" no lugar de "Mensalidade fixa". Seção 2 com 6 sinais. "Como funciona" volta
> aos 4 passos da LP (conversa inicial → Diagnóstico Inicial 15–20 dias → plano mensal → se o problema chegar) com o
> desenho do relatório, sem os rótulos "Fica". Planos no formato da LP (eyebrow "Planos", "para quem é", 4–5 itens),
> caixa "Processos" com os limites do `quezada-Produtos.md` (5 / 10 / 25), botões "Quero conhecer". Quem somos:
> "Razão e emoção." + capas dos livros de volta, recortadas sem a sombra semitransparente (sombra agora por
> `drop-shadow` no CSS). Dúvidas: 9 perguntas. Final: "Marque sua reunião por vídeo com nosso especialista" + botão
> "Marcar minha reunião". O primeiro contato agora é "nosso especialista" (não mais "30 min com o Angelson").


> **10/12/2026 — v4 (atual).** O Artur reprovou o texto da v3 ("confuso"): não dizia o que a Quezada é, não
> motivava e tinha frases estranhas. Escolheu o topo **"Advocacia e consultoria para donos de empresa."** e pediu
> o mesmo tom direto na página inteira. Regras da v4: dizer o que a Quezada é; frases curtas e ativas; o que o dono
> ganha; nada de rótulos como "Para quando / Fica"; nada de hipótese negativa no topo ("se virar processo…").
> Mesmas 9 seções da v3. Abas: **Consultoria** / **Jurídico**. Botão principal: **"Falar com a Quezada"**.
> Backups: `../quezada.com.br-backup-v3-enxuta-2026-12-10/` e `../quezada.com.br-backup-v2-completa-2026-12-10/`.

> **10/12/2026 — versão enxuta (v3) aplicada a pedido do Artur** ("ainda tem muita coisa"). A versão completa
> anterior está em `../quezada.com.br-backup-v2-completa-2026-12-10/`. Página ~33% mais curta no computador
> (13.880 → 9.317 px) e ~38% no celular (18.480 → 11.513 px, medido a 500 px).
>
> **Seções da v3 (9):** Topo (sem os 3 passos) → Reconhece algum destes? (4 sinais + celular) → O que fazemos
> (2 partes × 4; absorveu "Compare antes de contratar" e "O que muda") → Como funciona (3 passos, sem o relatório de
> exemplo) → Planos (3 itens + 1 linha de processos) → Quem conduz (bios curtas, vídeo, livros como links) → Raio-X →
> Dúvidas (5; absorveu "Para quem é") → Próximo passo. Saíram: janela de saída (`exitIntent: false`); o popup do Raio-X
> passou de 10 s para 30 s; a frase da seção Sinais não é mais atribuída ao Angelson; apagados `sala-*.webp` e
> `livro-*.webp` (estão no backup). As tabelas abaixo descrevem a v2 e continuam valendo para a medição e as pendências.

Versão nova do site **quezada.com.br**, feita em 10/12/2026 a partir da LP de captação
(`tuka-junq/quezada-lp`, a do quezadaconsultoria.com.br). **Mesma estrutura e mesmo visual da LP**; o texto foi
reescrito em português simples a partir da base nova do Leonardo (`../agente-whatsapp/base/02-quezada.md`,
aprovada pelo Artur em 07/12/2026). HTML, CSS e JS puros, sem build.

**Ainda não está no ar.** O que está no ar em quezada.com.br continua sendo o repo `tuka-junq/quezada-site`.

## Como abrir

Duplo clique em `index.html`. O popup do Raio-X aparece 10 s depois de abrir (igual à LP).

## O que mudou em relação à LP

| | LP (quezadaconsultoria.com.br) | Esta versão |
|---|---|---|
| Linguagem | "governança", "contencioso", "recuperação de crédito", "protocolo familiar", "execução" | "pôr a empresa em ordem", "processos", "cobrar quem não paga", "passar a empresa para a família", "cobrar na Justiça" |
| Primeiro passo | Conversa inicial → **Diagnóstico Inicial de 15 a 20 dias** | **Conversa de 30 min por vídeo com o Angelson** (base `[REUNIAO]`: não existe nada pago antes dela) |
| Planos | "gestão de todos os processos ativos" | Números da base: até 5 / 10 / 25 processos acompanhados; defesa trabalhista menor incluída na Parceria (até 10/ano) |
| Fabiana | "+15 anos ministrando aulas" | "+12 anos de cursos e palestras" (base `[FABIANA]`) |
| Cabeçalho | Só marca + WhatsApp | Menu (O que fazemos, Como funciona, Planos, Quem somos, Dúvidas), só em tela larga |
| FAQ | 8 perguntas | + "Como é a primeira conversa?" (horários da base) |
| Raio-X, `?angulo=`, popup, janela de saída | — | Mesma lógica, textos simplificados em `js/main.js` (`ANGLES`, `QUIZ`, `AREAS`) |
| IAs/Google | Sem robots, sitemap, llms.txt e JSON-LD | `robots.txt`, `sitemap.xml`, `llms.txt` e JSON-LD `LegalService` no `<head>` |

Seções (mesma ordem da LP): Hero → Compare antes de contratar → Sinais → O que muda → O que fazemos (2 partes × 4)
→ Como funciona → Planos → Quem conduz → Raio-X → Para quem é → Dúvidas → Próximo passo.

## Medição (preparada para o domínio quezada.com.br)

- GTM do site: **`GTM-NZGWVXPR`** (não o da LP). Meta `facebook-domain-verification` do site mantida.
- Todo link de WhatsApp sai com **`&ref=`** (`header`, `hero`, `contato`, `rodape`, `plano-essencial`,
  `plano-estrategica`, `plano-completa`, `raiox`; os outros levam o `data-track`). É o que os gatilhos de Click URL
  do container do site já leem, então o `Lead` atual continua contando nesses botões.
- O `main.js` também empurra os eventos da LP para o `dataLayer` (`raiox_envio`, `wa_click`, `video_play`…).
  **Para virar `Lead_Q`/`Lead_F` no pixel do site, é preciso copiar as tags da LP para o container `GTM-NZGWVXPR`.**
- `api/evento.mjs`: aceita as origens do quezada.com.br e os eventos das duas versões. Usa as variáveis
  `META_PIXEL_ID`/`META_CAPI_TOKEN` que o projeto `quezada-site` da Vercel já tem.
- A página antiga tinha o evento `Percurso` (`initMedicao`) e os gatilhos de âncora do `Interesse`
  (`#frentes`, `#planos`, livros). Aqui não há `initMedicao`, e as âncoras mudaram (`#solucoes`, `#planos`).

## Pendências antes de publicar

1. **Aprovação do texto** pelo Artur e pelo Angelson (OAB). A página não traz preço nem a palavra "gratuita"
   (a base fala em "reunião gratuita", mas a LP evitava gratuidade em publicidade); usa só "sem compromisso".
2. **Credencial do Angelson:** a base cita o "Grupo WGL Soluções em Energia"; aqui ficou "um grupo de energia", como
   a LP fazia sem nome. Decidir se entra o nome.
3. **Frases atribuídas:** a frase da seção Sinais ("É falta de organização. E organização se constrói.") foi
   simplificada e está assinada pelo Angelson. Confirmar com ele.
4. **GTM:** copiar as tags `Lead_Q`/`Lead_F`/`ViewContent` da LP para o `GTM-NZGWVXPR` (ou decidir ficar só no `Lead` atual).
5. **Publicar:** substituir o conteúdo do repo `tuka-junq/quezada-site` por esta pasta, num branch, e conferir o
   preview antes de mesclar. `privacidade.html` mantém a URL `/privacidade` (com `cleanUrls` do `vercel.json`).
6. Mídia em WEBP (como a LP). Se quiser AVIF, rodar a skill `midia-leve` nas imagens de `assets/img/`.
