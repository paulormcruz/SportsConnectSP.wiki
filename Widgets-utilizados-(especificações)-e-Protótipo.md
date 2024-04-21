# Visão ampla de cada tela

| Tela: | Tipo(s): | Widgets |
| ----- | ----- | ------- |
| Boas-vindas | Estática  | Text; Image; DecoratedBox; Stack.
| Menu  | Estática | Image; Text; Drawer; ListView; ListTile; Container.
| Informações | Estática e Dinâmica | Text; Image; IconButton; Container; GestureDetector; Card.
| Unidades de CEs por região  | Dinâmica | Text; GestureDetector; IconButton; Image; CarouselSlider.
| Como solicitar a carteirinha  | Estática | Text; Image; IconButton; Container.
| Avalie nosso app | Dinâmica | Text; Image; IconButton; ElevatedButton; SizedBox; Container; Row; GestureDetector; Column; SnackBar.

# Protótipo

Abaixo esta o protótipo do aplicativo que foi concluído, marcando um marco significativo no desenvolvimento. Este protótipo oferece uma visão inicial do que está por vir, com muitas características semelhantes às planejadas. No entanto, reconhecemos que ajustes podem ser necessários no futuro para melhor atender às necessidades dos usuários e às demandas do mercado, e caso necessário, pode haver algumas mudanças.

