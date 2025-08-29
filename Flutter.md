# Visual

## Página de Login:

- O login foi inserido no site afim de deixa-lo o mais semelhante possível de um app de streaming (Ex: Netflix, Amazon prime video, HBO MAX, etc).
O mesmo possui duas caixas de texto, sendo elas, a caixa de preenchimento do e-mail do usuário e a outra sendo a senha para entrar na "conta".
A tela de login também possui um botão denominado como "ENTRAR", cujo o qual leva o usuário até a página inicial (Home Screen) do Aplicativo.

![WhatsApp Image 2025-06-18 at 11 25 55](https://github.com/user-attachments/assets/7d649c75-f508-4118-81f7-7df3971221f5)

## Página Inicial (Home Screen):

- Nossa página inicial, acessada logo após o preenchimento de dados da página de login, também segue na estética de app de streaming como citado anteriormente, sendo possível observar um campo de pesquisa, uma aba de favoritos, uma aba de histórico, um campo de novidades(como se algo houvesse sido lançado no aplicativo) e também a aba de "**Filmes Utilizados**" cuja a qual tem 3 filmes sendo eles, "Central do Brasil" como escolha de filme brasileiro, "Oppenheimer" como escolha de filme extra e "O show de Truman" como escolha de filme reflexivo.

Além disso, a parte inferior do app possui uma homebar utilizada para retornar o usuário a pagina principal (**Ainda não Configurado**).

![WhatsApp Image 2025-06-18 at 11 25 17](https://github.com/user-attachments/assets/1994b376-d16e-4463-84db-90645c69f8c1)


# Código

## Tela de Login:

```csharp
import 'package:flutter/material.dart';
import 'package:filmes_dbc/telainicio.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: const LoginScreen(),
    );
  }
}

class LoginScreen extends StatelessWidget {
  const LoginScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      body: SafeArea(
        child: Center(
          child: Padding(
            padding: const EdgeInsets.symmetric(horizontal: 30.0),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Text(
                  'DBC',
                  style: TextStyle(
                    fontFamily: "Buran USSR",
                    fontSize: 40,
                    fontWeight: FontWeight.bold,
                    color: Colors.yellow,
                    letterSpacing: 2,
                  ),
                ),
                const Text(
                  'PROJECT',
                  style: TextStyle(
                    fontSize: 40,
                    fontWeight: FontWeight.bold,
                    color: Colors.yellow,
                    letterSpacing: 2,
                  ),
                ),
                const SizedBox(height: 40),

                // Email Field
                TextField(
                  decoration: InputDecoration(
                    hintText: 'Email',
                    prefixIcon: const Icon(Icons.person_outline),
                    filled: true,
                    fillColor: Colors.white,
                    contentPadding: const EdgeInsets.symmetric(
                        vertical: 15, horizontal: 20),
                    border: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(30),
                      borderSide: BorderSide.none,
                    ),
                  ),
                ),

                const SizedBox(height: 20),

                // Password Field
                TextField(
                  obscureText: true,
                  decoration: InputDecoration(
                    hintText: 'Senha',
                    prefixIcon: const Icon(Icons.lock_outline),
                    filled: true,
                    fillColor: Colors.white,
                    contentPadding: const EdgeInsets.symmetric(
                        vertical: 15, horizontal: 20),
                    border: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(30),
                      borderSide: BorderSide.none,
                    ),
                  ),
                ),

                const SizedBox(height: 30),

                // Login Button
                SizedBox(
                  width: double.infinity,
                  child: ElevatedButton(
                    onPressed: () {
                      Navigator.push(context, 
                      MaterialPageRoute(builder: (context) => Inicial())
                      );
                    },
                    style: ElevatedButton.styleFrom(
                      backgroundColor: Colors.yellow,
                      foregroundColor: Colors.black,
                      padding: const EdgeInsets.symmetric(vertical: 15),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(30),
                      ),
                    ),
                    child: const Text('ENTRAR'),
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

O código é basicamente o ponto de partida do app e monta a tela de login que o usuário vê primeiro. Ele começa com a função main(), que roda o widget MyApp. Esse widget, por sua vez, configura o MaterialApp, desativando o banner de debug que aparece no canto da tela e define que a primeira tela a ser exibida vai ser a LoginScreen para dar uma vibe de app streaming.

A LoginScreen é um widget do tipo StatelessWidget, ou seja, não tem estado interno. O layout dela é todo construído em cima de um Scaffold com fundo preto, e centralizado com uma Column dentro da SafeArea. O topo da tela mostra nossa logo “DBC PROJECT” com uma fonte estilizada, letras maiúsculas, na cor amarela, tudo pra dar uma personalidade a mais ao app.

Logo abaixo vêm os dois campos de entrada de dados. O primeiro é para o e-mail com um icone de pessoa (deixa mais entendível o que deve ser colocado no campo) e o segundo é o campo de senha, que funciona da mesma forma, mas com o texto oculto e um ícone de cadeado. Ambos são simples e servem só para capturar texto, sem validação nem nada por enquanto.

Logo abaixo temos botão “ENTRAR”. Ele é um ElevatedButton com fundo amarelo e texto preto. Quando o usuário clica nesse botão, o app navega utilizando o Navigator.push, que leva pra uma tela chamada Inicial  que está no arquivo telainicio.dart, cujo o qual também foi importado lá no início do código.
No geral, esse código monta uma interface de login bem direta, com visual estilizado e funcionalidade básica de navegação. Não tem autenticação real ou validação dos campos, mas serve como estrutura inicial para levar o usuário até a HomeScreen. Por enquanto, ele apenas serve como uma porta de entrada visual pro usuário acessar o restante do app. (Haverá mudanças posteriores!!).

## Tela Inicial (HomeScreen):

```csharp
import 'package:flutter/material.dart';

class Inicial extends StatelessWidget {
  const Inicial({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      bottomNavigationBar: BottomNavigationBar(
        showSelectedLabels: false,
        showUnselectedLabels: false,
        backgroundColor: Colors.white,
        selectedItemColor: Colors.black,
        unselectedItemColor: Colors.grey,
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.favorite_border), label: ''),
          BottomNavigationBarItem(icon: Icon(Icons.history), label: ''),
          BottomNavigationBarItem(icon: Icon(Icons.home), label: ''),
          BottomNavigationBarItem(icon: Icon(Icons.person_outline), label: ''),
        ],
      ),
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 16.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const SizedBox(height: 16),
              const Center(
                child: Text(
                  'DBC',
                  style: TextStyle(
                    color: Colors.yellow,
                    fontSize: 32,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ),
              const SizedBox(height: 16),

              // Search Bar
              TextField(
                decoration: InputDecoration(
                  hintText: 'Buscar',
                  prefixIcon: const Icon(Icons.search),
                  filled: true,
                  fillColor: Colors.white,
                  contentPadding: const EdgeInsets.symmetric(vertical: 0),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(30),
                    borderSide: BorderSide.none,
                  ),
                ),
              ),

              const SizedBox(height: 20),

              // Buttons
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: [
                  OutlinedButton.icon(
                    onPressed: () {},
                    icon:
                        const Icon(Icons.favorite_border, color: Colors.white),
                    label: const Text('Favoritos',
                        style: TextStyle(color: Colors.white)),
                    style: OutlinedButton.styleFrom(
                      side: const BorderSide(color: Colors.white),
                    ),
                  ),
                  OutlinedButton.icon(
                    onPressed: () {},
                    icon: const Icon(Icons.history, color: Colors.white),
                    label: const Text('Histórico',
                        style: TextStyle(color: Colors.white)),
                    style: OutlinedButton.styleFrom(
                      side: const BorderSide(color: Colors.white),
                    ),
                  ),
                ],
              ),

              const SizedBox(height: 16),

              // Banner
              Container(
                height: 195,
                decoration: BoxDecoration(
                  color: Colors.grey[800],
                  borderRadius: BorderRadius.circular(12),
                ),
                child: Row(
                  children: [
                    const SizedBox(width: 16),
                    const Text(
                      'Novidades',
                      style: TextStyle(color: Colors.white, fontSize: 18),
                    ),
                    const SizedBox(width: 16),
                    Expanded(
                      child: ClipRRect(
                        borderRadius: BorderRadius.circular(12.0),
                        child: Image.asset(
                        'assets/tlou2.jpg',
                        fit: BoxFit.cover,
                        )
                      ),
                    )
                  ],
                ),
              ),

              const SizedBox(height:100),

              const Text(
                'Filmes utilizados',
                style: TextStyle(
                    color: Colors.white,
                    fontSize: 18,
                    fontWeight: FontWeight.bold),
              ),

              const SizedBox(height: 12),

              // Movie List
              SizedBox(
                height: 250,
                child: ListView(
                  scrollDirection: Axis.horizontal,
                  children: [
                    movieCard(
                      image:
                          'assets/Central_do_Brasil.jpg',
                      title: 'Central do Brasil',
                      subtitle: 'Filme Brasileiro',
                    ),
                    movieCard(
                      image:
                          'assets/Oppenheimer.jpg',
                      title: 'Oppenheimer',
                      subtitle: 'Escolha Extra',
                    ),
                    movieCard(
                      image:
                          'assets/o_show_de_truman.jpg',
                      title: 'O show de Truman',
                      subtitle: 'Filme Reflexivo',
                    ),
                  ],
                ),
              )
            ],
          ),
        ),
      ),
    );
  }

  Widget movieCard(
      {required String image,
      required String title,
      required String subtitle}) {
    return Container(
      width: 120,
      margin: const EdgeInsets.only(right: 12),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          ClipRRect(
            borderRadius: BorderRadius.circular(8),
            child: Image.network(
              image,
              height: 120,
              width: 120,
              fit: BoxFit.cover,
            ),
          ),
          const SizedBox(height: 8),
          Text(
            subtitle,
            style: const TextStyle(color: Colors.white70, fontSize: 12),
          ),
          Text(
            title,
            style: const TextStyle(
                color: Colors.white, fontWeight: FontWeight.bold, fontSize: 14),
          ),
        ],
      ),
    );
  }
}
```

Este segundo código é responsável por mostrar a tela principal do app depois que o usuário faz o login. Ele começa com a classe Inicial, que também é um StatelessWidget, porém, é criado outro MaterialApp. Dentro do código, a tela principal mesmo é o HomeScreen. Ela também é Stateless e usa um Scaffold com fundo preto. A parte inferior da tela tem uma BottomNavigationBar, que serve como um menu fixo com quatro ícones: favoritos, histórico, home e perfil. Os botões estão ali prontos, com estilo e tudo, mas ainda não fazem nada quando clicados (Ainda preciso implementar a navegação entre as páginas quanto a esses botões).

Na parte de cima da tela tem um título central com a logo simplificada "DBC", estilizado em amarelo e com uma fonte um pouco maior. Logo abaixo temos uma barra de busca feita com TextField, com fundo branco, ícone de lupa e cantos arredondados. Assim como os campos da tela de login, ele só serve pra digitar e deixar com a estética de streming. (Não tem funcionalidade real de busca por enquanto).

Em baixo da barra de busca temos dois botões: "Favoritos" e "Histórico". Os dois são OutlinedButton.icon com ícones e texto na cor branca, e têm bordas contornadas. Eles também não fazem nada ainda, mas já estão complementando no visual do app. Após isso, é possível observar um banner que simula uma área de destaque com novidades de catalogo. Ele é feito com um Container cinza escuro e tem texto de um lado e uma imagem do outro. A imagem representando a obra de adaptação dos games distribuída pela HBO MAX “The Last of Us”.

Mais abaixo, próximo ao fim da tela, temos o campo de “Filmes utilizados”, com um título em branco. Logo após, temos uma ListView com três filmes escolhidos pelo grupo, sendo eles “Central do Brasil” como escolhade filme brasileiro, “Oppenheimer” como escolha de filme extra e por fim “O Show de Truman” como escolha de filme reflexivo. Cada filme é exibido usando uma função chamada movieCard, que cria um campo por assim dizer com a imagem banner de cada filme, um subtítulo (tipo “Filme Brasileiro”) e o nome do filme.




# Informações Importantes!!!

1. Não conseguimos puxar os scripts pelo git pois havia o seguinte erro:

![WhatsApp Image 2025-06-18 at 11 59 13](https://github.com/user-attachments/assets/17551c07-93bb-41dc-b362-1075f7424cc0)

Pedimos ajuda para a professora Nivia e ela também não conseguiu puxar os scripts e nos recomendou colocar os arquivos principais em .TXT e enviar no repositório.

2. Também não foi possivel colocar o video de funcionamento do flutter no github pois meu pc não aguenta a instalação do android studio (Ele começou a desligar sozinho no meio da instalação 😰).

# Informações Importantes 2.0!!!

Corrigimos o problema com o github e agora só falta gravar o vídeo e o JSON.




