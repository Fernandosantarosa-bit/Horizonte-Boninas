# Horizonte Boninas

**Plataforma de transporte personalizado | Angola**

Projecto de plataforma digital para apoiar a gestão de viagens e deslocações personalizadas, com foco nas ligações entre **Luanda, Sumbe e Benguela**.

## Objectivo

Organizar a experiência de passageiros, motoristas e equipa de operação numa solução digital única.

## Áreas previstas no projecto

- Área do passageiro
- Área do motorista
- Administração e despacho
- Gestão de viagens interprovinciais
- Gestão de encomendas
- Avaliações e suporte

## Tecnologias

- React
- TypeScript
- Vite
- Supabase
- Lucide React

## Executar localmente

Requisitos: Node.js e npm.

```bash
git clone https://github.com/Fernandosantarosa-bit/Horizonte-Boninas.git
cd Horizonte-Boninas
npm install
```

Criar um ficheiro `.env` na raiz com as variáveis definidas em `.env.example`:

```env
VITE_SUPABASE_URL=https://SEU-PROJECTO.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=SUA_CHAVE_PUBLICAVEL
```

Iniciar o ambiente de desenvolvimento:

```bash
npm run dev
```

Gerar a versão de produção:

```bash
npm run build
```

## Segurança

- Não colocar palavras-passe, tokens privados ou chaves secretas no código.
- Utilizar apenas a chave publicável no frontend.
- Configurar as políticas de acesso e Row Level Security no Supabase antes de disponibilizar dados reais.

---

Projecto desenvolvido por **Fernando Santa Rosa**.
