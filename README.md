# Manual de Treinamento KUTT — Teknova

Landing page do manual de boas-vindas da plotter KUTT, com os vídeos do YouTube incorporados.

## Como publicar no GitHub Pages (grátis)

1. Crie uma conta em github.com (se ainda não tiver).
2. Clique em **New repository**, dê um nome (ex.: `manual-kutt`), deixe como **Public** e crie.
3. Na página do repositório, clique em **Add file → Upload files** e arraste **o `index.html` e a pasta `assets`** (todo o conteúdo deste .zip). Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Source*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e clique em **Save**.
5. Depois de 1–2 minutos o site estará em:
   `https://SEU-USUARIO.github.io/manual-kutt/`

Para usar um domínio próprio (ex.: `manual.teknova.com.br`), preencha *Custom domain* na mesma tela de Pages e crie um registro CNAME no seu provedor de domínio apontando para `SEU-USUARIO.github.io`.

## Como editar

Tudo que muda com frequência fica no bloco **CONFIGURAÇÃO** no final do `index.html`:

- `WHATSAPP` — coloque o número do suporte (só dígitos, com 55 + DDD). O botão verde aparece sozinho.
- `TREINO` e `OUTROS` — lista de vídeos do passo 5. Cada linha é `['ID_DO_VIDEO', 'Título']`.
  O ID é o código depois de `youtu.be/` (ex.: em `https://youtu.be/s1vjW-6KzuQ` o ID é `s1vjW-6KzuQ`).

Os vídeos dos passos 2 e 4 estão no HTML, no atributo `data-video="..."` de cada cartão.

Você pode editar direto no GitHub: abra o `index.html`, clique no lápis ✏️, altere e clique em *Commit changes*. O site atualiza em ~1 minuto.
