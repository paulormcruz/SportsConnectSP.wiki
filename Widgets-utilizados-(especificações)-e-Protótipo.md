# Visão ampla de cada tela

| Tela: | Tipo(s): | Widgets |
| ----- | ----- | ------- |
| Boas-vindas | Estática  | Text; Image; DecoratedBox; Stack.
| Menu  | Estática | Image; Text; Drawer; ListView; ListTile; Container.
| Informações | Estática e Dinâmica | Text; Image; IconButton; Container; GestureDetector; Card.
| Unidades de CEs por região  | Dinâmica | Text; GestureDetector; IconButton; Image; CarouselSlider.
| Como solicitar a carteirinha  | Estática | Text; Image; IconButton; Container.
| Feedback | Dinâmica | Text; TextFormField; TextButton; ElevatedButton; Navigator; RichText; SizedBox; AlertDialog; SnackBar.

# Protótipo

Abaixo esta o protótipo do aplicativo que foi concluído, marcando um marco significativo no desenvolvimento. Este protótipo oferece uma visão inicial do que está por vir, com muitas características semelhantes às planejadas. No entanto, reconhecemos que ajustes podem ser necessários no futuro para melhor atender às necessidades dos usuários e às demandas do mercado, e caso necessário, pode haver algumas mudanças.

![1](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/fbab5f9b-e940-47dd-bbf1-69fbb4abe11a)
![2](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/7b96cad2-7cc9-4ad4-bd4a-27a935b1e62d)
![3](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/a9fb5818-b4ac-4f68-905a-214c15e53736)
![4](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/b11c6527-ea59-46ef-9f1d-ba936555f599)
![5](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/d8a92ac9-6623-4cd6-8f48-e65d3a784b5c)
![6](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/65bc0d5c-bfb6-49d6-bcf5-7137898c8b17)
![7](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/ce44f31d-58bb-402d-87fa-7586f591f3e4)
![8](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/e86a0740-debe-4485-94b1-27fee6bf42b6)
![9](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/e0961b6d-c511-4047-83a7-c22a8d517a67)
![10](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/1c1fb2a6-6350-48c2-99a0-a3e2fc0fa699)
![11](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/b601fad1-1b42-42a9-bf4e-8956bf5a1517)
![12](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/8cfdd52e-be20-4f50-bcb0-121cb6d13d3b)
![13](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/a14e9c32-d333-45a1-a019-eaca98ff337a)
![14](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/b0b4b9ea-d25a-4a14-a18a-7c4ad2a03647)
![15](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/764bac52-4432-4c9f-9e7f-a7f89bbb1a7c)
![16](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/dd8f292f-7784-4ac5-9abe-9b6e66723738)
![17](https://github.com/paulormcruz/SportsConnectSP/assets/127450671/a977489d-651d-431e-8001-7ecfeb0ef429)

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
### TextFormField (Código)
```
TextFormField(
  decoration: const InputDecoration(
    icon: Icon(Icons.person),
    hintText: 'What do people call you?',
    labelText: 'Name *',
  ),
  onSaved: (String? value) {
    // This optional block of code can be used to run
    // code when the user saves the form.
  },
  validator: (String? value) {
    return (value != null && value.contains('@')) ? 'Do not use the @ char.' : null;
  },
)
```
### TextButton (Código)
```
TextButton(
  onPressed: () {},
  child: const Text("Click Here"),
),
```
### ElevatedButton (Código)
```
ElevatedButton(
        child: const Text('Raised Button'),
        
      ),
onPressed: () => Navigator.of(context)
            .push(MaterialPageRoute(builder: (context) => const NewScreen())),
```
### Navigator
```
Navigator.push(context, MaterialPageRoute<void>(
  builder: (BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('My Page')),
      body: Center(
        child: TextButton(
          child: const Text('POP'),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
    );
  },
));
```
### RichText (Código)
```
RichText(
  text: TextSpan(
    text: 'Hello ',
    style: DefaultTextStyle.of(context).style,
    children: const <TextSpan>[
      TextSpan(text: 'bold', style: TextStyle(fontWeight: FontWeight.bold)),
      TextSpan(text: ' world!'),
    ],
  ),
)
```
### SizedBox
```
const SizedBox(
  width: 200.0,
  height: 300.0,
  child: Card(child: Text('Hello World!')),
)
```
### AlertDialog (Código)
```
Future<void> _showMyDialog() async {
  return showDialog<void>(
    context: context,
    barrierDismissible: false, // user must tap button!
    builder: (BuildContext context) {
      return AlertDialog(
        title: const Text('AlertDialog Title'),
        content: const SingleChildScrollView(
          child: ListBody(
            children: <Widget>[
              Text('This is a demo alert dialog.'),
              Text('Would you like to approve of this message?'),
            ],
          ),
        ),
        actions: <Widget>[
          TextButton(
            child: const Text('Approve'),
            onPressed: () {
              Navigator.of(context).pop();
            },
          ),
        ],
      );
    },
  );
}
```
### SnackBar (Código)
```
class SnackBarPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Center(
      child: RaisedButton(
        onPressed: () {
          final snackBar = SnackBar(
            content: Text('Voilá! Um SnackBar!'),
            action: SnackBarAction(
              label: 'Desfazer',
              onPressed: () {
                // código para desfazer a ação!
              },
            ),
          );
          // Encontra o Scaffold na árvore de widgets
          // e o usa para exibir o SnackBar!
          Scaffold.of(context).showSnackBar(snackBar);
        },
        child: Text('Exibir SnackBar'),
      ),
    );
  }
```