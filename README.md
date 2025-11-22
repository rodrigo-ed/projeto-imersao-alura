# 📖 Base de Conhecimento de Tecnologias

Um simples e elegante catálogo de tecnologias de programação, desenvolvido com HTML, CSS e JavaScript puro. Este projeto serve como uma base de conhecimento interativa, permitindo aos usuários visualizar e pesquisar informações sobre diversas linguagens, frameworks e ferramentas de desenvolvimento.

 <!-- Substitua com um screenshot real do seu projeto -->

## ✨ Funcionalidades

- **Visualização em Cards**: As tecnologias são apresentadas em um layout de cartões limpo e organizado.
- **Busca Dinâmica**: Filtre as tecnologias em tempo real digitando no campo de busca. A pesquisa considera tanto o nome quanto a descrição.
- **Links Externos**: Cada card contém um link "Saiba mais" para a documentação oficial ou página principal da tecnologia.
- **Design Responsivo**: Interface adaptável para diferentes tamanhos de tela (assumindo que um CSS responsivo será adicionado).

## 🚀 Tecnologias Utilizadas

- **HTML5**: Para a estrutura semântica da página.
- **CSS3**: Para a estilização dos componentes (não fornecido, mas implícito).
- **JavaScript (ES6+)**: Para a lógica de busca, manipulação do DOM e consumo de dados.
- **JSON**: Como formato para armazenar os dados das tecnologias.

## ⚙️ Como Executar o Projeto Localmente

Por utilizar a API `fetch` para carregar o arquivo `data.json`, o projeto precisa ser servido por um servidor web local para funcionar corretamente (abrir o `index.html` diretamente no navegador pode causar erros de CORS).

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/seu-usuario/seu-repositorio.git
    cd seu-repositorio
    ```

2.  **Inicie um servidor local:**
    Se você tiver o **Node.js** instalado, pode usar o pacote `live-server`:
    ```bash
    # Instale o live-server globalmente (apenas uma vez)
    npm install -g live-server

    # Inicie o servidor no diretório do projeto
    live-server
    ```
    Alternativamente, se você tiver o **Python** instalado:
    ```bash
    # Para Python 3.x
    python -m http.server
    ```

3.  **Acesse no navegador:**
    Abra seu navegador e acesse `http://localhost:8080` (ou o endereço fornecido pelo servidor).

## 📂 Estrutura do Projeto

```
.
├── 📄 index.html       # Arquivo principal da aplicação
├── 🎨 style.css        # Folha de estilos (a ser criada/adicionada)
├── 🧠 script.js        # Lógica da aplicação (busca e renderização)
└── 📚 data.json        # Banco de dados com as tecnologias
```

## 🤝 Como Contribuir

Contribuições são sempre bem-vindas! Se você deseja adicionar uma nova tecnologia ou corrigir alguma informação:

1.  Faça um **Fork** deste repositório.
2.  Crie uma nova **Branch** (`git checkout -b feature/nova-tecnologia`).
3.  Adicione a nova tecnologia ao arquivo `data.json`, mantendo a estrutura existente.
4.  Faça o **Commit** de suas alterações (`git commit -m 'Adiciona a tecnologia X'`).
5.  Envie para a sua Branch (`git push origin feature/nova-tecnologia`).
6.  Abra um **Pull Request**.

---