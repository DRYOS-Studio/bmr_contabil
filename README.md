# BMR Contabilidade — site

Site institucional de página única, **HTML estático**. Sem build, sem framework,
sem dependência de runtime: a Vercel serve os arquivos como estão.

## Antes do go-live — 3 valores para preencher

Tudo em `index.html`, um comando cada:

```bash
sed -i '' 's|55XXXXXXXXXXX|5521999998888|g' index.html
```

```bash
sed -i '' 's|TROCAR@dominio.com.br|contato@bmrcontabilidade.com.br|g' index.html
```

```bash
sed -i '' 's|https://SEU-DOMINIO.com.br|https://www.bmrcontabilidade.com.br|g' index.html
```

1. **WhatsApp** — `55` + DDD + número, só dígitos. Vale para os 2 botões "Falar no WhatsApp".
2. **E-mail** — usado no link "Ou escreva para" e no `mailto:` que o formulário monta.
3. **Domínio** — `canonical`, `og:url`, `og:image` e o JSON-LD.

## Duas seções desativadas de propósito

Estão comentadas no HTML, com o motivo em cada uma. Reativar é remover o comentário:

- **Depoimentos** — os 3 textos do canvas são placeholder literal ("Depoimento a
  substituir…"). Depende de depoimento real com autorização de uso do nome.
- **CRC** — o canvas trazia `CRC-RJ 123456/O-7`, número fictício. Depende dos
  registros reais da Brienne e da BMR.

## Como o formulário funciona

Não há backend. O submit monta uma mensagem e abre o programa de e-mail do
visitante já preenchido (`mailto:`), com nome, e-mail, empresa, atividade e
mensagem. `Nome` e `E-mail` são obrigatórios (validação nativa do browser).
Sem JavaScript, o visitante usa o WhatsApp ou o e-mail direto — ambos visíveis
na mesma seção.

## Arquivos

| caminho | o que é |
|---|---|
| `index.html` | o site inteiro |
| `styles/site.css` | componentes do design system traduzidos para CSS + layout + responsivo |
| `styles/tokens.css` | **gerado** — cópia dos tokens do design system (ver abaixo) |
| `assets/` | logos, foto e a imagem de compartilhamento (`og-bmr.png`) |
| `vercel.json` | `cleanUrls`, cache de assets, headers de segurança |
| `robots.txt` | libera o site, bloqueia as fontes de design |
| `Site BMR v2.dc.html` | **fonte de design** — canvas do Claude Design que originou o site |
| `Site BMR.dc.html` | versão anterior do canvas |
| `_ds/` | design system (tokens, componentes React, guidelines) |
| `support.js` | runtime do canvas — usado só pelos `.dc.html`, não pelo site |
| `uploads/` | material bruto (branding book) |

O canvas continua funcionando: abra `Site BMR v2.dc.html` num servidor local.

## Regenerar `styles/tokens.css`

Se os tokens do design system mudarem:

```bash
DS="_ds/bmr-contabilidade-design-system-13c107ad-262c-4315-9817-529e33523dbd/tokens" && { printf '/* ============================================================\n   GERADO de %s\n   Não editar à mão. Para regenerar, ver README.md.\n   ============================================================ */\n\n' "$DS"; for f in colors typography spacing elevation; do printf '/* --- %s.css --- */\n' "$f"; cat "$DS/$f.css"; printf '\n'; done; } > styles/tokens.css
```

Os tokens são copiados em vez de referenciados direto porque o site não deve
depender de um caminho que começa com `_` em runtime.

## Rodar local

```bash
python3 -m http.server 8899
```

Depois abra <http://localhost:8899>.
