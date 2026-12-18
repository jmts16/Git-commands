TUTORIAL DE GIT E GITHUB

git config: Este é o primeiro comando a ser executado após instalar o Git. Ele possibilita configurar seu nome e endereço de email que ficará vinculado às alterações.
   $ git config --global user.name "Nome do utilizador"
   $ git config --global user.email "seu@email.com"

   $ git config --list                                    // Mostra todas as definições
   $ git config user.name                                 // Mostra apenas o nome de utilizador
   $ git config user.email                                // Mostra apenas o email do utilizador

   $ git config --global init.defaultBranch main          // Define o nome padrão de novos repositórios

========================================================================================================================================================================================
git init: Inicia ou cria um repositório.

   $ dir                                                    // Mostra o diretório atual
   $ mkdir nome_da_pasta                                    // Cria uma pasta nova no diretório atual 
   $ cd nome_da_pasta                                       // Navega para a pasta
   $ git init                                               // Transforma a pasta num repositório, contendo um diretório .git (evitar mexer nestes ficheiros)

git status: Permite visualizar o estado do repositório.
   $ git status

Ficheiros num repositório podem estar nos seguintes estados:

   Untracked  →  Tracked
       ↓           ↓
   [Ignored]   Unmodified → Modified → Staged
                    ↑                    ↓
                    ←←←←←←←←←←←←←←←←←←←←←
                         (after commit)

========================================================================================================================================================================================
git add: Prepara o conteúdo para o próximo commit.
   $ git add nome_do_arquivo
   $ git add .

git commit: Salva o conteúdo atual junto com uma mensagem de registo do utilizador que descreve as alterações.
   $ git commit -m "Mensagem descritiva do commit"


Fluxo de trabalho em Git:
      1. Criar/Editar ficheiros
             ↓
      2. git add <ficheiros>      (estádio muda)
             ↓
      3. git commit -m "mensagem" (guarda snapshot)
             ↓
      4. Repetir

- Introduzir git init reinicializa o processo

========================================================================================================================================================================================
git commit tem várias funcionalidades:

# Commit com mensagem em linha
   $ git commit -m "A sua mensagem"

# Commit com mensagem de várias linhas (abre editor de texto)
   $ git commit

# Adicionar todos os ficheiros tracked e commit
   $ git commit -a -m "Messagem"
      # ou
   $ git commit -am "Messagem"

# Alterar o último commit
   $ git commit --amend

Portanto o git commit:
   1- Pega em tudo do staging area
   2- Cria um novo objeto comit, com:
        - Um hash SHA único
        - A informação do autor
        - Um timestamp
        - A mensagem de commit
        - Um indicador ao commit pai
   3- Atualiza o indicador do branch para o novo commit

========================================================================================================================================================================================
git diff permite ver o que foi alterado no diretório de trabalho (alterações não preparadas):

   $ git diff

# Ver o que está preparado para commit:
   $ git diff --staged
      # ou
   $ git diff --cached

# Comparar dois commits (através de identificadores):
   $ git diff abc123 def456

Exemplo de output diff:

      diff --git a/utils.js b/utils.js
      index 1234567..abcdefg 100644
      --- a/utils.js
      +++ b/utils.js
      @@ -1 +1,5 @@
      function greet() { return 'Hello!'; }
      +
      +function farewell() {
      +  return 'Goodbye!';
      +}

- As linhas que começam com - foram removidas
- As linhas que começam com + foram adicionadas

========================================================================================================================================================================================
O fluxo de trabalho em Git funciona da seguinte forma:

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Working        │     │    Staging      │     │   Repository    │
│  Directory      │ ──→ │    Area         │ ──→ │   (.git)        │
│                 │     │    (Index)      │     │                 │
│  (Your files)   │     │  (Next commit)  │     │  (All commits)  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
   git add ──────────────────→  │                       │
        │                git commit ──────────────────→ │
        │                       │                       │
   ←──────────────────── git checkout ←─────────────────│

Working Directory:	Ficheiros que se vê e edita
Staging Area:	Mudanças em espera para o próximo commit
Repository:  Armazenamento permanente de todos os commits

========================================================================================================================================================================================
git add tem várias funcionalidades:

# Adicionar um ficheiro específico
   $ git add nomeficheiro.js

# Adicionar vários ficheiros específicos
   $ git add ficheiro1.js ficheiro2.js ficheiro3.js

# Adicionar todos os ficheiros num diretório
   $ git add src/

# Adicionar todas as mudanças no diretório presente
   $ git add .

# Adicionar TODAS as mudanças em todo o lado
   $ git add -A

# Escolher o que adicionar de forma interativa
   $ git add -p

Portanto o git add:
   1- Tira um snapshot do conteúdo corrente do ficheiro 
   2- Armazena este na staging area
   3- Prepares o ficheiro para o próximo commit

========================================================================================================================================================================================
VISUALIZAR HISTÓRICO

git log permite visualizar o histórico de commits:

# Histórico completo
   $ git log

# Uma linha por commit
   $ git log --oneline

# Com um gráfico que mostra as branches
   $ git log --oneline --graph

# Últimos 5 commits
   $ git log -5

# Commits de um autor específico
   $ git log --author="O Teu Nome"

# Commits que afetam um ficheiro específico
   $ git log -- nomeficheiro.js

##################################################

git show permite ver um commit específico:

# Mostrar o commit mais recente
   $ git show

# Mostrar um commit específico
   $ git show abc1234

# Mostrar apenas os ficheiros alterados
   $ git show --stat abc1234

========================================================================================================================================================================================
REMOVER E MOVER FICHEIROS

# Remover do Git e do sistema (!)
   $ git rm nomeficheiro.js

# Remover apenas do Git (manter o ficheiro no sistema)
   $ git rm --cached nomeficheiro.js

# Após a remoção, submeter a alteração
   $ git commit -m "Remover nomeficheiro.js"


# Renomear um ficheiro
   $ git mv oldname.js newname.js

      # Isto é equivalente a:
      # mv oldname.js newname.js
      # git rm oldname.js
      # git add newname.js

# Submeter a renomeação
   $ git commit -m "Renomear oldname.js para newname.js"
   
################################################################
BOAS PRÁTICAS

Fazer commits com frequência:
   * Commits pequenos e focados são mais fáceis de compreender
   * É mais fácil encontrar e corrigir erros (*bugs*)
   * É mais fácil rever e reverter alterações

Escreva boas mensagens de commit:
   * Utilize o presente: "Adicionar funcionalidade", em vez de "Adicionada funcionalidade"
   * Seja específico: "Corrigir erro na validação de início de sessão", em vez do genérico "Corrigir erro"
   * Mantenha a primeira linha com menos de 50 caracteres

Fazer stage (add) de forma seletiva:
   * Agrupe apenas alterações relacionadas
   * Utilize `git add -p` para um controlo mais detalhado
   * Reveja as alterações preparadas antes de efetuar o *commit*


========================================================================================================================================================================================
ENTENDER A STAGING AREA

Working Directory          Staging Area           Repository
┌─────────────────┐       ┌─────────────────┐    ┌─────────────────┐
│                 │       │                 │    │                 │
│   file1.js ─────────────→  file1.js ────────→  │    Commit 1     │
│   file2.js      │       │                 │    │    Commit 2     │
│   file3.js ─────────────→  file3.js       │    │    Commit 3     │
│                 │       │                 │    │                 │
└─────────────────┘       └─────────────────┘    └─────────────────┘
                               ↑
                    "Shopping cart" for
                    your next commit


>PORQUÊ UMA STAGING AREA

A área de preparação oferece um controlo detalhado:

Submissões seletivas ->	Escolhe exatamente que alterações submeter
Revisão de alterações ->	Vê o que está prestes a ser submetido
Submissões lógicas -> 	Agrupa alterações relacionadas
Divisão de trabalho ->	Separa alterações não relacionadas em submissões diferentes


>ADICIONAR FICHEIROS
   
   # Adicionar um ficheiro específico
   $ git add filename.js
   
   # Adicionar vários ficheiros
   $ git add file1.js file2.js
   
   # Adicionar todos os ficheiros num diretório
   $ git add src/
   
   # Adicionar todas as alterações (novos, modificados, eliminados)
   $ git add .
   $ git add -A
   
   # Adicionar apenas ficheiros modificados e eliminados (não os novos)
   $ git add -u

>VERIFICAR O QUE ESTÁ NA "STAGING AREA"

   # Ver o estado
   $ git status
   
   # Ver as alterações preparadas (staged)
   $ git diff --staged
   $ git diff --cached  # O mesmo

>REMOVER FICHEIROS DA "STAGING AREA"
   
   # Remover um ficheiro específico da "staging area" (mantendo as alterações)
   $ git restore --staged filename.js
   
   # Sintaxe mais antiga (ainda funciona)
   $ git reset HEAD filename.js
   
   # Remover todos os ficheiros da "staging area"
   $ git restore --staged .
   $ git reset HEAD


>STAGING PARCIAL COM `git add -p`

A opção `-p` (ou `--patch`) permite escolher, de forma interativa, que partes de um ficheiro pretende preparar:

   $ git add -p filename.js

O Git apresenta cada alteração (designada por "hunk" ou bloco) e pergunta o que pretende fazer:

   @@ -1,5 +1,7 @@
   function login() {
   +  // Validação adicionada
   validateInput();
   +  logAttempt(); 
   return authenticate(); 
   }
   Preparar este bloco [y,n,q,a,d,s,e,?]?

Opções:

   y -> (Yes)       Preparar este bloco
   n -> (No)        Não preparar este bloco
   q -> (Quit)      Sair (e não preparar os restantes)
   a -> (All)       Preparar este bloco e todos os restantes
   d -> (Drop)      Não preparar este bloco nem os restantes
   s -> (Separate)  Dividir em blocos mais pequenos
   e -> (Edit)      Editar o bloco manualmente

>FICHEIRO DE ÍNDICE

A área de preparação (*staging area*) é armazenada em `.git/index`. 

Este ficheiro binário regista:
   * Que ficheiros estão na staging area;
   * O seu conteúdo (sob a forma de referências a *blobs*);
   * As permissões dos ficheiros e timestamps;

Pode inspecioná-lo com:

   $ git ls-files --stage


>PREPARAR REMOÇÃO DE FICHEIROS

Quando elimina um ficheiro, precisa de preparar essa remoção:

   # Eliminar e preparar num único comando
   $ git rm filename.js

   # Ou manualmente
   $ rm filename.js
   $ git add filename.js  # Prepara a remoção


>PREPARAR MUDANÇA DE NOME DE FICHEIROS

O Git deteta mudanças de nome através da semelhança de conteúdo:

   # Mudar o nome e preparar num único comando
   $ git mv oldname.js newname.js

   # Ou manualmente
   $ mv oldname.js newname.js
   $ git add oldname.js newname.js

O Git detetará a mudança de nome:

   $ git status
   # renamed:    oldname.js -> newname.js

========================================================================================================================================================================================
>BOAS PRÁTICAS:

   * Rever antes de fazer commit:
      $ git diff --staged  # Ver todas as mudanças
      $ git status         # Ver em quais ficheiros
     
   * Fazer commits atómicos (cada um com uma mudança lógica):
      # Exemplo:
      $ git add auth.js
      $ git commit -m "Add authentication logic"
      
      $ git add auth.test.js
      $ git commit -m "Add auth tests"

   * Não preparar código de debugging:
      Usar `git add -p` para não adicionar console.log statements
   
   * Utilizar o staging como um passo de revisão:
      $ git status                    # O que alterou?
      $ git diff                      # Revever mudanças
      $ git add specific-file         # Adicionar com intenção
      $ git diff --staged             # Verificar o que está staged
      $ git commit -m "Mensagem clara"

   * Se adicionou algo que não devia:

      $ git add wrong-file.js
      # Remover do staging:
      $ git restore --staged wrong-file.js

>BOAS PRÁTICAS PARA MENSAGENS DE COMMIT

1. USAR O MODO IMPERATIVO
Escreva como se estivesse a dar uma ordem:

✅ Bom:
   "Adicionar autenticação de utilizador"
   ​​"Corrigir fuga de memória no *parser*"
   "Atualizar dependências para as versões mais recentes"

❌ Mau:
   "Adicionada autenticação de utilizador"
   ​"Corrige fuga de memória"
   "Dependências atualizadas"

Pense: "Este *commit* vai... [a sua mensagem]"

2. SEJA ESPECÍFICO

✅ Bom:
   "Corrigir *null pointer exception* em UserService.getUser()"
   "Adicionar validação de e-mail ao formulário de registo"

❌ Mau:
   "Corrigir erro"
   "Atualizar código"
   "Alterações"

3. EXPLICAR O "PORQUÊ" E NÃO APENAS O "QUÊ"
   
   Adicionar limitação de taxa (*rate limiting*) aos *endpoints* da API
   
   Os utilizadores estavam a encontrar erros 503 durante picos de tráfego.
   A limitação de taxa evita a sobrecarga do servidor ao limitar
   os pedidos a 100/minuto por endereço IP.

4. FAZER REFERÊNCIA A PROBLEMAS

   Corrigir ciclo de redirecionamento no *login*
   
   Os utilizadores ficavam presos num ciclo de redirecionamento quando a sessão expirava.
   Agora, os *cookies* são devidamente limpos antes do redirecionamento.
   
   Corrige #234
   Fecha #235

========================================================================================================================================================================================   
>VER COMMITS

   # Full log
   $ git log
   
   # Ver uma linha por commit
   $ git log --oneline
   
   # Mostrar diffs
   $ git log -p
   
   # Mostrar os últimos 3 commits
   $ git log -3
   
   # Mostrar stats (files changed)
   $ git log --stat
   
   # Formato 'bonito'
   $ git log --pretty=format:"%h %an %ar - %s"
   
   # Histórico do branch em formato gráfico
   $ git log --oneline --graph --all  


>COMMITS VAZIOS

Por vezes, é necessário um commit sem alterações em ficheiros:

   $ git commit --allow-empty -m "Acionar compilação de CI"

Casos de utilização:

   * Acionar pipelines de CI/CD
   * Marcar marcos (milestones)
   * Commits que contêm apenas documentação


>ASSINAR COMMITS

Por motivos de segurança, pode assinar commits com GPG:
   
   # Configurar a chave GPG
   $ git config --global user.signingkey ID_DA_SUA_CHAVE
   
   # Assinar um commit
   $ git commit -S -m "Commit assinado"
   
   # Assinar sempre os commits
   $ git config --global commit.gpgsign true

>MODELOS DE COMMITS

É possível criar um modelo para obter mensagens consistentes:

   # Criar o ficheiro de modelo
   $ cat > ~/.gitmessage << 'EOF'

   # Título: Resumo, no imperativo, 50 caracteres ou menos

   # Corpo: Explique o *quê* e o *porquê* (não o *como*). Limite a 72 caracteres por linha.

   # Referências a *issues*:
   # Resolve #
   $ EOF

   # Configurar o Git para utilizar o modelo
   $ git config --global commit.template ~/.gitmessage

========================================================================================================================================================================================
VIZUALISAR O HISTÓRICO DE COMMITS   

O Git mantém um registo completo de todas as alterações feitas no seu projeto. 
Aprender a navegar e a explorar este histórico é essencial para compreender a base de código e localizar problemas.

   # Comando principal para visualizar o histórico de commits:
   $ git log

   # Visualizar em formato de uma linha:
   $ git log --oneline

   # Em formato de gráfico:
   $ git log --oneline --graph

   # Incluir todos os branches:
   $ git log --oneline --graph --all

   # Formato customizado:
   $ git log --pretty=format:"%h %an %ar - %s"

      Legenda:
         %H	   Full commit hash
         %h	   Abbreviated hash
         %an	Author name
         %ae	Author email
         %ar	Author date, relative
         %ad	Author date
         %s	   Subject (first line)
         %b	   Body

##############################################
LIMITAR O OUTPUT DO LOG

   Por Número:
      $ git log -5              # Últimos 5 commits
      $ git log -n 10           # Últimos 10 commits

   Por Data:
      $ git log --since="2025-01-01"
      $ git log --after="2 weeks ago"
      $ git log --until="2025-01-15"
      $ git log --before="yesterday"

   Por Autor:
      $ git log --author="Jane"
      $ git log --author="jane@example.com"

   Por Conteúdo da Mensagem:
      $ git log --grep="bug"
      $ git log --grep="fix" --grep="auth" --all-match  # Ambos os termos

   Por Alterações em Ficheiros:
      $ git log -- path/to/file.js
      $ git log -- src/

   Por Alterações no Conteúdo:
      # Encontrar commits que alteraram uma cadeia de caracteres específica
      $ git log -S "functionName"

      # Encontrar commits que correspondem a uma expressão regular (regex)
      $ git log -G "function.*validate"

#####################################################################################     
VER OS DETALHES DE UM COMMIT ESPECÍFICO

   # Mostrar o commit mais recente
   $ git show

   # Mostrar um commit específico
   $ git show a1b2c3d

   # Mostrar apenas a mensagem
   $ git show -s a1b2c3d

   # Mostrar apenas as estatísticas
   $ git show --stat a1b2c3d

   # Mostrar um ficheiro específico de um *commit*
   $ git show a1b2c3d:caminho/para/o/ficheiro.js

   # Comparar dois *commits*
   $ git diff a1b2c3d b2c3d4e

   # Comparar um *commit* com o estado atual
   $ git diff a1b2c3d

   # Mostrar apenas os nomes dos ficheiros
   $ git diff --name-only a1b2c3d b2c3d4e

   # Mostrar estatísticas
   $ git diff --stat a1b2c3d b2c3d4e

#####################################################################################    
BLAME: ENCONTRAR QUEM MUDOU O QUÊ

O comando `git blame` mostra quem modificou, pela última vez, cada linha:
   $ git blame path/to/file.js

Resultado:

   a1b2c3d4 (Jane Doe  2025-01-15 10:30:00 -0500  1) function login(user) {
   9876543a (John Smith 2025-01-14 15:45:00 -0500  2)   validateInput(user);
   a1b2c3d4 (Jane Doe  2025-01-15 10:30:00 -0500  3)   return authenticate(user);
   9876543a (John Smith 2025-01-14 15:45:00 -0500  4) }

Opções do `git blame`
   
   # Intervalo de linhas específico
   $ git blame -L 10,20 file.js
   
   # Mostrar o e-mail em vez do nome
   $ git blame -e file.js
   
   # Ignorar alterações em espaços em branco
   $ git blame -w file.js


========================================================================================================================================================================================
ANULAR ALTERAÇÕES

Toda a gente comete erros. 
O Git disponibiliza várias formas de anular alterações, desde correções simples até reversões completas. 

O Kit de Ferramentas de Anulação:

   * Remover um ficheiro da *staging area*	         git restore --staged
   * Descartar alterações no diretório de trabalho	   git restore
   * Modificar o último *commit*	                     git commit --amend
   * Anular *commits* (mantendo as alterações)	      git reset --soft
   * Anular *commits* (perdendo as alterações)	      git reset --hard
   * Anular um *commit* já enviado (*pushed*)	      git revert

#####################################################################################   
DESCARTAR ALTERAÇÕES NO DIRETÓRIO DE TRABALHO

Quando pretender descartar alterações que ainda não foram preparadas (staged):
   
   # Descartar alterações num ficheiro específico
   $ git restore filename.js
   
   # Descartar todas as alterações no diretório de trabalho
   $ git restore .
   
   # Sintaxe mais antiga (ainda funciona)
   $ git checkout -- filename.js

!! AVISO: isto descarta as suas alterações de forma permanente!

#####################################################################################   
RESTARURAR UM FICHEIRO A PARTIR DE UM COMMIT ESPECÍFICO
   
   # Obter ficheiro do commit anterior
   $ git restore --source HEAD~1 filename.js
   
   # Obter ficheiro de um commit específico
   $ git restore --source abc123 filename.js

#####################################################################################   
REMOVER FICHEIROS DA STAGING AREA

   # Remover um ficheiro específico da staging area (mantém as alterações no diretório de trabalho)
   $ git restore --staged filename.js
   
   # Remover todos os ficheiros da staging area
   $ git restore --staged .

#####################################################################################  
MODIFICAR O ÚLTIMO COMMIT

>Corrigir a Mensagem do Commit
   $ git commit --amend -m "Nova mensagem, melhor"

>Adicionar Ficheiros Esquecidos
   $ git add ficheiro-esquecido.js
   $ git commit --amend --no-edit

>Adicionar Alterações Esquecidas

   # Efetue as alterações
   $ echo "fix" >> ficheiro.js

   # Adicione-as à *staging area*
   $ git add ficheiro.js

   # Modifique o *commit* (abre o editor; em alternativa, adicione --no-edit)
   $ git commit --amend

!! IMPORTANTE: Apenas corrige commits que não foram pushed!

#####################################################################################  
ENTENDER O GIT RESET

O comando `git reset` desloca o ponteiro da *branch* e, opcionalmente, altera a *staging area* e o diretório de trabalho.

Três Modos de *Reset*
   
                       Desloca   Limpa     Limpa
                       HEAD      *Stage*   Dir. de Trabalho
                       ─────     ─────     ───────────────
   --soft                ✓         ✗         ✗
   --mixed (default)     ✓         ✓         ✗
   --hard                ✓         ✓         ✓

>SOFT RESET
Desloca o HEAD, mas mantém tudo na *staging area*:

   $ git reset --soft HEAD~1

      Antes:
      HEAD → C → B → A
      
      Depois:
      HEAD → B → A
      (As alterações de C estão agora na *staging area*)

   Caso de uso: Combinar vários *commits* num só.

>MIXED RESET (DEFAULT)
Desloca o HEAD e remove as alterações da *staging area*:

   $ git reset HEAD~1
   # O mesmo que: git reset --mixed HEAD~1

      Antes:
      HEAD → C → B → A
      
      Depois:
      HEAD → B → A
      (As alterações de C encontram-se no diretório de trabalho, fora da *staging area*)

   Caso de uso: Refazer os *commits* de uma forma diferente.
   
>HARD RESET
Desloca o HEAD e descarta todas as alterações:

   $ git reset --hard HEAD~1

      Antes:
      HEAD → C → B → A
      
      Depois:
      HEAD → B → A
      (As alterações de C DESAPARECERAM)

   !! AVISO: Esta operação é destrutiva! As alterações perdem-se.
   
   Caso de uso: Descartar completamente *commits* recentes.

>RESET PARA UM COMMIT ESPECÍFICO

   # Reset para um commit específico
   $ git reset --hard abc123

   # Reset para a origem/main
   $ git reset --hard origin/main

#####################################################################################  
ENTENDER O GIT REVERT

Ao contrário do `reset`, o `revert` cria um novo *commit* que anula as alterações. 
É uma operação segura para *commits* que já foram enviados (*pushed*).

   # Anular o último commit
   $ git revert HEAD

   # Anular um commit específico
   $ git revert abc123

   # Anular sem criar um commit automático (apenas prepara as alterações na *staging area*)
   $ git revert --no-commit abc123

>REVERT VS. RESET

   Reset (reescreve o histórico):
      A → B → C → D
      ↓
      A → B → C (o D desaparece)


   Revert (preserva o histórico):
      A → B → C → D
      ↓
      A → B → C → D → D' (o D' anula o D)

   
         Aspeto	               Reset	Revert
   Modifica o histórico	         Sim	Não
   Seguro para commits enviados	Não	Sim
   Cria um novo commit	         Não	Sim

#####################################################################################  
RECUPERAR DE ERROS - O REFLOG

O Git mantém um registo de todos os movimentos do HEAD:
   $ git reflog

   Output:
   
   abc123 HEAD@{0}: reset: a mover para HEAD~3
   def456 HEAD@{1}: commit: Adicionar funcionalidade
   789abc HEAD@{2}: commit: Corrigir erro

>RECUPERAR UM COMMIT "PERDIDO"

 Se, por engano, tiver recuado demasiado com um `reset`:

   # Encontrar o commit perdido no reflog
   $ git reflog

   # Voltar a esse ponto com um reset
   $ git reset --hard abc123
   
   # Ou criar uma nova branch a apontar para esse commit
   $ git branch recovered abc123

O reflog mantém registos durante cerca de 90 dias.

#####################################################################################  
LIMPEZA DE FICHEIROS NÃO RASTREADOS

É possível remover ficheiros não rastreados pelo Git:

   # Ver o que seria removido (simulação)
   $ git clean -n

   # Remover ficheiros não rastreados
   $ git clean -f

   # Remover ficheiros e diretórios não rastreados
   $ git clean -fd

   # Remover também ficheiros ignorados
   $ git clean -fdx

!! AVISO: o git clean elimina estes ficheiros permanentemente!

#####################################################################################  
CENÁRIOS COMUNS

>"Fiz um *commit* na *branch* errada"

   # Guarda o *hash* do *commit*
   $ git log -1  # Nota: abc123

   # Faz *reset* nesta *branch*
   $ git reset --hard HEAD~1

   # Muda para a *branch* correta
   $ git checkout correct-branch

   # Aplica o *commit* específico (*cherry-pick*)
   $ git cherry-pick abc123

>"Preciso de desfazer os últimos 3 *commits*, mas manter as alterações"

   $ git reset --soft HEAD~3
   # As alterações dos 3 *commits* estão agora na *staging area*
   # Podes voltar a fazer *commit* das mesmas de forma diferente

