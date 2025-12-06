## Main.dart

```csharp
import 'package:flutter/material.dart';
import 'package:api_tboi/menu.dart';
import 'package:api_tboi/creditos.dart';

void main() {
  runApp(const MaterialApp(title: "App", home: MainApp()));
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', 
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Container(
          decoration: BoxDecoration(
            image: DecorationImage(
              image: AssetImage('assets/img/bgCh.png'),
              fit: BoxFit.cover,
            ),
          ),
          padding: const EdgeInsets.all(20.0),
          child: GridView.count(
            crossAxisCount: 1,
            physics: NeverScrollableScrollPhysics(),
            children: <Widget>[
              // Primeira linha
              InkWell(
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute(builder: (context) => const Menu()),
                  );
                },
                child: Card(
                  shape: RoundedRectangleBorder(
                    side: BorderSide(
                      color: const Color.fromARGB(175, 77, 39, 28),
                      width: 2.0,
                    ),
                    borderRadius: BorderRadius.circular(16.0),
                  ),
                  color: Color.fromARGB(186, 202, 186, 178),
                  elevation: 4.0,
                  child: Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Image.asset(
                          'assets/img/boneco.png',
                          height: 300,
                          width: 600,
                        ),
                        SizedBox(height: 2),
                        Text(
                          "COMEÇAR?",
                          style: TextStyle(
                            color: const Color.fromARGB(255, 27, 9, 0),
                            fontSize: 30,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ],
                    ),
                  ),
                ),
              ),
              InkWell(
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute(builder: (context) => const Creditos()),
                  );
                },
                child: SizedBox(
                  width: 200,
                  height: 70,
                  child: Center(
                    child: Text(
                      "CRÉDITOS",
                      style: TextStyle(
                        fontSize: 24,
                        color: Color.fromARGB(255, 27, 9, 0),
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
A main.dart é a página principal do palicativo, sendo o ponto principal que faz a navegação funcionar por ser definida como MainApp. Ela possui uma AppBar que transparente mostrando uma logo fictícia criada pela dupla como uma imagem apenas para complementar a estilização do aplicativo.

No body temos uma imagem de fundo com relação ao tema do projeto, temos um card e dois botões que movem o usuário para outras telas e possuem as seguintes características:

- O card move para a tela de menu quando clicado. Ele possui uma cor de papel velho para se assemelhar ao seu fundo seguindo a estética do aplicativo e possui uma imagem de um personagem atrelado a ele e um texto logo abaixo dizendo "COMEÇAR?".

- O botão move o usuário para a tela de créditos da API quando clicado. Ele possui cores semelhantes a do card presente na mesma tela para não causar desconforto visual, dentro do botão tem um texto dizendo "CRÉDITOS" indicando para onde ele leva.

- o botão voltar tem um texto dizendo "VOLTAR" e quando clicado ele usa o pop(context) que faz voltar para a página anterior.
---

## Menu.dart

```csharp
import 'package:flutter/material.dart';
import 'package:api_tboi/personagens.dart';
import 'package:api_tboi/chefes.dart';
import 'package:api_tboi/itens.dart';

void main() {
  runApp(const Menu());
}

