# Chagi Flex

App web mobile (PWA) de flexibilidade para taekwondo: teste inicial, trilha de 12 semanas, timer guiado com voz e figura animada, programas extras, faixas/XP, medidas e backup por código.

- 100% estático: `index.html` + `manifest.webmanifest` + `sw.js` + `icons/`. Não precisa de build.
- Os dados ficam no aparelho (`localStorage`).
- Instalável na tela inicial (Android: "Instalar app"; iPhone: Compartilhar → "Adicionar à Tela de Início").
- Funciona offline depois da primeira visita.
- Mantém a tela acesa durante o treino e o botão voltar do celular fecha o treino e as telas abertas.

## Deploy na Vercel

**Pelo site:** vercel.com → Add New → Project → importe este repositório → Framework Preset: **Other** → sem comando de build, Output Directory vazio (raiz) → Deploy.

**Pela CLI:**

```bash
npm i -g vercel
vercel        # preview
vercel --prod # produção
```

## Rodar localmente

```bash
npx serve .
# ou: python3 -m http.server 8000
```

Ao mudar o app, aumente `VERSION` em `sw.js` para os celulares baixarem a versão nova.
