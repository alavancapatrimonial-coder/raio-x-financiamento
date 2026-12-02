# Raio-X do Financiamento

Simulador financiamento × consórcio Racon — Alavanca Patrimonial (Nikollas Campos & Rodrigo Valadão).

- Página única: `index.html` (HTML + JS puro, sem build).
- Captação: botões "falar com especialista" fazem POST no Web App do Apps Script **Simulador Patrimonio**
  (planilha *Captação Simulador patrimonio*), mesmo fluxo de acionamento da Jéssica.
- Configuração no bloco `CFG` no topo do script (taxas Racon, URL do Web App, WhatsApp).
- Modo consultor: `?consultor=1` · Rastreio de consultor: `?ref=nome`.

Deploy: Vercel → Import do repositório → Framework "Other", sem build. Cada `git push` na `main` publica.
