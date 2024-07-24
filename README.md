# Методичка по геометрии для 8 класса МБОУ "ФМЛ №31 г. Челябинска"

## Структура проекта
```
FML31_geometry_8/
├── <chapter number>_<chapter title>/
│   ├── <section number>_<section title>.tex
│   ...
├── title_page/
│   ├── about.tex
│   ├── table_of_contents.tex
│   └── title.tex
└── main.tex
```

## Установка
1. Установите [LaTex](https://www.tug.org/texlive/)
2. Установите [TexStudio](https://www.texstudio.org/)
3. Установите [Git](https://git-scm.com/)
4. Перейдите в директорию, в которой хотите разместить проект, и выполните
   
   ```
   git clone https://github.com/vlsralexey/FML31_geometry_8.git
   ```
   
5. В директории проекта создайте новую директорию `build`, а в ней директорию `asymptote`
6. Отройте скачанный проект в TexStudio
7. Перейдите в `Параметры/Конфигурация TexStudio/Компиляция`
8. В `Компилятор по умолчанию` выберите `Latexmk`
9. В левом нижнем углу включите `Показать расширенные параметры`
10. В `Параметры компиляции/Дополнительные пути поиска/Файл PDF` введите `build`

## Компиляция
Для компиляции в TexStudio выберите `Компиляция и просмотр`. После компиляции выходной PDF-файл будет сохранен в `FML31_geometry_8/build/`