>"Fiz *push* de um *commit* incorreto"

   # Cria um *commit* que anula o anterior
   $ git revert abc123
   
   # Faz *push* da anulação
   $ git push

>"Apaguei um ficheiro por engano"

   # Se não estiver na *staging area*
   $ git restore deleted-file.js
   
   # Se já tiver sido feito *commit*
   $ git checkout HEAD~1 -- deleted-file.js

#####################################################################################  
RESUMO

* Usa `git restore` para descartar alterações no diretório de trabalho
* Usa `git restore --staged` para remover ficheiros da *staging area*
* Usa `git commit --amend` para corrigir o último *commit*
* Usa `git reset` para mover o indicador da *branch* (`soft`/`mixed`/`hard`)
* Usa `git revert` para *commits* já enviados (*pushed*) —> isto cria um novo *commit*
* Usa `git reflog` para recuperar de erros de reversão
* Usa `git clean` para remover ficheiros não rastreados (*untracked*)

* Usa comandos destrutivos (`--hard`, `clean`) apenas quando tiveres a certeza!!

========================================================================================================================================================================================
BRANCHING

Um branch é, simplesmente, um ponteiro para um *commit*. 
Quando cria um branch, o Git cria um novo indicado — não copia quaisquer ficheiros:

   main:      A ← B ← C ← D
                          ↑
                         main (pointer)

O branch predefinido (normalmente `main` ou `master`) é apenas uma ramificação como qualquer outra.

Porquê usar branches:
   * Isolamento	               Trabalhar em funcionalidades sem afetar o código estável
   * Desenvolvimento paralelo	   Desenvolvimento de várias funcionalidades em simultâneo
   * Experimentação	            Testar ideias sem riscos
   * Revisão de código	         Rever alterações antes da integração
   * Lançamentos	               Manter diferentes versões

#####################################################################################  
COMO FUNCIONAM OS BRANCHES

* Antes de criar um Branch:

   A ← B ← C ← D
               ↑
               main
               HEAD

   - O HEAD aponta para o branch atual (main), que aponta para o *commit* D.


* Após Ccriar um Branch:

   A ← B ← C ← D
               ↑
               main
               feature ← HEAD

   - Tanto a branch *main* como a *feature* apontam para o mesmo *commit* (D).


* Após efetuar commits na feature

   A ← B ← C ← D
               ↑ ↖
               main  E ← F
                        ↑
                        feature
                        HEAD

   - A branch *feature* avançou com os novos commits E e F. A *main* permanece onde estava.

##################################################################################### 
O HEAD

O HEAD é um indicador especial que indica a sua posição atual no repositório:

   * Normalmente, aponta para o nome de uma *branch* (p. ex., HEAD → main → *commit* D)
   * Ao efetuar um *commit*, a *branch* atual avança
   * Ao fazer *checkout* de uma *branch*, o HEAD desloca-se para essa *branch*

HEAD Desacoplado (*Detached HEAD*):
Se o HEAD apontar diretamente para um *commit* (e não para uma *branch*), encontra-se no estado de "HEAD desacoplado" (*detached HEAD*):

      $ git checkout abc1234  # HEAD desacoplado

Isto é útil para consultar *commits* antigos, mas tenha cuidado: os *commits* criados nesta situação poderão perder-se se não criar uma *branch*.

##################################################################################### 
VISUALIZAR BRANCHES

   # Ver todos os branches
   $ git branch
   
   # Ver branches com o último *commit*
   $ git branch -v
   
   # Ver todos os branches, incluindo remotos
   $ git branch -a
   
   # Registo visual dos branches
   $ git log --oneline --graph --all

Resultado de: 
   $ git log --oneline --graph --all:

      * 7d3f8e2 (HEAD -> feature) Adicionar formulário de início de sessão
      * 5b2c1a0 Iniciar funcionalidade de início de sessão
      | * 9c4d3b2 (main) Corrigir erro na página inicial
      |/
      * 1a2b3c4 *Commit* inicial

##################################################################################### 
NOMENCLATURA DE BRANCHES

Os *branches* podem ter praticamente qualquer nome, mas devem seguir estas convenções:

Prefixos Comuns:
   
   * feature/	   Novas funcionalidades
   * bugfix/	   Correções de erros
   * hotfix/	   Correções urgentes em produção
   * release/	   Preparação de uma versão (release)
   * docs/	      Documentação
   * test/	      Testes

##################################################################################### 
OS BRANCHES SÃO BARATOS
Ao contrário de alguns sistemas de controlo de versões, os *branches* no Git são:

   * Rápidos de criar: Apenas criam um ficheiro de 41 bytes (um ponteiro)
   * Rápidos de alternar: Apenas atualizam alguns ponteiros
   * Eficientes em termos de espaço: Não duplicam ficheiros

##################################################################################### 
FLUXOS DE TRABALHOS COMUNS COM BRANCHES

Ramo de funcionalidade simples:
   
   main:     A ── B ── C ────────── M
                   \               /
   feature:         D ── E ── F ──

   1 - Criar um ramo a partir de `main`
   2 - Desenvolver a funcionalidade
   3 - Integrar (*merge*) de volta em `main`


Ramos de longa duração:

   main:       ○ ── ○ ── ○ ── ○ ── ○ ── ○
                  \           / \
   develop:        ○ ── ○ ── ○   ○ ── ○
                     \       /
   feature:           ○ ── ○

   * `main` está sempre estável/em produção
   * `develop` serve para integração
   * Utilizar `feature` para trabalho específico

========================================================================================================================================================================================
CRIAR E MUDAR BRANCHES

CRIAÇÃO

$ git branch

   # Cria um novo branch:
   $ git branch feature-login

Isto cria o branch `feature-login` mas não muda para ele. Mantém o HEAD no branch corrente:
   
        A ← B ← C ← D
                    ↑
                   main ← HEAD
                   feature-login

$ git checkout -b nome_branch  (Formato clássico)

   # Cria e muda de branch num único comando
   $ git checkout -b feature-login

$ git switch -c nome_branch     (Formato moderno)

   # Cria e muda de branch num único comando
   $ git switch -c feature-login

Ambos fazem a mesma coisa - criam um branch e mudam para ele

##################################################################################### 
MUDANÇA DE BRANCHES

$ git checkout   (Formato clássico)

   $ git checkout feature-login   

$ git switch     (Formato moderno)

   $ git switch feature-login 


Porquê `switch`?
   O `git checkout` tem muitas funções (mudar de branches, restaurar ficheiros, etc).
   O `git switch` é dedicado à mudança de branches, tornando o comando mais claro e seguro.

   # Ambos fazem a mesma coisa:
      $ git checkout main
      $ git switch main

   # Mas apenas checkout consegue restaurar ficheiros:
      $ git checkout -- file.js    # Restora ficheiro
      # git switch -- file.js      # Não funciona
   
##################################################################################### 
CRIAR BRANCHES A PARTIR DE PONTOS DIFERENTES

* A partir de outro branch:

   # Criar um branch a partir do 'main' (estando em qualquer branch)
   $ git branch feature-x main

   # Criar e mudar para o ramo
   $ git switch -c feature-x main

* A partir de um 'Commit' específico:

   # Criar um branch a partir de um 'commit'
   $ git branch bugfix abc123

   # Criar e mudar para branch
   $ git switch -c bugfix abc123

* A partir de uma 'Tag'

     $ git switch -c hotfix v1.0.0

##################################################################################### 
LISTAR BRANCHES

   # Lista branches locais
   $ git branch
   
   # Listar com mais informação
   $ git branch -v
   
   # Listar todos os branches (incluindo remotos)
   $ git branch -a
   
   # Listar apenas branches remotos
   $ git branch -r
   
   # Listar branches que contêm um commit específico
   $ git branch --contains abc123
   
   # Listar branches integrados
   $ git branch --merged
   
   # Listar branches não integrados
   $ git branch --no-merged

##################################################################################### 
RENOMEAR BRANCHES

   # Renomear a branch atual
   $ git branch -m novo-nome

   # Renomear uma branch específica
   $ git branch -m nome-antigo novo-nome

   # Forçar a renomeação (mesmo que o novo nome já exista)
   $ git branch -M novo-nome

>RENOMEAR A BRANCH PREDEFINIDA

   # Renomear 'master' para 'main'
   $ git branch -m master main
   
   # Atualizar o repositório remoto (se aplicável)
   $ git push -u origin main
   $ git push origin --delete master

##################################################################################### 
ELIMINAR BRANCHES

>ELIMINAR FUSED BRANCH

   $ git branch -d feature-login

O Git recusa a operação se a branch não estiver fundida:

   error: The branch 'feature-login' is not fully merged.
   If you are sure you want to delete it, run 'git branch -D feature-login'.

>ELIMINAÇÃO FORÇADA

   $ git branch -D feature-login

>ELIMINAR BRANCH REMOTA

   $ git push origin --delete feature-login
   # ou
   $ git push origin :feature-login

##################################################################################### 
MUDAR DE BRANCH COM ALTERAÇÕES NÂO SUBMETIDAS

Se tiver alterações não submetidas e tentar mudar de ramo:

>CASO 1: SEM CONFLITO
Se as suas alterações não entrarem em conflito com o ramo de destino, o Git transporta-as consigo:

   # Efetuar alterações no ficheiro file.js
   $ git switch other-branch
   # As alterações acompanham-no

>CASO 2: CONFLITO
Se as alterações corressem o risco de ser sobrescritas, o Git impede a mudança de ramo:

   error: Your local changes to the following files would be overwritten by checkout:
        file.js
   Please commit your changes or stash them before you switch branches.

>SOLUÇÕES:

   # Opção 1: Fazer commit das alterações
   $ git commit -am "WIP: guardar trabalho"
   $ git switch other-branch

   # Opção 2: Fazer stash das alterações
   $ git stash
   $ git switch other-branch
   $ git stash pop  # Mais tarde, restaurar as alterações
   
   # Opção 3: Descartar as alterações (cuidado!)
   $ git restore .
   $ git switch other-branch

##################################################################################### 
DETACHED HEAD STATE

Por vezes, é necessário consultar um *commit* antigo:
   $ git checkout abc123

Verá a seguinte mensagem:

   You are in 'detached HEAD' state. You can look around, make experimental
   changes and commit them, and you can discard any commits you make in this
   state without impacting any branches by switching back to a branch.

>TRABALHAR EM ESTADO 'DETACHED HEAD'

Pode efetuar *commits*, mas estes não estarão associados a nenhuma *branch*:

   $ git checkout abc123
   # Efetuar alterações
   $ git commit -m "Alteração experimental"
   # Este *commit* fica "órfão"

>PRESERVAR COMMITS EM ESTADO 'DETACHED HEAD'

Se pretender manter os *commits* realizados enquanto estava em 'detached HEAD':
   
   # Enquanto ainda estiver em 'detached HEAD'
   $ git switch -c my-experiment
   # Agora, os seus *commits* fazem parte de uma *branch*

Ou, caso já tenha mudado para outra referência:

   # Localizar o *commit* no *reflog*
   $ git reflog
   # Criar uma *branch* que aponte para esse *commit*
   $ git branch rescue abc123

========================================================================================================================================================================================
BRANCH MERGE

Depois de desenvolver uma funcionalidade numa ramificação, quererá integrá-la novamente na sua ramificação principal. 
A isto chama-se fusão (merge).

>O QUE É O MERGE?

   A fusão combina as alterações de uma ramificação noutra:
   
   Antes da fusão:
      main:      A ← B ← C
                          \
      feature:             D ← E
   
   Após a fusão:
      main:      A ← B ← C ← ← ← M
                          \     /
      feature:             D ← E

##################################################################################### 
TIPOS DE MERGES

>FAST-FORWARD MERGE
Quando a *branch* de destino não tem novos *commits* desde que a *branch* de origem se separou:

   Antes:
      main:      A ← B ← C
                         ↑
                         main
      feature:           D ← E
                         ↑
                         feature
   
   Depois (*fast-forward*):
      main:      A ← B ← C ← D ← E
                                 ↑
                                 main
                                 feature

- O Git apenas avança o ponteiro da *main*. Não é necessário um *commit* de fusão (*merge commit*).

   $ git switch main
   $ git merge feature
   # Fusão fast-forward

   Output:
   
   Updating abc123..def456
   Fast-forward
    login.js | 25 ++++++++++++++++
    1 file changed, 25 insertions(+)

>THREE-WAY MERGE
Quando ambos os *branches* têm *commits*:

   Antes:
      main:      A ← B ← C ← F
                         \
      feature:            D ← E
   
   Depois:
      main:      A ← B ← C ← F ← M
                         \     /
      feature:            D ← E

- O Git cria um commit merge (M) com dois branches pai.

   $ git switch main
   $ git merge feature
   # Three-way merge, creates merge commit
  
##################################################################################### 
EFETUAR MERGES

>MERGE BÁSICO

   # Mudar para o branch de destino
   $ git switch main

   # Fundir o branch de origem
   $ git merge feature

   # O branch 'feature' ainda existe
   $ git branch -d feature  # Pode-se eliminar se concluída

>MERGE COM MENSAGEM PERSONALIZADA

   $ git merge feature -m "Merge feature branch: adicionar início de sessão de utilizador"

>SEM FAST-FORWARD
   Forçar um merge de um *commit*, mesmo quando o fast-forward é possível:

   $ git merge --no-ff feature

- Isto preserva o histórico dos branches:

  Com --no-ff:
  
   main:      A ← B ← C ← ← ← M
                      \     /
   feature:            D ← E


  Sem --no-ff (fast-forward):
  
   main:      A ← B ← C ← D ← E
                            ↑
                          (feature history lost)

   
>SQUASH MERGE
   Combinar todos os *commits* num único *commit*:

   $ git merge --squash feature
   $ git commit -m "Adicionar funcionalidade de início de sessão"

   Antes:
      feature:  D ← E ← F (3 *commits*)
   
   Após squash merge:
      main:     ... ← X (um único *commit* com todas as alterações)

- Os *commits* da ramificação 'feature' são combinados. O histórico original perde-se na ramificação 'main'.

>OPÇÔES DE MERGING

--no-ff	      Cria sempre um *commit* de fusão
--ff-only	   Realiza a fusão apenas se for possível um avanço rápido (*fast-forward*)
--squash	      Combina num único *commit*
--no-commit	   Realiza a fusão, mas não efetua o *commit* automaticamente
--abort	      Cancela uma fusão em curso

##################################################################################### 
ENTENDER MERGE COMMITS

Um *commit* de *merge* tem dois (ou mais) pais:

   $ git log --oneline
   # abc123 Merge branch 'feature' into main
   # def456 Add login form (from feature)
   # 789abc Update homepage (from main)

   git show abc123
   # Mostra o *merge commit* com ambos os pais

##################################################################################### 
ESTRATÉGIAS DE MERGING

O Git usa diferentes estratégias dependendo da situação:

>RRECURSIVA (PADRÃO)
   Usada para *three-way merges*. Lida bem com a maioria dos casos.
   
   $ git merge -s recursive feature

>OURS
   Mantém a 'nossa' versão de tudo (descartas alterações de outros):

   $ git merge -s ours feature

>OCTOPUS
   Faz merge de vários branches de uma só vez:
   
   $ git merge feature1 feature2 feature3
   # Faz merge dos branches indicados

##################################################################################### 
VISUALIZAR O HISTÓRICO DE MERGES

   # Ver commits de fusão
   $ git log --merges
   
   # Ver commits que não são de fusão
   $ git log --no-merges
   
   # Visualização gráfica
   $ git log --oneline --graph
   
   # Apenas o primeiro progenitor (histórico da ramificação principal)
   $ git log --first-parent
   
##################################################################################### 
CANCELAR UM MERGE

Se algo correr mal durante um merge:
   
   $ git merge --abort

##################################################################################### 
BOAS PRÁTICAS DE MERGING

1. Atualizar antes de fazer *merge*:

   $ git switch main
   $ git pull                    # Obter as alterações mais recentes
   $ git switch feature
   $ git merge main              # Atualizar 'feature' com as alterações da 'main'
   # Resolver eventuais conflitos
   $ git switch main
   $ git merge feature           # Agora, fundir a 'feature' na 'main'


2. Utilizar --no-ff (no fast-foward) para Feature Branches

   $ git merge --no-ff feature -m "Merge feature: user authentication"

- Preserva o facto de uma funcionalidade ter sido desenvolvida num branch e não no main.


3. Eliminar *merged branches*:

   $ git branch -d feature

- Mantem a tua lista de ramos organizada.


4. Testar Antes de efetuar *merge*
   Verifique sempre se a fusão não compromete o funcionamento:

   $ git merge feature
   $ npm test                    # Executar testes
   $ npm run build               # Verificar a build

========================================================================================================================================================================================
RESOLVER CONFLITOS DE MERGING

Os conflitos de *merging* ocorrem quando o Git não consegue combinar automaticamente alterações provenientes de diferentes *branches*. 
Isto acontece quando as mesmas linhas de código são modificadas de formas diferentes em ambos os *branches*.

>QUANDO ACONTECEM CONFLITOS?
   * As mesmas linhas de código são alteradas em ambas as *branches*
   * Um ficheiro é modificado numa *branch* e apagado noutra
   * O mesmo ficheiro é adicionado em ambas as branches contendo conteúdo diferente

Exemplo:
   main:      Changed line 5 to "Hello World"
   feature:   Changed line 5 to "Hello Git"
   
   Git: "I don't know which one you want!"
   
##################################################################################### 
ANATOMIA DE UM CONFLITO

Quando um conflito ocorre, o Git marca as seções em conflito:

   function greet() {
   <<<<<<< HEAD
     return "Hello World";
   =======
     return "Hello Git";
   >>>>>>> feature
   }

MARCADOR	            SIGNIFICADO
-----------------------------------------------------------
<<<<<<< HEAD	   | Começo da versão do teu *branch* atual
=======	         | Separador entre versões
>>>>>>> feature   | Fim, mostra o nome do branch a ser integrado (merged)

- Tudo entre: 
      <<<<<<< 
         e 
      =======
pertence à TUA versão (neste exemplo, MAIN). 

- Tudo entre: 
      ======= 
         e 
      >>>>>>>
pertence à OUTRA versão (neste exemplo, FEATURE).

##################################################################################### 
PROCESSO DE RESOLUÇÃO DE UM CONFLITO

1. TENTAR EFETUAR O MERGE

   $ git merge feature

- Se houverem conflitos, o output deverá ser algo do género:
   
   Auto-merging file.js
   CONFLICT (content): Merge conflict in file.js
   Automatic merge failed; fix conflicts and then commit the result.

2. VERIFICAR O ESTADO

   $ git status

OUTPUT:
   On branch main
   You have unmerged paths.
     (fix conflicts and run "git commit")
   
   Unmerged paths:
     (use "git add <file>..." to mark resolution)
           both modified:   file.js

3. ABRIR O FICHEIRO EM CONFLITO

Abrir e editar o ficheiro para resolver conflitos:

      // Antes da resolução:
      function greet() {
      <<<<<<< HEAD
        return "Hello World";
      =======
        return "Hello Git";
      >>>>>>> feature
      }
      
      // Após resolução (escolhes o que manter):
      function greet() {
        return "Hello Git World";  // Neste caso combinou-se ambos
      }

4. MARCAR COMO RESOLVIDO

   $ git add file.js

5. COMPLETAR O MERGE

   $ git commit
   # Git gera automaticamente uma mensagem de commit do merge

Ou com uma mensagem customizada:

   $ git commit -m "Merge feature: resolver conflito de saudação"


##################################################################################### 
ESTRATÉGIAS DE RESOLUÇÃO

>MANTER A NOSSA

Manter a nossa versão, descartar a dos outros:

   // Remover a versão deles e os marcadores de conflito
   function greet() {
     return "Hello World";
   }

>MANTER A DELES

Manter a versão deles, descartar a nossa:

   function greet() {
     return "Hello Git";
   }

>COMBINAR AMBAS

Misturar a lógica de ambas:

   function greet() {
     return "Hello Git World";
   }

>SOBRESCREVER COMPLETAMENTE

Por vezes, nenhuma versão está correta:

   function greet(name) {
     return `Hello ${name}`;
   }

##################################################################################### 
USAR FERRAMENTAS DE MERGE

>Ferramenta integrada de *merge*

   $ git mergetool

Faz como que o Git abra a sua ferramenta de *merge* configura.

>Configurar uma ferramenta de *merge*

   # Usar VS Code
   $ git config --global merge.tool vscode
   $ git config --global mergetool.vscode.cmd 'code --wait $MERGED'

   # Usar vimdiff
   $ git config --global merge.tool vimdiff

>Resolver problemas de conflito no VS Code:

O VS Code mostra marcadores de conflito, com botões úteis:
   * "Aceitar a alteração atual" (a sua)
   * "Aceitar a alteração recebida" (a deles)
   * "Aceitar ambas as alterações"
   * "Comparar alterações"

##################################################################################### 
ABORTAR UM MERGE

Se quiser desistir do merge:

   $ git merge --abort

Isto devolve a tua *branch* ao estado em que se encontrava antes do *merge* ter começado.

##################################################################################### 
PREVENIR CONFLITOS

1. Comunique com a sua equipa:

- Coordene quem está a trabalhar em que ficheiros.

2. Faça *pull* frequentemente:

   $ git pull origin main

- Mantenha-se a par das alterações.

3. Faça alterações mais pequenas e focadas:

- Alterações extensas que afetam muitos ficheiros aumentam a probabilidade de conflitos.

4. Integre a *main* na sua *branch* regularmente:

   $ git switch feature
   $ git merge main  # Resolva os conflitos enquanto ainda são pequenos


#####################################################################################
CENÀRIOS DE CONFLITO COMPLEXOS

>FICHEIRO ELIMINADO NUM DOS BRANCHES

   OUTPUT:
   CONFLICT (modify/delete): file.js deleted in feature and modified in HEAD.

Opções:
   
   # Manter o ficheiro
   $ git add file.js
   
   # Eliminar o ficheiro
   $ git rm file.js

>FICHEIRO ADICIONADO EM AMBOS OS BRANCHES

   OUTPUT:
   CONFLICT (add/add): Merge conflict in config.js

Ambos os ramos adicionaram o mesmo ficheiro com conteúdos diferentes. 
Resolva tal como um conflito de conteúdo normal.

>CONFLITOS EM FICHEIROS BINÁRIOS

Ficheiros binários (imagens, etc.) não podem ser *merged* ao nível do texto:

   # Manter a nossa versão
   $ git checkout --ours image.png
   $ git add image.png
   
   # Manter a versão deles
   $ git checkout --theirs image.png
   $ git add image.png


#####################################################################################
USAR GIT CHECKOUT EM CONFLITOS

Durante conflitos, podes escolher as versões:

   # Usar a nossa versão por inteiro
   $ git checkout --ours file.js
   
   # Usar a versão deles por inteiro
   $ git checkout --theirs file.js
   
   # E marcar como resolvido
   $ git add file.js

#####################################################################################
VERIFICAR ESTADO DE CONFLITOS

   # Ver ficheiros em conflito
   $ git diff --name-only --diff-filter=U
   
   # Ver detalhes do conflito
   $ git diff
   
   # Ver ficheiro específico
   $ git diff file.js

#####################################################################################
SUMÁRIO

* Os conflitos ocorrem quando o Git não consegue fazer *merge* de alterações automaticamente;
* Os marcadores de conflito aparecem em ambas as versões do ficheiro;
* Resolução: editar o ficheiro → git add → git commit;
* Utilize `git merge --abort` para cancelar;
* Utilize `--ours` ou `--theirs` para uma resolução rápida;
* As ferramentas de *merge* facilitam a resolução;
* Previna conflitos efetuando *pull* frequentemente e comunicando;


========================================================================================================================================================================================
REPOSITÓRIOS REMOTOS

Um remoto é uma referência a um repositório hospedado noutro sítio (como GitHub, GitLab, ou Bitbucket).

   Your Computer                    Server (GitHub)
   ┌─────────────────┐             ┌─────────────────┐
   │  Local Repo     │ ←──────────→│  Remote Repo    │
   │  .git/          │             │  origin/        │
   │  - Your commits │   push/pull │  - All commits  │
   │  - Your branches│             │  - All branches │
   └─────────────────┘             └─────────────────┘

Ao clonar um repositório, o Git cria automaticamente um repositório remoto chamado "origin":
   
   $ git clone https://github.com/user/repo.git
   $ cd repo
   
   $ git remote -v
   # origin  https://github.com/user/repo.git (fetch)
   # origin  https://github.com/user/repo.git (push)

"origin" é apenas uma convenção — o nome predefinido para o repositório remoto principal.

#####################################################################################
GERIR REPOSITÓRIOS REMOTOS

>Ver Repositórios Remotos

   # Listar nomes dos repositórios remotos
   $ git remote
   
   # Listar com URLs
   $ git remote -v
   
   # Mostrar informações detalhadas
   $ git remote show origin

>Adicionar um Repositório Remoto

   $ git remote add upstream https://github.com/original/repo.git

   Agora tem dois repositórios remotos:
   
   * origin - O seu *fork*
   * upstream - O repositório original

