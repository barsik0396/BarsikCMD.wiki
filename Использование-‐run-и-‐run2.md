В BarsikCMD есть аргументы `-run` и `-run2`, вот что каждый из них делает:

## `-run`
Этот аргумент используется просто для выполнения команды BarsikCMD.

Использование:
```bash
barsikcmd -run <команда_barsikcmd>
```
Пример:
```bash
barsikcmd -run echo Привет, Linux!
```
Вывод примера:
```markdown
Привет, Linux!
```

## `-run2`
Это - почти тоже самое, как и `-run`, но BarsikCMD не будет завершатся.

Использование:
```bash
barsikcmd -run2 <команда_barsikcmd>
```

Пример:
```bash
barsikcmd -run2 update
```
Вывод примера:
```markdown
Проверка обновлений...
Обновлений нет. У вас актуальная версия (2026.3.3).
BarsikCMD v2026.3.3 — введи 'help' для списка команд

BarsikCMD> 
```