# ContraOTempo · Agenda de Shows

Site da agenda da banda ContraOTempo. Qualquer pessoa com o link pode ver, adicionar, editar e apagar eventos, sem senha.

Para isso funcionar, o site usa um banco de dados gratuito do Google (Firebase). Você configura uma vez, seguindo os passos abaixo.

## 1. Colocar no ar (GitHub Pages)

1. Crie uma conta em github.com (se ainda não tiver).
2. Clique em **New repository**, dê um nome (ex.: `contraotempo`) e deixe como **Public**.
3. Clique em **uploading an existing file** e envie os 4 arquivos: `index.html`, `config.js`, `eventos.json` e `README.md`.
4. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
5. Espere 1 a 2 minutos. O endereço aparece na mesma tela: `https://SEU-USUARIO.github.io/contraotempo`

## 2. Criar o banco de dados (Firebase, gratuito)

1. Entre em console.firebase.google.com com uma conta Google e clique em **Criar um projeto**. Dê um nome (ex.: `contraotempo`). Pode desligar o Google Analytics.
2. No menu da esquerda, vá em **Criação → Firestore Database** e clique em **Criar banco de dados**. Escolha um local (por exemplo `southamerica-east1`, São Paulo) e **modo de produção**.
3. Abra a aba **Regras**, apague o que estiver lá, cole o texto abaixo e clique em **Publicar**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /eventos/{evento} {
      allow read, write: if true;
    }
  }
}
```

4. Clique na engrenagem ⚙️ → **Configurações do projeto**. Em **Seus aplicativos**, clique no ícone da web `</>`, dê um apelido e registre o app. Vai aparecer um bloco `firebaseConfig`: copie os valores de `apiKey` e `projectId`.

## 3. Ligar o site ao banco

1. No repositório do GitHub, clique em `config.js` e depois no lápis (**Edit**).
2. Cole o `projectId` e o `apiKey` entre as aspas e clique em **Commit changes**.
3. Espere 1 a 2 minutos e abra o site. No fim da página, o formulário **Novo evento** já funciona.

Os eventos novos aparecem na hora para todo mundo que abrir ou recarregar o site. Para mudar ou apagar, abra o dia e use **Editar** ou **Excluir**.

## Cuidados

- Sem senha, qualquer pessoa que tiver o link consegue adicionar, mudar ou apagar eventos. Combine de não divulgar o link do site fora da banda e dos fãs.
- O `apiKey` aparece para quem olhar o código do site. Isso é normal no Firebase: quem protege o banco são as regras do passo 2.3.
- Se alguém bagunçar a agenda, dá para corrigir pelo próprio site, ou em **Firestore Database** no painel do Firebase, onde você vê e apaga os eventos.
- O plano gratuito do Firebase é mais que suficiente para uma agenda de banda.

## Observações

- Se o `config.js` estiver vazio, o site funciona só para leitura e mostra os eventos do `eventos.json` (os eventos de exemplo). Depois de ligar o banco, o `eventos.json` não é mais usado.
- Se você abrir o `index.html` dando dois cliques no computador, o navegador pode bloquear a leitura. Use o endereço do GitHub Pages.
