# ** Print da classe drama criada no drama.dart (arquivo direcionado a ela).**

1) Nela, declaramos 4 atributos: titulo, ano, descricao e diretor. Atribuimos seus tipos de dados, sendo o ano como int e os outros 3 como string.
Após isso, usamos o "Drama.v(this.titulo, this.ano, this.descricao, this.diretor);" para referenciar os dados da classe.

2) Posteriormente, implementamos o método FromJson para criar um objeto Dart a partir da estrutura Json, retornando um map. Dessa forma, associamos os atributos da classe aos atributos do arquivo json, como em "titulo = json["titulo"] as String,".

3) Também usamos o método ToJson, convertendo o objeto Dart em formato Json, retornando um map. Exemplo: "titulo": titulo,
![Captura de tela 2025-04-10 090728](https://github.com/user-attachments/assets/396712d1-0be9-414b-ba66-7c98e83707a6)