class Menu extends StatelessWidget {
  const Menu({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', // coloque o nome que você definir
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Scrollbar(
          child: Container(
            decoration: BoxDecoration(
              image: DecorationImage(
                image: AssetImage('assets/img/bgCh.png'),
                fit: BoxFit.cover,
              ),
            ),
            padding: const EdgeInsets.all(20.0),
            child: GridView.count(
              crossAxisCount: 1,
              children: <Widget>[
                // Primeira linha
                InkWell(
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(builder: (context) => const Person()),
                    );
                  },
                  child: Card(
                    shape: RoundedRectangleBorder(
                      side: BorderSide(
                        color: const Color.fromARGB(175, 77, 39, 28),
                        width: 2.0,
                      ),
                      borderRadius: BorderRadius.circular(16.0),
                    ),
                    color: Color.fromARGB(186, 202, 186, 178),
                    elevation: 4.0,
                    child: Center(
                      child: Column(
                        mainAxisAlignment: MainAxisAlignment.center,
                        children: [
                          Image.asset(
                            'assets/img/personagem.png',
                            height: 200,
                            width: 900,
                          ),
                          SizedBox(height: 2),
                          Text(
                            "PERSONAGENS",
                            style: TextStyle(
                              color: const Color.fromARGB(255, 27, 9, 0),
                              fontSize: 30,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                        ],
                      ),
                    ),
                  ),
                ),
                InkWell(
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(builder: (context) => const Chefe()),
                    );
                  },
                  child: Card(
                    shape: RoundedRectangleBorder(
                      side: BorderSide(
                        color: const Color.fromARGB(175, 77, 39, 28),
                        width: 2.0,
                      ),
                      borderRadius: BorderRadius.circular(16.0),
                    ),
                    color: Color.fromARGB(186, 202, 186, 178),
                    elevation: 4.0,
                    child: Center(
                      child: Column(
                        mainAxisAlignment: MainAxisAlignment.center,
                        children: [
                          Image.asset(
                            'assets/img/chefe.webp',
                            height: 300,
                            width: 600,
                          ),
                          SizedBox(height: 2),
                          Text(
                            "CHEFES",
                            style: TextStyle(
                              color: const Color.fromARGB(255, 27, 9, 0),
                              fontSize: 30,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                        ],
                      ),
                    ),
                  ),
                ),
                InkWell(
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(builder: (context) => const Item()),
                    );
                  },
                  child: Card(
                    shape: RoundedRectangleBorder(
                      side: BorderSide(
                        color: const Color.fromARGB(175, 77, 39, 28),
                        width: 2.0,
                      ),
                      borderRadius: BorderRadius.circular(16.0),
                    ),
                    color: Color.fromARGB(186, 202, 186, 178),
                    elevation: 4.0,
                    child: Center(
                      child: Column(
                        mainAxisAlignment: MainAxisAlignment.center,
                        children: [
                          Image.asset(
                            'assets/img/item.webp',
                            height: 200,
                            width: 600,
                          ),
                          SizedBox(height: 2),
                          Text(
                            "ITENS",
                            style: TextStyle(
                              color: const Color.fromARGB(255, 27, 9, 0),
                              fontSize: 30,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                        ],
                      ),
                    ),
                  ),
                ),
                InkWell(
                  onTap: () {
                    Navigator.pop(context);
                  },
                  child: SizedBox(
                    width: 200,
                    height: 70,
                    child: Center(
                      child: Text(
                        "VOLTAR",
                        style: TextStyle(
                          fontSize: 24,
                          color: Color.fromARGB(255, 27, 9, 0),
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```
O menu.dart é acessado após o usuário clicar no card da tela main, ela tem uma estrutura parecida com a anterior só que agora com 3 cards que funcionam como botões que levam para a próxima tela, cada um dos cards possuem imagens salvas dentro da pasta do projeto e tem como principais características:

- O primeiro card possui uma imagem do personagem principal do jogo e um texto escrito "PERSONAGENS" indicando a tela que leva quando clicado sendo ela
Personagens.dart.

- O segundo card segue o mesmo padrão de imagem e texto, sua imagem agora é um chefe do jogo e o seu texto diz "CHEFES", quando clicado leva o usuário
para a página Chefes.dart.

- O terceiro card possui uma imagem de um item do jogo e um texto dizendo "ITENS" indicando que quando for clicado levará até a página Itens.dart

e por fim temos um botão na parte de baixo de voltar como dito anteriormente.<p></p>

---

## Creditos.dart
```csharp
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

void main() {
  runApp(const Creditos());
}

class Creditos extends StatelessWidget {
  const Creditos({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', // coloque o nome que você definir
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Container(
          decoration: BoxDecoration(
            image: DecorationImage(
              image: AssetImage('assets/img/bgCh.png'),
              fit: BoxFit.cover,
            ),
          ),
          padding: const EdgeInsets.all(20.0),
          child: GridView.count(
            crossAxisCount: 1,
            physics: NeverScrollableScrollPhysics(),
            children: <Widget>[
              // Primeira linha
              InkWell(
                onTap: () async {
                  const url = 'https://bindingofisaac.docs.apiary.io/#';
                  if (await canLaunchUrl(Uri.parse(url))) {
                    await launchUrl(
                      Uri.parse(url),
                      mode: LaunchMode.externalApplication,
                    );
                  }
                },
                child: Card(
                  shape: RoundedRectangleBorder(
                    side: BorderSide(
                      color: const Color.fromARGB(175, 77, 39, 28),
                      width: 2.0,
                    ),
                    borderRadius: BorderRadius.circular(16.0),
                  ),
                  color: Color.fromARGB(186, 202, 186, 178),
                  elevation: 4.0,
                  child: Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Text(
                          "QUEREMOS ENTREGAR OS NOSSOS AGRADECIMENTOS PARA A API UTILIZADA, ESTA QUE FOI UTILIZADA PARA TODAS INFORMAÇÕES COLOCADAS DENTRO DO APP!",
                          style: TextStyle(
                            fontSize: 24,
                            color: Color.fromARGB(255, 27, 9, 0),
                            fontWeight: FontWeight.bold,
                          ),
                          textAlign: TextAlign.center,
                        ),
                        SizedBox(height: 50),
                        Text(
                          "CLIQUE PARA CONHECER!",
                          style: TextStyle(
                            color: const Color.fromARGB(255, 27, 9, 0),
                            fontSize: 30,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ],
                    ),
                  ),
                ),
              ),
              InkWell(
                onTap: () {
                  Navigator.pop(context);
                },
                child: SizedBox(
                  width: 200,
                  height: 70,
                  child: Center(
                    child: Text(
                      "VOLTAR",
                      style: TextStyle(
                        fontSize: 24,
                        color: Color.fromARGB(255, 27, 9, 0),
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
A creditos.dart é uma página simples que se assemelha em estilo com a página main, ela mmostra um grande card que possui um texto explicando sobre o projeto e o uso da API e quando é clicado utiliza do launchUrl que faz ele abrir o endereçõ original da API usada no projeto e possui um botão na parte de baixo de voltar como dito anteriormente.

---

## Personagens.dart

```csharp
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:api_tboi/classes.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(const Person());
}

class Person extends StatefulWidget {
  const Person({super.key});

  @override
  State<Person> createState() => _PersonState();
}

class _PersonState extends State<Person> {
  List<Personagens> personagem = List.empty();

  void acharPersonagens() async {
    final response = await http.get(
      Uri.parse("https://isaac.jamesmcfadden.co.uk/api/v1/character"),
    );

    if (response.statusCode == 200) {
      // Se o servidor retornar uma resposta OK, decodifica o JSON
      final data = json.decode(response.body);
      setState(() {
        personagem = (data["data"] as List)
            .map((personagem) => Personagens.fromJson(personagem))
            .toList();
      });
    } else {
      // Se a requisição falhar, lance uma exceção
      throw Exception('Falha ao carregar item');
    }
  }

  @override
  void initState() {

    super.initState();
    acharPersonagens();
  }

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', // coloque o nome que você definir
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Container(
          decoration: BoxDecoration(
            image: DecorationImage(
              image: AssetImage('assets/img/bgCh.png'),
              fit: BoxFit.cover,
            ),
          ),
          padding: const EdgeInsets.all(20.0),
          child: GridView.builder(
            itemCount: personagem.length,
            gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 2,
              crossAxisSpacing: 2,
              mainAxisSpacing: 2,
              childAspectRatio: 0.75,
            ),
            physics: NeverScrollableScrollPhysics(),
            itemBuilder: (context, index) {
              return SizedBox(
                width: 200,
                height: 70,
                child: Center(
                  child: InkWell(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const Person(),
                        ),
                      );
                    },
                    child: Card(
                      shape: RoundedRectangleBorder(
                        side: BorderSide(
                          color: const Color.fromARGB(175, 77, 39, 28),
                          width: 2.0,
                        ),
                        borderRadius: BorderRadius.circular(16.0),
                      ),
                      color: Color.fromARGB(186, 202, 186, 178),
                      elevation: 4.0,
                      child: Center(
                        child: Column(
                          mainAxisAlignment: MainAxisAlignment.center,
                          children: [
                            Image.network(
                              personagem[index].spriteUrl ?? "",
                              height: 200,
                              width: 900,
                            ),
                            SizedBox(height: 2),
                            Text(
                              personagem[index].name ?? "",
                              style: TextStyle(
                                color: const Color.fromARGB(255, 27, 9, 0),
                                fontSize: 30,
                                fontWeight: FontWeight.bold,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),
                ),
              );
            },
          ),
        ),
      ),
    );
  }
}
```

Começamos o script `personagens.dart` fazendo com que ela receba `widget` `stateful` que é um widget mutável. Isso vai permitir a atualização de configurações dentro da página. 

Logo em seguida, criamos o parâmetro `acharPersonagens` que funcionaria de forma assíncrona, esperando que o http.get pegue os dados mantidos na API na aba `"Characters"`. Isso caso a API estivesse funcionando. Nota-se que ela somente funcionará após o servidor ter respondido, isso sendo feito com o `final response`. Então, caso responda, ele retornará uma resposta "Ok" (200), então ele retorna uma resposta em `Json` então retornamos "Data" em uma lista e colocamos o objeto personagem em Personagens, mas caso dê erro, ele envia uma mensagem como forma de exceção "Falha ao carregar item".

Buscamos logo em seguida todos os dados. Depois disso, no método build, construímos toda a interface da página.
Começamos com um `MaterialApp`, seguido de um `Scaffold` que define a estrutura principal da tela. A AppBar é personalizada com fundo transparente, maior altura e o logo centralizado.
No corpo da página colocamos um Container com uma imagem de fundo, e dentro dele utilizamos um `GridView.builder` para exibir todos os personagens retornados pela API. Cada item do grid é um Card clicável `(InkWell)`, mostrando a imagem `(Image.network)` e o nome do personagem.
Ao clicar em qualquer card, o usuário é levado para outra página usando `Navigator.push`, permitindo navegar aos detalhes do personagem.


---
## Itens.dart

```csharp
import 'dart:convert';
import 'package:api_tboi/personagens.dart';
import 'package:flutter/material.dart';
import 'package:api_tboi/classes.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(const Item());
}

class Item extends StatefulWidget {
  const Item({super.key});

  @override
  State<Item> createState() => _ItemState();
}

class _ItemState extends State<Item> {
  List<Itens> item = List.empty();

  void acharItem() async {
    final response = await http.get(
      Uri.parse("https://isaac.jamesmcfadden.co.uk/api/v1/item"),
    );

    if (response.statusCode == 200) {
      // Se o servidor retornar uma resposta OK, decodifica o JSON
      final data = json.decode(response.body);
      setState(() {
        item = (data["data"] as List)
            .map((item) => Itens.fromJson(item))
            .toList();
      });
    } else {
      // Se a requisição falhar, lance uma exceção
      throw Exception('Falha ao carregar item');
    }
  }

  @override
  void initState() {
    super.initState();
    acharItem();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', // coloque o nome que você definir
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Container(
          decoration: BoxDecoration(
            image: DecorationImage(
              image: AssetImage('assets/img/bgIt.png'),
              fit: BoxFit.cover,
            ),
          ),
          padding: const EdgeInsets.all(20.0),
          child: GridView.builder(
            itemCount: item.length,
            gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 2,
              crossAxisSpacing: 2,
              mainAxisSpacing: 2,
              childAspectRatio: 0.75,
            ),
            physics: NeverScrollableScrollPhysics(),
            itemBuilder: (context, index) {
              return SizedBox(
                width: 200,
                height: 70,
                child: Center(
                  child: InkWell(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const Person(),
                        ),
                      );
                    },
                    child: Card(
                      shape: RoundedRectangleBorder(
                        side: BorderSide(
                          color: const Color.fromARGB(175, 77, 39, 28),
                          width: 2.0,
                        ),
                        borderRadius: BorderRadius.circular(16.0),
                      ),
                      color: Color.fromARGB(186, 202, 186, 178),
                      elevation: 4.0,
                      child: Center(
                        child: Column(
                          mainAxisAlignment: MainAxisAlignment.center,
                          children: [
                            Image.network(
                              item[index].spriteUrl ?? "",
                              height: 200,
                              width: 900,
                            ),
                            SizedBox(height: 2),
                            Text(
                              item[index].name ?? "",
                              style: TextStyle(
                                color: const Color.fromARGB(255, 27, 9, 0),
                                fontSize: 30,
                                fontWeight: FontWeight.bold,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),
                ),
              );
            },
          ),
        ),
      ),
    );
  }
}
```

Começamos o script `item.dart` do mesmo jeito que fizemos com personagens e chefes: usando um `StatefulWidget` para permitir que a tela atualize automaticamente assim que a API devolver os dados. Esse padrão já funciona muito bem no seu projeto, então seguimos ele aqui também.

Logo em seguida, criamos o método `acharItem`, que funciona de forma assíncrona e segue praticamente a mesma lógica dos outros métodos que você fez. Ele faz um `http.get`, só que agora acessando a rota "item" da API. Como sempre, o final response fica esperando o servidor responder antes de continuar.

Se o servidor devolver o famoso status 200, nós decodificamos o JSON, pegamos o campo "data" e transformamos tudo em uma lista de objetos Itens, usando o `Itens.fromJson`. Depois disso colocamos tudo dentro do `setState`, assim a tela se reconstrói com os itens carregados. Caso aconteça algum erro, a exceção é lançada com a mesma frase “Falha ao carregar item”, mantendo o padrão do projeto.

No `initState`, chamamos o `acharItem()` logo que a página é inicializada — igualzinho ao que fizemos com personagens e chefes.

A parte visual segue totalmente o mesmo estilo das outras telas, só mudando a imagem de fundo (agora é a bgIt.png). Continuamos com o `MaterialApp` e o `Scaffold`, a `AppBar` transparente com o logo centralizado e uma altura maior, deixando o visual consistente em todas as páginas.

Dentro do corpo (body), usamos novamente um `Container` com a imagem de fundo e o `GridView.builder` para listar os itens. Cada item aparece dentro de um Card com borda personalizada, cor, sombra e arredondamento — tudo igual às páginas anteriores, justamente para manter sua identidade visual.

Cada card contém a imagem do item carregada com `Image.network` e logo abaixo o nome do item. Tudo organizado dentro de uma coluna, centralizado e com o mesmo estilo de texto dos outros menus.

Envolvendo o card temos um `InkWell`, o que deixa ele clicável. Quando o usuário toca nele, chamamos o `Navigator.push` para levar para outra página — exatamente do mesmo jeito que você já fez nas outras classes.

Ou seja: aqui seguimos o mesmo padrão de tudo que você já estruturou antes. A diferença real está só na rota da API, na classe que recebe os dados (Itens) e no fundo que muda conforme o conteúdo da página. Todo o resto mantém o estilo que você já criou, deixando o projeto bem organizado e consistente.


---

##  Chefes.dart

```csharp
import 'dart:convert';
import 'package:api_tboi/personagens.dart';
import 'package:flutter/material.dart';
import 'package:api_tboi/classes.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(const Chefe());
}

class Chefe extends StatefulWidget {
  const Chefe({super.key});

  @override
  State<Chefe> createState() => _ChefeState();
}

class _ChefeState extends State<Chefe> {
  List<Chefes> chefes = List.empty();

  void acharChefes() async {
    final response = await http.get(
      Uri.parse("https://isaac.jamesmcfadden.co.uk/api/v1/boss"),
    );

    if (response.statusCode == 200) {
      // Se o servidor retornar uma resposta OK, decodifica o JSON
      final data = json.decode(response.body);
      setState(() {
        chefes = (data["data"] as List)
            .map((chefes) => Chefes.fromJson(chefes))
            .toList();
      });
    } else {
      // Se a requisição falhar, lance uma exceção
      throw Exception('Falha ao carregar item');
    }
  }

  @override
  void initState() {

    super.initState();
    acharChefes();
  }

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        extendBodyBehindAppBar: true,
        appBar: AppBar(
          backgroundColor: const Color.fromARGB(0, 0, 0, 0),
          elevation: 0,
          centerTitle: true,
          // Aumenta a altura da AppBar
          toolbarHeight: 120,
          title: Image.asset(
            'assets/img/logo.png', // coloque o nome que você definir
            fit: BoxFit.contain,
            height: 120,
          ),
        ),

        body: Container(
          decoration: BoxDecoration(
            image: DecorationImage(
              image: AssetImage('assets/img/bgEm.png'),
              fit: BoxFit.cover,
            ),
          ),
          padding: const EdgeInsets.all(20.0),
          child:GridView.builder(
            itemCount: chefes.length,
            gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 2,
              crossAxisSpacing: 2,
              mainAxisSpacing: 2,
              childAspectRatio: 0.75,
            ),
            physics: NeverScrollableScrollPhysics(),
            itemBuilder: (context, index) {
              return SizedBox(
                width: 200,
                height: 70,
                child: Center(
                  child: InkWell(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const Person(),
                        ),
                      );
                    },
                    child: Card(
                      shape: RoundedRectangleBorder(
                        side: BorderSide(
                          color: const Color.fromARGB(175, 77, 39, 28),
                          width: 2.0,
                        ),
                        borderRadius: BorderRadius.circular(16.0),
                      ),
                      color: Color.fromARGB(186, 202, 186, 178),
                      elevation: 4.0,
                      child: Center(
                        child: Column(
                          mainAxisAlignment: MainAxisAlignment.center,
                          children: [
                            Image.network(
                              chefes[index].spriteUrl ?? "",
                              height: 200,
                              width: 900,
                            ),
                            SizedBox(height: 2),
                            Text(
                              chefes[index].name ?? "",
                              style: TextStyle(
                                color: const Color.fromARGB(255, 27, 9, 0),
                                fontSize: 30,
                                fontWeight: FontWeight.bold,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),
                ),
              );
            },
          ),
        ),
      ),
    );
  }
}
```
---

## Classes.dart (Todas as classes utilizadas)

```csharp
class Personagens {
  String? id;
  String? name;
  String? url;
  String? spriteUrl;

  Personagens({this.id, this.name, this.url, this.spriteUrl});

  Personagens.fromJson(Map<String, dynamic> json) {
    id = json['id'];
    name = json['name'];
    url = json['url'];
    spriteUrl = json['sprite_url'];
  }

  Map<String, dynamic> toJson() {
    final Map<String, dynamic> data = <String, dynamic>{};
    data['id'] = id;
    data['name'] = name;
    data['url'] = url;
    data['sprite_url'] = spriteUrl;
    return data;
  }
}


class Chefes {
  String? id;
  String? name;
  String? url;
  String? spriteUrl;

  Chefes({this.id, this.name, this.url, this.spriteUrl});

  Chefes.fromJson(Map<String, dynamic> json) {
    id = json['id'];
    name = json['name'];
    url = json['url'];
    spriteUrl = json['sprite_url'];
  }

  Map<String, dynamic> toJson() {
    final Map<String, dynamic> data = <String, dynamic>{};
    data['id'] = id;
    data['name'] = name;
    data['url'] = url;
    data['sprite_url'] = spriteUrl;
    return data;
  }
}

class Itens {
  String? id;
  String? name;
  String? url;
  String? spriteUrl;

  Itens({this.id, this.name, this.url, this.spriteUrl});

  Itens.fromJson(Map<String, dynamic> json) {
    id = json['id'];
    name = json['name'];
    url = json['url'];
    spriteUrl = json['sprite_url'];
  }

  Map<String, dynamic> toJson() {
    final Map<String, dynamic> data = <String, dynamic>{};
    data['id'] = id;
    data['name'] = name;
    data['url'] = url;
    data['sprite_url'] = spriteUrl;
    return data;
  }
}
```