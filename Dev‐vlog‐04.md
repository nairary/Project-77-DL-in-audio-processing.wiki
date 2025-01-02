# Streamlit

# API - описание ручек
***
### /api/v1/models/upload_data ###

Ручка чтобы загрузить датасет. Можно сразу загрузить готовый .npz файл с признаками или указать пути на данные чтобы достать из них признаки

В репозитории демо датасет находится по таким путям и в докере следует использовать их же:
``
{"mp3_vocals_root":"/Dataset/LMD/mp3_vocals", 
"lmd_aligned_vocals_root":"/Dataset/LMD/lmd_aligned_vocals",
"match_scores_json":"/Dataset/LMD/match-scores.json"}
``
____
### /api/v1/models/train_model ###

Ручка для обучения модели, нужно передать id модели и гиперпараметры

Формат гиперпараметров описан в ``/logistical_regression/model_trainer/serializers/serializers.py``
____
### /api/v1/models/get_model_list ###

Ручка, выводящая список обученных моделей. Изначально есть дефолтная ``default_model.pkl``
____
### /api/v1/models/set_model ###

Ручка для того чтобы по названию модели ``<id>.pkl`` установить её активной (дальнейшие действия буду происходить с ней)
____
### /api/v1/models/get_selected_model ###

Ручка, выводящая активную модель. Изначально стоит дефолтная ``default_model.pkl``
____
### /api/v1/models/predict ###

Ручка для предикта, по полученному аудио-файлу выдаёт миди разметку в виде массива, а также загружает ``.mid`` файл в ``/logistical_regression/data/predictions/``
# API - Видео  демонстрация


https://youtu.be/dFQTXxoEdHs