>Renomear um Repositório Remoto

   $ git remote rename origin github

>Alterar o URL de um Repositório Remoto

   $ git remote set-url origin git@github.com:user/repo.git

>Remover um Repositório Remoto

   $ git remote remove upstream

#####################################################################################
REMOTE TRACKING BRANCHES

Ao efetuar um *fetch* a partir de um repositório remoto, o Git cria branches de acompanhamento remoto (*remote-tracking branches*):

   Ramos locais:                Ramos de acompanhamento remoto:
   main                         origin/main
   feature                      origin/feature
                                origin/develop

Os ramos de acompanhamento remoto (como o `origin/main`) são referências apenas de leitura que indicam a posição em que os ramos remotos se encontravam na última vez que realizou um *fetch*.

>Visualizar Ramos de Acompanhamento Remoto

   # Todos os ramos, incluindo os de acompanhamento remoto
   $ git branch -a

   # Apenas os ramos de acompanhamento remoto
   $ git branch -r

   OUTPUT:

   * main
   feature
   remotes/origin/HEAD -> origin/main
   remotes/origin/main
   remotes/origin/develop


#####################################################################################
COMPREENDER URLS REMOTOS

>URLs HTTPS

   https://github.com/username/repository.git

* Funcionam através de firewalls
* Requerem nome de utilizador/palavra-passe ou um token
* Mais fáceis de configurar

>URLs SSH

   git@github.com:username/repository.git

* Requerem a configuração de uma chave SSH
* Não solicitam palavra-passe após a configuração
* Mais seguros

>Alternar entre Protocolos
   
   # Verificar o URL atual
   $ git remote -v
   
   # Mudar para SSH
   $ git remote set-url origin git@github.com:user/repo.git
   
   # Mudar para HTTPS
   $ git remote set-url origin https://github.com/user/repo.git

#####################################################################################
MÚLTIPLOS REMOTOS

É possível ter múltiplos remotos para diferentes finalidades:

   # O seu fork
   $ git remote add origin git@github.com:you/project.git
   
   # Projeto original (para obter atualizações)
   $ git remote add upstream git@github.com:org/project.git
   
   # Servidor de produção
   $ git remote add production ssh://deploy@server.com/var/git/project.git

>Nomes comuns para remotos:

* origin - O seu remoto principal (o seu fork)
* upstream - O projeto original a partir do qual criou o fork
* production - Servidor de produção
* staging - Servidor de pré-produção (staging)

#####################################################################################
O CICLO DE FETCH, PUSH E PULL

   ┌──────────────────────┐
   │    Remote Server     │
   │    (e.g., GitHub)    │
   └──────────────────────┘
       ↑           ↓
  push │           │ fetch
       │           ↓
   ┌──────────────────────┐
   │   Your Local Repo    │
   │                      │
   │   origin/main ←────── fetched data
   │   main ←────────────── your work
   │                      │
   └──────────────────────┘

* fetch: Download alterações (não faz merge)
* pull: Download + merge
* push: Upload das suas alterações


#####################################################################################
CONFIGURAÇÃO DE REMOTOS

As definições de remotos são armazenadas em .git/config:
   
   [remote "origin"]
      url = git@github.com:user/repo.git
      fetch = +refs/heads/*:refs/remotes/origin/*
   
   [remote "upstream"]
      url = https://github.com/org/repo.git
      fetch = +refs/heads/*:refs/remotes/upstream/*
   
   [branch "main"]
      remote = origin
      merge = refs/heads/main

Pode editar isto diretamente ou utilizar o `git config`:

   $ git config remote.origin.url
   $ git config remote.origin.url "new-url"

========================================================================================================================================================================================
PUSHING E PULLING

O *push* e o *pull* são a forma de sincronizar alterações entre o seu repositório local e repositórios remotos.

GIT PUSH

>O *push* envia os seus *commits* locais para um repositório remoto.

   $ git push origin main

>Push *branch* atual:

   $ git push

Se o seu *branch* estiver a acompanhar um *branch* remoto, isto efetua um *push* para a mesmo.

>Push com *upstream*

   $ git push -u origin feature
   # ou
   $ git push --set-upstream origin feature

A *flag* -u:
- Envia a *branch*
- Configura o *tracking* (para que, futuramente, o `git push` e o `git pull` funcionem diretamente)

>Push de todos os *branches*

   $ git push --all origin

>Push tags

   # Enviar uma etiqueta específica
   $ git push origin v1.0.0

   # Enviar todas as etiquetas
   $ git push origin --tags

#####################################################################################
O QUE ACONTECE AO FAZER PUSH
   
   Antes do push:
   Local:    A ← B ← C ← D ← E  (main)
                          ↑
                        origin/main
   
   Remote:   A ← B ← C ← D      (main)
   
   Após push:
   Local:    A ← B ← C ← D ← E  (main)
                              ↑
                            origin/main
   
   Remote:   A ← B ← C ← D ← E  (main)

#####################################################################################
REJEIÇÕES DE PUSH

Se o repositório remoto contiver commits que tu não tens ao tentar fazer *push*:

   ! [rejected]        main -> main (non-fast-forward)
   error: failed to push some refs to 'origin'
   hint: Updates were rejected because the tip of your current branch is behind
   hint: its remote counterpart. Integrate the remote changes before pushing again.

Soluções:

# Opção 1: Fazer pull primeiro (recomendado)
   $ git pull origin main
   $ git push origin main

# Opção 2: Forçar o push (PERIGOSO – reescreve o histórico)
   $ git push --force origin main

AVISO: Nunca force um push para *branches* partilhados, a menos que saiba exatamente o que está a fazer!

#####################################################################################
GIT PULL

Pull faz download e integração de mudanças remotas.

   $ git pull origin main

Isto é equivalente a:

   $ git fetch origin main
   $ git merge origin/main

>Pull *branch* corrente:

   $ git pull
   
Se o *tracking* estiver configurado, efetua um *pull* a partir da *branch* remota seguida.

>Pull com Rebase

   $ git pull --rebase origin main

Em vez de efetuar um *merge*, esta operação aplica as suas alterações sobre as alterações remotas (rebase). 
Cria um histórico mais limpo.

#####################################################################################
O QUE ACONTECE QUANDO FAZ PULL

Antes do pull:
Local:    A ← B ← C ← D  (main)
                   ↑
                 origin/main

Remote:   A ← B ← C ← E ← F  (main)


Após pull (com merge):
Local:    A ← B ← C ← D ← ← ← M  (main)
                   \       /
                    E ← F
                        ↑
                      origin/main


Após pull --rebase:
Local:    A ← B ← C ← E ← F ← D'  (main)
                          ↑
                        origin/main

#####################################################################################
O FLUXO DE PULL/PUSH

Fluxo de trabalho diário típico:

   # Início do dia: Obter as alterações mais recentes
   $ git pull origin main
   
   # Efetuar as alterações
   # ... editar ficheiros ...
   
   # Submeter o trabalho
   $ git add .
   $ git commit -m "Adicionar funcionalidade"
   
   # Antes de enviar, obter eventuais novas alterações
   $ git pull origin main
   
   # Enviar as alterações
   $ git push origin main

#####################################################################################
LIDAR COM CONFLITOS DE PUSH

Quando não consegue fazer *push* porque o repositório remoto divergiu:

>Abordagem de *Merge* (Predefinição)

   $ git pull origin main   # *Fetch* + *Merge*
   # Resolver quaisquer conflitos
   $ git push origin main

>Abordagem de *Rebase* (Histórico mais limpo)

   $ git pull --rebase origin main
   # Resolva eventuais conflitos
   $ git rebase --continue  # Caso tenham ocorrido conflitos
   $ git push origin main

>*Push* Forçado (Utilize com cuidado!)

   $ git push --force origin main
   # ou, de forma mais segura:
   $ git push --force-with-lease origin main

O `--force-with-lease` apenas efetua um *force push* se mais ninguém tiver feito *push* desde a sua última operação de *fetch*.

#####################################################################################
OPÇÕES DE PUSH
   
   # Enviar (push) e definir a branch upstream
   $ git push -u origin feature
   
   # Eliminar uma branch remota
   $ git push origin --delete feature
   
   # Enviar todas as branches
   $ git push --all
   
   # Enviar as tags
   $ git push --tags
   
   # Forçar o envio (perigoso!)
   $ git push --force
   $ git push -f
   
   # Forçar o envio de forma mais segura
   $ git push --force-with-lease
   
   # Dry-run (simulação)
   $ git push --dry-run

#####################################################################################
OPÇÕES DE PULL

   # Pull com rebase
   $ git pull --rebase
   
   # Pull e guardar automaticamente as alterações locais
   $ git pull --autostash
   
   # Pull de um repositório remoto/ramo específico
   $ git pull origin feature
   
   # Pull de todos os repositórios remotos
   $ git pull --all

#####################################################################################
CONFIGURAR COMPORTAMENTO PADRÃO

>Set Push Default

   # Push branch atual a branch remota correspondente
   $ git config --global push.default current
   
   # Apenas efetuar push se o upstream estiver definido (predefinição)
   $ git config --global push.default simple

>Set Pull Default

   # Fazer sempre rebase no pull
   $ git config --global pull.rebase true

   # Fazer sempre merge no pull (predefinição)
   git config --global pull.rebase false


========================================================================================================================================================================================
FETCH VS PULL

Compreender a diferença entre *fetch* e *pull* é crucial para trabalhar de forma eficaz com repositórios remotos:

   git fetch	- Transfere alterações, mas não as integra
   git pull	   - Transfere alterações E integra-as

Portanto:
   git pull = git fetch + git merge

#####################################################################################
GIT FETCH

O `fetch` descarrega alterações remotas sem afetar o seu diretório de trabalho:

   $ git fetch origin

>O que o `fetch` faz:

* Contacta o repositório remoto
* Descarrega quaisquer novos *commits*
* Atualiza os *branches* com seguimento remoto (por exemplo, `origin/main`)
* NÃO altera os seus ramos locais
* NÃO altera o seu diretório de trabalho

   Antes do `fetch`:
      Local main:      A ← B ← C
      origin/main:     A ← B ← C
      Remote main:     A ← B ← C ← D ← E
   
   Após `fetch`:
      Local main:      A ← B ← C        (inalterado!)
      origin/main:     A ← B ← C ← D ← E  (atualizado)
      Remote main:     A ← B ← C ← D ← E

>Porquê utilizar o Fetch? 
* Seguro: Não compromete o seu trabalho atual
* Pré-visualização: Vê o que mudou antes de integrar
* Controlo: Decide quando e como integrar

>Comandos Fetch
   
   # Obter todas as branches da origem
   $ git fetch origin
   
   # Obter uma branch específica
   $ git fetch origin main
   
   # Obter de todos os repositórios remotos
   $ git fetch --all
   
   # Obter e remover referências a branches eliminadas
   $ git fetch --prune
   
   # Obter tags
   $ git fetch --tags

>Após o Fetch

- Veja o que foi obtido:

   # Ver a diferença
   $ git log main..origin/main
   
   # Ver que commits são novos
   $ git log --oneline origin/main ^main
   
   # Ver as alterações
   $ git diff main origin/main

- Depois, integre quando estiver pronto:
   
   # Faça *merge* as alterações obtidas
   $ git merge origin/main
   
   # Ou efetue um rebase
   $ git rebase origin/main

#####################################################################################
GIT PULL

Pull combina *fetch* e *merge* num só comando:

   $ git pull origin main

>O que o Pull faz

* Obtém alterações do repositório remoto (tal como o `git fetch`)
* Integra-as na sua ramificação atual (tal como o `git merge`)

   Antes do pull:
   Local main:      A ← B ← C
   origin/main:     A ← B ← C
   Remote main:     A ← B ← C ← D ← E
   
   Após pull (fetch + merge):
   Local main:      A ← B ← C ← ← ← M
                             \     /
                              D ← E
   origin/main:     A ← B ← C ← D ← E
   Remote main:     A ← B ← C ← D ← E

>Pull com Rebase

   $ git pull --rebase origin main

Em vez de efetuar um *merge*, aplica os seus *commits* locais por cima (rebase):

   Após pull --rebase:
   Local main:      A ← B ← C ← D ← E ← C'
                                    ↑
                                 origin/main
   
O seu *commit* C é reaplicado como C' após D e E.

#####################################################################################
QUANDO UTILIZAR CADA UM

>Utilize o `fetch` quando:

* Pretende ver o que foi alterado antes de integrar
* Ainda não tem a certeza se quer integrar
* Pretende integrar de uma forma específica (rebase ou merge)
* Pretende comparar ramos (branches) antes de efetuar um merge
* Está a trabalhar em algo sensível e não quer surpresas

   $ git fetch origin
   $ git log --oneline main..origin/main    # O que há de novo?
   $ git diff main origin/main              # O que mudou?
   # Parece bem; agora, efetue o merge
   $ git merge origin/main

>Utilize o `pull` quando:

* Apenas pretende obter as alterações mais recentes rapidamente
* Confia nas alterações remotas
* Vai iniciar um novo trabalho e precisa de atualizar primeiro
* O fluxo de trabalho é simples e não existem alterações locais por submeter (commit)

   $ git pull origin main
   # Concluído!

#####################################################################################
COMPARAR BRANCHES APÓS UM *FETCH*

   # *Commits* no remoto que não tem localmente
   $ git log main..origin/main
   
   # *Commits* que tem localmente, mas que não existem no remoto
   $ git log origin/main..main
   
   # Ambas as direções (diferença simétrica)
   $ git log main...origin/main
   
   # Ficheiros alterados
   $ git diff --stat main origin/main
   
   # Comparação de ficheiros específicos
   $ git diff main origin/main -- path/to/file.js

#####################################################################################
FLUXO DE *FETCH-THEN-MERGE*

Uma alternativa mais segura ao `pull`:

   # 1. Obter as alterações
   $ git fetch origin
   
   # 2. Rever as novidades
   $ git log --oneline main..origin/main
   $ git diff main origin/main
   
   # 3. Se estiver tudo correto, efetuar o `merge`
   $ git merge origin/main
   
   # 4. Ou efetuar um `rebase` para um histórico mais limpo
   $ git rebase origin/main

#####################################################################################
CONFLITOS DE PULL

Se o `pull` encontrar conflitos:

   $ git pull origin main
   # CONFLITO!

   # Resolver conflitos
   # Editar ficheiros para corrigir os conflitos
   $ git add .
   $ git commit

Com `rebase`:

   $ git pull --rebase origin main
   # CONFLITO!
   
   # Resolver conflitos
   $ git add .
   $ git rebase --continue

#####################################################################################
CONFIGURAR COMPORTAMENTO DO PULL
   
   # Fazer sempre rebase em vez de merge
   $ git config --global pull.rebase true
   
   # Efetuar pull apenas se for possível um fast-forward
   $ git config --global pull.ff only
   
   # Avisar se um pull resultar na criação de um commit de merge
   $ git config --global pull.rebase merges

#####################################################################################
SUMÁRIO DE FETCH VS PULL

┌─────────────────────────────────────────────────────┐
│                     FETCH                           │
├─────────────────────────────────────────────────────┤
│  ✓ Faz download de alterações                       │
│  ✓ Atualiza branches com tracking remoto            │
│  ✗ NÃO modifica branches locais                     │
│  ✗ NÃO modifica o diretório de trabalho             │
│  → Seguro, não-destrutivo                           │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                      PULL                           │
├─────────────────────────────────────────────────────┤
│  ✓ Faz download de alterações (fetch)               │
│  ✓ Integra as mudanças (via merge ou rebase)        │
│  ✓ Atualiza o branch local                          │
│  ✓ Atualiza o diretório de trabalho                 │
│  → Conveniente, mas pode gerar conflitos            │
└─────────────────────────────────────────────────────┘

========================================================================================================================================================================================
TRACKING BRANCHES

As *tracking branches* criam uma ligação entre as suas *branches* locais e as *branches* remotas, tornando as operações de *push* e *pull* mais simples e intuitivas.

>O que é uma *Tracking Branch*?

   Uma *tracking branch* é uma *branch* local que mantém uma relação direta com uma *branch* remota:
   
   Local Branch         Remote-Tracking Branch       Remote Branch
   main         ←────→  origin/main          ←────→  origin's main
   feature      ←────→  origin/feature       ←────→  origin's feature

Quando um ramo local segue um ramo remoto:
   
   * o `git push` sabe para onde enviar as alterações;
   * o `git pull` sabe de onde obter as alterações;
   * o `git status` mostra o seu avanço ou atraso em relação ao ramo remoto.

#####################################################################################
ATIVAR O TRACKING

>Ao Clonar
Ao clonar um repositório, a `main` é configurada automaticamente para acompanhar a `origin/main`:

   $ git clone https://github.com/user/repo.git
   $ cd repo

   $git status
   # Na branch main
   # A tua branch está atualizada com 'origin/main'.

>Ao Enviar (Push) uma Nova Branch
Utiliza `-u` (ou `--set-upstream`) para configurar o acompanhamento:

   $ git push -u origin feature

Agora, a `feature` acompanha a `origin/feature`.

>Para Branches Existentes

   # Definir a upstream para a branch atual
   $ git branch --set-upstream-to=origin/feature

   # Forma abreviada
   $ git branch -u origin/feature

>Ao Mudar (Checkout) para Branches Remotas

   # Acompanhamento automático se o nome da branch coincidir
   $ git checkout feature
   # Se a origin/feature existir, a 'feature' local irá acompanhá-la
   
   # Ou explicitamente
   $ git checkout -b feature origin/feature

#####################################################################################
VER TRACKING INFO

>Usando `git branch` com a `flag` Verbose:
   
   $ git branch -vv

   OUTPUT:

   * main      abc123 [origin/main] Latest commit message
     feature   def456 [origin/feature: ahead 2] Add new feature
     bugfix    789abc [origin/bugfix: behind 3] Fix bug
     local     111222 Work in progress  # No tracking (no brackets)

Os parenteses retos mostram:
* Qual o branch remoto que é rastreado
* Quantos commits está adiantado/atrasado

>Usando `git status`:

   $ git status

Mostra a tracking info:

   On branch feature
   Your branch is ahead of 'origin/feature' by 2 commits.
     (use "git push" to publish your local commits)

>Usando `git remote show`:

   $ git remote show origin

Mostra quais *branches* locais acompanham que *branches* remotos.


#####################################################################################
ADIANTADO E ATRASADO

Quando o seu *branch* local e o *branch* remoto divergiram:

   git status
   # A sua ramificação e a 'origin/main' divergiram,
   # apresentando 2 e 3 commits diferentes, respetivamente.

   
   Local main:   A ← B ← C ← D ← E        (adiantado 2)
                         \
   origin/main:           F ← G ← H       (atrasado 3)


Verifica as contagens específicas:
   
   # Commits à frente da origem
   git rev-list --count origin/main..main
   
   # Commits atrás da origem
   git rev-list --count main..origin/main
   
   # Ambos
   git rev-list --left-right --count main...origin/main
   # Resultado: 2    3  (2 à frente, 3 atrás)

#####################################################################################
ALTERAR OU REMOVER TRACKING

>Alterar o que um *branch* acompanha (tracking)

   $ git branch -u origin/other-branch

>Remover o tracking

   $ git branch --unset-upstream

>Alterar para um *branch* específico
   
   $ git branch -u origin/main feature

#####################################################################################
TRACKING E O PUSH/PULL

>Sem Tracking
Tem de especificar o repositório remoto e a ramificação:

   $ git push origin feature
   $ git pull origin feature

>Com Tracking
Basta utilizar os comandos diretamente:

   $ git push
   $ git pull

O Git sabe para onde enviar (push) e de onde obter (pull) as alterações.

#####################################################################################
TRACKING DE BRANCHES QUE AINDA NÃO EXISTEM

Quando cria um novo ramo e pretende enviá-lo para o repositório remoto:

   # Criar ramo
   $ git checkout -b new-feature
   
   # Enviar e configurar o seguimento num único comando
   $ git push -u origin new-feature

#####################################################################################
FETCHING E TRACKING

Após efetuar *fetch*, aparecem novos *branches* remotos:
   
   $git fetch origin
   
   $ git branch -r
   # origin/main
   # origin/feature
   # origin/new-branch  (novo!)

>Para trabalhar neste novo *branch*:
   
   # Tracking automático se os nomes coincidirem
   git checkout new-branch
   
   # Ou explicitamente
   git checkout -b new-branch origin/new-branch

#####################################################################################
CONFIGURAÇÃO DO UPSTREAM

O tracking é armazenado em `.git/config`:

   [branch "feature"]
       remote = origin
       merge = refs/heads/feature

Pode visualizá-lo com:

   $ git config --get branch.feature.remote
   # origem
   
   $ git config --get branch.feature.merge
   # refs/heads/feature

#####################################################################################
CONFIGURAÇÃO PREDEFINIDA DE PUSH

Pode configurar o comportamento predefinido do *push*:
   
   # Enviar a *branch* atual para a sua *branch* remota associada
   $ git config --global push.default current
   
   # Enviar apenas se existir uma *upstream* definida (predefinição desde o Git 2.0)
   $ git config --global push.default simple
   
   # Enviar todas as *branches* correspondentes
   $ git config --global push.default matching

========================================================================================================================================================================================
INTRODUÇÃO AO GITHUB

O GitHub é a maior plataforma do mundo para alojar e colaborar em repositórios Git. 
Acrescenta funcionalidades poderosas ao Git que facilitam a colaboração.

>O que é o GitHub?

O GitHub é uma plataforma baseada na web que disponibiliza:
   * Alojamento de repositórios: Armazene os seus repositórios Git na nuvem
   * Ferramentas de colaboração: Trabalhe em código com equipas
   * Funcionalidades sociais: Siga programadores, adicione projetos aos favoritos (*star*)
   * Gestão de projetos: *Issues* (questões/tarefas), projetos, marcos (*milestones*)
   * Automação: GitHub Actions para CI/CD
   * Documentação: Wikis, visualização de ficheiros README


Git	                           |  GitHub
---------------------------------------------------------------------
Software de controlo de versões	|  Plataforma de alojamento na nuvem
Corre no seu computador	         |  Corre na nuvem
Ferramenta de linha de comandos	|  Interface web + API
Gratuito, *open source*	         |  Nível gratuito + planos pagos
Funciona *offline*	            |  Requer ligação à Internet

Pode utilizar o Git sem o GitHub (recorrendo ao GitLab, Bitbucket ou a uma solução alojada por si), mas a maioria dos programadores utiliza o GitHub.


>Repositório

Um repositório no GitHub contém:
   * Os ficheiros do seu projeto
   * O histórico completo do Git
   * Problemas e discussões
   * Pedidos de *Pull*
   * Definições do projeto

#####################################################################################
PÁGINA DE REPOSITÓRIO

┌─────────────────────────────────────────────────────────┐
│  owner/repository                          Star  Fork   │
├─────────────────────────────────────────────────────────┤
│  Code  Issues  Pull requests  Actions  Projects  Wiki   │
├─────────────────────────────────────────────────────────┤
│  main ▼  |  branches  |  tags  |  Go to file  |  Code ▼ │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📁 src/                                                │
│  📁 tests/                                              │
│  📄 README.md                                           │
│  📄 package.json                                        │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  README.md                                              │
│  ─────────────────────────                              │
│  # Project Name                                         │
│  Description of the project...                          │
└─────────────────────────────────────────────────────────┘

>Separadores Principais:

Separador	   |  Objetivo
--------------------------------------------------------------
Código	      |  Explorar ficheiros, ver o README
Problemas	   |  Relatos de erros, pedidos de funcionalidades
Pedidos *pull*	|  Propostas de alteração de código
Ações	         |  Fluxos de trabalho de CI/CD
Projetos	      |  Quadros Kanban, planeamento
Wiki	         |  Documentação
Segurança	   |  Alertas de vulnerabilidades
Informações	   |  Análises, gráficos
Definições	   |  Configuração do repositório


>Forks
Um *fork* é uma cópia pessoal de um repositório de outra pessoa:
   * Cópia completa na sua conta
   * Possibilidade de efetuar alterações livremente
   * Utilizado para contribuir para projetos


>Watch
Receba notificações sobre a atividade no repositório:
   * A participar: *Issues*/*PRs* em que está envolvido
   * Toda a atividade: Todas as *issues*, *PRs* e *commits*
   * Ignorar: Sem notificações
   * Personalizado: Escolha o que pretende acompanhar

#####################################################################################
LINHAS DE COMANDO GITHUB

O GitHub disponibiliza uma ferramenta de linha de comandos (CLI) chamada `gh`:

   # Instalar (macOS)
   $ brew install gh
   
   # Autenticar
   $ gh auth login
   
   # Criar repositório
   $ gh repo create my-project --public
   
   # Clonar repositório
   $ gh repo clone owner/repo
   
   # Criar issue
   $ gh issue create --title "Bug" --body "Descrição"
   
   # Criar PR
   $ gh pr create --title "Funcionalidade" --body "Descrição"

========================================================================================================================================================================================
CRIAR REPOSITÓRIOS NO GITHUB

>Criar um Novo Repositório

Através da Interface Web:
   * Clique no botão + no canto superior direito
   * Selecione "Novo repositório"
   * Preencha os detalhes:

