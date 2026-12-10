# Лабораторная работа №9. Git

## Оценка 3

**Проверка ветки и истории (`git status`, `git log`):** работа ведётся в ветке `master`, рабочее дерево чистое.
![alt text](image.png)

**Создание `sort.c` и первый коммит:** файл прошёл путь от неотслеживаемого через индекс до фиксации в истории.

![alt text](image-1.png)

**Добавление первого комментария и индексация:** в `sort.c` добавлен первый комментарий, после чего изменение переведено в область *stage* командой `git add sort.c`.

![alt text](image-2.png)

**Двойное изменение файла:** добавлен второй комментарий без `git add` и выполнен `git commit`. Коммит зафиксировал только проиндексированное изменение, а второй комментарий остался в `Changes not staged for commit`.

![alt text](image-3.png)

**Фиксация второго комментария и отправка на сервер:** оставшееся изменение проиндексировано, закоммичено и отправлено в удалённый репозиторий командой `git push origin master`.

![alt text](image-4.png)

**Создание и переключение на `mybranch`:** создана ветка `mybranch` и выполнен переход на неё; в выводе `git status` первая строка изменилась с `On branch master` на `On branch mybranch`.

![alt text](image-5.png)

**Коммит в `mybranch`:** создан и закоммичен `file1.txt`, граф `git log --oneline --graph` показывает, что указатель `HEAD -> mybranch` опережает `master` на один коммит.

![alt text](image-6.png)

**Возврат на `master` и расхождение веток:** при переключении на `master` коммит с `file1.txt` не виден; после создания и коммита `file2.txt` граф `git log --oneline --graph --all` показывает две расходящиеся ветки.

![alt text](image-7.png)

**Возврат на `mybranch` и сравнение веток:** при переключении обратно на `mybranch` команда `ls` показывает, что `file2.txt` пропал из рабочей папки, а `git diff mybranch master` выводит разницу между ветками.

![alt text](image-8.png)

## Оценка 4

**Сравнение `git diff` и `git diff --staged`:** до `git add` изменения видны только в `git diff`, после индексации — только в `git diff --staged`.

![alt text](<Screenshot 2026-12-10 203139.png>)
![alt text](<Screenshot 2026-12-10 203150.png>)

**Двойное состояние файла и `git restore --staged`:** после изменения проиндексированного файла `sort.c` отображается в `git status` дважды (`git diff` сравнивает рабочий каталог со *stage*, а `git diff --staged` — *stage* с последним коммитом). Команда `git restore --staged` отменяет индексацию.

![alt text](<Screenshot 2026-12-10 203345.png>)
![alt text](<Screenshot 2026-12-10 203410.png>)

**Откат изменений рабочего каталога (`git restore`):** добавленная строка `printf` отменена командой `git restore sort.c`, файл вернулся к состоянию последнего коммита.

![alt text](<Screenshot 2026-12-10 203554.png>)
![alt text](<Screenshot 2026-12-10 203607.png>)

**Работа с веткой `feature/uppercase`:** создана ветка `feature/uppercase`, содержимое `greeting.txt` изменено на `HELLO` и закоммичено.

![alt text](<Screenshot 2026-12-10 203828.png>)

**Слияние веток (`feature/uppercase` и `mybranch` в `master`):** выполнено fast-forward слияние `feature/uppercase`, удаление временной ветки и слияние `mybranch` в `master`.

![alt text](<Screenshot 2026-12-10 204006.png>)

## Оценка 5

**Возникновение merge-конфликта в `file.txt`:** при слиянии ветки `branch1` в `master` обе ветки изменили одну строку файла, что вызвало конфликт (`both modified: file.txt`).

![alt text](<Screenshot 2026-12-10 211025.png>)
![alt text](<Screenshot 2026-12-10 211039.png>)

**Разрешение конфликта в `file.txt`:** маркеры конфликта удалены, обе строки сохранены в итоговом файле, выполнен коммит слияния и отправка на GitHub.

![alt text](<Screenshot 2026-12-10 211211.png>)

**Merge-конфликт в `mergesort.py`:** при слиянии `Mergesort-Impl` в `master` возникли конфликты в порядке объявления `left`/`right` и в имени переменной четвёртой части массива (`fourth` и `last`).

![alt text](<Screenshot 2026-12-10 211703.png>)
![alt text](<Screenshot 2026-12-10 212427.png>)

**Разрешение конфликтов в `mergesort.py` и отправка на GitHub:** конфликты устранены, итоговый файл закоммичен и отправлен в ветку `master`.

![alt text](<Screenshot 2026-12-10 212537.png>)