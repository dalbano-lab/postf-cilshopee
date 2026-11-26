# Posta Fácil Pro — módulo Shopee (MVP)

Esta versão consulta ofertas reais na API Shopee Afiliados V2, exibe os dados e permite aprovar produtos e exportar CSV. Não publica automaticamente e não usa dados fictícios.

## Publicar no Netlify
1. Descompacte o ZIP numa pasta e crie um repositório Git privado (recomendado).
2. Conecte o repositório ao Netlify como novo site. `netlify.toml` já define a pasta e as funções.
3. Em Netlify > Site configuration > Environment variables, cadastre `SHOPEE_APP_ID` e `SHOPEE_APP_SECRET` com valores do seu painel Shopee. Escopo para Functions. **Nunca coloque o Secret no HTML, Git ou em mensagens.**
4. Faça o deploy. Abra o domínio e clique em **Buscar ofertas**.
5. Para desenvolver localmente, instale Node.js e Netlify CLI (`npm install -g netlify-cli`), copie `.env.example` como `.env` e preencha localmente; execute `netlify dev`. Mantenha `.env` fora do controle de versão.

## Limites conhecidos
- Não houve teste real autenticado sem as credenciais; campos/opções devem ser conferidos contra o Explorer da sua conta caso haja erro de esquema.
- CSV é exportado localmente; aprovações não persistem. Módulos de Supabase e integração Facebook estão para a etapa seguinte.
- Os resultados, preços e comissões mudam; confirme antes de publicar.
- Se o endpoint reclamar de campo desconhecido, remova-o da query em `netlify/functions/offers.mjs` segundo o esquema exibido no Explorer.

## Segurança
- A assinatura SHA256 é feita na função de backend. Nunca exponha Secret ao navegador.
- Para uso público, proteja `/api/offers` com autenticação e rate limiting: este MVP é adequado somente para testes em acesso restrito.
- Não publique o URL do MVP abertamente enquanto não houver autenticação.