Campo	               |  Descrição
----------------------------------------------------------------------
Nome do repositório	|  Nome compatível com URLs (p. ex., meu-projeto)
Descrição	         |  Breve explicação (opcional)
Visibilidade	      |  Público ou Privado
Inicializar	         |  Adicionar README, .gitignore, licença


>Nomenclatura de Repositórios

Bons nomes são:
   * Em minúsculas e com hífenes: meu-projeto-fantastico
   * Descritivos: react-todo-app
   * Concisos: blog-api

Evite:
   * Espaços (utilize hífenes em vez disso)
   * Caracteres especiais
   * Nomes genéricos, como projeto1

#####################################################################################
OPÇÕES DE INICIALIZAÇÃO

>README.md

Um ficheiro README é a primeira coisa que os visitantes veem:

   # Nome do Projeto

   Breve descrição do que este projeto faz.

   ## Instalação
   
   ```bash
   npm install my-project
   ```
   
>Licenciamento

O GitHub disponibiliza modelos para diferentes linguagens/frameworks:

   ### Licença
   
   Licenças comuns:
   
   | Licença | Descrição |
   |---------|-------------|
   | **MIT** | Permite qualquer utilização, mantendo o aviso de licença |
   | **Apache 2.0** | MIT + proteção de patentes |
   | **GPL v3** | As obras derivadas devem ser também de código aberto (open source) |
   | **BSD** | Semelhante à MIT |
   | **Unlicense** | Domínio público |
   
   Escolha com cuidado — a licença determina a forma como outros podem utilizar o seu código.
   
   ## Criar a partir de um Projeto Existente
   
   ### Enviar (Push) um Repositório Local Existente
   
   Se tiver um repositório Git local:
   
   ```bash
   # Crie um repositório vazio no GitHub (sem README/gitignore)
   
   # Adicione o repositório remoto
   git remote add origin https://github.com/username/repo.git
   
   # Envie (Push)
   git push -u origin main
   ```

>Importar de Outro Serviço

O GitHub pode importar de:
   * GitLab
   * Bitbucket
   * Outros serviços de alojamento Git


>Criar a partir de um modelo
Alguns repositórios estão assinalados como modelos:
   * Aceda ao repositório-modelo
   * Clique em "Use this template"
   * Selecione "Create a new repository"
   * Dê um nome ao seu novo repositório

O seu repositório terá os mesmos ficheiros, mas um histórico Git novo.

>Transformar o seu repositório num modelo:

Definições → Geral → Selecione "Template repository"

#####################################################################################
OPÇÔES DE REPOSITÓRIO

>Após a Criação
Navegue até ao separador Configurações:

   Configuração   |  Propósito
   -----------------------------------------------------
   General        |  Nome, visibilidade, recursos
   Collaborators  |  Adicionar membros da equipa
   Branches       |  Regras de proteção
   Pages          |  Hospedar site estático
   Secrets        |  Variáveis ​​de ambiente para Ações


>Proteção de Branches
Proteger branches importantes:

   Ramo: main
   Regras:
   ✓ Exigir pull request antes de fundir
   ✓ Exigir aprovações: 1
   ✓ Exigir que as verificações de estado sejam aprovadas
   ✓ Exigir que as branches estejam atualizadas

>Recursos a Ativar/Desativar
   * Issues
   * Wiki
   * Projetos
   * Discussões
   * Patrocínio

#####################################################################################
VISIBLIDADE DO REPOSITÓRIO

>Alterar a Visibilidade:

Definições → Geral → Zona de Perigo → Alterar visibilidade
⚠️ Aviso: Tornar público um repositório privado expõe todo o histórico!

>Opções de Visibilidade:

Opção	    | Caso de Uso
--------------------------------------------------
Público	 | Código aberto, projetos de portfólio
Privado	 | Projetos de trabalho, código sensível

#####################################################################################
TRABALHAR COM O NOVO REPOSITÓRIO

>Clonar para o sistema local:
   
   # HTTPS
   $ git clone https://github.com/username/repo.git
   
   # SSH
   $ git clone git@github.com:username/repo.git
   
   # GitHub CLI
   $ gh repo clone username/repo

>Configuração inicial após clonagem

   $ cd repo

   # Verificar repositório remoto
   $ git remote -v
   
   # Iniciar o trabalho
   git checkout -b feature
   # ... fazer alterações ...
   git commit -m "Adicionar funcionalidade"
   git push -u origin feature

#####################################################################################
CRIAR REPOSITÓRIOS DE UM ORGANIZAÇÃO

Para equipas/empresas:

1. Mudar para o contexto da organização
2. Crie o repositório normalmente
3. Defina os acessos da equipa:
   * Administrador
   * Manutenção
   * Escrita
   * Triagem
   * Ler


#####################################################################################
BOAS PRÁTICAS DE REPOSITÓRIO

>Inclua estes ficheiros:
   
   ├── README.md                      # Documentação do projeto
   ├── LICENSE                        # Como outros o podem usar
   ├── .gitignore                     # Ficheiros a excluir
   ├── CONTRIBUTING.md                # Como contribuir
   ├── CODE_OF_CONDUCT.md             # Código de conduta
   ├── CHANGELOG.md                   # Histórico de versões
   └── .github/
       ├── ISSUE_TEMPLATE/
       ├── PULL_REQUEST_TEMPLATE.md
       └── workflows/                 # Ações do GitHub


>Estrutura de um bom README:
   * Título e emblemas
   * Descrição: O quê, porquê
   * Instalação: Como configurar
   * Utilização: Exemplos básicos
   * API/Documentação: Ligação ou detalhes
   * Contribuir: Como ajudar
   * Licença: Termos legais

#####################################################################################
ARQUIVAR E DELETAR

>Arquivar

Definições → Zona de Perigo → Arquivar

   * Torna o repositório apenas de leitura
   * Mantém todo o histórico
   * Útil para projetos obsoletos

>Eliminar

Definições → Zona de Perigo → Eliminar

   * ⚠️ Permanente – não pode ser anulado
   * Introduza o nome do repositório para confirmar


========================================================================================================================================================================================
CLONAR E FAZER FORK
Existem duas formas de obter uma cópia de um repositório: 
- clonar (para os seus próprios repositórios ou para trabalhar localmente)
- fazer um *fork* (para contribuir para repositórios de terceiros).


#####################################################################################
CLONAR REPOSITÓRIOS

A clonagem cria uma cópia local de um repositório remoto.

>Clonagem Básica

   # HTTPS
   $ git clone https://github.com/owner/repository.git
   
   # SSH (recomendado)
   $ git clone git@github.com:owner/repository.git
   
   # GitHub CLI
   $ gh repo clone owner/repository

>O que a Clonagem Faz
   * Cria um diretório com o nome do repositório
   * Transfere todos os ficheiros e o histórico
   * Configura o *remote* `origin` a apontar para a origem
   * Faz *checkout* da *branch* predefinida


>Opções de Clonagem

   # Clonar para uma pasta específica
   $ git clone https://github.com/owner/repo.git my-folder
   
   # Clonar uma *branch* específica
   $ git clone -b develop https://github.com/owner/repo.git
   
   # Clonagem superficial (*shallow clone* – apenas o histórico recente)
   $ git clone --depth 1 https://github.com/owner/repo.git
   
   # Clonar com submódulos
   $ git clone --recursive https://github.com/owner/repo.git

>Após a Clonagem
   
   $ cd repository
   
   # Ver o *remote*
   $ git remote -v
   # origin  https://github.com/owner/repository.git (fetch)
   # origin  https://github.com/owner/repository.git (push)
   
   # Ver as *branches*
   $ git branch -a
   
   # Começar a trabalhar
   $ git checkout -b my-feature

#####################################################################################
FAZER FORK DE REPOSITÓRIOS

Um *fork* é uma cópia pessoal, no GitHub, de um repositório pertencente a outra pessoa.

>Porquê fazer um *fork*?

Caso de uso	      | Descrição
----------------------------------------------------------------------
Contribuir	      | Efetuar alterações para propor a sua integração
Experimentar	   | Testar ideias sem afetar o original
Ponto de partida	| Utilizar como base para o seu próprio projeto
Arquivar	         | Guardar uma cópia de código importante


>Como fazer um *fork*:
   1. Aceda ao repositório no GitHub
   2. Clique no botão *Fork*
   3. Escolha onde criar o *fork* (na sua conta ou numa organização)
   4. Aguarde que o GitHub copie o repositório


>*Fork* vs. *Clone*

*Fork*	                |  *Clone*
-------------------------------------------------------------
Cria uma cópia no GitHub |	 Cria uma cópia no seu computador
Reside na nuvem	       |  Reside localmente
Ligado ao original	    |  Apenas transfere os ficheiros
Para contribuir	       |  Para trabalho local

Fluxo de trabalho típico: fazer um *fork* no GitHub e, de seguida, clonar esse *fork* para o sistema local.


#####################################################################################
FLUXO DE TRABALHO DO FORK

>Passo 1: Criar um *fork* no GitHub

   Clique em "Fork" no repositório original.


>Passo 2: Clonar o seu *fork*
   
   $ git clone git@github.com:your-username/repository.git
   $ cd repository


>Passo 3: Adicionar o remoto *upstream*

   $ git remote add upstream https://github.com/original-owner/repository.git
   
   $ git remote -v
   # origin    git@github.com:your-username/repository.git (fetch)
   # origin    git@github.com:your-username/repository.git (push)
   # upstream  https://github.com/original-owner/repository.git (fetch)
   # upstream  https://github.com/original-owner/repository.git (push)


>Passo 4: Manter o seu *fork* atualizado

   # Obter atualizações do repositório original
   $ git fetch upstream
   
   # Fazer *merge* na sua *branch* principal (main)
   $ git checkout main
   $ git merge upstream/main
   
   # Fazer *push* para o seu *fork*
   $ git push origin main
   

>Passo 5: Efetuar alterações

   # Criar uma *branch* para a funcionalidade/correção
   $ git checkout -b fix-typo
   
   # Efetuar alterações
   # ...
   
   # Fazer *push* para o seu *fork*
   $ git push -u origin fix-typo

>Passo 6: Criar um *Pull Request*

No GitHub, crie um *Pull Request* (PR) a partir da *branch* do seu *fork* para o repositório original.


#####################################################################################
SINCRONIZAR UM FORK

>Via Linha de Comandos

   # Obter alterações do repositório original (upstream)
   $ git fetch upstream
   
   # Fazer *merge* no seu *branch*
   $ git checkout main
   $ git merge upstream/main
   
   # Fazer *push* para o seu *fork*
   $ git push origin main


>Via Interface do GitHub

   1. Aceda ao seu fork no GitHub
   2. Clique no botão "Sync fork"
   3. Clique em "Update branch"


>Resolver Conflitos de Sincronização

Se o seu fork tiver divergido:

   # Obter alterações do repositório original (upstream)
   $ git fetch upstream
   
   # Faça *rebase* das suas alterações sobre o repositório original (upstream)
   $ git checkout main
   $ git rebase upstream/main
   
   # Faça *push* forçado (apenas do seu fork!)
   git push --force origin main

#####################################################################################
QUANDO CLONAR VS FAZER FORK

>Clonar quando:
   * É o seu próprio repositório
   * Tem acesso direto para *push*
   * Apenas pretende uma cópia local para consulta
   * Está a trabalhar num projeto de equipa privado

>Fazer um *fork* quando:
   * Pretende contribuir para o projeto de outra pessoa
   * Não tem acesso para *push*
   * Pretende ter a sua própria cópia para efetuar alterações
   * Pretende propor alterações através de um *pull request*

#####################################################################################
LINHA DE COMANDOS DO GITHUB PARA CLONAR E FAZER FORK

   # Clonar um repositório
   $ gh repo clone owner/repo
   
   # Fazer *fork* and clonar numa única linha
   $ gh repo fork owner/repo --clone
   
   # Fazer *fork* sem clonar
   $ gh repo fork owner/repo
   
   # Clonar o seu próprio repositório
   $ gh repo clone my-repo

>Submódulos

Alguns repositórios contêm outros repositórios:

   # Clonar com submódulos (recursivamente)
   $ git clone --recursive https://github.com/owner/repo.git
   
   # Inicializar submódulos após a clonagem
   $ git submodule init
   $ git submodule update
   
   # Atualizar submódulos
   $ git submodule update --remote


>Repositórios Grandes

Para repositórios muito grandes:

   # Clonagem superficial (mais rápida, menos histórico)
   $ git clone --depth 1 https://github.com/owner/large-repo.git
   
   # Mais tarde, obter mais histórico, se necessário
   $ git fetch --unshallow
   
   # Clonagem parcial (Git 2.22+)
   $ git clone --filter=blob:none https://github.com/owner/large-repo.git
   
#####################################################################################
RESOLUÇÃO DE PROBLEMAS

>Problemas de autenticação

   # Se o HTTPS solicitar palavra-passe, utilize o token
   $ git clone https://token@github.com/owner/repo.git
   
   # Ou mude para SSH
   $ git remote set-url origin git@github.com:owner/repo.git


>Permissão negada
   * Verifique se a chave SSH foi adicionada ao GitHub
   * Verifique as permissões de acesso ao repositório
   * Utilize HTTPS com token de acesso pessoal

>Clonagem lenta
   * Utilize clonagem superficial: `--profundidade 1`
   * Clone apenas o branch específico
   * Verifique a ligação de rede

#####################################################################################
SUMÁRIO

* Clone: ​​Cria uma cópia local para trabalhar
* Fork: Cria uma cópia no GitHub para contribuir
* Utilize SSH para autenticação sem palavra-passe
* Adicione o *remote* *upstream* para acompanhar o repositório original
* Mantenha os *forks* sincronizados com o *upstream*
* Utilize *clones* superficiais (*shallow clones*) para transferências mais rápidas
* O fluxo de trabalho com *forks* é essencial para contribuir para projetos de código aberto


========================================================================================================================================================================================
PEDIDOS DE PULL

Os *pull requests* (PRs) são a forma de propor alterações no GitHub. 
Constituem o centro do desenvolvimento colaborativo, permitindo a revisão de código, a discussão e a realização de testes automatizados antes das alterações serem integradas.

>O que é um *pull request*?

Um *pull request* diz: "Tenho alterações na minha *branch* que gostaria de integrar na tua *branch*."


   Your Branch (feature)     →     Target Branch (main)
          ↓                                 ↓
      Your commits                 Request to merge
      awaiting review                  into main


Apesar do nome, na verdade está a pedir ao responsável pela manutenção que faça *pull* as suas alterações para o *branch* deles.

#####################################################################################
CRIAR UM PULL REQUEST

>A partir da interface web do GitHub

1- Envie a sua *branch* para o GitHub
2- Aceda ao repositório
3- Clique em "Compare & pull request" (surge após o envio)
4- Ou: separador *Pull requests* → *New pull request*


>A partir da linha de comandos do GitHub

   # Criar um PR interativamente
   $ gh pr create
   
   # Criar um PR com título e corpo
   $ gh pr create --title "Adicionar sistema login" --body "Descrição aqui"
   
   # Criar e abrir no browser
   $ gh pr create --web

#####################################################################################
COMPONENTES DE UM PULL REQUEST

>Título

Resumo breve e descritivo:

   ✅ "Adicionar autenticação de utilizador com JWT"
   ✅ "Corrigir fuga de memória no processador de imagens"
   ❌ "Alterações"
   ❌ "Corrigir erro"

>Descrição

Explicar o quê e porquê:

   ## Resumo
   Breve descrição do que este PR realiza.
   
   ## Alterações
   - Adicionado *endpoint* de início de sessão
   - Criado o modelo de Utilizador
   - Adicionado *middleware* de autenticação
   
   ## Testes
   Como testar estas alterações:
   1. Executar `npm test`
   2. Tentar iniciar sessão com credenciais de teste
   
   ## Problemas Relacionados
   Fecha o #123

>Etiquetas (Labels)

Categorizar o seu PR:

   * bug, feature, enhancement
   * documentation, refactor
   * breaking-change, needs-review

>Reviewers

Pedir que determinadas pessoas revejam o seu código

>Responsáveis (Assignees)

Quem é responsável pelo Pull Request

>Problemas relacionados

Ligar a problemas relacionados:

   * "Fecha a #123" (fecha automaticamente ao efetuar o *merge*)
   * "Corrige a #456"
   * "Relacionada com a #789"

#####################################################################################
CICLO DE VIDA DE UM PULL REQUEST

   1. Create Branch
          ↓
   2. Make Commits
          ↓
   3. Push to GitHub
          ↓
   4. Create PR ←────────────────┐
          ↓                      │
   5. CI Checks Run              │
          ↓                      │
   6. Code Review ─── Requested Changes
          ↓
   7. Approval
          ↓
   8. Merge
          ↓
   9. Delete Branch

#####################################################################################
VERIFICAÇÃO DE ESTADO DE UM PULL REQUEST

O GitHub pode executar verificações automatizadas:
   
   Verificação	   | Objetivo
   -----------------------------------------------------------
   Testes de CI	| Executar testes automatizados
   Linting	      | Verificar o estilo do código
   Compilação	   | Verificar se a compilação é bem-sucedida
   Segurança	   | Procurar vulnerabilidades
   Cobertura	   | Verificar a cobertura de testes

Os PRs podem exigir a conclusão bem-sucedida de verificações antes da integração (merge).


#####################################################################################
VER UM PULL REQUEST

>Separador Ficheiros Alterados

   Apresenta os diffs:
   
   * Verde: Linhas adicionadas
   * Vermelho: Linhas removidas
   * Amarelo: Ficheiros modificados

>Separador Conversa

   * Descrição
   * Comentários e discussão
   * Resumos da revisão
   * Estados das verificações

>Separador Commits

   Lista de todos os *commits* no PR.

>Separador Verificações

   Estado das verificações automatizadas.



#####################################################################################
ATUALIZAR UM PULL REQUEST

>Adicionar mais *commits*

Basta fazer *push* de mais *commits* para a mesma *branch*:

   # Efetuar alterações
   $ git add .
   $ git commit -m "Incorporar feedback da revisão"
   $ git push

O *Pull Request* (PR) é atualizado automaticamente.

>Manter-se a par da *branch* base

Se a *branch* de destino contiver novos *commits*:

   # Abordagem com *merge*
   $ git fetch origin
   $ git checkout feature
   $ git merge origin/main
   $ git push
   
   # Abordagem com *rebase* (histórico mais limpo)
   $ git fetch origin
   $ git checkout feature
   $ git rebase origin/main
   $ git push --force-with-lease


#####################################################################################
OPÇÕES DE MERGE

>Merge Commit

   main:    ─────────────M
                        /
   feature: ───────────

Preserva a história completa com *merge commit*


>Squash e merge

   main:    ─────────────S (single commit)

Combina todos os *Pull Requests* num só


>Rebase e Merge

   main:    ─────────────A'─B'─C' (rebased commits)

Aplica os *commits* linearmente sem fazer *merge commit*


#####################################################################################
FECHAR PULL REQUESTS

>Merge

Clique em "Merge pull request" (Integrar pull request) quando este estiver aprovado e as verificações tiverem passado.


>Fechar sem efetuar *merge*

Para pull requests (PRs) que não serão integrados:

   * Clique em "Close pull request" (Fechar pull request)
   * Deixe um comentário a explicar o motivo


>Rascunho → Pronto

Para PRs em estado de rascunho, clique em "Ready for review" (Pronto para revisão) quando terminar.


#####################################################################################
BOAS PRÁTICAS

>Mantenha os PRs Pequenos
   * Mais fáceis de rever
   * Mais rápidos de integrar
   * Menor risco
   * Tente manter as alterações abaixo das 400 linhas.

>Uma Tarefa por PR
Cada PR deve focar-se numa única tarefa lógica:
   * Uma funcionalidade
   * A correção de um erro (bug)
   * Uma refatorização

>Escreva Boas Descrições
Ajude os revisores a compreender:
   * Que alterações foram feitas
   * Por que motivo foram feitas
   * Como testar

>Responda ao Feedback
   * Aborde todos os comentários
   * Explique as suas decisões
   * Esteja aberto a sugestões


========================================================================================================================================================================================
REVISÃO DE CÓDIGO

A revisão de código é uma parte fundamental do desenvolvimento de software. 
Deteta erros, melhora a qualidade do código, promove a partilha de conhecimento e reforça a coesão da equipa.

>Porquê a Revisão de Código?

   Benefício	               | Descrição
   ------------------------------------------------------------------------
   Qualidade	               | Detetar erros antes de chegarem a produção
   Partilha de conhecimento	| Aprender com o código uns dos outros
   Consistência	            | Manter as normas de código
   Mentoria	                  | Ajudar os programadores júnior a evoluir
   Documentação	            | Os comentários explicam o "porquê"


#####################################################################################
PROCESSO DE REVISÃO

Enquanto Revisor:

   * Compreenda o contexto: Leia a descrição do *Pull Request* (PR)
   * Analise o panorama geral: A abordagem faz sentido? 
   * Reveja o código: Analise a implementação
   * Teste, se necessário: Obtenha o código e execute-o localmente
   * Deixe *feedback* construtivo: Seja prestável, não ríspido
   * Aprove ou solicite alterações: Tome uma decisão

Enquanto Autor:
   
   * Faça uma autoavaliação: Verifique o seu próprio código
   * Escreva uma boa descrição: Ajude os revisores a compreender
   * Mantenha os *Pull Requests* pequenos: Facilitam a revisão
   * Responda prontamente: Mantenha o processo em andamento
   * Esteja aberto a *feedback*: A revisão de código é um trabalho colaborativo


#####################################################################################
FERRAMENTAS DE REVISÃO NO GITHUB

>Iniciar uma revisão

   * Aceda ao separador "Ficheiros alterados"
   * Clique no + em qualquer linha para adicionar um comentário
   * Selecione "Adicionar comentário individual" ou "Iniciar uma revisão"

>Tipos de revisões

   * Comentário - Feedback geral, sem decisão de aprovação
   * Aprovar - As alterações estão corretas, prontas a integrar
   * Solicitar alterações - É necessário corrigir problemas antes da integração

>Sugerir alterações

Utilize a funcionalidade de sugestão:

   ```suggestion
   const result = items.filter(item => item.active);
   ```

Autores podem aplicar sugestões com um clique.


>Ver commits específicos

Analise commits individuais se o PR contiver muitos:
   - Separador "Commits" → Clique no commit
   - Útil para PRs de grande dimensão


#####################################################################################
O QUE PROCURAR NAS REVISÕES

>Lógica e Correção

   - O código faz o que é suposto fazer?
   - Existem casos limite (*edge cases*) que não são tratados?
   - Poderão existir erros de desvio de uma unidade (*off-by-one errors*)?
   - Os cenários de erro são tratados?

>Segurança
   
   - Validação de dados de entrada (*input*)
   - Riscos de injeção SQL
   - Vulnerabilidades XSS
   - Segredos (credenciais, chaves) no código
   - Problemas de autenticação/autorização

>Performance

   - Ciclos ou cálculos desnecessários
   - Problemas de consultas N+1
   - Fugas de memória
   - Problemas com estruturas de dados de grande dimensão

>Manutenibilidade
   
   - O código é legível?
   - Os nomes são claros e com sentido?
   - Existe documentação adequada?
   - O código é demasiado complexo?

>Testes

   - Existem testes?
   - Os testes cobrem as alterações efetuadas?
   - Os casos limite são testados?
   - Os testes são legíveis?

>Estilo

   - Segue as convenções da equipa
   - Formatação consistente
   - Sem código comentado
   - Sem instruções de debug


#####################################################################################
ESCREVER BONS COMENTÁRIOS

>Seja Específico

   ❌ "Isto está errado."
   ✅ "Isto falhará quando `items` estiver vazio. Considere adicionar uma verificação de `null`."

>Seja Construtivo

   ❌ "Este código é péssimo."
   ✅ "Isto poderia ser simplificado utilizando `reduce()`. Aqui fica um exemplo..."

>Explique o Porquê

   ❌ "Não utilizes `var`."
   ✅ "Utiliza `const` em vez de `var` para evitar reatribuições acidentais e seguir as nossas convenções de ES6."

>Coloque Perguntas

   ❌ "Isto é confuso."
   ✅ "Podes explicar por que razão esta verificação é necessária? Quero garantir que percebo a lógica."

>Reconheça o Bom Código
   
   ✅ "Excelente solução! Está muito mais limpa do que a abordagem anterior."
   ✅ "Muito bem observado no que toca ao tratamento de casos limite."


>Prefixos de comentários

Utilize prefixos para indicar a importância:

|    Prefixo      |                Significado                    |
|-----------------|-----------------------------------------------|
| **nit:**        | Sugestão menor, não bloqueante (nitpick)      |
| **question:**   | Pedido de esclarecimento                      |
| **suggestion:** | Melhoria opcional                             |
| **important:**  | Tem de ser tratado                            |
| **blocking:**   | Impede a integração (merge) até ser corrigido |

Exemplos:

   nit: Considere utilizar *template literals* aqui para melhorar a legibilidade.
   
   blocking: Isto causará uma vulnerabilidade de segurança. É necessário higienizar a entrada do utilizador antes da renderização.


#####################################################################################
ETIQUETA NA REVISÃO