![1](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/9d84df5f-764f-4f5b-a65b-6389d88485d2)
![2](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/60e50ae4-2a6c-40bb-9124-018a8ebc3519)
![3](https://github.com/paulormcruz/SportsConnect/assets/127450671/5eed4c5a-b8eb-4f5c-befc-129e1e6f74f3)
![4](https://github.com/paulormcruz/SportsConnect/assets/127450671/db2e7ea1-25be-452c-bffb-694a725a9d84)
![5](https://github.com/paulormcruz/SportsConnect/assets/127450671/fac67498-2fd2-4245-9d28-e7cdba196037)
![6](https://github.com/paulormcruz/SportsConnect/assets/127450671/60fa4588-940c-4b90-8296-00ca59b696da)
![7](https://github.com/paulormcruz/SportsConnect/assets/127450671/ebfe5f52-e4eb-455c-b4f1-b663c83881ea)
![8](https://github.com/paulormcruz/SportsConnect/assets/127450671/287f3503-d967-4141-8a69-6e6fb5156c63)
![9](https://github.com/paulormcruz/SportsConnect/assets/127450671/b6ae6348-3c0c-45bb-9b2f-0a471f65d3ed)
![10](https://github.com/paulormcruz/SportsConnect/assets/127450671/5643ee3c-bb9e-4f48-8c1a-0dcb48cf3f98)
![11](https://github.com/paulormcruz/SportsConnect/assets/127450671/60703b4d-0233-4efe-97e0-95e7edee4b70)
![12](https://github.com/paulormcruz/SportsConnect/assets/127450671/4c82a1e2-a257-4303-81fc-3814196363ca)
![13](https://github.com/paulormcruz/SportsConnect/assets/127450671/dce9cfd7-11fe-4ee6-a900-4a1412747c80)
![14](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/a2d732bf-ae16-4523-8ac6-cbc1968fe18c)

# Especificação de cada widget usado
### Stack (Código)

``` 
Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    Container(
      width: 90,
      height: 90,
      color: Colors.green,
    ),
    Container(
      width: 80,
      height: 80,
      color: Colors.blue,
    ),
  ],
)
```
### Container (Código)

``` Center(
  child: Container(
    margin: const EdgeInsets.all(10.0),
    color: Colors.amber[600],
    width: 48.0,
    height: 48.0,
  ),
)
```
### DecoratedBox (Código)
```
const DecoratedBox(
  decoration: BoxDecoration(
    gradient: RadialGradient(
      center: Alignment(-0.5, -0.6),
      radius: 0.15,
      colors: <Color>[
        Color(0xFFEEEEEE),
        Color(0xFF111133),
      ],
      stops: <double>[0.9, 1.0],
    ),
  ),
)
```
### IconButton (Código)

``` 
class IconButtonExampleApp extends StatelessWidget {
  const IconButtonExampleApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('IconButton Sample')),
        body: const IconButtonExample(),
      ),
    );
  }
}

class IconButtonExample extends StatelessWidget {
  const IconButtonExample({super.key});

  @override
  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.white,
      child: Center(
        child: Ink(
          decoration: const ShapeDecoration(
            color: Colors.lightBlue,
            shape: CircleBorder(),
          ),
          child: IconButton(
            icon: const Icon(Icons.android),
            color: Colors.white,
            onPressed: () {},
          ),
        ),
      ),
    );
  }
}
```
### Image (Código)
```
const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
```

### Text (Código)
```
      class MyApp extends StatelessWidget {
        @override
        Widget build(BuildContext context) {
          return MaterialApp(
            home: Scaffold(
                appBar: AppBar(title: const Text('Hello World!')),
            ),
          );
        }
      }
```
### NavigationDrawer (Código)
```
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: <Widget>[
            UserAccountsDrawerHeader(
              accountEmail: Text("user@mail.com"),
              accountName: Text("Seu zé"),
              currentAccountPicture: CircleAvatar(
                child: Text("SZ"),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
### ListView (Código)
```
ListView(
  padding: const EdgeInsets.all(8),
  children: <Widget>[
    Container(
      height: 50,
      color: Colors.amber[600],
      child: const Center(child: Text('Entry A')),
    ),
    Container(
      height: 50,
      color: Colors.amber[500],
      child: const Center(child: Text('Entry B')),
    ),
    Container(
      height: 50,
      color: Colors.amber[100],
      child: const Center(child: Text('Entry C')),
    ),
  ],
)
```
### ListTile (Código)
```
const ColoredBox(
  color: Colors.green,
  child: Material(
    child: ListTile(
      title: Text('ListTile with red background'),
      tileColor: Colors.red,
    ),
  ),
)
```
### GestureDetector (Código)
```
class GestureDetectorExampleApp extends StatelessWidget {
  const GestureDetectorExampleApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: GestureDetectorExample(),
    );
  }
}

class GestureDetectorExample extends StatefulWidget {
  const GestureDetectorExample({super.key});

  @override
  State<GestureDetectorExample> createState() => _GestureDetectorExampleState();
}

class _GestureDetectorExampleState extends State<GestureDetectorExample> {
  bool _lightIsOn = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        alignment: FractionalOffset.center,
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: Icon(
                Icons.lightbulb_outline,
                color: _lightIsOn ? Colors.yellow.shade600 : Colors.black,
                size: 60,
              ),
            ),
            GestureDetector(
              onTap: () {
                setState(() {
                  // Toggle light when tapped.
                  _lightIsOn = !_lightIsOn;
                });
              },
              child: Container(
                color: Colors.yellow.shade600,
                padding: const EdgeInsets.all(8),
                // Change button text when light changes state.
                child: Text(_lightIsOn ? 'TURN LIGHT OFF' : 'TURN LIGHT ON'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
### Card (Código)
```
class CardExampleApp extends StatelessWidget {
  const CardExampleApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Card Sample')),
        body: const CardExample(),
      ),
    );
  }
}

class CardExample extends StatelessWidget {
  const CardExample({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Card(
        // clipBehavior is necessary because, without it, the InkWell's animation
        // will extend beyond the rounded edges of the [Card] (see https://github.com/flutter/flutter/issues/109776)
        // This comes with a small performance cost, and you should not set [clipBehavior]
        // unless you need it.
        clipBehavior: Clip.hardEdge,
        child: InkWell(
          splashColor: Colors.blue.withAlpha(30),
          onTap: () {
            debugPrint('Card tapped.');
          },
          child: const SizedBox(
            width: 300,
            height: 100,
            child: Text('A card that can be tapped'),
          ),
        ),
      ),
    );
  }
}
```
### CarouselSlider (Código)
```
CarouselSlider(
  options: CarouselOptions(height: 400.0),
  items: [1,2,3,4,5].map((i) {
    return Builder(
      builder: (BuildContext context) {
        return Container(
          width: MediaQuery.of(context).size.width,
          margin: EdgeInsets.symmetric(horizontal: 5.0),
          decoration: BoxDecoration(
            color: Colors.amber
          ),
          child: Text('text $i', style: TextStyle(fontSize: 16.0),)
        );
      },
    );
  }).toList(),
)
```
### ElevatedButton (Código)
```
class ElevatedButtonExampleApp extends StatelessWidget {
  const ElevatedButtonExampleApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('ElevatedButton Sample')),
        body: const ElevatedButtonExample(),
      ),
    );
  }
}

class ElevatedButtonExample extends StatefulWidget {
  const ElevatedButtonExample({super.key});

  @override
  State<ElevatedButtonExample> createState() => _ElevatedButtonExampleState();
}

class _ElevatedButtonExampleState extends State<ElevatedButtonExample> {
  @override
  Widget build(BuildContext context) {
    final ButtonStyle style =
        ElevatedButton.styleFrom(textStyle: const TextStyle(fontSize: 20));

    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: <Widget>[
          ElevatedButton(
            style: style,
            onPressed: null,
            child: const Text('Disabled'),
          ),
          const SizedBox(height: 30),
          ElevatedButton(
            style: style,
            onPressed: () {},
            child: const Text('Enabled'),
          ),
        ],
      ),
    );
  }
}
```
### SizedBox (Código)
```
const SizedBox(
  width: 200.0,
  height: 300.0,
  child: Card(child: Text('Hello World!')),
)
```
### Row (Código)
```
const Row(
  children: <Widget>[
    Expanded(
      child: Text('Deliver features faster', textAlign: TextAlign.center),
    ),
    Expanded(
      child: Text('Craft beautiful UIs', textAlign: TextAlign.center),
    ),
    Expanded(
      child: FittedBox(
        child: FlutterLogo(),
      ),
    ),
  ],
)
```
### SnackBar (Código)
```
Widget build(BuildContext context) {
    return MaterialApp(
      title: 'SnackBar Demo',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('SnackBar Demo'),
        ),
        body: const SnackBarPage(),
      ),
    );
  }
}

class SnackBarPage extends StatelessWidget {
  const SnackBarPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: ElevatedButton(
        onPressed: () {
          final snackBar = SnackBar(
            content: const Text('Yay! A SnackBar!'),
            action: SnackBarAction(
              label: 'Undo',
              onPressed: () {
                // Some code to undo the change.
              },
            ),
          );

          // Find the ScaffoldMessenger in the widget tree
          // and use it to show a SnackBar.
          ScaffoldMessenger.of(context).showSnackBar(snackBar);
        },
        child: const Text('Show SnackBar'),
      ),
    );
  }
}
```