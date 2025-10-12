# Projeto de Formulário de Contato em PHP

Este é um projeto simples de um site com um formulário de contato desenvolvido em PHP. Ele permite que os usuários enviem mensagens, que são armazenadas em um banco de dados MySQL e exibidas na mesma página.

## ✨ Funcionalidades

- **Formulário de Contato:** Campos para nome, e-mail, telefone e mensagem.
- **Armazenamento de Dados:** As informações do formulário são salvas em um banco de dados MySQL.
- **Listagem de Contatos:** Exibe uma lista com todos os contatos já registrados.
- **Criação Automática de Tabela:** O script PHP cria automaticamente a tabela `contatos` no banco de dados, se ela não existir.
- **Design Responsivo:** Utiliza Bootstrap 5 para uma interface limpa e adaptável a diferentes tamanhos de tela.

## 🛠️ Tecnologias Utilizadas

- **Backend:** PHP
- **Banco de Dados:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Framework CSS:** Bootstrap 5

## 🚀 Como Executar o Projeto

Siga os passos abaixo para configurar e executar o projeto em seu ambiente local.

### Pré-requisitos

- Um servidor web local com suporte a PHP e MySQL (XAMPP, WAMP, MAMP, etc.).
- Um editor de código (como o VS Code).

### Passos de Instalação

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/GuilhermeOliveira23/Projeto-php.git
    ```

2.  **Mova os arquivos:**
    - Mova a pasta do projeto para o diretório raiz do seu servidor web (por exemplo, `htdocs` no XAMPP).

3.  **Crie o Banco de Dados:**
    - Inicie o seu servidor Apache e MySQL.
    - Acesse o painel do seu banco de dados (ex: `http://localhost/phpmyadmin`).
    - Crie um novo banco de dados com o nome `SiteForm`.

4.  **Configure a Conexão:**
    - Abra o arquivo `sitePortfolio/config/database.php`.
    - Se necessário, altere as credenciais de acesso ao banco de dados para as suas configurações locais:
      ```php
      $host = "localhost";
      $username = "root"; // Seu usuário
      $password = ""; // Sua senha
      $database = "SiteForm";
      ```

5.  **Acesse o site:**
    - Abra seu navegador e acesse o link para o projeto (ex: `http://localhost/Projeto-php/sitePortfolio/`).
    - A tabela `contatos` será criada automaticamente na primeira vez que você acessar a página.

Agora você pode testar o formulário e ver os contatos sendo listados na página!

## 📂 Estrutura de Arquivos

```
Projeto-php/
├── sitePortfolio/
│   ├── index.php           # Página principal com o formulário e a lista de contatos.
│   ├── processa_form.php   # Script que processa e salva os dados do formulário.
│   ├── lista_contatos.php  # Script que busca e exibe os contatos do banco.
│   ├── config/
│   │   └── database.php    # Configuração da conexão com o banco de dados.
│   ├── css/
│   │   └── style.css       # Folha de estilos personalizada.
│   └── js/
│       └── script.js       # Arquivo JavaScript (atualmente vazio).
└── README.md               # Este arquivo.
```

## ✒️ Autor

- **Guilherme Oliveira** - [GuilhermeOliveira23](https://github.com/GuilhermeOliveira23)
