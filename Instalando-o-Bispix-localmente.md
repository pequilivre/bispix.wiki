1. Instale o [Git](http://git-scm.com/downloads);
   - [Vídeo tutorial](https://www.youtube.com/watch?v=WVLhm1AMeYE) sobre Git.

2. Instale o Apache, PHP e MySQL;
   - Sugerimos o [XAMPP](https://www.apachefriends.org/pt_br/download.html) pela sua facilidade de instalação;
   - Para usuários mais avançados, sugerimos o [Laravel Homestead](https://laravel.com/docs/5.3/homestead), que virtualiza um servidor pré-configurado a partir do VirtualBox e o Vagrant.

3. Instale o [Composer](https://getcomposer.org/download/), o gerenciador de dependências do PHP;

4. Obtenha o Bispix pelo GitHub;
   - clone o repositório via linha de comando através do Git Bash:
      1. Se você estiver usando o XAMPP, navegue até o diretório ``htdocs``;
         - Para usuários de Windows, o diretório normalmente é ``C:/xampp/htdocs``.
      1. Execute pelo [[Git Bash]] o seguinte comando ``` git clone https://github.com/FreeUFG/bispix.git```;
      2. Uma pasta ```bispix``` será gerada contendo todo o conteúdo do repositório.
 
5. Instale os pacotes via Composer;
   - É necessário que haja conexão com a internet para a realização deste passo;   
   - No diretório do Bispix, execute no Git Bash: ```composer install```;
   - Normalmente, demora alguns minutos para esta etapa ser realizada... é normal. 

6. Rode o servidor Apache e inicie o MySQL;
   - No XAMPP, basta você abrir o painel de controle e clicar em ```Start``` para Apache e também para MySQL.

7. Crie um esquema no banco MySQL;
   - No diretório do Bispix, há um arquivo ``.env`` com os valores-padrão para o banco de dados, que deve ser:
      - ``DB_DATABASE=bispix`` (nome do esquema no banco)
      - ``DB_USERNAME=root`` (nome do usuário do banco)
      - ``DB_PASSWORD=`` (senha do usuário do banco - neste caso, senha vazia)
   - Crie o esquema ``bispix`` e verifique o nome de usuário e senha de acesso ao banco;
   - Se preferir, adapte estes valores no arquivo ``.env`` e no seu banco de dados.

8. Instale as migrações e popule o banco;
   - No diretório do Bispix, execute no Git Bash: 
      - ```php artisan migrate``` e
      - ```php artisan db:seed```.

9. Acesse a página principal do Bispix.
   - No XAMPP, vá no seu navegador preferido e digite ``localhost/bispix/public``.

Pronto! Seu Bispix deve estar executando normalmente.
