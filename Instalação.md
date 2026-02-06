## 💻 Page: Instalação

# Guia de Instalação Local

## Pré-requisitos
*   Docker & Docker Compose
*   Node.js 18+
*   Python 3.11+

## Passo a Passo

### 1. Clone o Repositório
```bash
git clone https://github.com/GabrielSalazar/options-signals.git
cd options-signals
```

### 2. Configuração do Backend
```bash
cd b3-options-signals-py
# Crie o ambiente virtual
python -m venv venv
source venv/bin/activate # ou venv\Scripts\activate no Windows

# Instale dependências
pip install -r requirements.txt

# Configure .env
cp .env.example .env
# Preencha TELEGRAM_BOT_TOKEN e outras variáveis
```

### 3. Configuração do Frontend
```bash
cd ../b3-options-signals-web
npm install

# Configure .env.local
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
```

### 4. Rodando Tudo (Via Docker)
A maneira mais fácil é usar o Docker Compose na raiz:
```bash
docker-compose up --build
```
Acesse:
*   Frontend: `http://localhost:3000`
*   Swagger API: `http://localhost:8000/docs`

---