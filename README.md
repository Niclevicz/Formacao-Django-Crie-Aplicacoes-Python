# 🚀 Formação Django: Crie Aplicações em Python - Projeto Alura Space

Bem-vindo(a) ao meu repositório da formação "Django: Crie Aplicações em Python" da Alura! Este espaço documenta a construção das aplicações "Alura Space" (uma galeria de fotos espaciais) e "Tech Autenticação" (um sistema de login com OAuth 2.0), desenvolvidas ao longo dos cursos.
O foco aqui é a aplicação prática dos fundamentos do framework Django, cobrindo desde templates e persistência de dados com o Admin, até a criação de formulários, autenticação de usuários e integração com OAuth 2.0.

## 📂 Estrutura do Projeto

Este repositório está organizado nas seguintes pastas principais, cada uma correspondendo a um projeto ou módulo da formação:

1.  **`Alura_Space`**: Contém o código-fonte principal do projeto "Alura Space", onde aplicamos os conceitos dos cursos "Django: templates e boas práticas", "Django: persistência de dados e Admin" e "Django: autenticação de formulários e alerta".
2.  **`Django_autenticação_com_OAuth2.0`**: Contém o código-fonte do projeto "Tech Autenticação", focado no curso "Django: autenticação com OAuth2.0".

## 🛠️ Tecnologias Utilizadas

Neste projeto, as principais tecnologias e ferramentas utilizadas foram:

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

* **Python:** Linguagem principal para toda a lógica back-end.
* **Django:** Framework web utilizado para construir toda a estrutura das aplicações "Alura Space" e "Tech Autenticação", incluindo o Admin, gerenciamento de models, views e templates.
* **django-allauth:** Biblioteca utilizada para implementar o fluxo de autenticação social com OAuth 2.0, usando o GitHub como provedor.
* **HTML/CSS:** Utilizados para a estruturação e estilização das páginas (templates) das aplicações.
* **SQLite:** Banco de dados padrão utilizado pelo Django no ambiente de desenvolvimento.

## ☕ Como Usar/Executar o Projeto

Este repositório contém duas aplicações Django separadas. As instruções de configuração inicial são as mesmas, mas a execução é feita em suas respectivas pastas.

### 1. Configuração Inicial (Obrigatória)

Antes de executar qualquer aplicação, você precisa configurar o ambiente:

1.  **Clone o Repositório:**
    ```bash
    git clone https://github.com/Niclevicz/Formacao-Django-Crie-Aplicacoes-Python.git
    cd Formacao-Django-Crie-Aplicacoes-Python
    ```

2.  **Crie e Ative o Ambiente Virtual:**
    É uma boa prática criar um ambiente virtual (venv) para isolar as dependências do projeto.
    ```bash
    # Criar o ambiente
    python -m venv venv
    
    # Ativar no Windows
    .\venv\Scripts\activate
    
    # Ativar no macOS/Linux
    source venv/bin/activate
    ```

3.  **Instale as Dependências:**
    Cada projeto tem seu próprio `requirements.txt`. Você precisará instalar as dependências para o projeto que deseja executar.
    ```bash
    # Exemplo para o Alura_Space
    cd Alura_Space
    pip install -r requirements.txt
    cd ..
    
    # Exemplo para o Tech Autenticação
    cd Django_autenticação_com_OAuth2.0
    pip install -r requirements.txt
    cd ..
    ```

---
### 2. Executando a Aplicação 1 (Alura Space)

Esta é a aplicação principal da galeria de fotos.

1.  Navegue até a pasta do projeto (caso não esteja nela):
    ```bash
    cd Alura_Space
    ```

2.  **Aplique as Migrações do Banco de Dados:**
    Este comando cria o banco de dados `db.sqlite3` e aplica as tabelas dos models.
    ```bash
    python manage.py migrate
    ```

3.  **Crie um Superusuário:**
    Você precisará de um superusuário para acessar a área de administração (`/admin`).
    ```bash
    python manage.py createsuperuser
    ```
    (Siga as instruções para criar seu usuário e senha)

4.  **Execute o Servidor:**
    ```bash
    python manage.py runserver
    ```

5.  **Acesse a Aplicação:**
    * **Site Principal:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
    * **Admin (Login):** [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---
### 3. Executando a Aplicação 2 (Tech Autenticação - OAuth)

Esta é a aplicação focada na autenticação com o GitHub.

1.  Navegue até a pasta do projeto:
    ```bash
    cd Django_autenticação_com_OAuth2.0
    ```

2.  **Aplique as Migrações:**
    ```bash
    python manage.py migrate
    ```

3.  **Crie um Superusuário:**
    ```bash
    python manage.py createsuperuser
    ```

4.  **Configure o OAuth (Obrigatório):**
    Antes de executar, você precisa registrar a aplicação no GitHub para obter suas chaves `client_id` e `secret`.
    * Acesse: GitHub > Settings > Developer settings > OAuth Apps > Register a new application.
    * **Homepage URL:** `http://127.0.0.1:8000`
    * **Authorization callback URL:** `http://localhost:8000/accounts/github/login/callback`
    * Copie o `Client ID` e o `Client Secret` gerados e cole-os no arquivo `setup/settings.py` na seção `SOCIALACCOUNT_PROVIDERS`.

5.  **Execute o Servidor:**
    ```bash
    python manage.py runserver
    ```

6.  **Acesse a Aplicação:**
    * **Página de Login:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
    * **Área de Membros (Protegida):** [http://127.0.0.1:8000/members/](http://127.0.0.1:8000/members/)

## 📖 Conteúdo Detalhado

Abaixo, um detalhamento do conteúdo abordado em cada projeto principal da formação, com links para as respectivas pastas:

1.  **[Alura_Space](./Alura_Space/)**:
    * Estruturação de projetos Django (MVT), configuração de ambientes virtuais (`venv`), criação de views e gerenciamento de rotas (`urls.py`).
    * Utilização do sistema de templates, gerenciamento de arquivos estáticos (CSS, imagens) e `partials` (`_header`, `_footer`, etc).
    * Criação de `models`, uso do ORM do Django e execução de `migrations` para o banco de dados.
    * Personalização do Django Admin, upload de imagens (`media`) e implementação de funcionalidade de busca.
    * Criação de um sistema de autenticação (login, cadastro, logout) com `Django Forms`, validação de dados e uso do `messages framework` para feedback.

2.  **[Django_autenticação_com_OAuth2.0](./Django_autenticação_com_OAuth2.0/)**:
    * Implementação de um sistema de login social (login com GitHub) utilizando o protocolo OAuth 2.0.
    * Configuração da biblioteca `django-allauth` e registro de provedores sociais (GitHub).
    * Proteção de rotas para usuários autenticados (`@login_required`) e gerenciamento de sessões.

***Clique nos links acima para explorar os arquivos de cada projeto.***

## 🎓 Certificações

Os certificados de conclusão desta formação (em formato `.png`) podem ser encontrados dentro das respectivas pastas de curso neste repositório, documentando a conclusão e o aprendizado adquirido em cada etapa.

## 📝 Licença

O conteúdo deste repositório está licenciado sob a [Licença MIT](LICENSE).

Sinta-se à vontade para explorar o código para fins de aprendizado, mas lembre-se de dar o devido crédito se utilizá-lo como base para seus próprios projetos.
