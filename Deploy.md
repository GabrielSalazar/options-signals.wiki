## ☁️ Page: Deploy

# Deploy em Produção

O projeto está configurado para deploy contínuo (CD).

## Backend (Render)
Hospedado via Docker Container.
*   **URL:** `https://options-signals-b79i.onrender.com` (Exemplo)
*   **Configuração:** Uso de Blueprint (`render.yaml`) ou Dockerfile multi-stage.
*   **Variáveis Críticas:**
    *   `PORT`: 8000
    *   `ALLOWED_ORIGINS`: URL do frontend (sem barra final).

## Frontend (Vercel)
Hospedado como aplicação Serverless Next.js.
*   **Configuração:** Importação direta do Git.
*   **Variáveis Críticas:**
    *   `NEXT_PUBLIC_API_URL`: URL do backend Render.

---