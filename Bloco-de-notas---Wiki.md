Projeto do bloco de notas:
* O usuário cria anotações textuais (Salvas em arquivos .txt)
* Cada anotação é associada a um nome, a data e hora da criação ou última modificação. 
* O usuário pode editar, apagar e salvar suas anotações.


Planejamento:

   Etapa 1:
      Envolve a criação do primeiro arquivo de um usuário. Ainda sem interface, o usuário cria um arquivo .txt com suas anotações.

   Etapa 2:
      Envolve a criação de novas classes, como editar, permitindo que o usuário encontre suas anotações e edite-as.

   Etapa 3:
      Envolve a criação de interface, compondo o menu de opções e outras interações com o usuário.

   Etapa 4:
      Envolve testes. Verificação de erros e constatação da consequências de operações diversas. Através de método exaustivo, resolver conflitos encontrados e realizar o tratamento de exceções.

Classes:

    BlocoDeNotas:
        Onde se localiza a main. Engloba a criação do caminho onde será salvo o arquivo .txt e a verificação de sua existência prévia. Engloba também a outras classes: Edita; Menu; salvar.

    BlocoDeNotasInterface:
        Trata-se da interface. Aparência da janela, visualmente e estruturalmente editável. 

    Blocoindiv:
        Classe responsável pela formação estrutural de um arquivo .txt individualmente. Onde se captura a data e hora de criação/modificação do arquivo, salvando a informação no próprio arquivo. 

    Editar:
        Iniciada quando se escolhe a opção "Editar" no menu de opções. A classe abre uma anotação já existente para ser editada. Nela há duas opções: Visualizar a anotação, permitindo continua-la ou mesmo corrigi-la; Sem visualizar, reescrever a anotação, descartando edições passadas.

    EscreverNoBloco:
        Responsável pela primeira escrita no arquivo de anotação. Classe integrada à interface, possibilitando o usuário escrever no bloco.

    Menu:
        Quando verificou-se a existência de um bloco de anotação com o nome do usuário escrito a classe "Menu" opera. Trata-se de uma interface que possibilita o usuário Apagar, Editar ou Salvar sua anotação.

    NovaAnotacao:
        Quando verificou-se a não existência de um bloco de anotação com o nome do usuário escrito se abre a janela responsável pela criação de uma anotação. Antes dela não se chega a aparecer o menu de opções.

    Procura:
        Classe onde ocorre a busca seja pelo nome, pela meta-tag ou pela data de modificação da anotação. Esta classe usa o método de StringTokenizer que ler cada string de um arquivo. Comparando-se as strings lidas com o que se queira é quese completa a busca.

Evolução:
    O projeto pode evoluir e ser aperfeiçoado a fim de ter mais opções de formato de arquivo 
para o bloco por exemplo .pdf e outros. A interface é bastante flexível, podendo se obter aspectos cada
vez mais modernos. O recurso de associar dois ou mais blocos (de usuários diferentes) pode ser também acionado
A fim de ver mais de uma anotação por vez. A criação de sistema de proteção para acesso a visualização ou edição
de um bloco pode ser outra opção de evolução para o projeto.

Vídeo do Projeto:

https://drive.google.com/open?id=0B4sv8yZW6mEVYTE2clgzWkIxUDA