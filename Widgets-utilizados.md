# Visão ampla de cada tela

| Tela: | Tipo(s): | Widgets |
| ----- | ----- | ------- |
| Boas-vindas | Estática  | Text; Image; Container; 
| Menu  | Estática | Image; Text; NavigationDrawer; ListView; ListTile;
| Informações | Estática e Dinâmica | Text; Image; IconButton; Container; GestureDetector; Card.
| Unidades de CEs por região  | Dinâmica | Text; GestureDetector; IconButton; Image; CarouselSlider.
| Como solicitar a carteirinha  | Estática | Text; Image; IconButton; Container.
| Avalie nossa página  | Dinâmica | Text; Image; IconButton; RaisedButton; Container

# Protótipo

Abaixo esta o protótipo do aplicativo que foi concluído, marcando um marco significativo no desenvolvimento. Este protótipo oferece uma visão inicial do que está por vir, com muitas características semelhantes às planejadas. No entanto, reconhecemos que ajustes podem ser necessários no futuro para melhor atender às necessidades dos usuários e às demandas do mercado, e caso necessário, pode haver algumas mudanças, caso necesário.

![1](https://github.com/paulormcruz/SportsConnect/assets/127450671/84c7e5e3-eddd-41ce-8c23-1496472622dc)
![2](https://github.com/paulormcruz/SportsConnect/assets/127450671/c9db062e-a2ed-493b-8595-5f9f1ad94341)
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
![14](https://github.com/paulormcruz/SportsConnect/assets/127450671/9c19286d-b476-4beb-a467-6ad245a07403)

# Especificação de cada widget usado

IconButton 
`import 'package:flutter/material.dart';

/// Flutter code sample for [IconButton].

void main() => runApp(const IconButtonExampleApp());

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
}`

