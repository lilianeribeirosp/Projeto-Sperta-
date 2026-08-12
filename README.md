# Plataforma de Assessoria

App de mesa de trabalho para assessorias: cadastro de clientes, conteúdos entregues
e tarefas por cliente. Os dados ficam salvos no `localStorage` do navegador (não
sincronizam entre dispositivos ou pessoas — veja o topo de `src/App.jsx`).

## Rodando localmente

```bash
npm install
npm run dev
```

Abre em `http://localhost:5173`.

## Build de produção

```bash
npm run build
npm run preview
```

## Estrutura

- `src/App.jsx` — todo o app (componente principal + formulários)
- `src/main.jsx` — ponto de entrada React
- `src/index.css` — diretivas do Tailwind

## Próximos passos possíveis

- Trocar o adaptador de `localStorage` por um banco real (Firebase, Supabase) para
  os dados sincronizarem entre pessoas/dispositivos.
- Deploy rápido: [Vercel](https://vercel.com) ou [Netlify](https://netlify.com),
  basta conectar o repositório do GitHub.
