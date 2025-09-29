# Crypto Sentiment Frontend - Interface Web para Sentimento de Mercado de Criptomoedas

## Propósito do Serviço
Este repositório gerencia o frontend web do projeto Crypto Sentiment, construído em React. Ele fornece uma interface responsiva para votação de sentimentos, visualização em tempo real do humor da comunidade (ex: índice de 0 a 100) e gráficos históricos. Integra com o backend para dados e autenticação, priorizando usabilidade em desktops e mobiles.

## Instruções de Configuração e Execução
1. Clone o repositório: `git clone https://github.com/Cxrzin08/crypto-sentiment-frontend.git`
2. Instale dependências: `npm install`
3. Rode localmente: `npm start`
4. Para Docker:
   - Build: `docker build -t crypto-frontend .`
   - Run: `docker run -d -p 3000:3000 crypto-frontend`
5. Acesse em http://localhost:3000.

## Pré-requisitos
- Node.js 14+.
- npm ou yarn.
- Docker (opcional para containerização).
- Navegador moderno (Chrome, Firefox).

## Variáveis de Ambiente Necessárias
- `REACT_APP_BACKEND_URL`: URL do backend (ex: http://localhost:5000).
- `REACT_APP_FIREBASE_CONFIG`: Configuração JSON do Firebase (para auth).

## Outras Informações Relevantes
- Stack: React, Tailwind CSS para estilização, Chart.js para gráficos.
- Desenvolvimento Inicial: Layout com componentes de votação (botões) e dashboard de sentimento (gráfico de pizza). Comunicação com backend via Axios.
- Build para produção: `npm run build`.
- Testes: Use Jest.
- Acessibilidade: Foco em ARIA labels para melhor UX.

Veja exemplos de telas na pasta `/screenshots`.