Bash
====
cd, ls, cat, mkdir - утилиты работы с папками и файлами.

awk
---

Скриптовый язык построчного разбора и обработки входного потока по заданным шаблонам

`awk -F: '{print $1}' /etc/passwd` - Вывод первой колонки из /etc/passwd, где сепаратор ":"

`BEGIN` - препроцессор. Что сделает awk прежде, чем начнет все остальное

`END` - постпроцессор. Что сделать в конце

Пример:

```
awk 'BEGIN {print "The File Contents:"}

{print $0}

END {print "File footer"}' myfile
```

**Условия:**

```
if(условие)
then
  {
   Список действий 1
  }
else
  {
   Список действий 2
  }
```

**Циклы:**

```
do{
    Тело цикла
}while (условие)
```

```
while(условие){
    Тело цикла
}
```

Встроенные переменные:

|Переменная|Значение|Пример|
|---|---|---|
|FIELDWIDTHS|Specifies the field width.||
|RS|Specifies the record separator.||
|FS |Specifies the field separator.|awk 'BEGIN{FS=":"; OFS=":"} {print $1,$NF}' /etc/passwd|
|OFS|Specifies the Output separator.|FS - входной разделитель, OFS - выходной|
|ARGC|Retrieves the number of passed parameters.|> `awk 'BEGIN{print ARGC,ARGV[1]}' myfile`|
|ARGV|Retrieves the command line parameters.|> `2 myfile`|
|ENVIRON|Array of the shell environment variables and corresponding values.|`awk 'BEGIN{print ENVIRON["PATH"]}` Выведет $PATH. Можно PATH vars использовать и без ENVIRON|
|FILENAME |The file name that is processed by awk.||
|NF|Fields count of the line being processed.|$NF - последний элемент строки|
|NR|Retrieves total count of processed records.|считает строки в процессе работы программы|
|FNR|The record which is processed.|Считает строки в процессе обработки одного файла|
|IGNORECASE|To ignore the character case.||
