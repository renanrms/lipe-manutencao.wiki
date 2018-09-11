Quando se tenta executar um programa Java recém-baixado ou copiado para o computador, pode-se ver este erro caso não se tenha o devido cuidado:

![Erro!](https://github.com/renanrms/lipe-manutencao/blob/master/wiki-dados/erro_bit_executavel.png)

O erro fica mais ou menos explicado na imagem: O arquivo não está marcado como executável e, por isso, não é permitido executá-lo por uma questão de segurança.

Para resolver o problema é só clicar com o botão direito no arquivo, clicar em "propriedades", ir para a aba "permissões" e selecionar "Permitir execução do arquivo como um programa".

Para uma solução via treminal, vá na pasta e digite:

    sudo chmod 744 nomeDoArquivo