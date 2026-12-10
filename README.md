# Bolão The Game Awards 2026

Uma cartela de palpites online. Cada pessoa entra com **nome + PIN de 4 números** e os palpites ficam salvos numa **Planilha Google**. O ranking e a cartela de todo mundo ficam visíveis. Os palpites travam às 21h30 (Brasília) do dia 10/12, e só quem tem a senha de administrador marca os vencedores.

- `index.html`: o site, que vai para o GitHub Pages
- `apps-script.gs`: o "servidor", que vai na Planilha Google

## 1. Criar a planilha e o Apps Script (5 min)

1. Crie uma planilha nova no Google Sheets (ex.: "Bolão TGA 2026").
2. Abra **Extensões > Apps Script**, apague o código que estiver lá e cole todo o conteúdo de `apps-script.gs`.
3. Na linha `const ADMIN_SENHA = 'troque-esta-senha';`, coloque a sua senha. É com ela que você marca os vencedores.
4. Salve (ícone de disquete).
5. Clique em **Implantar > Nova implantação**. Na engrenagem, escolha **App da Web**:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
6. Clique em **Implantar** e autorize. Se aparecer "o Google não verificou este app", clique em **Avançado > Acessar (não seguro)**: o app é seu.
7. Copie a **URL do App da Web**, que termina em `/exec`.

As abas `palpites` e `resultado` são criadas sozinhas no primeiro uso. Os PINs ficam salvos embaralhados (hash), não em texto.

## 2. Ligar o site à planilha

Abra `index.html` e troque:

```js
const API_URL = 'COLE_AQUI_A_URL_DO_APPS_SCRIPT';
```

pela URL que você copiou.

## 3. Publicar no GitHub Pages

**Jeito com o .bat (Windows):**

1. Crie o repositório vazio em **github.com/new**: nome `bolao-tga-2026`, **Public**, sem README, .gitignore ou licença.
2. Deixe o `enviar_github.bat` na mesma pasta do `index.html` e dê dois cliques. Ele pergunta a URL do Apps Script (pode deixar em branco e rodar de novo depois), faz o commit e envia. O `apps-script.gs` não vai para o GitHub.
3. No repositório, vá em **Settings > Pages > Branch: main / (root) > Save**.

**Jeito manual (upload pelo site):**


1. Crie um repositório público no GitHub (ex.: `bolao-tga-2026`).
2. Clique em **Add file > Upload files** e envie o `index.html`. Não envie o `apps-script.gs`, porque ele tem a sua senha.
3. Vá em **Settings > Pages**, escolha **Branch: main / (root)** e clique em **Save**.
4. Em 1 ou 2 minutos o site sai em `https://matheussrios92.github.io/bolao-tga-2026/`.

Mande esse link para o pessoal.

## Como usar

- **Jogadores:** entram com nome e PIN e tocam no palpite de cada categoria, que é salvo automaticamente. Para voltar em outro aparelho, basta usar o mesmo nome e PIN.
- **Ranking:** atualiza a cada 20 s. O botão **Ver** abre a cartela de qualquer pessoa.
- **Vencedores (só você):** abra o site com `#admin` no fim do link (ex.: `.../bolao-tga-2026/#admin`). Vá em **Marcar vencedores**, digite a senha e toque no vencedor de cada categoria. A pontuação de todo mundo atualiza.

## Se mudar o código do Apps Script depois

Vá em **Implantar > Gerenciar implantações > editar (lápis) > Versão: Nova versão > Implantar**. Assim a URL continua a mesma.
