
# Анализ характеристик музыкальных треков
**Автор:** Виноградова Валерия Михайловна, группа ИД24-3

## Описание проекта
Проект посвящен анализу музыкальных треков (2010–2024 гг.) для поиска паттернов популярности и определения жанровой принадлежности на основе аудио-признаков. 

## Источники данных
* Spotify Tracks: https://www.kaggle.com/datasets/gauthamvijayaraj/spotify-tracks-dataset-updated-every-week
* Discogs Data Dumps: https://data.discogs.com/
* Deezer API: https://developers.deezer.com/api
* Pitchfork Reviews: https://www.kaggle.com/datasets/nolanbconaway/pitchfork-reviews

## Порядок запуска
Перед запуском положите в корневую папку проекта два файла:
1. `spotify_tracks.csv` — датасет Spotify (скачать с Kaggle).
2. `database.sqlite` — база данных Pitchfork Reviews (скачать с Kaggle).
   
Установите необходимые библиотеки:

```bash
pip install pandas numpy scikit-learn requests matplotlib seaborn plotly ipywidgets
```

### Особенности работы с файлами:
* Discogs (XML): При первом запуске скрипт скачивает дамп из интернета (~1 мин) и сохраняет результат в `discogs_raw.csv`. При повторных запусках данные берутся из этого файла.
* Deezer (API): Скрипт делает запросы к API с паузами и сохраняет результаты в `deezer_raw.csv` порциями. При следующем запуске скачанные треки не будут запрашиваться заново.
