# Данные
https://disk.yandex.ru/d/OwgxFdiQ0JiE9w

# Описание
## Songsterr


### Для сбора данных с сайта сонгстер был написан [скрапер](https://github.com/nairary/Project-77-DL-in-audio-processing/tree/main/Dataset/Songster)


- Songsterr.zip - датасет на 474 трека состоящий из:
- songs_data.json - метаданные по аудио-файлам
- donwloads_audio - скачанные с ютуб аудио
- downloads_midi - скачанные с songster midi - файлы
- Songsterr_parsed.zip содержит то же самое, что и Songsterr.zip c небольшим добавлением:
- midi_all - 471 файл приведённый и .gp в миди (3 файла потерялись)
- midi_vocals - 273 файла только с дорожкой вокала (в остальных файлах не получилось найти вокальную дорожку)
## Hooktheory
- Hooktheory.json.gz - Содержит весь датасет из 50 часов различных треков с сайта [HookTheory](https://www.hooktheory.com/) в упрощенном виде без аудиофайлов. Для каждого трека есть название его midi версии, ссылки на ютуб для аудио версии, а также разметка для выравнивания миди/аудио и другая мета информация
- Hooktheory_Train_MIDI.tar.gz - 80% от всего датасета midi для обучения модели
- Hooktheory_Valid_MIDI.tar.gz - 10% от всего датасета midi для валидации модели
- Hooktheory_Test_MIDI.tar.gz  - 10% от всего датасета midi для тестирования модели

## GuitarSet
- annotation.zip - Записи треков в формате jams
- audio_hex-pickup_debleed.zip -
- audio_hex-pickup_original.zip -
- audio_mono-mic.zip - 
- audio_mono-pickup_mix.zip - 