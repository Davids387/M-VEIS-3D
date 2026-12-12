# Visual 3D

Visualizador de móveis de marcenaria em 3D para celular: vistas, zoom, medidas, explodir, portas e gavetas.

Este repositório publica o app no **GitHub Pages** e serve de base para gerar o **.apk** de Android pelo PWABuilder.

---

## Passo a passo

### 1. Crie o repositório com o nome certo

1. Entre em [github.com/new](https://github.com/new).
2. Em **Repository name**, escreva exatamente `davids387.github.io`.
3. Deixe **Public** marcado. O GitHub Pages grátis só funciona em repositório público.
4. Clique em **Create repository**.

> **Por que esse nome?** Com ele o app fica no endereço raiz `https://davids387.github.io/`. Só no endereço raiz o Android aceita o arquivo de verificação do passo 6, que faz o app abrir em tela cheia, sem a barra do Chrome. Com outro nome o app também funciona, mas mostra uma barrinha com o endereço no topo.

### 2. Envie os arquivos

1. Na página do repositório novo, clique em **uploading an existing file**.
2. Arraste para a página **tudo** o que está dentro desta pasta: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, a pasta `icons` e o arquivo `.nojekyll`.
3. Clique em **Commit changes**.

> **O arquivo `.nojekyll` sumiu?** Ele começa com ponto, e alguns computadores escondem esse tipo de arquivo. Se ele não aparecer na lista do GitHub, crie à mão: **Add file → Create new file**, nome `.nojekyll`, conteúdo vazio, e **Commit changes**. Sem ele o GitHub ignora a pasta `.well-known` do passo 6.

### 3. Ligue o GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`. Clique em **Save**.
4. Espere de 1 a 2 minutos. O endereço `https://davids387.github.io/` aparece no topo dessa página.

### 4. Confira no celular

Abra `https://davids387.github.io/` no Chrome do celular. Devem aparecer a esfera, os projetos e o 3D. Se tudo abrir, o site está pronto para virar .apk.

### 5. Gere o .apk no PWABuilder

1. Entre em [pwabuilder.com](https://www.pwabuilder.com), cole `https://davids387.github.io/` e clique em **Start**.
2. Quando a análise terminar, clique em **Package For Stores** e escolha **Android**.
3. Confira os campos:
   - **Package ID:** `io.github.davids387.visual3d` (ou o que o site sugerir)
   - **App name:** `Visual 3D`
   - **Display mode:** `Standalone`
4. Clique em **Download Package**. Vem um `.zip` com:
   - o arquivo `.apk`, para instalar direto no celular;
   - o arquivo `.aab`, para a Play Store, se um dia quiser publicar;
   - o arquivo `signing.keystore` e um texto com a senha;
   - o arquivo `assetlinks.json`.

> ⚠️ **Guarde o `signing.keystore` e a senha num lugar seguro**, por exemplo no seu Google Drive. Sem eles não dá para lançar atualizações do mesmo app nem publicar na Play Store depois. **Não envie esses dois para o GitHub**, porque o repositório é público.

### 6. Deixe o app em tela cheia (assetlinks)

1. No repositório, clique em **Add file → Upload files**.
2. Antes de arrastar, escreva `.well-known/` no nome da pasta. Ou crie o arquivo à mão: **Add file → Create new file**, nome `.well-known/assetlinks.json`, e cole o conteúdo do `assetlinks.json` que veio do PWABuilder.
3. Clique em **Commit changes** e espere 1 minuto.

O arquivo precisa abrir em `https://davids387.github.io/.well-known/assetlinks.json`. Sem ele o app funciona, mas mostra a barra de endereço no topo.

### 7. Instale no Android

1. Passe o `.apk` para o celular, pelo Drive ou pelo WhatsApp.
2. Toque no arquivo. O Android pede para permitir instalação de **fontes desconhecidas**: permita só para esse app.
3. O **Visual 3D** aparece na tela com o ícone do cubo.

---

## Como atualizar o app

O .apk mostra o que está publicado no site. Para atualizar:

1. Troque o `index.html` no repositório: abra o arquivo, clique no lápis ou envie a versão nova por **Add file → Upload files**.
2. Clique em **Commit changes**.

Em 1 a 2 minutos o app instalado passa a abrir a versão nova sozinho, sem gerar outro .apk. Só gere um .apk novo se mudar o nome, o ícone ou o Package ID, e use sempre a mesma `signing.keystore`.

## Móveis que já abrem prontos

Envie para o repositório um destes arquivos e o app já abre com ele:

- `modelo.skp`, `modelo.glb` ou `modelo.json` para um móvel só;
- `projetos.json` para a lista do carrossel.

## Funciona sem internet?

Funciona depois da primeira vez. O `sw.js` guarda o app e as bibliotecas 3D no aparelho. Sem internet só não dá para carregar arquivos novos da nuvem.

---

## APK de verdade (app instalado, sem depender do site)

A pasta `android/` é um projeto Android com o app **dentro do APK**: o `index.html`, os ícones e a biblioteca 3D vão juntos, então ele abre sem internet desde a primeira vez. A internet só é usada para abrir arquivos **.skp** e carregar as fontes.

A automação `.github/workflows/apk.yml` gera o **Visual3D.apk** sozinha sempre que o `index.html`, os ícones ou a pasta `android/` mudam, e publica em **Releases**.

### Configurar uma vez

1. **Guarde a chave do app nos Secrets.** No repositório, vá em **Settings → Secrets and variables → Actions → New repository secret** e crie dois:
   - `ANDROID_KEYSTORE_BASE64`: cole todo o conteúdo do arquivo `ANDROID_KEYSTORE_BASE64.txt`.
   - `ANDROID_KEYSTORE_PASSWORD`: cole o conteúdo do arquivo `ANDROID_KEYSTORE_PASSWORD.txt`.

   Sem esses dois Secrets a automação ainda funciona, mas gera um APK de teste que não instala por cima da versão anterior.

2. **Rode a automação.** Vá em **Actions → Gerar APK → Run workflow**. Leva de 3 a 6 minutos.

### Baixar e instalar

Abra no celular: **https://github.com/Davids387/davids387.github.io/releases/latest**, baixe o **Visual3D.apk** e toque nele. O Android pede para permitir **fontes desconhecidas**: permita só para esse app.

Nas próximas versões, baixe o APK novo do mesmo link e instale por cima. Os dados do app continuam.

> ⚠️ A chave (`visual3d.keystore`) e a senha **nunca** vão para o repositório, que é público. Guarde uma cópia no seu Drive. Sem ela não dá para instalar atualizações por cima, só desinstalando e instalando de novo.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `manifest.webmanifest` | Nome, ícone e cores para instalar como aplicativo |
| `sw.js` | Guarda o app no aparelho para abrir sem internet |
| `icons/` | Ícone do cubo em 192 e 512 px, e a versão para o formato do ícone do Android |
| `.nojekyll` | Faz o GitHub Pages publicar a pasta `.well-known` |
| `android/` | Projeto Android com o app dentro do APK |
| `.github/workflows/apk.yml` | Gera o APK sozinho e publica em Releases |
| `.gitignore` | Impede que a chave do app suba para o GitHub |
