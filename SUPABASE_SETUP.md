# Configurar banco de dados do Roteiro São Paulo

O site continua hospedado no GitHub Pages. O armazenamento entre dispositivos é feito pelo Supabase (PostgreSQL), usando Supabase Auth e políticas RLS.

## 1. Criar projeto

1. Acesse https://supabase.com/dashboard e crie um projeto.
2. Aguarde a criação do banco de dados.
3. No projeto, abra **SQL Editor**.
4. Abra o arquivo [supabase/schema.sql](./supabase/schema.sql), copie todo o conteúdo e execute no SQL Editor.

A tabela criada é `public.trip_plans`. O roteiro de cada conta fica em uma linha JSONB, identificada pelo usuário autenticado. A política RLS permite que cada usuário consulte e altere apenas a própria linha.

## 2. Configurar autenticação

1. Abra **Authentication → Providers → Email** e mantenha Email habilitado.
2. Em **Authentication → URL Configuration**, informe como Site URL:
   `https://rogersgti87.github.io/roteiro-sao-paulo/`
3. Adicione também essa URL à lista de Redirect URLs:
   `https://rogersgti87.github.io/roteiro-sao-paulo/`

A confirmação de e-mail pode estar habilitada. Nesse caso, depois de criar a conta, confirme a mensagem recebida e entre novamente no site.

## 3. Inserir URL e chave pública

1. No Supabase, abra **Project Settings → API** (ou **Integrations → API Keys**, conforme a versão do painel).
2. Copie a **Project URL**.
3. Copie a chave **publishable** (ou a chave pública legada **anon**).
4. Edite o arquivo `config.js` deste repositório e preencha:

```js
window.ROTEIRO_CONFIG = {
  SUPABASE_URL: "https://SEU-PROJETO.supabase.co",
  SUPABASE_ANON_KEY: "SUA_CHAVE_PUBLICA"
};
```

5. Salve/commit a alteração. O GitHub Pages publicará o site atualizado automaticamente.
6. Abra o site, clique em **Banco de dados**, crie sua conta e entre.

**Nunca use a chave `service_role` ou uma chave `secret` no site.** A chave publishable/anon é apropriada para o navegador somente porque a tabela está protegida por RLS. Não remova as políticas do SQL.

## 4. Como usar

- Entre com a mesma conta nos dispositivos em que quer acessar o roteiro.
- As alterações são sincronizadas automaticamente no PostgreSQL.
- **Criar lugar manualmente** permite cadastrar nome, endereço, horário, descrição, custo, fotos e links de vídeo.
- **Pesquisar lugar** consulta o OpenStreetMap quando você envia a busca (não é autocomplete). Ao escolher um resultado, o sistema tenta enriquecer a ficha com um resumo/foto da Wikipédia e oferece uma busca de vídeos no YouTube.
- O salvamento local continua como cópia de conveniência; quando a conta está conectada, o banco na nuvem é a fonte compartilhada.

## Busca externa

A pesquisa de locais usa Nominatim/OpenStreetMap em consultas deliberadas, com cache local e atribuição visível. O serviço público tem limite rigoroso de uso; não faça consultas automáticas em massa. Para tráfego alto, substitua por um provedor de geocodificação contratado ou uma instância própria.
