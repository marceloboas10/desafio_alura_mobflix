# Mobflix 🎬

App Flutter para **organizar vídeos do YouTube por categoria**, feito a partir de um desafio da Alura.

## ✨ Funcionalidades

- Cadastro de vídeo pela URL do YouTube, com **pré-visualização** antes de salvar
- Categorias com cores próprias: Entretenimento, Esportes, Games, Estudo, Tecnologia e Notícia
- Player do YouTube dentro do app
- Vídeos salvos localmente com SQLite

## 🛠️ Tecnologias

Flutter · Dart · youtube_player_flutter · sqflite · path

## 📁 Estrutura

```
lib/app/
├── data/        # banco local (sqflite) e categorias
├── pages/       # home e cadastro
├── components/  # lista de vídeos e de categorias
├── widgets/     # banner, cabeçalho, vídeo e categoria
└── theme/       # tema e cores
```

## ▶️ Como rodar

```bash
git clone https://github.com/marceloboas10/desafio_alura_mobflix.git
cd desafio_alura_mobflix
flutter pub get
flutter run
```

## 👨‍💻 Autor

**Marcelo Vilas Boas**, desenvolvedor Flutter · [LinkedIn](https://www.linkedin.com/in/marceloboas10)
