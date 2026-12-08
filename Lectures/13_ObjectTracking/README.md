# 13 · Трекинг объектов / Object tracking

## Материалы / Materials

- [Практика RU/EN](Practice_RU_EN.ipynb) · [Colab](https://colab.research.google.com/github/alexander-toschev/cv-course/blob/main/Lectures/13_ObjectTracking/Practice_RU_EN.ipynb). Четыре подробных задания по 5–10 минут с проверками / Four detailed exercises with executable checks.
- [Отдельное ДЗ 13 · TRK-13 RU/EN](Homework_RU_EN.ipynb) · [Colab](https://colab.research.google.com/github/alexander-toschev/cv-course/blob/main/Lectures/13_ObjectTracking/Homework_RU_EN.ipynb).
- [Презентации и видео RU/EN / Slides and videos](https://drive.google.com/drive/folders/1_ApZZSujyMgDlJibh3f8R-i5J3Qv_-q0).
- Выполненные решения практики и ДЗ с построчными RU/EN-комментариями — в закрытой преподавательской папке Google Drive. / Executed practice and homework solutions with line-by-line RU/EN comments are in private instructor Drive.

## Данные, протокол, темы / Data, protocol and topics

[MOT15](https://motchallenge.net/data/MOT15/): TUD-Campus и TUD-Stadtmitte; наблюдения — кадры улицы, признаки — пиксели и публичные детекции, цели — рамки и ID пешеходов. Первый запуск скачивает официальный архив 1.31 GB с SHA256, извлекает только две сцены. Данные не включены в репозиторий; соблюдайте условия оригинальных источников и указывайте MOTChallenge/TUD. / Street-video frames, image pixels and public detections, pedestrian boxes and IDs. The first run downloads the official 1.31 GB archive with SHA256 and extracts two scenes only. Respect original-source terms and attribution; data are not redistributed.

Campus — настройка, Stadtmitte — однократная итоговая оценка. Обе сцены входят в официальный train; это учебное разделение, не скрытый benchmark. Не перемешивайте соседние кадры. Учебный Kalman/IoU-трекер не реализует Deep SORT; TP/FP/FN и учебный счётчик смен ID не равны официальному протоколу MOTChallenge. / Campus is development, Stadtmitte is held-out teaching evaluation; both belong to the official training set. Never shuffle adjacent frames. The teaching Kalman/IoU tracker is not Deep SORT; its counts are not the official benchmark protocol.

Практика переработана 08.12.2026: видео без рамок → разметка GT → публичные детекции → собственная функция IoU → прогноз Калмана → коррекция → Hungarian и жизненный цикл трека → видео с пропущенными измерениями и отдельная сцена. Четыре задания: `frame_boxes`, `box_iou`, `kalman_predict`, `kalman_correct`. После каждого — проверки и короткий вопрос по реальным кадрам. / Revised practice: raw video → GT → public detections → implement IoU → Kalman prediction → correction → Hungarian and track lifecycle → missing-measurement video and a separate scene. Four exercises, each with checks and a short real-frame investigation.

Готовый трекер использует только детекции. GT нужен для показа и независимой оценки. Зелёные рамки обновлены измерением; оранжевые — только прогноз. Плеер MP4 работает в Colab; первые видео доступны до решения заданий. / The supplied tracker receives detections only. GT is used for visualization and independent evaluation. Green boxes received a measurement; orange boxes are prediction-only. Colab MP4 playback is available before solving the exercises.

Сопоставление с лекцией: слайды 5–8 — данные/координаты; 14–16 — tracking-by-detection и Калман; 17–19 — IoU/Hungarian; 20–21 — lifecycle/окклюзия; 22–23 — отличие Deep SORT и частиц. Переработанный ноутбук заменяет старое перечисление заданий на слайде 31. / Slide mapping: 5–8 data/coordinates; 14–16 detection tracking and Kalman; 17–19 IoU/Hungarian; 20–21 lifecycle/occlusion; 22–23 Deep SORT/particle-filter context. The revised notebook supersedes the old exercise list on slide 31.

ДЗ TRK-13 сохраняет прежние четыре функции и контракт проверки. / Homework TRK-13 retains its existing four functions and grading contract.

Сохранены исходные темы: KLT, Kalman/Hungarian, Deep SORT, Condensation. Обновление 2026: реальные сцены, явный lifecycle, воспроизводимые измерения и ограничения метрик, отдельное TRK-13. / Original topics retained: KLT, Kalman/Hungarian, Deep SORT and Condensation. The 2026 revision adds real scenes, explicit lifecycle, reproducible measurements, metric caveats and separate TRK-13 homework.

## Сдача / Submission

TRK-13: четыре функции × 25 = 100 баллов. Заполните ФИО и группу, выполните ноутбук сверху вниз, сдайте ipynb с выводами. Последняя ячейка выводит JSON для home-work-checker; блоки проверок независимы. / Four functions × 25 = 100 points. Enter name and group, run all cells in order, submit the notebook with outputs. Independent checks produce a final home-work-checker JSON.

[Матрица сроков / Deadlines](https://docs.google.com/spreadsheets/d/15N5GGHujXPAzRNuyOfmooT7A7sKhXgrMfWHkUkvYYiM/edit): «Сроки ДЗ», N; дату вводит преподаватель, она означает 23:59 МСК, без дополнительного запаса. Просрочка линейно снижает балл до нуля за 14 дней. Затем отсутствие отметки практики №13 («Практика», N) умножает балл на 0.9 ровно один раз. Время сдачи и штрафы определяет внешний проверяющий, не ноутбук студента. / Instructor enters the deadline in column N, 23:59 Moscow, no extra grace. Lateness reduces the score linearly to zero over 14 days; missing practice 13 in column N then multiplies it by 0.9 once. The external grader uses verified receipt time.

CPU: NumPy, SciPy, OpenCV, matplotlib; стандартная среда Colab. Нет обучения тяжёлых сетей. / Standard Colab CPU dependencies; no heavy network training. Legacy course materials remain in Archive.

Видео / Videos: [RU · 37:09](https://drive.google.com/file/d/1TxPKDu1eXhMo1DMStLtwvGGNJi6baeDy/view?usp=drivesdk) · [EN · 39:14](https://drive.google.com/file/d/1Um6pFwxZnQbFbA7YjbUI-j_9CRJl5YhT/view?usp=drivesdk).

Презентации / Slides: [RU](https://docs.google.com/presentation/d/1f6AUtMGND0f1HeT2Hd7ZvrE0Ct9p-HebEnDMQMN9JMY/edit?usp=drivesdk) · [EN](https://docs.google.com/presentation/d/15JYVLxpFrYOyc0On4vP7fotDq82RRyVdrRnEulv7PAU/edit?usp=drivesdk).

### Дополнительное задание / Optional bonus

[BNS-02: RU/EN notebook](Bonus_Continuity_RU_EN.ipynb) — до 8 дополнительных баллов к итоговой оценке / up to 8 extra course points. [Правила / Policy](../../bonus_policy.json).
