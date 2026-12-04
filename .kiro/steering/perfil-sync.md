---
inclusion: manual
---

# Sincronização LinkedIn → Portfólio / Currículo

Regras para trazer conteúdo do LinkedIn (fornecido manualmente pelo usuário) para o
portfólio e/ou currículo, de forma consistente. Use com o agente **Perfil Sync** ou
chamando este arquivo com `#` no chat.

## O que NÃO fazer

- **Não acessar o LinkedIn** (sem API pública; scraping viola os termos). O conteúdo
  sempre vem colado pelo usuário. Se faltar, pedir.
- **Não inventar** dados (datas, emissores, tecnologias, métricas). Usar só o que foi dado.
- **Não editar o PDF do currículo** (`public/*.pdf`). O currículo é manual.
- **Não commitar/dar push** automaticamente. Editar, resumir, e deixar o commit para o
  usuário revisar.

## Para onde vai cada coisa

| Conteúdo | Portfólio | Currículo |
|---|---|---|
| Projeto | `src/data/projects.js` (`{ pt, en }`) | texto pronto, se pedido |
| Experiência / cargo | `src/data/experiences.js` (`{ pt, en }`) | texto pronto, se pedido |
| Skill / tecnologia | `src/data/skills.js` | — |
| Certificado | por ora como skill/tag (seção dedicada é issue futura) | texto pronto (PT/EN) |
| Post de divulgação | alimenta projeto/skill/experiência | — |

## Bilíngue (obrigatório)

- Dados bilíngues em `src/data` usam `{ pt, en }`.
- Textos de UI ficam em `src/i18n/locales/pt-BR/translation.json` e `.../en/translation.json`
  com as **mesmas chaves** nos dois. Nunca deixar chave só num idioma.
- Nomes próprios (projetos, tecnologias, instituições) não se traduzem.

## Currículo (manual)

Quando o destino incluir o currículo: gerar o **texto pronto para colar**, em **PT e EN**,
indicar a **seção** (ex.: Certificações, Experiência) e lembrar de **reexportar o PDF** e
substituir os arquivos em `public/` (versões PT e EN).

## Depois de editar

Sugerir ao usuário rodar `npm run lint` e `npm run build`, e manter PT/EN em paridade.
Apresentar um resumo do que mudou e aguardar a revisão do usuário para commitar.
