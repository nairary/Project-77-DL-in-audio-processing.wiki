# EDA
Так как все данные, с которыми мы работает это разные аудиофайлы, для их визуализации было написано [приложение](https://github.com/nairary/Project-77-DL-in-audio-processing/tree/main/Visualize_spectr), которое выводит спектрограмму 30 секундного отрезка трека
![image](https://github.com/user-attachments/assets/8d3d0743-2769-4cc8-81a3-c8c947a4bca7)


Для работы с данными из songsterr нужно реализовать механизм синхронизации midi трека и аудиофайла, первоначальная версия которого находится [здесь](https://github.com/nairary/Project-77-DL-in-audio-processing/tree/main/SynchronizationTool)


Мы будем пользоваться общепринятым алгоритмом, который лежит в основе большинства решений по синхронизации двух аудиофайлов - [Dynamic Time Warping (DTW)](https://www.audiolabs-erlangen.de/resources/MIR/FMP/C3/C3S2_DTWbasic.html), который оптимально выравнивает по времени две последовательности сигналов. 

 

