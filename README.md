# lgpd-sites

Skill para IAs criarem sites já respeitando a **LGPD** (Lei Geral de Proteção de Dados Pessoais, Lei nº 13.709/2018) — com um checklist de **100 itens em 18 temas** que a IA passa item por item antes de entregar qualquer site.

Diferente de skill com comando, esta **não tem gatilho**: ela é consultada automaticamente durante a criação ou reforma de qualquer site — landing page, site institucional, formulário, loja, área de cliente, página de orçamento/agendamento. Igual `llms.txt`, `robots.txt` e `sitemap.xml` fazem parte da entrega, a LGPD também faz.

## Como usar

Instale a skill na sua IA (Claude, Muse, Copilot, Cursor...) e peça o site normalmente:

```
Cria uma landing page pra minha oficina, com formulário de orçamento.
```

A IA cria o site já desenhado certo — só coleta o dado necessário, consentimento desmarcado, banner de cookies com aceitar **e recusar**, política de privacidade em português claro — e antes de entregar passa pelo checklist de 100 itens, corrigindo o que estiver fora. Se um item não se aplica (site sem formulário, por exemplo), ela risca conscientemente, não por esquecimento.

## Por que 100 itens?

Porque "só os 13 principais" não basta. LGPD em site não é só banner de cookies: é formulário que pede CPF sem precisar, pixel que dispara antes do aceite, orçamento antigo guardado pra sempre numa planilha sem senha, foto de cliente publicada sem permissão, placa de veículo aparecendo no portfólio. Os 100 itens cobrem os 18 temas onde site de negócio pequeno costuma errar:

coleta e minimização · formulários · consentimento · cookies, analytics e pixel · política de privacidade e termos · segurança · armazenamento e prazo de guarda · compartilhamento com terceiros · direitos do titular · crianças e adolescentes · dados sensíveis e saúde · e-commerce e pagamento · WhatsApp e contato · imagens, depoimentos e placas · llms.txt, robots.txt e SEO · acessibilidade e transparência · incidentes e vazamento · contratos, transferência internacional e registro.

Custa quase nada fazer certo na criação — e sai caro consertar depois de uma reclamação. Site que nasce respeitando o dado do cliente também passa confiança: quem lê uma política simples e honesta percebe que o negócio é sério.

## O que a skill ensina

- **O essencial da LGPD em linguagem prática** — dado pessoal, dado sensível, base legal (consentimento, execução de contrato, legítimo interesse), princípios, direitos do titular, criança e adolescente, ANPD e multas (até 2% do faturamento no Brasil, limitada a R$ 50 milhões por infração — teto, não piso; ninguém vende medo com o número máximo).
- **Checklist de 100 itens numerados**, um por um, pra conferir antes da entrega.
- **Modelos curtos** de consentimento no formulário, estrutura de política de privacidade para negócio pequeno e banner de cookies — para adaptar, nunca copiar cego.
- **Exemplo** de aplicação: site de serviço local sem formulário (risco baixo) e o que mudaria se tivesse formulário de orçamento.

## Limite honesto

Esta skill **reduz risco e organiza** o site; ela **não é advogado**, não garante imunidade e não substitui análise do caso concreto. Caso complexo pede profissional: dado de saúde, site voltado a criança/adolescente, grande volume de dados, loja com pagamento e cadastro em escala, ou qualquer uso de dado sensível. Nesses casos, a skill aponta o risco e recomenda ajuda especializada — não inventa solução jurídica.

## Arquivos

- `SKILL.md` — a skill completa: o essencial da LGPD, o checklist de 100 itens, os modelos e o exemplo.
- `template-modelos.md` — os modelos preenchíveis (consentimento, política de privacidade, banner de cookies).

## Licença

MIT — use, copie e melhore à vontade.

Feito por [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
