![Captura de tela 2025-04-10 090805](https://github.com/user-attachments/assets/70db5e5c-2113-49ec-a8c5-c222e0907157)

1) Iniciamos o Main Dart com o procedimento padrão, criando o Scaffold, MaterialApp, AppBar e etc.

2) Após isso, criamos o FilmListState e dentro dele, criamos a variável filmes, sendo uma lista que está vazia por enquanto.

3) Então, criamos o método LoadMovies. Esse método é responsável por ler o documento Json e passar suas informações para a variável filmes. Aprofundando esse método, ele determina a variável local JsonString que recebe a resposta do método LoadString, que compila uma cadeia de caracteres e retorna um resultado. Também criamos a variável local JsonResponse, que recebe o resultado do método json.decode(JsonString), responsável por decodificar o Json. Para finalizar, setamos um estado e estabelecemos que o filmes (a lista sem valor até entao) será igual a JsonResponse, fazendo com que os dados do Json sejam passados a uma variável

![Captura de tela 2025-04-10 090816](https://github.com/user-attachments/assets/8a1ac17e-1ef3-42b2-b47c-0442544e6364)


4) Já o segundo print corresponde a forma que implementamos a lista na página

5) Criamos um listbuilder com a extensão correspondente a quantidade de itens presentes na lista.

6) Então fazemos que retornem cards que apresentarão todos os objetos presentes no json. Para fazer que os dados apareçam, colocamos title: Text(filme["titulo"]), que faz que o título tenha o valor do atributo "titulo" presente na lista filmes, fazemos o mesmo com a parte do ano, descrição e diretor.

![Captura de tela 2025-04-10 103520](https://github.com/user-attachments/assets/caacaef0-369d-4530-aa05-33fbc10fc081)

**Nosso projeto em funcionamento, provando que o código está correto :)**


