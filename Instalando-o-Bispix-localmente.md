1. Instale o [Git](http://git-scm.com/downloads): Sistema para controle de versão de código;

2. Instale o Apache, PHP e MySQL;
   - Sugerimos o [XAMPP](https://www.apachefriends.org/pt_br/download.html) pela sua facilidade de instalação;
   - Para usuários mais avançados, sugerimos o [Laravel Homestead](https://laravel.com/docs/5.3/homestead), que virtualiza um servidor pré-configurado a partir do VirtualBox e o Vagrant.

3. Instale o [Composer](https://getcomposer.org/download/), o gerenciador de dependências do PHP;

4. Obtenha o Bispix pelo GitHub;
   - **Forma 1** - clone o repositório via linha de comando através do [Git](http://git-scm.com/downloads):
      1. Execute pelo [[Git Bash]] o seguinte comando ``` git clone https://github.com/FreeUFG/bispix.git```;
      2. Uma pasta ```bispix``` será gerada contendo todo o conteúdo do repositório.
   - **Forma 2** - baixe a pasta compactada com todo o conteúdo do repositório através do link <https://github.com/FreeUFG/bispix/archive/master.zip>.

5. Instale os pacotes via Composer;
   - É necessário que haja conexão com a internet para a realização deste passo;   
   - No diretório do Bispix, execute no Git Bash: ```composer install```;
   - Normalmente, demora alguns minutos para esta etapa ser realizada... é normal.   

6. Rode o servidor Apache e inicie o MySQL;
   - No XAMPP, basta você abrir o painel de controle e clicar em ```Start``` para Apache e também para MySQL.

7. Acesse a página principal do Bispix.
   - No XAMPP, vá no seu navegador preferido e digite ``localhost/bispix/public``.
