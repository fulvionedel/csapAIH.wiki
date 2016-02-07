Welcome to the csapAIH wiki!
## PARECE que já tá pronto (versão 0.0.7)
* O pacote pode ser instalado com `devtools::install_github/fulvionedel/csapAIH`
    * em Linux (Ubuntu, ao menos), OS X e rWindows
* O pacote pode ser instalado a partir de arquivos binários (.zip e .tar.gz) locais ou url, nas três plataformas

## TODO coisas IMEDIATAS
* **Arrumei o erro em sexo ignorado, tem de reconstruir os .tar.gz e .zip**
* Revisar o texto das ajudas, especialmente o csapAIH.Rd muita coisa mudou da versão `0.0.5` pra `0.0.7` (v. "ficaram pra trás") que não foi bem documentada
* Mensagem de ERRO do LaTeX na compilação do manual, ao verificar ('check')
    * Não gera o manual, só o latex. Mas esse arquivo é compilado depois sem erro só 'warnings'
    * NÃO ENCONTRO ESSE ERRO, possivelmente relacionado ao acento no nome do autor no DESCRIPTION file :8ball:
    * Mas acho que só é importante pra submissão do pacote que, total, tá em português
* No rWindows, o 'pop-up' da ajuda que aparece ao escrever o nome da função tem conflito de encoding, aparece com símbolos estranhos.
    * Na ajuda (`?csapAIH?`) aparece bem.  
* Depois de tudo, acho que essa tem de ser a versão 0.0.1 e apagar as demais
    * Mudar a versão no DESCRIPTION file
* Repositório pros arquivos binários
    * Ainda não entendi se posso ou devo colocá-los aqui no GitHub, onde e como
    * *Source forge* é uma alternativa, mas aí ter uma conta no Git Hub e outra no Source Forge??!!
    * Insistir um pouco mais com a pasta pública do Dropbox, testar isso daí
    * Ver com a Revista a questão da url
    
## Coisas que FICARAM PRA TRÁS
* leitura de arquivos em outros formatos

## TODO próxima versão
* Prescindir de Hmisc: rotular as variáveis com algum `attr(var, which='label') <- "kkk"

#### PROPOSTAS e DIVAGAÇÕES
* Pensar em **pacote** mesmo, não em *função*: quebrar a função em várias, separar suas funcionalidades
    * criar funções específicas, *v.g.* uma pra identificação e leitura do objeto, outra pra classificação do CID, outra juntando as anteriores **(aprender a usar `source()`)**
        * Já iniciei isso: ver o "`lerAIH.R`"
        * Aí quem sabe retomar a leitura de arquivos em outros formatos