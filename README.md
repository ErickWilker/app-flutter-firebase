# App Flutter com Firebase

Aplicativo mobile desenvolvido em **Flutter (Dart)** com integração ao **Firebase**, criado como projeto de estudos durante a graduação em Análise e Desenvolvimento de Sistemas.

> **Transparência:** este é um projeto de estudos, feito para aprender Flutter e a integração com os serviços do Firebase (configuração do app, banco de dados e regras). Não é um produto publicado em loja.

## O que o projeto demonstra

- Estrutura de um app Flutter (telas, widgets e organização do projeto)
- Configuração do Firebase no app (`firebase.json`, `google-services`/regras)
- Uso de regras de banco de dados do Firebase (`database.rules.json`)
- Boas práticas iniciais de um projeto mobile multiplataforma (Android/iOS a partir do mesmo código)

## Tecnologias

- **Flutter** e **Dart**
- **Firebase** (configuração e Realtime Database/rules)
- Android Studio / VS Code

## Como rodar

Pré-requisitos: Flutter SDK instalado e um projeto Firebase próprio configurado (as chaves de acesso não ficam no repositório).

```bash
git clone https://github.com/ErickWilker/app-flutter-firebase.git
cd app-flutter-firebase
flutter pub get
flutter run
```

## Estrutura

```
app-flutter-firebase/
├── lib/                 # Código Dart do aplicativo
├── pubspec.yaml         # Dependências do Flutter
├── firebase.json        # Configuração do Firebase
├── database.rules.json  # Regras do banco de dados
└── README.md
```

## Próximos passos

- Tela de login com Firebase Authentication
- CRUD completo usando os dados do banco
- Publicar uma versão de demonstração (APK de teste)

---

Desenvolvido por **Erick Wilker** como projeto de estudos em Flutter e Firebase.
