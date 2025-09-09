# **Descrição do Desenvolvimento do App**

Este aplicativo foi desenvolvido em Flutter com o objetivo de apresentar informações detalhadas sobre filmes, incluindo sinopse, direção, elenco, prêmios, links oficiais e uma galeria de imagens exclusiva para cada título. Também apresenta os jogos de inspiração para o nosso jogo, além de um arquivo JSON que lista os filmes e jogos.

# **Planejamento**

Planejamos o app primeiro fazendo o seu protótipo no canva. O protótipo inicialmente incluia tela inicial e 3 telas para cada filme, uma incluindo sinopse, outra incluindo informações gerais e outra para a galeria de imagens, porém decidimos na versão final deixar a tela de sinopse e informações gerais juntas, ficando assim 2 telas por filme e tela inicial. Fizemos o mesmo com a parte dos jogos, aplicando um padrão no projeto.


# **Processo de Criação**

Durante o desenvolvimento, utilizamos o Google Fonts para aplicar uma tipografia bonita, e o widget Stack com Image.asset para compor o background das telas.

Na tela incial, usamos principalmente o Image.asset, Align e child para organizar bem as imagens e títulos dos filmes, além do título da página.

Cada tela de filme possui um layout organizado com SingleChildScrollView para ter scroll na tela, imagens e blocos de texto formatados com RichText para deixar algumas partes do texto em negrito. Ao final de cada página, há um botão que redireciona o usuário para uma galeria de imagens do respectivo filme, criada com GridView.count, exibindo miniaturas em grade onde ficam as imagens.

O app usa conceitos de navegação entre telas com Navigator.push, uso de imagens locais, personalização visual e boa organização de código.