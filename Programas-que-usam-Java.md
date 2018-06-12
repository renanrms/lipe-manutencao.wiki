Quando se baixa ou se copia para o computador um arquivo executável Java, pode-se ver este erro caso não se tenha o devido cuidado:

![Erro!]( https://github.com/renanrms/lipe-manutencao/blob/master/Captura%20de%20tela%20de%202018-06-12%2001:01:04.png )

O erro fica mais ou menos explicado na imagem: O arquivo não está marcado como executável e, por isso, não é permitido executá-lo por uma questão de segurança.

Para resolver o problema é só clicar com o botão direito no arquivo, clicar em "propriedades", ir para a aba "permissões" e selecionar "Permitir execução do arquivo como um programa".

Para uma solução via treminal, vá na pasta e digite:

    sudo chmod 744 nomeDoArquivo