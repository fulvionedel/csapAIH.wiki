Welcome to the csapAIH wiki!
## Versão 0.0.1
* O pacote pode ser instalado com `devtools::install_github("fulvionedel/csapAIH")`
    * em Linux (Ubuntu, ao menos), OS X e Windows
* O pacote pode ser instalado a partir de arquivos binários (.zip e .tar.gz) locais ou url, nas três plataformas

## Versão 0.0.2

## TODO coisas IMEDIATAS
* Revisar o texto das ajudas, especialmente o csapAIH.Rd muita coisa mudou da versão `0.0.5` pra `0.0.7` (v. "ficaram pra trás") que não foi bem documentada
    * acho que tá
* No rWindows, o 'pop-up' da ajuda que aparece ao escrever o nome da função tem conflito de encoding, aparece com símbolos estranhos.
    * Na ajuda (`?csapAIH?`) aparece bem.  
    * tirei os acentos em  alguns títulos
* Repositório pros arquivos binários
    * Ainda não entendi se posso ou devo colocá-los aqui no GitHub, onde e como
    * Essa é uma das funções da "release"?
    
## TODO próxima versão

#### Pensar em **pacote** mesmo, não em *função*
  * quebrar a função em várias, separar suas funcionalidades
    * criar funções específicas, *v.g.* uma pra identificação e leitura do objeto, outra pra classificação do CID, outra juntando as anteriores **(aprender a usar `source()`)**
        * Já iniciei isso: ver o "`lerAIH.R`"
        * Trazer pra cá também a "plot_pir(){Rcoisas}"
  * passar pro inglês :|

#### Retornar data frame com frequências de excluídos

