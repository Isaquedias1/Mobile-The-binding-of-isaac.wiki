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
```csharp