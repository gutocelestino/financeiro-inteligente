# Financeiro Inteligente

Aplicativo web de organização financeira pessoal e empresarial.

## Stack
- HTML, CSS e JavaScript
- Supabase Auth para login e cadastro
- Supabase Postgres com Row Level Security (RLS) para persistência
- GitHub Pages para hospedagem estática (deploy automático pela branch `main`)

## Publicação
Este é um site estático: o arquivo `index.html` fica na raiz. Ao importar o repositório no Vercel, selecione o preset **Other** e deixe Build Command e Output Directory vazios (ou use a configuração padrão de site estático).

## Segurança
O frontend usa somente a chave publishable do Supabase. Não adicionar chaves secret ou service_role ao repositório. As tabelas expostas usam RLS e políticas por `auth.uid() = user_id`.

## Observações
- Mercado Pago e Carteira – Barbearia ainda não estão conectados.
- O protótipo local anterior não é importado automaticamente; o app começa vazio por conta de usuário para evitar misturar dados demonstrativos com registros reais.
