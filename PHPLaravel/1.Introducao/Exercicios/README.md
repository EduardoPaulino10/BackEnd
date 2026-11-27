1. **Evolução Arquitetural:**

**Resposta:** A construção do MVC artesanal ajudou a entender a separação entre Model, View e Controller, facilitando a organização do código e a compreensão de como o Laravel trabalha com essa arquitetura.

2. **A Nova Arquitetura do Laravel 11:**

**Resposta:** O Laravel 11 simplificou sua estrutura, reduzindo arquivos de configuração. O principal ponto de configuração passou a ser o arquivo `bootstrap/app.php`.

3. **Padrão 12-Factor App:**

**Resposta:** Porque deixar senhas diretamente no código pode expor informações importantes, principalmente quando o projeto é enviado para o GitHub. O arquivo `.env` permite guardar essas informações separadamente.

4. **O Papel da `APP_KEY`:**

**Resposta:** Alterar a `APP_KEY` pode fazer com que dados que foram criptografados anteriormente não possam mais ser acessados, como sessões e informações protegidas dos usuários.

5. **Isolamento de Diretórios:**

**Resposta:** Porque a pasta `public/` contém os arquivos que podem ser acessados pelo navegador. Apontar o servidor para a raiz do projeto pode expor arquivos importantes, como configurações e senhas.

6. **Artisan CLI:**

**Resposta:** O `php arquivo.php` executa diretamente um arquivo PHP. Já o `php artisan` permite utilizar comandos próprios do Laravel para criar arquivos, executar tarefas e administrar a aplicação.

7. **O Arquivo `.env.example`:**

**Resposta:** Porque ele serve como modelo para configurar o ambiente do projeto. Mantê-lo atualizado facilita a instalação por outros desenvolvedores, mostrando quais variáveis precisam ser configuradas.

8. **Motor de Templates Blade:**

**Resposta:** A diretiva `{{ $variavel }}` escapa os dados automaticamente, ajudando a proteger contra ataques XSS. Já `{!! $variavel !!}` exibe o conteúdo sem escapar, podendo permitir a execução de códigos maliciosos.

9. **Responsabilidade do Controller:**

**Resposta:** Porque o Controller deve apenas receber as requisições e organizar as respostas. Consultas SQL e regras de negócio extensas devem ficar em outras partes do sistema, facilitando a manutenção e a organização do código.

10. **A Ferramenta Tinker:**

**Resposta:** O Tinker permite executar comandos PHP dentro do Laravel pelo terminal. Ele ajuda a testar funções, consultar dados e verificar o funcionamento de partes do sistema sem precisar criar arquivos temporários.