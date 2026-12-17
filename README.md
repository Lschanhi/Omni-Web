# Omni-Web — Frontend do OmniMarket

Interface web do marketplace **OmniMarket**, projeto de TCC do curso Técnico em Desenvolvimento de Sistemas.

## Recursos

- Cadastro, login e recuperação de senha.
- Catálogo, busca, páginas de produtos e lojas.
- Carrinho, pagamento, páginas de sucesso e perfil de usuário.
- Integração com a API por serviços HTTP.

## Tecnologias

React 19 · TypeScript · Vite 8 · Tailwind CSS 3 · TanStack Router · Zustand · ESLint.

## Estrutura

- `src/Components/`: componentes de interface.
- `src/Services/`: integração com a API.
- `src/pages/` e `src/routes/`: telas e navegação.
- `src/store/` e `src/context/`: estado da aplicação.
- `src/types/`: tipos TypeScript.

## Executar localmente

Instale uma versão de Node.js compatível com Vite 8.

```bash
git clone https://github.com/Lschanhi/Omni-Web.git
cd Omni-Web
npm ci
npm run dev
```

Configure `VITE_API_BASE_URL` para apontar a uma API de desenvolvimento autorizada antes de testar funcionalidades de cadastro, pedido ou pagamento. Nunca coloque chaves privadas em variáveis Vite: elas são disponibilizadas no frontend.

Outros comandos: `npm run build` e `npm run lint`.

## Repositórios relacionados

- [OmniMarket — solução integrada](https://github.com/Lschanhi/Omnimarket)
- [Omni-Api — backend independente](https://github.com/Lschanhi/Omni-Api)

O fluxo de deploy para Azure está configurado no GitHub Actions; alterações na branch `main` podem iniciar a publicação.
