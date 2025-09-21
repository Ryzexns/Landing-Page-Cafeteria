# Landing Page — Expresso Coffee

Projeto simples: uma landing page responsiva para a cafeteria "Expresso Coffee".

## O que tem aqui

- `index.html` — página principal (HTML sem frameworks).
- `style.css` — estilos mobile-first e responsivos.
- `images/` — imagens usadas na página (atenção a nomes com espaços).

## Funcionalidades

- Layout mobile-first e responsivo (grid/flex).
- Menu mobile com botão de hambúrguer (acessível com aria-*).
- Hero, seção de destaques, localização e formulário de inscrição.
- Acessibilidade básica: roles, aria-labels, sr-only.
- Imagens com `loading="lazy"` quando aplicável.
- Pequeno script para toggle de menu e smooth scroll.

## Como testar localmente

Opção 1 — Abrir diretamente
- Na maioria dos sistemas, dê duplo clique em `index.html` para abrir no navegador.

Opção 2 — Servidor local (recomendado para evitar problemas com caminhos/feature de fetch)
- Com Python 3 instalado (PowerShell):

```powershell
python -m http.server 8000
# Em seguida abra http://localhost:8000 no navegador
```

- Ou use a extensão "Live Server" do VS Code para live reload.

## Boas práticas e próximos passos sugeridos

- Otimizar imagens: gerar versões WebP/JPEG otimizadas e usar `srcset`/`sizes` para diferentes resoluções.
- Extrair e inline o CSS crítico para melhorar o First Contentful Paint (FCP).
- Minificar o `style.css` para produção.
- Adicionar validação real do formulário (backend ou integração com serviço de e-mail).
- Usar nomes de arquivo sem espaços (ex.: `cafe-2.jpg`) para evitar problemas com URLs.

## Notas de desenvolvimento

- Breakpoints: 700px e 1000px no `style.css`.
- Tema de cores definido em `:root` no arquivo CSS.

Se quiser, eu já posso:
- Gerar versões otimizadas das imagens (webp) e atualizar `index.html` com `srcset`.
- Gerar uma versão minificada do CSS ou extrair o critical CSS.
- Ajudar a publicar no GitHub Pages ou em um host estático.

---

Criado automaticamente. Se desejar ajustes no conteúdo do README, diga o que quer incluir.