>Para os Revisores

   1. Sejam céleres: Realizem a revisão no prazo de 24 horas, se possível.
   2. Sejam minuciosos: Não se limitem a uma leitura superficial.
   3. Sejam cordiais: Lembrem-se de que existe uma pessoa por detrás do código.
   4. Sejam claros: Apresentem sugestões concretas e acionáveis.
   5. Partam do princípio da boa-fé: Os autores estão a dar o seu melhor.

>Para os Autores
   
   1. Não levem a peito: O *feedback* diz respeito ao código, não a vós.
   2. Respondam a todos os comentários: Mesmo que seja apenas com um "Feito" ou "Recebido".
   3. Expliquem o vosso raciocínio: Se discordarem, discutam o assunto.
   4. Agradeçam aos revisores: Eles estão a ajudar-vos a melhorar.


#####################################################################################
LIDAR COM DESACORDOS

Quando discordar de um feedback:
   
   1. Procure compreender: Coloque questões de esclarecimento
   2. Explique a sua perspetiva: Partilhe o seu raciocínio
   3. Encontre pontos de convergência: Procure um compromisso
   4. Suba a questão, se necessário: Recorra a uma terceira opinião
   5. Documente as decisões: Para referência futura


#####################################################################################
PULL REQUESTS GRANDES

Para *Pull Requests* (PRs) que são necessariamente extensos:

   >Enquanto Autor
      - Adicione documentação adicional
      - Divida em *commits* lógicos
      - Destaque as alterações principais
      - Disponibilize-se para explicar o conteúdo
   
   >Enquanto Revisor
      - Analise *commit* a *commit*
      - Foque-se primeiro nas áreas de maior risco
      - Faça pausas para manter a atenção
      - Utilize a caixa de verificação "visualizado"


#####################################################################################
AUTOMATIZAÇÃO

Automatize o que for possível:
   
   - Linting: Detete automaticamente problemas de estilo
   - Formatação: Prettier, Black, etc.
   - Testes: Execute testes em cada PR
   - Análise de segurança: Detete vulnerabilidades

Isto permite que quem faz a revisão se foque na lógica e no design.


========================================================================================================================================================================================
MODELOS DE PULL REQUESTS

Os modelos de *pull request* ajudam a garantir que todos os *pull requests* incluem as informações necessárias. 
Estes orientam os colaboradores e mantêm a consistência em todo o projeto.

>Porquê utilizar modelos?

   * Consistência - Todos os PR ficam com a mesma estrutura
   * Completude - Não se esquece de informações importantes
   * Eficiência - Há menos trocas de mensagens a pedir detalhes
   * Integração - Os novos colaboradores sabem o que é esperado


#####################################################################################
CRIAR UM MODELO DE PULL REQUEST

>Modelo Único

   Crie um ficheiro numa destas localizações:
      .github/PULL_REQUEST_TEMPLATE.md
      .github/pull_request_template.md
      docs/pull_request_template.md
      PULL_REQUEST_TEMPLATE.md
   
   A localização .github/ é a mais comum.

Exemplo:

   ## Summary
   <!-- Brief description of your changes -->
   
   ## Changes Made
   <!-- List the specific changes -->
   -
   -
   -
   
   ## Type of Change
   <!-- Check all that apply -->
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update
   
   ## Testing
   <!-- How did you test these changes? -->
   - [ ] Unit tests pass
   - [ ] Manual testing performed
   
   ## Checklist
   - [ ] My code follows the project's style guidelines
   - [ ] I have performed a self-review
   - [ ] I have added necessary documentation
   - [ ] My changes don't introduce new warnings
   
   ## Related Issues
   <!-- Link any related issues -->
   Closes #


>Modelos Múltiplos

Para projetos com diferentes tipos de PRs

Estrutura de diretório:

   .github/
   └── PULL_REQUEST_TEMPLATE/
       ├── bug_fix.md
       ├── feature.md
       └── documentation.md


>Utilizar links para modelos

Ao criar um PR, adicione um parâmetro de consulta:
   
   `https://github.com/owner/repo/compare/main...feature?template=feature.md`

Ou utilize o menu pendente de modelos na interface do GitHub.


#####################################################################################
EXEMPLOS DE MODELOS POR TIPO

>Modelo de Elemento
   
   ## Feature Description
   <!-- What does this feature do? -->
   
   ## Motivation
   <!-- Why is this feature needed? -->
   
   ## Implementation Details
   <!-- Key technical decisions -->
   
   ## Screenshots
   <!-- If applicable, add screenshots -->
   
   ## Breaking Changes
   <!-- List any breaking changes -->
   - None
   
   ## Migration Guide
   <!-- If there are breaking changes, how to migrate -->
   
   ## Checklist
   - [ ] Feature is complete
   - [ ] Tests added
   - [ ] Documentation updated
   - [ ] No console.log statements
   - [ ] Ready for review

>Modelo de Bug Fix

   ## Bug Description
   <!-- What was the bug? -->
   
   ## Root Cause
   <!-- What caused it? -->
   
   ## Solution
   <!-- How did you fix it? -->
   
   ## Steps to Reproduce
   <!-- How to reproduce the bug -->
   1.
   2.
   3.
   
   ## Before/After
   <!-- If visual, show before and after -->
   
   ## Testing
   - [ ] Added test to prevent regression
   - [ ] Verified fix locally
   - [ ] Tested edge cases
   
   ## Related Issues
   Fixes #


>Modelo de documentação

   ## Documentation Change
   <!-- What documentation is being updated? -->
   
   ## Reason for Change
   <!-- Why is this change needed? -->
   
   ## Affected Pages
   <!-- List pages that are affected -->
   -
   
   ## Preview Link
   <!-- If applicable, link to preview -->
   
   ## Checklist
   - [ ] Spelling and grammar checked
   - [ ] Links verified
   - [ ] Code examples tested
   - [ ] Images have alt text


#####################################################################################
BOAS PRÁTICAS

>Ser conciso

Não sobrecarregar os contribuidores

❌ Muito longo:

   ## Summary
   ## Background
   ## Motivation
   ## Implementation Details
   ## Technical Decisions
   ## Alternatives Considered
   ## Screenshots
   ## Performance Impact
   ## Security Impact
   ## Breaking Changes
   ## Migration Guide
   ## Documentation
   ## Testing
   ## Deployment Notes
   ## Rollback Plan
   ## Checklist

✅ Apenas o essencial:

   ## Summary
   ## Changes
   ## Testing
   ## Checklist

>Utilizar comentários como guia

   ## Summary
   <!-- 1-2 sentences describing what this PR does -->
   
   ## Testing
   <!-- Describe how you tested. Include steps if complex -->

>Fazer checklists acionáveis/marcáveis

   ## Checklist
   - [ ] Code follows style guide
   - [ ] Tests pass locally
   - [ ] Documentation updated (if needed)
   - [ ] No sensitive data exposed

>Incluir exemplos
   
   ## Commit Message Format
   <!-- Use conventional commits: type(scope): description -->
   <!-- Examples: feat(auth): add login, fix(api): handle null -->



#####################################################################################
SEÇÕES CONDICIONAIS

   Utilize comentários HTML para seções opcionais:
   
   ## Screenshots
   <!-- Delete this section if no UI changes -->
   
   ## Breaking Changes
   <!-- Delete if no breaking changes, otherwise list them -->
   None



#####################################################################################
INTEGRAR COM PROBLEMAS

Ligar o modelo ao modelo de problemas:

   ## Related Issues
   <!--
   Link issues using keywords:
   - Closes #123 (closes when merged)
   - Fixes #456 (same as closes)
   - Relates to #789 (just links)
   -->

#####################################################################################
CONFIGURAÇÃO DE MODELOS

>Impor a Utilização de Modelos

Nas definições do repositório:

   - Exigir descrição no Pull Request
   - Utilizar regras de proteção de *branches*


>Etiquetas Predefinidas
>
Pode sugerir etiquetas nos modelos:

   <!-- Adicione as etiquetas adequadas: bug, feature, docs -->

No entanto, a atribuição automática de etiquetas requer GitHub Actions ou bots.


#####################################################################################
AUTOMATIZAÇÃO COM MODELOS

>Ações de integração do GitHub

Os modelos podem solicitar a automatização:
   
   ## Deployment
   - [ ] Ready for staging deployment
   - [ ] Needs production deployment
   
   <!--
   Check 'Ready for staging' to trigger automatic deployment.
   A maintainer will handle production deployment.
   -->

>Comandos do bot

Alguns projetos utilizam comandos de bot em modelos:
   
   ## Bot Commands
   <!-- Uncomment to use -->
   <!-- /deploy staging -->
   <!-- /run-benchmarks -->


========================================================================================================================================================================================
RASCUNHOS DE PULL REQUESTS

Os *pull requests* em rascunho permitem-lhe partilhar código em desenvolvimento sem solicitar uma revisão completa. 
São ideais para obter *feedback* numa fase inicial, demonstrar a sua abordagem ou colaborar em funcionalidades ainda não concluídas.

>O que é um PR em rascunho?

Um PR em rascunho é assinalado como "não pronto para revisão":
   
   ┌────────────────────────────────────────────┐
   │  🟡 Draft                                  │
   │  This pull request is still a work in      │
   │  progress                                  │
   └────────────────────────────────────────────┘

PRs em rascunho:
   * Não pode ser *merged* acidentalmente
   * Não enviar pedidos de revisão
   * Executar verificações de CI (se configuradas)
   * Pode receber comentários e feedback


#####################################################################################
QUANDO UTILIZAR PRs RASCUNHO

   Cenário	                           | Utilizar Rascunho?
   ---------------------------------------------------------------
   Feedback inicial sobre a abordagem	| ✅
   Trabalho em curso	                  | ✅
   Bloqueado por uma dependência	      | ✅
   Partilha para colaboração	         | ✅
   Executar CI antes de estar pronto	| ✅
   Pronto para revisão completa	      | ❌ Utilizar um PR normal
   Correção rápida e simples	         | ❌ Utilizar um PR normal

#####################################################################################
CRIAR PRs RASCUNHO

>A partir da interface web do GitHub

   1- Envie a sua *branch*
   2- Clique em "Compare & pull request"
   3- Clique na seta em "Create pull request"
   4- Selecione "Create draft pull request"

>A partir da linha de comandos do GitHub

   # Create draft PR
   $ gh pr create --draft
   
   # Create with details
   $ gh pr create --draft --title "WIP: Add user auth" --body "Early implementation"

>Converter um PR existente em rascunho

   1- Aceda ao PR
   2- Clique em "Converter em rascunho" na barra lateral

Nota: Isto remove os pedidos de revisão existentes.


#####################################################################################
BOAS PRÁTICAS DE PRs RASCUNHO

>Títulos Claros

Indique o estado de desenvolvimento:
   
   Em curso: Adicionar autenticação de utilizador
   [Rascunho] Implementar camada de cache
   🚧 Refatorar consultas à base de dados


>Descreva o que pretende

Seja específico quanto ao tipo de feedback que deseja:

   ## Estado
   Este trabalho encontra-se em curso. Procuro:
   
   - [ ] Feedback sobre a abordagem geral
   - [ ] Sugestões para o design da API
   - [ ] Opiniões sobre a estratégia de tratamento de erros

   ## O que está concluído
   - Fluxo básico de autenticação
   - Hashing de palavras-passe
   
   ## O que falta concluir
   - Gestão de sessões
   - Funcionalidade "Lembrar-me"
   - Testes
   
>Utilize Listas de Tarefas

Acompanhe o progresso no âmbito do PR:
   
   ## Progresso
   - [x] Criar modelo de utilizador
   - [x] Adicionar hashing de palavras-passe
   - [ ] Implementar tokens JWT
   - [ ] Adicionar tokens de atualização (*refresh tokens*)
   - [ ] Escrever testes
   - [ ] Adicionar documentação

>Atualize regularmente

Mantenha a descrição do PR atualizada:

   * Assinale as tarefas concluídas
   * Indique impedimentos ou questões
   * Resuma as alterações recentes


#####################################################################################
TRABALHAR COM PRs RASCUNHO

>Obter Feedback

Mesmo numa versão preliminar, pode:
   
   * Solicitar revisões informais a colegas de equipa
   * Mencionar pessoas específicas (usando @) para obter contributos
   * Colocar questões nos comentários

>Executar CI

A maioria dos sistemas de CI funciona com versões preliminares:

   * Detetar problemas de compilação numa fase inicial
   * Executar testes durante o desenvolvimento
   * Verificar a cobertura de código

>Colaborar

Várias pessoas podem efetuar *push* para uma versão preliminar:
   
   # Um colega de equipa adiciona alterações à sua *branch*
   $ git checkout -b feature origin/feature
   
   # Efetuar alterações
   $ git push origin feature

#####################################################################################
CONVERTER PARA PRONTO

Quando o seu trabalho estiver concluído:

>A partir da interface web

   1- Desloque-se até ao fundo do PR
   2- Clique em "Ready for review"
   3- Isto envia notificações aos revisores

>A partir da CLI

   $ gh pr ready

#####################################################################################
FLUXO DE TRABALHO DE PRs RASCUNHO

   ┌─────────────────────────────────────────────────┐
   │                    DRAFT PR                     │
   ├─────────────────────────────────────────────────┤
   │                                                 │
   │  1. Create draft PR early                       │
   │         ↓                                       │
   │  2. Push commits as you work                    │
   │         ↓                                       │
   │  3. Get informal feedback                       │
   │         ↓                                       │
   │  4. Watch CI results                            │
   │         ↓                                       │
   │  5. Complete task list                          │
   │         ↓                                       │
   │  6. Self-review                                 │
   │         ↓                                       │
   │  7. Mark as "Ready for review"                  │
   │         ↓                                       │
   │  8. Formal code review                          │
   │         ↓                                       │
   │  9. Merge                                       │
   │                                                 │
   └─────────────────────────────────────────────────┘


#####################################################################################
PRs RASCUNHO VS BRANCHES

Porquê abrir um *Pull Request* (PR) em rascunho em vez de trabalhar apenas numa *branch*?

PR em rascunho	                        | Apenas *branch*
----------------------------------------------------------------------
Progresso visível	                     | Trabalho oculto
Possibilidade de *feedback* precoce	   | Sem revisão até estar pronto
Execução automática de CI	            | Acionamento manual de CI
Discussão centralizada	               | Comunicação dispersa
Intenção clara de *merge*	            | Destino desconhecido


#####################################################################################
PADRÕES COMUNS

>PRs amontoados (stacked)

Utilize rascunhos para PRs dependentes:

   PR 3: Add UI components (Draft - depends on PR 2)
     ↓
   PR 2: Add API endpoints (Draft - depends on PR 1)
     ↓
   PR 1: Add database models (Ready for review)

>Funcionalidades de Longa Duração

Para funcionalidades que demoram semanas a ser completadas:

   ## Feature: New Dashboard
   
   This is a multi-week effort. Current status:
   
   ### Week 1 (Complete)
   - [x] Data models
   - [x] API design
   
   ### Week 2 (In Progress)
   - [x] Basic API endpoints
   - [ ] Authentication integration
   
   ### Week 3 (Planned)
   - [ ] Frontend components
   - [ ] E2E tests

>Refatorar Código/PRs de proposta

Por vezes, pretende-se obter feedback antes de programar:
   
   ## RFC: New Caching Strategy
   
   This is a proposal PR. The code is a rough prototype.
   I'm looking for feedback on the approach before investing more time.
   
   ### Proposed Approach
   ...
   
   ### Alternatives Considered
   ...
   
   ### Questions for Reviewers
   1. Does this approach make sense?
   2. Any concerns about the cache invalidation strategy?
   3. Should we use Redis or Memcached?

========================================================================================================================================================================================
FLUXO DE TRABALHO DA *BRANCH* DE FUNCIONALIDADES (FEATURE)

Este fluxo de trabalho é um dos mais populares utilizados no Git. É simples, flexivel e funciona bem para equipas de qualquer tamanho.

>Conceito base

Cada funcionalidade ou correção ganha o seu próprio *branch*:
   
   main:     ─────●─────────●─────────●─────
                  ↑         ↑         ↑
   feature-a:     └──●──●──→│         │
                            │         │
   feature-b:               └──●──●──→│
                                      │
   bugfix-x:                          └──●──→


   * `main` está sempre estável/pronta a ser colocada em produção
   * funcionalidades são desenvolvidas de forma isolada
   * *branches* são integradas através de *pull requests*
   * *branches* de funcionalidade são eliminadas após a integração


#####################################################################################
FLUXO DE TRABALHO

>Passo 1: Atualizar a branch `main`

   $ git checkout main
   $ git pull origin main


>Passo 2: Criar uma branch de funcionalidade (*feature branch*)

   $ git checkout -b feature/user-authentication


>Passo 3: Desenvolver

   # Efetuar alterações
   $ git add .
   $ git commit -m "Adicionar formulário de login"
   
   # Mais alterações
   $ git add .
   $ git commit -m "Adicionar validação de palavra-passe"
   
   # Enviar para o repositório remoto
   $ git push -u origin feature/user-authentication


>Passo 4: Manter atualizado

   # Sincronizar periodicamente com a `main`
   $ git fetch origin
   $ git merge origin/main
   # ou
   $ git rebase origin/main


>Passo 5: Criar um *Pull Request*

No GitHub:
   
   1- Abrir um *pull request*
   2- Solicitar revisões
   3- Responder ao *feedback*
   4- Obter aprovação


>Passo 6: *Merge* (Fusão)

Após a aprovação:

   1- Efetuar o *merge* do *pull request* (no GitHub)
   2- Eliminar a *feature branch*


>Passo 7: Limpeza local

   $ git checkout main
   $ git pull origin main
   $ git branch -d feature/user-authentication


#####################################################################################
CONVENÇÕES DE NOMES DE *BRANCHES*
   
   PREFIXO    | CASO DE USO
   -----------------------------------------------
   feature/	  | Novas funcionalidades
   bugfix/	  | Correções de erros
   hotfix/	  | Correções urgentes em produção
   refactor/  | Refatoração de código
   docs/	     | Documentação
   test/	     | Adição de testes

Exemplos:
   feature/user-authentication
   feature/shopping-cart
   bugfix/login-redirect
   hotfix/security-patch
   docs/api-documentation


#####################################################################################
ESTRATÉGIAS DE *MERGE*

>Merge commit

   $ git checkout main
   $ git merge --no-ff feature/user-auth

Preserva o histórico do *branch* com um *merge commit*

   main:     ─────●───────────●───────
                   \         /
   feature:         ●───●───●

>Squash merge

Combina todas os commits de *feature* num só:

   main:     ─────●───────────●───────
                              ↑
                       (all feature commits squashed)

Histórico mais limpo, mas perde commits individuais.


>Rebase e merge

Reaplica commits dentro do *main*:

   main:     ─────●───────────●──●──●──
                              ↑
                       (feature commits rebased)

Histórico linear, como se tivesse sido desenvolvido sequencialmente.

#####################################################################################
BOAS PRÁTICAS

>Mantenha os ramos de curta duração

   * Dias, não semanas
   * Alterações mais pequenas = revisões mais fáceis
   * Menor risco de conflitos de *merge*


>Um único objetivo por ramo

❌ Mau:

   $ git checkout -b feature/auth-and-cart-and-refactor

✅ Bom:
   
   $ git checkout -b feature/authentication
   $ git checkout -b feature/shopping-cart
   $ git checkout -b refactor/database-layer


>Sincronize frequentemente

   # Pelo menos diariamente
   $ git fetch origin
   $ git merge origin/main  # ou rebase

Evita conflitos de *merge* grandes e complexos.


>Eliminar após o *merge*

   # Local
   $ git branch -d feature/completed-feature
   
   # Remoto
   $ git push origin --delete feature/completed-feature

Mantenha a sua lista de ramos organizada.

#####################################################################################
LIDAR COM FUNCIONALIDADES DE DESENVOLVIMENTO LONGO

Para funcionalidades que demorem mais tempo a ser desenvolvidas:

>Opção 1: Integração regular

   # Merge main into feature regularly
   $ git checkout feature/big-feature
   $ git merge origin/main
   # Resolve conflicts if any
   $ git push


>Opção 2: Quebrar em funcionalidades mais pequenas

   feature/auth-models      (fazer merge primeiro)
   feature/auth-api         (fazer merge em segundo)
   feature/auth-ui          (fazer merge em terceiro)


>Opção 3: Bandeiras de funcionalidades (feature flags)

Faça merge de código incompleto atrás de uma bandeira (flag):
   
   if (FEATURE_FLAGS.newAuth) {
     // New authentication code
   } else {
     // Old authentication code
   }

#####################################################################################
QUANDO UTILIZAR ESTAS ESTRATÉGIAS

Adequado para	            |    Menos adequado para
-------------------------------------------------------------------
Equipas pequenas a médias	|   Lançamentos altamente regulamentados
Implementação contínua	   |   Múltiplos lançamentos em paralelo
Aplicações SaaS	         |   Calendários de lançamento complexos
Desenvolvimento ágil       |


========================================================================================================================================================================================
FLUXO DE TRABALHO NO GITFLOW

O Gitflow é um modelo de ramificação robusto, concebido para projetos com lançamentos agendados. 
Oferece uma estrutura rigorosa para a gestão de funcionalidades, lançamentos e correções urgentes.

Utiliza múltiplos *branches* de longa duração:

           hotfix
              ↓
   main  ────●────────────●────────────●────
             ↑            ↑            ↑
             │            │            │
   release   │      ●──●──┘            │
             ↑      ↑                  │
             │      │                  │
   develop ──●──●───●──●──●────────●───┘
                ↑      ↑           ↑
                │      │           │
   feature      ●──●   ●──●──●     │


#####################################################################################
TIPOS DE BRANCHES

