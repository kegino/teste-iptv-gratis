# TesteIPTVGrátis — Site 1: teste iptv grátis

Site estático do **teste IPTV grátis por 5 horas, sem cartão**, com ativação pelo WhatsApp em minutos.

> ⚠️ **Domínio a confirmar/trocar:** o canonical e o sitemap usam o domínio sugerido **`https://testeiptvgratis.site`**. Confirme se esse é o domínio final; se for outro, troque em: `index.html` e demais páginas (`canonical`, `og:url`, JSON-LD), `sitemap.xml`, `robots.txt` e `manifest.webmanifest`. Não use o title/H1 da home em nenhum outro site — são únicos deste site.

- **Home title:** Teste IPTV Grátis 5 Horas — Sem Cartão | TesteIPTVGrátis
- **Home H1:** Teste IPTV grátis por 5 horas, sem cartão
- **WhatsApp (todos os CTAs):** https://api.whatsapp.com/send?phone=5562982658713&text=Olá,%20Gostaria%20de%20falar%20sobre%20o%20teste%20iptv%20grátis
- **Planos:** Mensal R$35 / Trimestral R$90 / Semestral R$170 / Anual R$280
- **Identidade:** verde-esmeralda escuro, gradientes CSS e SVG inline/locais, sem imagens externas, sem template do rx purple. A imagem TMDB indicada na tarefa **não** foi usada.

## Estrutura

- `index.html` — Home
- `planos/`, `como-funciona/`, `teste/`, `faq/` (8+ perguntas, Schema FAQPage)
- `blog/` + 2 artigos completos (`como-pedir-teste-iptv-gratis`, `teste-iptv-smarters-ou-xciptv`) + 3 rascunhos com estrutura pronta (`teste-iptv-24-horas`, `gerador-teste-iptv`, `teste-iptv-na-smart-tv`)
- `teste-iptv-5-horas/`, `teste-iptv-24-horas/` (comparativo 5h vs 24h vs 72h)
- `contato/`, `politica-de-privacidade/`, `termos-de-uso/`
- `assets/css/style.css` (único CSS), `assets/js/main.js` (menu mobile + acordeão FAQ)
- `favicon.svg`, `sitemap.xml`, `robots.txt`, `manifest.webmanifest`, `Dockerfile`

## Rodar localmente

```bash
cd teste-iptv-gratis
python3 -m http.server 8000
# abrir http://localhost:8000
```

Ou com Docker:

```bash
docker build -t teste-iptv-gratis .
docker run -p 8080:80 teste-iptv-gratis
# abrir http://localhost:8080
```

## Deploy no EasyPanel (Dockerfile)

1. Crie um novo repositório no GitHub (dono `kegino`, repositório novo — não altere os 37 sites existentes) e envie este diretório.
2. No EasyPanel, crie um novo **App / Service a partir do Dockerfile** apontando para esse repositório.
3. O `Dockerfile` usa `nginx:alpine` e serve os arquivos estáticos na porta **80** — configure a porta do serviço como 80.
4. Aponte o domínio (a confirmar, ver aviso acima) para o serviço no EasyPanel e ative o HTTPS.
5. Confira: home abre, CSS carrega, links internos funcionam e o botão do WhatsApp abre a conversa certa.

## Verificação no Google Search Console

1. Adicione a propriedade com o domínio final (confirmado) no Google Search Console.
2. Confirme a propriedade (DNS ou arquivo HTML, conforme o Search Console indicar).
3. Envie o sitemap: `https://testeiptvgratis.site/sitemap.xml` (troque o domínio se necessário).
4. Solicite a indexação da home e das páginas principais e acompanhe erros de rastreamento e de dados estruturados (FAQPage, Organization, WebSite, BreadcrumbList).
5. Valide o JSON-LD das páginas com FAQ no validador de resultados ricos do Google antes de publicar.

## Pendências marcadas com `Confirme no WhatsApp antes de assinar.` no site indicam dado real que falta e não foi inventado: depoimentos/avaliações, velocidade mínima recomendada, limite de telas simultâneas do teste, disponibilidade/condições dos testes de 24h e 72h, player web, formas de pagamento/prazo de ativação/reembolso, e-mail e horário de atendimento, e dados de LGPD (DPO). Completar antes de divulgar como definitivo.