Branch	  | Objetivo   	           | Duração
---------------------------------------------------
main	     | Código de produção	     | Permanente
develop	  | Ramo de integração	     | Permanente
feature/*  | Novas funcionalidades	  | Temporário
release/*  | Preparação de lançamento | Temporário
hotfix/*	  | Correções em produção	  | Temporário


#####################################################################################
BRANCHES PRINCIPAIS

>main (ou master)

   * Reflete sempre o estado de produção
   * Recebe *merges* apenas a partir de *release* e *hotfix*
   * Cada *merge* é identificada com uma versão

>develop
   
   * *Branch* principal de integração
   * Reflete as alterações de desenvolvimento mais recentes
   * As funcionalidades (*features*) sofrem *merge* aqui
   * Inicialmente, deriva do ramo *main*


#####################################################################################
BRANCHES DE SUPORTE

>Feature Branches

Derivam de `develop` e fazem *merge* para `develop`

   # Criar feature branch
   $ git checkout develop
   $ git checkout -b feature/user-profile
   
   # Trabalhar na funcionalidade
   $ git commit -m "Add profile page"
   $ git commit -m "Add avatar upload"
   
   # Fazer merge de volta ao *develop*
   $ git checkout develop
   $ git merge --no-ff feature/user-profile
   $ git branch -d feature/user-profile

>Release Branches
   
Derivam de `develop` e fazem *merge* para `develop` e `main`

   # Começar release
   $ git checkout develop
   $ git checkout -b release/1.2.0
   
   # Apenas bug fixes são permitidos aqui
   $ git commit -m "Fix typo in error message"
   $ git commit -m "Update version number"
   
   # Acabar release
   $ git checkout main
   $ git merge --no-ff release/1.2.0
   $ git tag -a v1.2.0 -m "Release 1.2.0"
   
   $ git checkout develop
   $ git merge --no-ff release/1.2.0
   $ git branch -d release/1.2.0

>Hotfix Branches

Derivam de `main` e fazem *merge* para `develop` e `main`

   # Começar hotfix
   $ git checkout main
   $ git checkout -b hotfix/1.2.1
   
   # Corrigir o problema
   $ git commit -m "Fix critical security bug"
   
   # Acabar hotfix
   $ git checkout main
   $ git merge --no-ff hotfix/1.2.1
   $ git tag -a v1.2.1 -m "Hotfix 1.2.1"
   
   $ git checkout develop
   $ git merge --no-ff hotfix/1.2.1
   $ git branch -d hotfix/1.2.1

#####################################################################################
FLUXO COMPLETO

>Iniciar um Projeto

   # Inicializar a partir da main
   $ git init
   $ git commit --allow-empty -m "Commit inicial"
   
   # Criar a branch develop a partir da main
   $ git checkout -b develop
   $ git push -u origin develop
   
>Desenvolvimento Diário

   1. Criar uma *branch* de funcionalidade (feature) a partir da `develop`
   2. Desenvolver e efetuar *commits*
   3. Fazer merge de volta para a `develop`
   4. Eliminar a *branch* de funcionalidade

>Preparar uma Release
   
   1. Criar uma *branch* de lançamento (release) a partir da `develop`
   2. Apenas correções de erros (sem novas funcionalidades)
   3. Atualizar os números de versão
   4. Fazer *merge* para a `main` e criar uma tag
   5. Fazer *merge* de volta para a `develop`
   6. Eliminar a *branch* de lançamento

>Correção de Emergência (Hotfix)
   
   1. Criar uma branch de correção de emergência (hotfix) a partir da main
   2. Corrigir o problema
   3. Fazer merge para a main e criar uma tag
   4. Fazer merge para a develop (ou para a branch de lançamento atual)
   5. Eliminar a branch de correção de emergência


#####################################################################################
FERRAMENTA GIT-FLOW

É uma ferramenta para simplificar comandos Git-Flow:

   # macOS
   $ brew install git-flow
   
   # Ubuntu
   $ apt-get install git-flow
   
   # Windows
   # Já vem com o Git em Windows

Utilização:
   
   # Initialize
   $ git flow init
   
   # Feature
   $ git flow feature start user-profile
   $ git flow feature finish user-profile
   
   # Release
   $ git flow release start 1.2.0
   $ git flow release finish 1.2.0
   
   # Hotfix
   $ git flow hotfix start 1.2.1
   $ git flow hotfix finish 1.2.1


#####################################################################################
GIT-FLOW VS FEATURE BRANCHES

Gitflow	                             | Ramo de funcionalidade
-------------------------------------------------------------------
Múltiplos ramos de longa duração	     | Um único ramo principal
Lançamentos agendados	              | Implementação contínua
Mais estruturado	                    | Mais flexível
Ramos de lançamento para preparação	  | Sem ramos de lançamento
Complexo	                             | Simples


#####################################################################################
QUANDO UTILIZAR GIT-FLOW

Bom para:

   * Produtos com lançamentos agendados
   * Múltiplas versões em produção
   * Processo dedicado de garantia de qualidade (QA) e lançamento
   * Software empresarial
   * Aplicações móveis com avaliações nas lojas

Não é ideal para:
   
   * Implementação contínua
   * Equipas ou projetos de pequena dimensão
   * Aplicações web com implementações frequentes
   * Projetos que requerem simplicidade


#####################################################################################
DESAFIOS COMUNS

>Inferno de Fusões

Ramos de longa duração podem divergir significativamente:

Solução: Fundir o `develop` nos ramos de funcionalidade (*feature branches*) com frequência:

   $ git checkout feature/big-feature
   $ git merge develop


>Complexo para Pequenas Equipas

O Gitflow completo pode ser excessivo:

Solução: Gitflow Simplificado

   * Ignorar *release branches* em lançamentos pequenos
   * Utilizar apenas `main` + `develop` + *feature branches*


>Conflitos *Hotfixes*

Um *hotfix* pode entrar em conflito com o lançamento atual:

Solução: Fazer *merge* do *hotfix* no *release branch*, em vez do `develop`, caso o lançamento esteja em curso.

#####################################################################################
VERSION TAGGING

Fazer sempre *tag* de *releases*:
   
   # Tag ligeiro
   $ git tag v1.2.0
   
   # Tags anotados (recommended)
   $ git tag -a v1.2.0 -m "Release version 1.2.0"
   
   # Fazer push de tags específicas
   $ git push origin v1.2.0
   # ou de todos as tags
   $ git push origin --tags


========================================================================================================================================================================================
TRUNK-BASED DEVELOPMENT

O Trunk-Based Development (TBD) é uma estratégia de ramificação em que os programadores trabalham em ramos de curta duração (ou diretamente no ramo principal) e realizam fusões com frequência. 
Foi concebido para a integração contínua e a implementação rápida.

Princípios Fundamentais

   * Fonte única: Uma ramificação principal (*trunk*)
   * Ramificações de curta duração: De horas a dias, não semanas
   * Integração frequente: Múltiplos *merges* por dia
   * Sempre pronto a lançar: O *trunk* está sempre pronto para ser colocado em produção


   main (trunk):  ──●──●──●──●──●──●──●──●──●──●──
                    ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑
                    │  │  │  │  │  │  │  │  │  │
   branches:        ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
                 (each lives < 1-2 days)

#####################################################################################
COMO FUNCIONA

>equenas Alterações, Fusões Rápidas

   # Criar uma branch de curta duração
   $ git checkout main
   $ git pull
   $ git checkout -b add-logout-button
   
   # Efetuar uma alteração pequena e focada
   # ... editar ficheiros ...
   $ git add .
   $ git commit -m "Adicionar botão de terminar sessão ao cabeçalho"
   
   # Fazer push e criar um PR
   $ git push -u origin add-logout-button
   
   # Merge no próprio dia (após revisão)
   # Depois, eliminar a branch


>Ou Fazer Commit Diretamente

Algumas equipas preferem fazem commits diretamente na main:

   $ git checkout main
   $ git pull
   # Efetuar a alteração
   $ git add .
   $ git commit -m "Corrigir erro de digitação na mensagem de erro"
   $ git push

Isto exige disciplina por parte da equipa e do sistema de CI


#####################################################################################
PRÁTICAS CHAVE

1. *Feature Flags*

Envie funcionalidades incompletas protegidas por *flags*:

   // *Feature flag* no código
   if (featureFlags.newCheckout) {
   return <NewCheckoutFlow />;
   }
   return <OldCheckoutFlow />;
   
Vantagens:
   
   * Integração de trabalho incompleto
   * Lançamento gradual
   * Reversão facilitada
   * Testes A/B

2. *Branches* por abstração

Para grandes mudanças, crie uma camada de abstração:
   
   Passo 1: Criar abstração
   ┌──────────────────────┐
   │  Abstraction Layer   │
   ├──────────────────────┤
   │   Old Implementation │
   └──────────────────────┘
   
   Passo 2: Construir detrás da abstração
   ┌──────────────────────┐
   │  Abstraction Layer   │
   ├──────────────────────┤
   │ Old │ New (disabled) │
   └──────────────────────┘
   
   Passo 3: Mudar para o que foi criado
   ┌──────────────────────┐
   │  Abstraction Layer   │
   ├──────────────────────┤
   │     New (active)     │
   └──────────────────────┘
   
   Remover 4: Remover conteúdo antigo
   ┌──────────────────────┐
   │  New Implementation  │
   └──────────────────────┘


3. CI/CD Forte

Cada *commit* aciona:

   * Testes automatizados
   * *Linting*
   * Verificação da *build*
   * Análises de segurança
   * *Deployment* para o ambiente de *staging*


4. Rever código rapidamente

   * PRs pequenos = revisões rápidas
   * Verificações automáticas reduzem trabalho manual
   * Programação em pares pode substituir revisões formais


#####################################################################################
TRUNK BASED VS GIT-FLOW
   
   Trunk-Based	                  | Gitflow
   -------------------------------------------------------------------------------
   Uma *branch* principal	      | Múltiplas *branches* de longa duração
   *Branches* de curta duração	| *Branches* de funcionalidades de longa duração
   Implementação contínua	      | Lançamentos agendados
   *Feature flags*	            | Ramificações de funcionalidades
   Simples	                     | Complexo
   Exige elevada disciplina	   | Oferece maior estrutura


#####################################################################################
ESTRATÉGIAS DE LANÇAMENTO

>Lançamento contínuo

Cada build nova vai para a produção:
   
   commit → tests → staging → production
            (automatic if green/new)


>Release Branches (se necessário)

Para lançamentos com versões, criar *branches* do *trunk*:
   
   main:      ──●──●──●──●──●──●──●──
                   ↓        ↓
   release:       1.0      1.1
   
*Release branches* apenas recebem *fixes*, não funcionalidades novas.

#####################################################################################
ESCALAR DESENVOLVIMENTO BASEADO EM TRUNK

>Para Equipas Grandes

   * Uma CI robusta é essencial
   * Utilize *feature flags* de forma extensiva
   * Considere uma abordagem de *trunk* à escala, com *branches* de lançamento
   * Testes automatizados a todos os níveis

>Para repositórios únicos/pequenos
   
   # Executar apenas os testes afetados
   $ npm test --affected
   
   # Compilar apenas os pacotes alterados
   $ npm build --affected


>Guias consoante o tamanho das equipas
   
   Dimensão da Equipa	| Abordagem
   ------------------------------------------------------------------------
   1-5	               | Possibilidade de *commits* diretos no *trunk*
   5-20	               | *Branches* de curta duração com *Pull Requests*
   20+	               | *Branches* curtas + CI robusta + *feature flags*

Benefícios:
   
   * Integração mais rápida: Sem o inferno dos *merges*
   * Entrega contínua: Sempre pronto a colocar em produção
   * Complexidade reduzida: Menos *branches* para gerir
   * Colaboração na equipa: Todos veem todas as alterações
   * Feedback rápido: Problemas detetados imediatamente

#####################################################################################
DESAFIOS

>Funcionalidades Incompletas

Solução: *Feature flags* (sinalizadores de funcionalidade)

   // Ocultar funcionalidade incompleta
   if (isFeatureEnabled('new-dashboard')) {
   showNewDashboard();
   }

>Alterações Incompatíveis (*Breaking Changes*)

Solução: Padrão *Expand-Contract* (Expandir-Contrair)

   // Passo 1: Expandir (adicionar o novo, manter o antigo)
   function processPayment(amount, currency = 'USD') { ... }
   
   // Passo 2: Migrar as chamadas
   // ... atualizar todas as chamadas para utilizar a nova assinatura ...
   
   // Passo 3: Contrair (remover o antigo)
   function processPayment(amount, currency) { ... }
   
>Velocidade de Revisão de Código

Solução: *Pull Requests* (PRs) pequenos + automatização

   * Os PRs devem ter < 200 linhas
   * Testes automatizados detetam a maioria dos problemas
   * Programação em pares para alterações complexas


#####################################################################################
FAZER A MUDANÇA

>A partir de *Feature Branches*

   * Reduzir gradualmente a duração das *branches*
   * Introduzir *feature flags*
   * Melhorar o *pipeline* de CI/CD
   * Formar a equipa nestas práticas

>A partir do Gitflow

   * Deixar de criar *release branches*
   * Fazer *merge* da *develop* para a *main*
   * Utilizar apenas a *main* e *branches* de curta duração
   * Adicionar *feature flags* para trabalho incompleto


========================================================================================================================================================================================
FORKING WORKFLOW

O *Forking Workflow* é o padrão para a contribuição em projetos de código aberto. 
Em vez de efetuar *push* para um repositório partilhado, cada programador tem o seu próprio *fork*, realizando contribuições através de *pull requests*.


#####################################################################################
COMO FUNCIONA

   ┌─────────────────────────────────────────────────────────┐
   │                 UPSTREAM (Original Repo)                │
   │                 github.com/org/project                  │
   │                                                         │
   │              ←── Pull Request ←──                       │
   │                                 ↑                       │
   └─────────────────────────────────│───────────────────────┘
                                     │
                       ┌─────────────┴─────────────┐
                       │                           │
   ┌───────────────────┴───────┐   ┌───────────────┴───────┐
   │     YOUR FORK             │   │   THEIR FORK          │
   │  github.com/you/project   │   │  github.com/them/...  │
   │                           │   │                       │
   │      ↑ push    ↓ clone    │   │                       │
   └───────────────────────────┘   └───────────────────────┘
              │
   ┌──────────┴──────────────────────────────────────────────┐
   │                    YOUR LOCAL MACHINE                   │
   │                                                         │
   │  origin → your fork                                     │
   │  upstream → original repo                               │
   └─────────────────────────────────────────────────────────┘


#####################################################################################
GUIA PASSO-A-PASSO

>Passo 1: Criar um *Fork* do Repositório

No GitHub:

   * Aceda ao repositório original
   * Clique no botão "Fork"
   * Escolha a sua conta

Agora tem `github.com/you/project`.


>Passo 2: Clonar o seu *Fork*

   $ git clone git@github.com:you/project.git
   $ cd project


>Passo 3: Adicionar o Repositório Remoto *Upstream*

   $ git remote add upstream https://github.com/org/project.git

   # Verificar os repositórios remotos
   $ git remote -v
   # origin    git@github.com:you/project.git (fetch)
   # origin    git@github.com:you/project.git (push)
   # upstream  https://github.com/org/project.git (fetch)
   # upstream  https://github.com/org/project.git (push)


>Passo 4: Sincronizar com o *Upstream*

Antes de começar a trabalhar:
   
   $ git fetch upstream
   $ git checkout main
   $ git merge upstream/main
   $ git push origin main


>Passo 5: Criar uma *Branch* para a Funcionalidade/Correção

   $ git checkout -b fix-typo-in-readme


>Passo 6: Efetuar Alterações

   # Editar ficheiros
   $ git add README.md
   $ git commit -m "Corrigir erro de digitação na secção de instalação"

>Passo 7: Fazer *push* para o seu *Fork*

   $ git push -u origin fix-typo-in-readme


>Passo 8: Criar um *Pull Request*

No GitHub:

   1- Aceda ao repositório original
   2- Clique em "New pull request"
   3- Clique em "compare across forks"
   4- Selecione o seu *fork* e a *branch*
   5- Crie o *Pull Request*


#####################################################################################
MANTER O SEU FORK ATUALIZADO

>Sincronização Regular

   # Obter alterações do upstream
   $ git fetch upstream

   # Fundir na branch main
   $ git checkout main
   $ git merge upstream/main

   # Enviar para o seu fork
   $ git push origin main

>Sincronizar Branch de Funcionalidade

Se a branch do seu PR ficar desatualizada:

   $ git checkout my-feature
   $ git fetch upstream
   $ git rebase upstream/main
   $ git push --force-with-lease origin my-feature

#####################################################################################
GUIDELINES DE CONTRIBUIÇÃO

A maioria dos projetos tem um ficheiro CONTRIBUTING.md. Leia-o!

Requisitos comuns:

   * Assinar um CLA (Contributor License Agreement)
   * Seguir o estilo de código
   * Incluir testes
   * Atualizar a documentação
   * Assinar os commits

#####################################################################################
FAZER BOAS CONTRIBUIÇÕES

>Antes de Começar

   * Verifique problemas existentes: Evite trabalho duplicado
   * Verifique os *Pull Requests* (PRs) existentes: Alguém poderá já estar a trabalhar nisso
   * Abra um problema (*issue*): Discuta antes de programar (para alterações de maior dimensão)
   * Leia o guia de contribuição: Siga as normas do projeto

>A Contribuição

   * Uma tarefa por PR: Foque-se num único problema
   * Alterações pequenas: Mais fáceis de rever
   * Inclua testes: Se o projeto os tiver
   * Atualize a documentação: Se necessário
   * Siga o estilo: Mantenha a consistência com o código existente

>Descrição do PR

   ## Resumo
   Breve descrição das alterações.
   
   ## *Issues* Relacionadas
   Resolve a #123
   
   ## Alterações
   - Corrigido erro de digitação no README
   - Atualizadas as instruções de instalação
   
   ## Testes
   - [ ] Executados os testes existentes
   - [ ] Adicionados novos testes (se aplicável)
   
   ## Lista de Verificação
   - [ ] Li o ficheiro CONTRIBUTING.md
   - [ ] Segui o estilo de código
   - [ ] Os testes passaram
   - [ ] Documentação atualizada


#####################################################################################
RESPONDER A REVIEWS

Os responsáveis ​​pela manutenção podem solicitar alterações:

   # Efetuar as alterações solicitadas
   $ git add .
   $ git commit -m "Responder à revisão: melhorar a mensagem de erro"
   $ git push

Seja paciente e profissional. Os responsáveis ​​pela manutenção são voluntários!


#####################################################################################
CENÁRIOS COMUNS

>O teu PR tem conflitos

   $ git fetch upstream
   $ git checkout my-feature
   $ git rebase upstream/main
   # Resolve os conflitos
   $ git add .
   $ git rebase --continue
   $ git push --force-with-lease

>O responsável solicita um *squash*

   $ git checkout my-feature
   $ git rebase -i upstream/main
   # Altera 'pick' para 'squash' nos commits a combinar
   # Guarda e edita a mensagem combinada
   $ git push --force-with-lease

>Precisas de atualizar a tua *branch*

   $ git checkout my-feature
   $ git fetch upstream
   $ git rebase upstream/main
   $ git push --force-with-lease

#####################################################################################
BOAS PRÁTICAS DE FORKING

>Mantenha a branch `main` limpa

Não faça commits na `main` do seu *fork*:

   * Utilize *feature branches*
   * A `main` deve espelhar o *upstream*
   * Facilita a sincronização

>Elimine branches integradas (*merged*)

   # Local
   $ git branch -d my-merged-feature
   
   # Remoto
   $ git push origin --delete my-merged-feature

>Utilize nomes descritivos para as *branches*

   fix/issue-123-login-bug
   feature/add-dark-mode
   docs/update-api-reference

#####################################################################################
FORKS MÚLTIPLOS

Se contribuir para muitos projetos:

   # Clonar cada um
   $ git clone git@github.com:you/project-a.git
   $ git clone git@github.com:you/project-b.git
   
   # Cada um tem o seu próprio upstream
   $ cd project-a
   $ git remote add upstream https://github.com/org/project-a.git
   
   $ cd project-b
   $ git remote add upstream https://github.com/other-org/project-b.git


#####################################################################################
SUMÁRIO

   * O *fork* cria a sua cópia pessoal no GitHub
   * Clone o seu fork e adicione o repositório remoto original
   * Sincronizar com o repositório original antes de começar a trabalhar
   * Trabalhar em *branches* de funcionalidades
   * Envie alterações para o seu *fork* e faça pull requests para o repositório original
   * Mantenha o *branch* principal do seu *fork* sincronizado com o repositório original
   * Siga as orientações de contribuição do projeto
   * Seja paciente e profissional com os responsáveis pela manutenção

========================================================================================================================================================================================
REBASING VS MERGING

*Rebasing* e *merging* são duas formas de integrar mudanças entre *branches*. Entender quando aplicar cada método é crucial para manter uma história limpa no Git.

#####################################################################################
DIFERENÇAS

>Merge

Cria um novo *commmit* que combina as duas *branches*:
   
   Antes:
      main:    A ← B ← C
                    \
      feature:       D ← E
      
   Depois do merge:
      main:    A ← B ← C ← ← ← M
                    \       /
      feature:       D ← E ←┘

>Rebase

Reaplica *commits* sobre outro *branch*:

   Antes:
      main:    A ← B ← C
                    \
      feature:       D ← E
   
   Após rebase:
      main:    A ← B ← C
                        \
      feature:           D' ← E'

Os commits D e E são reaplicados como D' e E' sobre o C.


#####################################################################################
QUANDO UTILIZAR CADA

Use Merge quando:

   Cenário                                        | Porquê
   -----------------------------------------------------------------------------------------------
   Integrar branches partilhados                  | Preserva o histórico completo
   Sucursais públicos/partilhados                 | Seguro; não reescreve o histórico
   Quiser visualizar o histórico de um branch     | O commit de merge indica o ponto de integração
   Trabalhar com outras pessoas no mesmo branch   | Gera menos confusão

Utilize o Rebase quando:
   Cenário                                            | Porquê
   -----------------------------------------------------------------------------------------------
   Limpar um branch pessoal                           | Cria um histórico linear
   Antes de realizar o merge de um *feature branch*   | Histórico de *Pull Request* mais limpo
   Atualizar a partir do branch principal (main)      | Evita commits de merge desnecessários
   Quiser um histórico linear                         | Mais fácil de ler


#####################################################################################
REBASE BÁSICO

   # On feature branch
   $ git checkout feature
   $ git rebase main

Isto reaplica `feature` em cima do `main`.

>O que acontece:

   1- O Git encontra o antepassado comum
   2- Guarda os teus *commits* temporariamente
   3- Repõe o estado da *branch* de destino
   4- Reaplica os teus *commits*, um a um
   5- Ficas com novos *commits* (novos *hashes*)


#####################################################################################
FLUXO DE TRABALHO COM REBASE


>Manter a *Branch* de Funcionalidade Atualizada:

   # Na *branch* de funcionalidade
   $ git fetch origin
   $ git rebase origin/main
   
   # *Push* (forçado, uma vez que o histórico foi alterado)
   $ git push --force-with-lease

>Antes de fazer *merge* de um PR

   # Garante que a tua *branch* está atualizada
   $ git checkout feature
   $ git fetch origin
   $ git rebase origin/main
   
   # Resolve eventuais conflitos
   # Depois, faz *push*
   $ git push --force-with-lease
   
   # Agora, o PR está pronto para uma fusão limpa


#####################################################################################
FLUXO DE TRABALHO COM MERGE

>Fundir a *main* na *feature*

   $ git checkout feature
   $ git merge main
   # Resulta num *commit* de fusão

>Fundir a *feature* na *main*

   $ git checkout main
   $ git merge feature
   # ou sem *fast-forward*
   $ git merge --no-ff feature


#####################################################################################
RESOLVER CONFLITOS

>Durante um Rebase

   $ git rebase main
   # CONFLITO!
   
   # Corrija o conflito nos ficheiros
   $ git add conflicted-file.js
   
   # Continue o rebase
   $ git rebase --continue
   
   # Ou cancele, se a situação estiver demasiado confusa
   $ git rebase --abort

>Durante um Merge
   
   $ git merge feature
   # CONFLITO!
   
   # Corrija o conflito
   $ git add conflicted-file.js
   
   # Conclua o merge
   $ git commit


#####################################################################################
REGRA DE OURO DE REBASING

>Nunca fazer *rebase* em *branches* públicos ou partilhados!
   
   # NUNCA faças isto:
   $ git checkout main
   $ git rebase feature  # ❌ Reescreve o histórico da *main*!

>Fazer *rebase* apenas em *branches* que:

   * Sejam estritamente locais
   * Sejam a tua *feature branch* pessoal
   * Não tenham sido partilhadas/*pushed* (ou, caso contrário, terás de fazer um *force push* apenas no TEU *fork*)


#####################################################################################
COMPARAR HISTÓRICOS

>Histórico de *merge*

   git log --oneline --graph
   
   *   e7f8g9h (HEAD -> main) Merge branch 'feature'
   |\
   | * d5e6f7g Add feature part 2
   | * c4d5e6f Add feature part 1
   |/
   * b3c4d5e Previous work
   * a2b3c4d Initial commit

>Histórico de *rebase*

   git log --oneline --graph
   
   * d5e6f7g (HEAD -> main) Add feature part 2
   * c4d5e6f Add feature part 1
   * b3c4d5e Previous work
   * a2b3c4d Initial commit

Linear, sem *commits* de *merge*


#####################################################################################
PULL COM REBASE

Em vez de fazer um *merge* ao efetuar um *pull*:

   # *Pull* predefinido (faz *merge*)
   $ git pull origin main
   
   # *Pull* com *rebase* (mais limpo)
   $ git pull --rebase origin main

Configurar como predefinição:

   $ git config --global pull.rebase true


#####################################################################################
PRÓS E CONTRAS

>Merge

Vantagens:
   * Seguro para branches partilhados
   * Preserva o histórico completo
   * Resolução de conflitos simples (feita de uma só vez)
   * Não destrutivo

Desvantagens:
   * Cria commits de *merge*
   * O histórico pode tornar-se confuso
   * Mais difícil de ler um histórico linear

>Rebase

Vantagens:
   * Histórico limpo e linear
   * Mais fácil de compreender
   * Sem commits de *merge*
   * Melhor para a utilização de *bisect*

Desvantagens:
   * Reescreve o histórico (perigoso se for partilhado)
   * Pode ser confuso para principiantes
   * Exige a resolução de conflitos em cada commit
   * Requer um *force push*


#####################################################################################
CONVENÇÕES DE EQUIPA

>Definir uma estratégia de equipa:

   Estratégia                             | Quando utilizar
   ------------------------------------------------------------------------------
   Mesclar sempre                         | Simples, seguro, funciona para todos
   Sempre rebase                          | Histórico limpo, pessoal disciplinado
   Rebase da *feature*, merge na *main*   | O melhor dos dois mundos


#####################################################################################
SUMÁRIO

* *Merge* combina branches com um commit de fusão
* *Rebase* reproduz commits em cima de outra branch
* *Merge* preserva o histórico, rebase cria um histórico linear
* Nunca fazer *rebase* de *branches* públicas/partilhadas
* Utilize o *rebase* para manter *feature branches* atualizadas
* Utilize o *merge* para integrar *features* no *main*
* Escolha com base nas convenções da equipa e na situação


========================================================================================================================================================================================
REBASE INTERATIVO

O *rebase* interativo é uma ferramenta poderosa para reescrever o histórico de *commits*. 
Pode agrupar, reordenar, editar e até eliminar *commits* antes de partilhar o seu trabalho.


#####################################################################################
O QUE É O REBASE INTERATIVO?

O *interactive rebase* (`git rebase -i`) permite-lhe modificar *commits*:
   
   * *Squash*: Combinar vários *commits* num só
   * *Reword*: Alterar as mensagens dos *commits*
   * *Edit*: Modificar o conteúdo de um *commit*
   * *Reorder*: Alterar a ordem dos *commits*
   * *Drop*: Remover *commits* por completo
   * *Fixup*: Combinar *commits* (*squash*) sem manter a mensagem


#####################################################################################
COMEÇAR COM O REBASE INTERATIVO

   # Rebase os últimos 3 commits
   $ git rebase -i HEAD~3
   
   # Rebase de commit específico (sem o incluir)
   $ git rebase -i abc123
   
   #Rebase para main
   $ git rebase -i main


#####################################################################################
EDITOR INTERATIVO

Ao correr `run git rebase -i HEAD~3`, é aberto um editor:

   pick abc1234 Add user model
   pick def5678 Add user validation
   pick 789abcd Fix typo in user model
   
   # Rebase 123abc4..789abcd onto 123abc4 (3 commands)
   #
   # Commands:
   # p, pick = use commit
   # r, reword = use commit, but edit the commit message
   # e, edit = use commit, but stop for amending
   # s, squash = use commit, but meld into previous commit
   # f, fixup = like "squash", but discard this commit's log message
   # x, exec = run command (the rest of the line) using shell
   # d, drop = remove commit
   #
   # These lines can be re-ordered; they are executed from top to bottom.
   #
   # If you remove a line here THAT COMMIT WILL BE LOST.


#####################################################################################
SQUASHING COMMITS

Combina *múltiplos* commits num só

>Antes:
   pick abc1234 Add user model
   pick def5678 Add user validation
   pick 789abcd Fix typo in user model
   
>Depois (combina tudo no primeiro):
   pick abc1234 Add user model
   squash def5678 Add user validation
   squash 789abcd Fix typo in user model

>Guarda e fecha. Irá surgir um novo editor para escrever a mensagem combinada:

   # This is a combination of 3 commits.
   # This is the 1st commit message:
   
   Add user model
   
   # This is the commit message #2:
   
   Add user validation
   
   # This is the commit message #3:
   
   Fix typo in user model
   
   # Please enter the commit message for your changes.

>Edita para:

   Add user model with validation
   
   - Created User class
   - Added email validation
   - Added password validation

#####################################################################################
USAR FIXUP

Semelhante ao *squash*, mas descarta a mensagem do *commit*:

   pick abc1234 Add user model
   fixup def5678 fix typo
   fixup 789abcd another fix

O resultado contém apenas a mensagem "Adicionar modelo de utilizador".

>Criar *commits* de *fixup*
   
   # Criar uma correção para um *commit* anterior
   git commit --fixup=abc1234
   
   # Mais tarde, aplicar o *autosquash*
   git rebase -i --autosquash main

O Git marca automaticamente os *commits* de correção com *fixup*.


#####################################################################################
EDITAR COMMITS

Pára e modifica um commit:
   
   pick abc1234 Add user model
   edit def5678 Add validation
   pick 789abcd Add tests

O Git pára em `def5678`. É possível:

   # Fazer mudanças
   # ...
   
   # Amendar o commit
   $ git add .
   $ git commit --amend
   
   # Continuar o rebase
   $ git rebase --continue


#####################################################################################
REORDENAR COMMITS

Simplesmente modifica a ordem:

Antes:

   pick abc1234 Third feature
   pick def5678 First feature
   pick 789abcd Second feature

Depois:

   pick def5678 First feature
   pick 789abcd Second feature
   pick abc1234 Third feature


#####################################################################################
ELIMINAR COMMITS

É possível remover um commit por inteiro:

   pick abc1234 Add feature
   drop def5678 Debug code (remove this)
   pick 789abcd Add tests

Ou apenas apaga a linha para o mesmo efeito.


#####################################################################################
FLUXOS DE TRABALHO COMUNS

>Limpar antes de um Pull Request
   
   # Ver os teus commits
   $ git log --oneline main..HEAD
   
   # Rebase interativo
   $ git rebase -i main
   
   # Agrupar commits relacionados
   # Reformular mensagens pouco claras
   # Remover commits de depuração ou de trabalho em progresso (WIP)
   
   # Envio forçado (force push)
   $ git push --force-with-lease

>Combina *commits* WIP (Work-in-progress)

Antes:
   WIP: start feature
   WIP: more work
   WIP: almost done
   Fix bug
   Add tests

Depois:
   Add new feature with tests

>Separar um *commit*

Usa o `edit` para parar num *commit*, e depois:

   # Repor o commit (manter as alterações)
   git reset HEAD~1
   
   # Criar vários commits
   git add part1.js
   git commit -m "Adicionar parte 1"
   
   git add part2.js
   git commit -m "Adicionar parte 2"
   
   # Continuar
   git rebase --continue

#####################################################################################
LIDAR COM CONFLITOS

Durante um *rebase* interativo, poderão surgir conflitos:

   # Corrigir conflitos
   git add conflicted-file.js
   
   # Continuar
   git rebase --continue
   
   # Ou cancelar tudo
   git rebase --abort


#####################################################################################
CONSELHOS DE SEGURANÇA

>Cria um cópia de segurança de um *branch*
   
   $ git branch backup-before-rebase
   $ git rebase -i HEAD~5
   # Se algo correr mal:
   $ git checkout backup-before-rebase

>Utiliza o Reflog

Se cometer um erro:

   # Encontrar o ponto onde estava anteriormente
   $ git reflog
   
   # Repor para esse ponto
   $ git reset --hard HEAD@{5}

>Nunca fazer *rebase* de *commits* que já foram enviados (*pushed*)

A menos que se trate da sua ramificação pessoal e vá efetuar um *force push*.


#####################################################################################
FUNCIONALIDADE AUTO-SQUASH

>Para *squashing* automático:

   # Criar um *commit* para ser incorporado (*squashed*) no abc123
   $ git commit --fixup abc123
   
   # Criar um *commit* com uma mensagem para incorporar (*squash*)
   $ git commit --squash abc123
   
   # Executar *rebase* com *autosquash*
   $ git rebase -i --autosquash main

O Git ordena e marca automaticamente os *commits* do tipo *fixup*/*squash*.

>Configurar como predefinição:

   $ git config --global rebase.autosquash true


#####################################################################################
SUMÁRIO

   * *Rebase* interativo reescreve o histórico de *commits*;
   * Utilize `git rebase -i HEAD~n` para começar;
   * *pick*: Mantem o commit como está
   * *squash/fixup*: Combina com o anterior
   * *reword*: Altera a mensagem
   * *edit*: Pára para modificar
   * *drop*: Remove commit
   * Limpe antes de partilhar (PRs)
   * Nunca efetuar rebase do histórico partilhado/público
   * Utilize `--autosquash` para *commits* de correção(*fixup*)


========================================================================================================================================================================================
SELEÇÃO DE COMMITS

O *cherry-pick* permite aplicar *commits* específicos de uma *branch* noutra, sem fundir a *branch* inteira. 
É como colher cerejas individuais de uma árvore.


#####################################################################################
O QUE É CHERRY-PICKING?

O *cherry-pick* copia um *commit* para a sua *branch* atual:
   
   Antes:
   
   main:    A ← B ← C
                 \
   feature:       D ← E ← F
   
   Depois de fazer cherry-pick de E para main:
   
   main:    A ← B ← C ← E'
                 \
   feature:       D ← E ← F

Nota: E' é um novo *commit* com as mesmas mudanças que E, mas com um *hash* diferente.


#####################################################################################
CHERRY-PICK BÁSICO
   
   # Mudar para o *branch* de destino
   $ git checkout main
   
   # Aplicar um *commit* específico
   $ git cherry-pick abc1234

Isto aplica as alterações do commit `abc1234` ao seu *branch* atual.


#####################################################################################
OPÇÕES DE CHERRY-PICK

>Múltiplos *Commits*

   # Selecionar múltiplos commits
   $ git cherry-pick abc1234 def5678 789abcd
   
   # Selecionar um intervalo (exclui o primeiro commit)
   $ git cherry-pick abc1234..def5678
   
   # Selecionar um intervalo (inclui o primeiro commit)
   $ git cherry-pick abc1234^..def5678

>Sem Criar um Commit

   # Aplicar alterações, mas sem criar um commit
   $ git cherry-pick --no-commit abc1234
   
   # Agora pode modificar ou combinar com outras alterações
   $ git commit -m "Mensagem personalizada"

>Preservar a Autoria Original
   
   # Manter o autor original (comportamento predefinido)
   $ git cherry-pick abc1234
   
   # Adicionar assinatura (sign-off)
   $ git cherry-pick -s abc1234

>Registar o Commit Original

   # Adicionar uma nota sobre o commit original
   $ git cherry-pick -x abc1234
   # Mensagem: "Cherry-picked from commit abc1234"


#####################################################################################
QUANDO UTILIZAR CHERRY-PICK

>Cenário 1: Aplicação de um *hotfix* em várias *branches*

   # A correção encontra-se na *branch* 'develop'
   # abc1234 - Correção de uma falha de segurança crítica
   
   # Aplicar na *branch* de produção
   $ git checkout production
   $ git cherry-pick abc1234
   
   # Aplicar na *branch* de *release*
   $ git checkout release/2.0
   $ git cherry-pick abc1234

>Cenário 2: Importar funcionalidades específicas de uma *feature branch*

   # A *feature branch* contém:
   # abc1234 - Adicionar validação (pretendido)
   # def5678 - WIP: outras alterações (não pretendido)
   # 789abcd - Adicionar testes (pretendido)
   
   $ git checkout main
   $ git cherry-pick abc1234 789abcd

>Cenário 3: Recuperar trabalho perdido

   # Encontrado um *commit* órfão no *reflog*
   $ git reflog
   # abc1234 HEAD@{10}: commit: Trabalho importante
   
   # Aplicar na *branch* atual
   $ git cherry-pick abc1234

>Cenário 4: *Backport* para uma versão anterior

   # A correção existe na v3
   # É necessário aplicá-la na *branch* de manutenção da v2
   
   $ git checkout v2-maintenance
   $ git cherry-pick abc1234


#####################################################################################
LIDAR COM CONFLITOS

Se o `cherry-pick` criar um conflito:

   $ git cherry-pick abc1234
   # CONFLITO!
   
   # Opção 1: Resolver e continuar
   # Editar os ficheiros em conflito
   $ git add ficheiro-resolvido.js
   $ git cherry-pick --continue
   
   # Opção 2: Abortar
   $ git cherry-pick --abort
   
   # Opção 3: Ignorar este commit
   $ git cherry-pick --skip


#####################################################################################
CHERRY-PICK VS MERGE VS REBASE

   Método	      | Caso de uso
   -----------------------------------------------------
   Merge	         | Integrar um ramo completo
   Rebase	      | Mover/reaplicar commits noutro ramo
   Cherry-pick	   | Copiar commits específicos

>Quando NÃO utilizar o *Cherry-pick*
   
   * Se precisar do *branch* completo → Utilize o *merge*
   * Se estiver a atualizar o seu *branch* → Utilize o *rebase*
   * Se os *commits* dependerem uns dos outros → Aplique o *cherry-pick* a todos eles


#####################################################################################
CHERRY-PICK E MERGE COMMITS

Os *commits* de *merge* têm dois progenitores. Deve especificar a diferença (*diff*) de qual progenitor pretende utilizar:
   
   # -m 1 significa "relativamente ao primeiro progenitor"
   $ git cherry-pick -m 1 hash-do-commit-de-merge

Normalmente:

-m 1: Alterações provenientes da *branch* fundida (*merged branch*)
-m 2: Alterações provenientes da *branch* de base (*base branch*)


#####################################################################################
MONITORIZAR CHERRY-PICKS

>Adicionar referência numa mensagem

   $ git cherry-pick -x abc1234

Adiciona:
   Original commit message

   (cherry picked from commit abc1234)

>Usar Git Notes

   # Adicionar uma nota ao commit
   $ git notes add -m "Cherry-picked from feature branch"


#####################################################################################
ERROS COMUNS

Se fizer *cherry-pick* da mesma mudança duas vezes, poderão surgir conflitos:


   main: ... E' ...   (cherry-picked E)
             ↓
   Merge feature with original E
             ↓
   Conflict: Same changes exist twice!


Faça *merge* ou *rebase* se pretender fundir a *branch* mais tarde.


#####################################################################################
BOAS PRÁTICAS

* Utilize com moderação: O *cherry-pick* é poderoso, mas pode causar confusão.
* Documente: Utilize a opção `-x` para registar a origem.
* Considere alternativas: *Merge* ou *rebase* poderão ser opções melhores.
* Teste minuciosamente: O código importado via *cherry-pick* poderá não incluir todas as dependências.
* Evite *merges* duplicados: Tenha cuidado caso a *branch* venha a ser integrada mais tarde.


#####################################################################################
SUMÁRIO

* O *cherry-pick* copia *commits* específicos para a *branch* atual
* Utilize `git cherry-pick <hash>` para *commits* individuais
* Utilize intervalos para múltiplos *commits*
* Utilize a opção `-x` para documentar a origem dos *commits*
* Trate os conflitos da mesma forma que num *merge*
* Útil para *hotfixes*, *backports* e alterações seletivas
* Tenha atenção às dependências e a futuros *merges*


========================================================================================================================================================================================
GIT STASH

O `git stash` coloca as suas alterações temporariamente de parte, permitindo-lhe trabalhar noutra coisa e, mais tarde, voltar e reaplicá-las.


#####################################################################################
O QUE É STASHING?

O *stashing* é como colocar o trabalho em curso numa gaveta:

   Working Directory                 Stash
   ┌────────────────┐               ┌────────────────┐
   │  Modified      │               │                │
   │  files         │ ──git stash──→│  Saved for     │
   │  (WIP)         │               │  later         │
   └────────────────┘               └────────────────┘
          ↓                                ↓
     (clean state)                   (retrieve when ready)


#####################################################################################
QUANDO FAZER STASHING?

   Cenário	                                 | Porquê usar o *stash*?
   --------------------------------------------------------------------------------------------------------
   Mudar de *branch* a meio do trabalho	   | Não é possível mudar se existirem conflitos não consolidados
   Necessidade de fazer *hotfix*	            | Guardar o trabalho em curso, corrigir o erro, retomar
   Efetuar *pull* com alterações locais	   | Guardar no *stash*, efetuar *pull*, recuperar do *stash*
   Testar sem as suas alterações	            | Remover temporariamente o trabalho em curso
   Experimentar	                           | Guardar o estado atual antes de testar algo novo


#####################################################################################
STASHING BÁSICO

>Armazena mudanças

   # Guardar ficheiros monitorizados e modificados
   $ git stash
   
   # Guardar com uma mensagem
   $ git stash save "WIP: autenticação de utilizador"
   # ou
   $ git stash push -m "WIP: autenticação de utilizador"

>O que é armazenado

Por predefinição, o `stash` guarda:

   Ficheiros monitorizados modificados
   Alterações preparadas (*staged*)

Não são guardados no `stash` por predefinição:

   Ficheiros não monitorizados
   Ficheiros ignorados

>Incluir ficheiros não monitorizados

   # Incluir ficheiros não monitorizados
   $ git stash -u
   $ git stash --include-untracked
   
   # Incluir ficheiros não monitorizados E ignorados
   $ git stash -a
   $ git stash --all


#####################################################################################
VER STASHES

   # Listar todas as stashes
   $ git stash list

Output:
   
   stash@{0}: WIP on main: abc1234 Latest commit
   stash@{1}: On feature: def5678 Working on login
   stash@{2}: WIP on main: 789abcd Fix bug

>Vêr o conteûdo de uma *stash*

   # Mostrar resumo do stash mais recente
   $ git stash show
   
   # Mostrar a diferença completa
   $ git stash show -p
   
   # Mostrar um stash específico
   $ git stash show stash@{2}
   $ git stash show -p stash@{2}


#####################################################################################
RECUPERAR ALTERAÇÕES ARMAZENADAS

>Pop (Aplicar e Remover)

   # Aplicar o stash mais recente e removê-lo da lista de stashes
   $ git stash pop
   
   # Aplicar um stash específico
   $ git stash pop stash@{2}

>Apply (Manter no Stash)

   # Aplicar o stash mais recente, mas mantê-lo na lista de stashes
   $ git stash apply
   
   # Aplicar um stash específico
   $ git stash apply stash@{1}


>Diferença entre *Pop* e *Apply*:

   Comando	   | Ação
   -----------------------------------------
   pop	      | Aplicar + eliminar o stash
   apply	      | Aplicar, manter o stash

Utilize `apply` quando puder vir a precisar do stash novamente.


#####################################################################################
OPERAÇÕES DE STASH

>Criar uma branch a partir de um stash

   # Criar uma nova branch e aplicar o stash
   $ git stash branch my-feature stash@{0}

Isto:

1- Cria uma branch a partir do commit onde o stash foi guardado
2- Aplica o stash
3- Remove o stash, caso a operação seja bem-sucedida

>Remover um stash

   # Eliminar um stash específico
   $ git stash drop stash@{0}
   
   # Eliminar todos os stashes
   $ git stash clear


#####################################################################################
STASHING PARCIAL

>Guardar apenas ficheiros específicos

   # Guardar apenas ficheiros específicos
   $ git stash push -m "guardar readme" README.md
   
   # Guardar vários ficheiros
   $ git stash push -m "guardar configurações" config.js settings.json

>Guardar de forma interativa

   $ git stash -p
   # ou
   $ git stash push -p

O Git pergunta sobre cada alteração:

   `Stash this hunk [y,n,q,a,d,s,e,?]?`

`y`: Guardar este bloco
`n`: Não guardar este bloco
`s`: Dividir em blocos mais pequenos
`q`: Sair (guardar os blocos selecionados)


#####################################################################################
STASH E STAGE

>Manter Alterações Preparadas

   # Guardar apenas as alterações não preparadas (manter as preparadas)
   $ git stash --keep-index

>Recriar a Área de Preparação
   
   # Aplicar o stash e recriar a distinção entre alterações preparadas e não preparadas
   $ git stash apply --index


#####################################################################################
FLUXOS DE TRABALHO COMUNS

>Mudança Rápida de Contexto

   # A trabalhar numa funcionalidade...
   # Chefe: "Corrige o erro em produção AGORA!"
   
   $ git stash push -m "WIP: trabalho na funcionalidade"
   $ git checkout main
   $ git pull
   $ git checkout -b hotfix
   # ... corrigir o erro ...
   $ git checkout feature-branch
   $ git stash pop
   # Continuar o trabalho na funcionalidade

>Fazer 'pull' com Alterações Locais

   # Tens alterações locais e precisas de fazer 'pull'
   $ git stash
   $ git pull
   $ git stash pop
   # Resolver conflitos, se existirem

>Testar Sem Alterações

   # Remover temporariamente as tuas alterações
   $ git stash
   
   # Executar testes com código limpo
   $ npm test
   
   # Restaurar as tuas alterações
   $ git stash pop


#####################################################################################
CONFLITOS DE STASH

Se a aplicação de um *stash* causar conflitos:

   $ git stash pop
   # CONFLITO!
   
   # Resolver conflitos
   # Editar os ficheiros em conflito
   $ git add ficheiro-resolvido.js
   
   # O *stash* NÃO é removido automaticamente
   # Remova-o manualmente, caso o conflito esteja resolvido
   $ git stash drop


#####################################################################################
BOAS PRÁTICAS

>Utilize Mensagens Descritivas

   # Mau
   $ git stash
   
   # Bom
   $ git stash push -m "WIP: validação do formulário de utilizador, requer testes"

>Não Deixe Acumular Stashes

Os *stashes* são temporários. Utilize-os, não os acumule:

   # Verifique regularmente a lista de stashes
   $ git stash list
   
   # Elimine stashes antigos
   $ git stash drop stash@{5}

>Considere Fazer um Commit

Para interrupções mais longas, faça um *commit* do seu trabalho em curso:
   
   # Crie um commit de WIP
   $ git commit -am "WIP: trabalho em curso"
   
   # Mais tarde, anule o commit, mas mantenha as alterações
   $ git reset --soft HEAD~1
   

#####################################################################################
SUMÁRIO

* O `stash` guarda temporariamente alterações não submetidas
* Utilize `git stash` para guardar e `git stash pop` para recuperar
* Inclua ficheiros não rastreados com a opção `-u`
* Adicione mensagens com `-m "descrição"`
* Visualize os elementos guardados com `git stash list`
* Utilize `apply` para manter o conteúdo guardado após a aplicação
* Utilize `stash -p` para guardar alterações de forma interativa e parcial
* Não deixe acumular elementos no `stash` — utilize-os ou efetue um *commit*


========================================================================================================================================================================================
GITHUB ISSUES

O GitHub Issues é um sistema integrado de gestão de problemas. É o local onde as equipas reportam erros, solicitam funcionalidades, colocam questões e discutem ideias.


#####################################################################################
O QUE SÃO PROBLEMAS (ISSUES)?

As *Issues* são discussões em formato de tópicos associadas a um repositório:
   
   * Relatos de erros
   * Pedidos de funcionalidades
   * Questões
   * Tarefas
   * Pedidos de documentação
   * Qualquer tópico de discussão


#####################################################################################
CRIAR UM PROBLEMA

>A partir da interface web
   
   1- Aceda ao repositório
   2- Clique no separador "Issues"
   3- Clique em "New issue"
   4- Preencha o título e a descrição
   5- Clique em "Submit new issue"

>A partir da CLI do GitHub

   # Criar de forma interativa
   $ gh issue create
   
   # Criar com detalhes
   $ gh issue create --title "Bug: Login fails" --body "Descrição aqui"
   
   # Criar a partir de um ficheiro
   $ gh issue create --title "New feature" --body-file description.md


#####################################################################################
COMPONENTES DE ISSUES

>Título

Resumo claro e descritivo:

✅ Bom:

   * "Falha no início de sessão com caracteres especiais na palavra-passe"
   * "Adicionar suporte para modo escuro"
   * "Documentação: Adicionar exemplos de API"

❌ Mau:

   * "Erro"
   * "Não funciona"
   * "Ajuda"

>Descrição

Utilize Markdown para a formatação:

## Descrição
Breve descrição da questão.

   ## Passos para Reproduzir
   1. Aceder à página de início de sessão
   2. Introduzir nome de utilizador com @
   3. Clicar em submeter
   
   ## Comportamento Esperado
   Deveria iniciar sessão com sucesso.
   
   ## Comportamento Atual
   Aparece uma mensagem de erro.
   
   ## Ambiente
   - SO: macOS 14.0
   - Navegador: Chrome 120
   - Versão: 2.1.0
   
   ## Capturas de Ecrã
   ![captura de ecrã](url)

>Etiquetas

Categorizar questões:

   Etiqueta	         | Objetivo
   ----------------------------------------------------------
   bug	            | Algo não está a funcionar
   feature	         | Pedido de nova funcionalidade
   enhancement	      | Melhoria numa funcionalidade existente
   documentation	   | Apenas documentação
   good first issue	| Ideal para novos colaboradores
   help wanted	      | Requer atenção adicional
   duplicate	      | Já existe
   wontfix	         | Não será resolvido
   priority: high	   | Urgente


>Responsáveis

Quem é responsável pela questão.


>Milestones

Agrupar questões para uma versão ou *sprint*.


>Projetos

Adicionar a um quadro de projeto (gestão ao estilo Kanban).


#####################################################################################
MODELOS DE PROBLEMAS

>Criar Modelos

Crie o ficheiro `.github/ISSUE_TEMPLATE/bug_report.md`:

   ---
   name: Relatório de Erro
   about: Reportar um erro
   title: 'Erro: '
   labels: bug
   assignees: ''
   ---
   
   ## Descrição
   <!-- Descrição clara do erro -->
   
   ## Passos para Reproduzir
   1.
   2.
   3.
   
   ## Comportamento Esperado
   <!-- O que deveria acontecer -->
   
   ## Comportamento Atual
   <!-- O que acontece realmente -->
   
   ## Ambiente
   - Sistema Operativo:
   - Navegador:
   - Versão:
   
   ## Capturas de Ecrã
   <!-- Se aplicável -->
   
   ## Contexto Adicional
   <!-- Qualquer outra informação -->


>Configuração do Modelo

Crie o ficheiro `.github/ISSUE_TEMPLATE/config.yml`:
   
   blank_issues_enabled: false
   contact_links:
     - name: Community Support
       url: https://discussions.example.com
       about: Ask questions here


#####################################################################################
TRABALHAR COM PROBLEMAS

>Comentar

   * Mencionar pessoas: @nome_de_utilizador
   * Referenciar outros problemas: #123
   * Referenciar PRs: #456
   * Utilizar formatação Markdown


>Ligar problemas e PRs

Na descrição do PR:

   Corrige #123
   Fecha #456
   Resolve #789

Quando o PR é fundido, estes problemas são fechados automaticamente.


>Referências entre repositórios

   owner/repo#123


>Reações

Reagir a problemas/comentários com:

   👍 👎 ❤️ 🎉 😕 🚀 👀

Melhor do que comentários do tipo "+1"!


#####################################################################################
GESTÃO DE PROBLEMAS 

>Pesquisar

   is:issue is:open label:bug
   is:issue author:username
   is:issue assignee:me
   is:issue milestone:"v2.0"
   is:issue created:>2025-01-01
   is:issue updated:>2025-01-01
   is:issue no:assignee
   is:issue no:label

>Filtrar

Utilize a barra de filtros:

   * is:open / is:closed
   * label:bug
   * author:username
   * assignee:username
   * milestone:"Sprint 1"

>Ordenar

Ordenar por:

   * Mais recentes / Mais antigos
   * Com mais comentários
   * Atualizados recentemente
   * Melhor correspondência (na pesquisa)


#####################################################################################
FECHAR PROBLEMAS

>Através da interface web

Clique no botão "Fechar issue".


>Através de um commit/PR

   % git commit -m "Corrigir erro no início de sessão

   Resolve a #123"


>Através da CLI

   $ gh issue close 123
   $ gh issue close 123 --comment "Corrigido na v2.1"


>Reabrir

Clique em "Reabrir issue" se esta tiver sido fechada por engano.


#####################################################################################
BOAS PRÁTICAS PARA A GESTÃO DE PROBLEMAS

>Para quem reporta

   * Pesquise primeiro: Verifique se o problema já existe
   * Utilize modelos: Preencha-os na totalidade
   * Seja específico: Indique passos exatos, versões e ambiente
   * Forneça exemplos: Código, capturas de ecrã, registos (*logs*)
   * Um problema por tópico: Não misture assuntos não relacionados

>Para quem faz a manutenção

   * Responda prontamente: Mesmo que seja apenas para confirmar a receção
   * Aplique etiquetas de forma consistente: Utilize etiquetas padrão
   * Assinale duplicados: Faça referência a problemas relacionados
   * Seja acolhedor: Incentive as contribuições
   * Feche problemas inativos: Mantenha a lista num tamanho gerível


#####################################################################################
AUTOMATIZAÇÃO

>GitHub Actions

Atribuição automática de etiquetas a *issues*:

   # .github/workflows/labeler.yml
   name: Atribuição de etiquetas a issues
   on:
   issues:
   types: [opened]
   jobs:
   label:
   runs-on: ubuntu-latest
   steps:
   - uses: actions/labeler@v4

>Bots

   * Bot para *issues* inativas (*Stale bot*): Fecha *issues* inativas
   * Bot para novos colaboradores (*First-timers bot*): Dá as boas-vindas a novos colaboradores
   * Atribuição automática (*Auto-assign*): Atribui com base nos ficheiros alterados


#####################################################################################
SUMÁRIO
   
   * As *issues* permitem acompanhar erros, funcionalidades e discussões
   * Escreva títulos claros e descrições detalhadas
   * Utilize etiquetas, responsáveis ​​e marcos (*milestones*)
   * Crie modelos para garantir consistência
   * Associe *issues* a *pull requests* (PRs) através de palavras-chave
   * Pesquise e filtre para encontrar *issues*
   * Responda prontamente e seja acolhedor


========================================================================================================================================================================================
GITHUB PROJECTS

O GitHub Projects fornece gestão de projetos no estilo Kanban diretamente no seu repositório. Ajuda as equipas a planear, acompanhar e gerir o trabalho visualmente.

#####################################################################################
O QUE É O GITHUB PROJECTS?

Os Projects são quadros flexíveis para organizar *issues* e *pull requests*:

   ┌─────────────┬─────────────┬─────────────┬─────────────┐
   │   To Do     │ In Progress │  In Review  │    Done     │
   ├─────────────┼─────────────┼─────────────┼─────────────┤
   │ Issue #1    │ Issue #3    │ PR #5       │ Issue #2    │
   │ Issue #4    │ PR #6       │             │ PR #4       │
   │ Issue #7    │             │             │             │
   └─────────────┴─────────────┴─────────────┴─────────────┘


#####################################################################################
CRIAR UM PROJETO

>Projeto de Repositório

   1. Aceda ao repositório
   2. Clique no separador "Projects"
   3. Clique em "New project"
   4. Escolha um modelo ou comece do zero
   5. Dê um nome ao seu projeto

>Projeto de Organização

   1. Aceda à página da organização
   2. Clique no separador "Projects"
   3. Crie um projeto que abranja vários repositórios


#####################################################################################
MODELOS DE PROJETO

O GitHub disponibiliza modelos:

   Modelo	      | Descrição
   ---------------------------------------------------
   Quadro	      | Colunas Kanban clássicas
   Tabela	      | Visualização tipo folha de cálculo
   Roteiro	      | Visualização em cronologia
   Personalizado	| Começar do zero


#####################################################################################
QUADRO

Kanban clássico com colunas:

>Colunas predefinidas

   * A fazer: Por iniciar
   * Em curso: Em execução
   * Concluído: Finalizado

>Adicionar colunas personalizadas

Clique em "+ Adicionar coluna":

   * Backlog
   * Em revisão
   * Bloqueado
   * Testes de QA

>Mover itens

Arraste e largue entre colunas, ou:

   * Clique no item → Alterar estado
   * Automatize com fluxos de trabalho


#####################################################################################
TABELA

Formato de folha de cálculo para acompanhamento detalhado:

   ┌────────────┬────────┬──────────┬────────────┬─────────┐
   │ Title      │ Status │ Assignee │ Priority   │ Due     │
   ├────────────┼────────┼──────────┼────────────┼─────────┤
   │ Issue #1   │ Todo   │ @alice   │ High       │ Jan 15  │
   │ Issue #2   │ Done   │ @bob     │ Medium     │ Jan 10  │
   │ PR #3      │ Review │ @carol   │ High       │ Jan 12  │
   └────────────┴────────┴──────────┴────────────┴─────────┘

>Campos Personalizados

Adicionar campos personalizados:

   * Texto: Notas, ligações
   * Número: Pontos de história, estimativas
   * Data: Datas limite, sprints
   * Seleção única: Prioridade, tipo
   * Iteração: Acompanhamento de sprints


#####################################################################################
ROADMAP

Linha do tempo para planeamento:

   January                February               March
   ├────────────────────┼────────────────────┼────────────────────┤
   │ ████████ Feature A  │                    │                    │
   │                    │ ████████████ Feature B                   │
   │        ████ Bug Fix                     │                    │
   │                    │              █████████████ Feature C     │

Utilizar para:

   * Planeamento de lançamentos
   * Planeamento de sprints
   * Acompanhamento de marcos

#####################################################################################
ADICIONAR ITENS

>Adicionar Issues/PRs existentes

   1. Clique em "+ Adicionar item"
   2. Pesquise a issue ou o PR
   3. Selecione para adicionar

   Ou arraste a partir da lista de issues.

>Criar itens de rascunho

Ideias rápidas antes de criar issues formais:

   1. Clique em "+ Adicionar item"
   2. Escreva a descrição
   3. Adicione como rascunho

Converter numa issue mais tarde:

   * Clique no item → "Converter em issue"

>Adição em massa

   # Via CLI
   $ gh project item-add 1 --owner org --url https://github.com/org/repo/issues/123

#####################################################################################
AUTOMATIZAÇÃO

>Fluxos de Trabalho Integrados

Projetos → Definições → Fluxos de Trabalho:

   Gatilho	                     | Ação
   -----------------------------------------------------------------------
   Item adicionado	            | Definir estado como "A fazer"
   Item reaberto	               | Definir estado como "A fazer"
   Item fechado	               | Definir estado como "Concluído"
   PR integrado (merged)	      | Definir estado como "Concluído"
   Revisão de código aprovada	   | Definir estado como "Revisão Concluída"

>Automatização Personalizada

Utilize o GitHub Actions:

   # Adicionar automaticamente novas issues ao projeto
   # Auto-add new issues to project
   name: Add to Project
   on:
     issues:
       types: [opened]
   
   jobs:
     add-to-project:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/add-to-project@v0.5.0
           with:
             project-url: https://github.com/orgs/my-org/projects/1
             github-token: ${{ secrets.PROJECT_TOKEN }}

#####################################################################################
FILTRAR E ORDENAR

>Sintaxe de Filtros

   status:Todo
   assignee:@me
   label:bug
   no:assignee
   is:open
   is:issue
   is:pr
   milestone:"v2.0"

>Guardar Vistas

Crie vistas guardadas para filtros utilizados frequentemente:

   1. Aplique os filtros
   2. Clique em "Guardar"
   3. Dê um nome à vista

Exemplos:

   * "Os Meus Itens": assignee:@me
   * "Prioridade Alta": priority:High
   * "Apenas Erros": label:bug


#####################################################################################
INSIGHTS

Acompanhar métricas do projeto:

   * Itens por estado
   * Itens por responsável
   * Gráficos de *burndown*
   * Acompanhamento da velocidade

Aceda através do separador "Insights".


#####################################################################################
BOAS PRÁTICAS

>Mantenha Atualizado

   * Mova os itens quando o estado mudar
   * Evite a acumulação excessiva em "Em Curso"
   * Arquive os itens concluídos

>Utilize Campos Consistentes

Defina convenções para a equipa:

   * O que significa "Em Curso"
   * Quando mover para "Revisão"
   * Campos obrigatórios

>Limite o WIP

Limite o trabalho em curso:

   * Máximo de 3 a 5 itens por pessoa
   * Evita a sobrecarga
   * Melhora a concentração

>Refinamento Regular

   * Revisão semanal do *backlog*
   * Arquive itens obsoletos
   * Atualize as prioridades

#####################################################################################
COMANDOS CLI

   # Listar projetos
   $ gh project list
   
   # Ver projeto
   $ gh project view 1
   
   # Adicionar item
   $ gh project item-add 1 --owner org --url issue-url
   
   # Atualizar item
   $ gh project item-edit --id ITEM_ID --field-id FIELD_ID --value "Done"


#####################################################################################
INTEGRAÇÃO COM OUTRAS FERRAMENTAS

>GitHub CLI

Gestão completa de projetos a partir da linha de comandos.

>API

API GraphQL para integrações personalizadas:
   
   query {
     organization(login: "my-org") {
       projectV2(number: 1) {
         items(first: 10) {
           nodes {
             content {
               ... on Issue {
                 title
               }
             }
           }
         }
       }
     }
   }

>Ferramentas de terceiros

   * Sincronização com o Jira
   * Integração com o Slack
   * Automatização com o Zapier


#####################################################################################
SUMÁRIO
   
   * Projetos proporcionam uma gestão no estilo Kanban
   * Visualizações de quadro, tabela e guião disponíveis
   * Adicione campos personalizados ao seu fluxo de trabalho
   * Utilize a automação para atualizações de estado
   * Filtrar e guardar visualizações
   * Acompanhe o progresso com insights
   * Mantenha os painéis atualizados e arrumados


========================================================================================================================================================================================
GITHUB ACTIONS

O GitHub Actions automatiza fluxos de trabalho diretamente no seu repositório. Crie, teste e implemente código; responda a eventos; automatize tarefas repetitivas — tudo no GitHub.

#####################################################################################
O QUE SÃO GITHUB ACTIONS?

As ações são fluxos de trabalho automatizados desencadeados por eventos:

   Event (push, PR, schedule, etc.)
           ↓
       Workflow runs
           ↓
       Jobs execute
           ↓
       Steps run commands


#####################################################################################
CONCEITOS CHAVE

>Fluxos de trabalho (Workflows)

Um processo automatizado e configurável:

   * Definido em .github/workflows/*.yml
   * Acionado por eventos
   * Contém uma ou mais tarefas (jobs)

>Eventos

O que aciona um fluxo de trabalho:

   * `push`: Código enviado (push)
   * `pull_request`: Pedido de integração (PR) aberto/atualizado
   * `schedule`: Agendamento (cron)
   * `workflow_dispatch`: Acionamento manual
   * `issues`: Problema (issue) criado/atualizado
   * Muitos outros...

>Tarefas (Jobs)

Um conjunto de passos que são executados no mesmo executor (runner):

   * As tarefas são executadas em paralelo, por predefinição
   * É possível definir dependências entre tarefas

>Passos (Steps)

Tarefas individuais dentro de um *job*:

   * Executar comandos
   * Utilizar ações (unidades reutilizáveis)

>Ações (Actions)

Unidades de código reutilizáveis:

   * Oficiais: actions/checkout, actions/setup-node
   * Da comunidade: Milhares disponíveis
   * Personalizadas: Crie as suas próprias


#####################################################################################
O SEU PRIMEIRO WORKFLOW

Crie `.github/workflows/ci.yml`:

   name: CI
   
   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]
   
   jobs:
     build:
       runs-on: ubuntu-latest
   
       steps:
         - name: Checkout code
           uses: actions/checkout@v4
   
         - name: Setup Node.js
           uses: actions/setup-node@v4
           with:
             node-version: '20'
   
         - name: Install dependencies
           run: npm ci
   
         - name: Run tests
           run: npm test
   
         - name: Build
           run: npm run build


#####################################################################################
SINTAXE DO WORKFLOW

>Triggers (on):

   # Push para branches específicos
   on:
     push:
       branches: [main, develop]
   
   # Pull requests
   on:
     pull_request:
       branches: [main]
   
   # Scheduled (cron)
   on:
     schedule:
       - cron: '0 0 * * *'  # Daily at midnight
   
   # Gatilho manual
   on:
     workflow_dispatch:
   
   # Multipleos eventos
   on:
     push:
       branches: [main]
     pull_request:
     schedule:
       - cron: '0 0 * * 0'  # Weekly

>Jobs:

   jobs:
     # Job ID (qualquer nome)
     build:
       runs-on: ubuntu-latest
       steps:
         - run: echo "Building..."
   
     test:
       runs-on: ubuntu-latest
       needs: build  # Esperar que a build complete
       steps:
         - run: echo "Testing..."
   
     deploy:
       runs-on: ubuntu-latest
       needs: [build, test]  # Esperar por ambos
       steps:
         - run: echo "Deploying..."

>Steps:
   
   steps:
     # Correr comando na shell
     - run: npm install
   
     # Usar uma ação
     - uses: actions/checkout@v4
   
     # Step com nome, ações e inputs
     - name: Setup Node
       uses: actions/setup-node@v4
       with:
         node-version: '20'
   
     # Comando multi-linha
     - name: Run script
       run: |
         echo "Line 1"
         echo "Line 2"
         npm test

#####################################################################################
AÇÕES COMUNS

>Actions/checkout

Clona o repositório:

   - uses: actions/checkout@v4
     with:
       fetch-depth: 0  # Full history (for tags, etc.)

>Actions/setup-node

Prepara o Node.js:
   
   - uses: actions/setup-node@v4
     with:
       node-version: '20'
       cache: 'npm'  # Cache dependencies

>Actions/cache

Guarda dependências em cache:

   - uses: actions/cache@v4
     with:
       path: ~/.npm
       key: npm-${{ hashFiles('package-lock.json') }}

>Actions/upload-artifact

Guarda ficheirs entre jobs:

   - uses: actions/upload-artifact@v4
     with:
       name: build
       path: dist/

#####################################################################################
VARIÁVEIS DO AMBIENTE

   env:
     # Nível do workflow
     NODE_ENV: production
   
   jobs:
     build:
       env:
         # Nível dos jobs
         CI: true
   
       steps:
         - name: Build
           env:
             # Nível dos steps
             API_URL: ${{ secrets.API_URL }}
           run: npm run build


#####################################################################################
SEGREDOS

Armazena dados sensíveis:

   1. Aceda a Definições → Segredos e variáveis ​​→ Actions
   2. Adicionar segredo
   3. Utilizar no fluxo de trabalho:

   steps:
     - name: Deploy
       env:
         API_KEY: ${{ secrets.API_KEY }}
       run: ./deploy.sh


#####################################################################################
BUILDS EM MATRIZ

Testam em várias versões:

   jobs:
     test:
       strategy:
         matrix:
           node: [18, 20, 22]
           os: [ubuntu-latest, windows-latest]
   
       runs-on: ${{ matrix.os }}
   
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: ${{ matrix.node }}
         - run: npm test

Este exemplo cria 6 jobs (3 versões de Node × 2 Sistemas Operativos).


#####################################################################################
EXECUÇÃO CONDICIONAL

   steps:
     # Apenas no push (not PR)
     - run: ./deploy.sh
       if: github.event_name == 'push'
   
     # Apenas no main branch
     - run: ./release.sh
       if: github.ref == 'refs/heads/main'
   
     # Apenas se os passos anteriores foram bem-sucedidos
     - run: ./notify-success.sh
       if: success()
   
     # Apenas se os passos anteriores falharem
     - run: ./notify-failure.sh
       if: failure()
   
     # Correr sempre
     - run: ./cleanup.sh
       if: always()


#####################################################################################
EXEMPLOS DE WORKFLOW COMUNS

>CI Pipeline

   name: CI
   on: [push, pull_request]
   
   jobs:
     lint:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
         - run: npm ci
         - run: npm run lint
   
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
         - run: npm ci
         - run: npm test
   
     build:
       needs: [lint, test]
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
         - run: npm ci
         - run: npm run build

>Fazer Deploy automaticamente ao fazer Release

   name: Deploy
   on:
     release:
       types: [published]
   
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - run: npm ci
         - run: npm run build
         - run: ./deploy.sh
           env:
             DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}

#####################################################################################
VISUALIZAR WORKFLOWS

   1. Aceda ao separador "Actions"
   2. Selecione o fluxo de trabalho
   3. Clique na execução para ver os detalhes
   4. Consulte os registos de cada passo


#####################################################################################
SUMÁRIO

   * As Actions automatizam fluxos de trabalho no seu repositório
   * Os fluxos de trabalho são definidos em ficheiros YAML
   * São acionados por eventos (push, PR, agendamento, etc.)
   * Os jobs contêm passos que executam comandos ou ações
   * Utilize compilações em matriz (matrix builds) para testes multiplataforma
   * Armazene dados sensíveis em segredos (secrets)
   * Consulte as execuções no separador Actions


========================================================================================================================================================================================
CRIAR RELEASES

As Releases do GitHub permitem-lhe empacotar e distribuir versões do seu software. 
Baseiam-se em tags do Git e oferecem uma forma mais intuitiva de descarregar versões específicas.


#####################################################################################
O QUE SÃO RELEASES

Releases são *snapshots* marcados do seu projeto:

   Repository
       │
       ├── v1.0.0 (Release)
       │   ├── Source code (zip/tar.gz)
       │   └── Compiled binaries
       │
       ├── v1.1.0 (Release)
       │   ├── Source code
       │   └── Compiled binaries
       │
       └── v2.0.0 (Pre-release)
           └── Source code (beta)


#####################################################################################
TAGS VS RELEASES

   Etiquetas	                              | Lançamentos
   ------------------------------------------------------------------------------
   Funcionalidade do Git	                  | Funcionalidade do GitHub
   Apenas uma referência para um *commit*	   | Etiqueta + informações adicionais
   Apenas linha de comandos	               | Interface Web
   Sem ficheiros anexos	                     | Possibilidade de anexar binários
   Sem notas de lançamento	                  | Notas de lançamento completas

Os lançamentos são construídos com base em etiquetas.


#####################################################################################
CRIAR TAGS

>Tags ligeiras

   # Um simples ponteiro para um commit
   $ git tag v1.0.0
   $ git push origin v1.0.0


>Tags anotadas (recomendado)

   # Tag com messagem, autor, date
   $ git tag -a v1.0.0 -m "Release version 1.0.0"
   $ git push origin v1.0.0


>Tag de um commit específico

   $ git tag -a v1.0.0 abc1234 -m "Release 1.0.0"


>Listar tags

   $ git tag
   $ git tag -l "v1.*"  # Pattern matching


>Apagar tags

   # Local
   $ git tag -d v1.0.0
   
   # Remoto
   $ git push origin --delete v1.0.0


#####################################################################################
CRIAR UMA RELEASE

>A partir da interface web

   1. Aceda ao repositório
   2. Clique em "Releases" (barra lateral direita)
   3. Clique em "Create a new release"
   4. Escolha ou crie uma *tag*
   5. Preencha os detalhes
   6. Anexe ficheiros
   7. Publique

>A partir da CLI do GitHub
   
   # Criar release a partir de uma tag existente
   $ gh release create v1.0.0 --title "Version 1.0.0" --notes "Release notes here"
   
   # Criar tag e release ao mesmo tempo
   $ gh release create v1.0.0 --generate-notes
   
   # Upload dos dados
   $ gh release create v1.0.0 dist/app.zip dist/app.tar.gz
   
   # Criar release rascunho
   $ gh release create v1.0.0 --draft
   
   # Criar pre-release
   $ gh release create v1.0.0-beta --prerelease


#####################################################################################
COMPONENTES DE UMA RELEASE

>Tag

Identificador de versão (p. ex., v1.0.0).


>Título

Nome legível por humanos (p. ex., "Versão 1.0.0 – Novo Painel").


>Descrição

Notas de lançamento em Markdown:

   ## Novidades
   
   ### Funcionalidades
   - Adicionado modo escuro (#123)
   - Novo widget no painel (#456)
   
   ### Correções de Erros
   - Corrigido o *timeout* no início de sessão (#789)
   - Resolvida fuga de memória (*memory leak*) (#101)
   
   ### Alterações Incompatíveis (*Breaking Changes*)
   - API v1 obsoleta (utilizar a v2)
   
   ## Guia de Atualização
   
   1. Atualizar dependências
   2. Executar migrações
   3. Limpar a cache
   
   ## Contribuidores
   
   Obrigado a @user1 e @user2 pelas suas contribuições!


>Recursos

Anexar ficheiros para transferência:

   * Binários compilados
   * Instaladores
   * Documentação
   * *Checksums*


>Indicador de Pré-lançamento

Marcar como pré-lançamento (beta, alpha, RC):

   * Apresenta um aviso aos utilizadores
   * Não é apresentado como a "versão mais recente"

>Lançamento mais recent

A versão mais recente que não seja um pré-lançamento é marcada como "Mais recente".


#####################################################################################
NOTAS DE LANÇAMENTO GERADAS AUTOMATICAMENTE

O GitHub pode gerar notas a partir de PRs integrados:

>Através da interface web

Clique no botão "Generate release notes".

>Através da CLI

   $ gh release create v1.0.0 --generate-notes

>Configuração

Crie o ficheiro .github/release.yml:

   Changelog:
     exclude:
       labels:
         - skip-changelog
     categories:
       - title: Features
         labels:
           - feature
           - enhancement
       - title: Bug Fixes
         labels:
           - bug
           - bugfix
       - title: Documentation
         labels:
           - documentation
       - title: Other Changes
         labels:
           - "*"

#####################################################################################
SEMÂNTICA DE VERSÕES

Utilize semântica de versões (SemVer):

   MAJOR.MINOR.PATCH
   
   v1.0.0 → v1.0.1 (patch: bug fixes)
   v1.0.1 → v1.1.0 (minor: new features, backwards compatible)
   v1.1.0 → v2.0.0 (major: breaking changes)

Versões de Pre-release:
   
   v2.0.0-alpha.1
   v2.0.0-beta.1
   v2.0.0-rc.1
   v2.0.0


#####################################################################################
LANÇAMENTOS AUTOMATIZADOS

>GitHub Actions

   name: Release
   
   on:
     push:
       tags:
         - 'v*'
   
   jobs:
     release:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
   
         - name: Build
           run: npm run build
   
         - name: Create Release
           uses: softprops/action-gh-release@v1
           with:
             files: |
               dist/*.zip
               dist/*.tar.gz
             generate_release_notes: true

>Entrega contínua

   name: Release on Merge
   
   on:
     push:
       branches: [main]
   
   jobs:
     release:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
           with:
             fetch-depth: 0
   
         - name: Get next version
           id: version
           run: echo "version=$(./scripts/next-version.sh)" >> $GITHUB_OUTPUT
   
         - name: Create tag
           run: |
             git tag v${{ steps.version.outputs.version }}
             git push origin v${{ steps.version.outputs.version }}
   
         - name: Create release
           uses: softprops/action-gh-release@v1
           with:
             tag_name: v${{ steps.version.outputs.version }}
             generate_release_notes: true


#####################################################################################
FAZER DOWNLOAD DE RELEASES

>A partir da interface web

   1. Aceda à página de Lançamentos
   2. Localize a versão
   3. Transfira o código-fonte ou os recursos

>A partir da CLI

   # Listar releases
   $ gh release list
   
   # Download dos ficheiros
   $ gh release download v1.0.0
   
   # Download de um ficheiro específico
   $ gh release download v1.0.0 --pattern "*.zip"

>De URLs diretos

   # Source code
   https://github.com/owner/repo/archive/refs/tags/v1.0.0.zip
   
   # Specific asset
   https://github.com/owner/repo/releases/download/v1.0.0/app.zip
   
   # Latest release
   https://github.com/owner/repo/releases/latest


#####################################################################################
BOAS PRÁTICAS DE RELEASES

>Versionamento Consistente

Utilize o versionamento semântico de forma consistente.


>Notas de Lançamento Significativas

   * Liste todas as alterações
   * Destaque alterações que quebram a compatibilidade
   * Inclua instruções de atualização
   * Agradeça aos colaboradores


>Testar Antes do Lançar

Execute o conjunto completo de testes no *commit* marcado (*tag*).


>Assinar Lançamentos

Para projetos sensíveis em termos de segurança:

   * *Tags* assinadas com GPG
   * *Checksums* para os ficheiros disponibilizados


>Mantenha um Changelog.md:
   
   # Changelog
   
   ## [1.1.0] - 2025-01-15
   
   ### Added
   - New feature X
   
   ### Fixed
   - Bug in Y
   
   ## [1.0.0] - 2025-01-01
   
   Initial release.


#####################################################################################
SUMÁRIO
   
   * Os *releases* são a forma de o GitHub distribuir software com versões definidas
   * Baseiam-se em *tags* do Git e incluem funcionalidades adicionais
   * Contêm notas de lançamento, *assets* e metadados
   * Utilizam versionamento semântico (MAJOR.MINOR.PATCH)
   * Geram automaticamente notas a partir de *pull requests*
   * Automatizam os *releases* através do GitHub Actions
   * Identificam adequadamente as pré-versões (*pre-releases*)


========================================================================================================================================================================================
