Общая информация
---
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

sed
---

**Замены:**

`$sed 's/unix/linux/' geekfile.txt` - заменяем в файле unix на linux. По умолчанию sed заменит только первое совпадение на строке

`$sed 's/unix/linux/2' geekfile.txt` - заменяем каждое второе совпадение на строке

`$sed 's/unix/linux/g' geekfile.txt` - заменяем все совпадения в файле (g - global)

`echo "Welcome To The Geek Stuff" | sed 's/\(\b[A-Z]\)/\(\1\)/g'` - используем regex и закрываем в скобках каждый первый символ слова и получаем `(W)elcome (T)o (T)he (G)eek (S)tuff`

`$sed '3 s/unix/linux/' geekfile.txt` - меняем слова только на третьей строке (отсчет с 1)

**Работа со строками:**

`$sed 's/unix/linux/p' geekfile.txt` - выводим еще раз (дубликат) строку, в которой произошли изменения

`$sed -n 's/unix/linux/p' geekfile.txt` - выводим только те строки, в которых произошли изменения

`$ sed '5d' filename.txt` - удалить 5ую строку

`$ sed '$d' filename.txt` - удалить последнюю строку

`$ sed '3,6d' filename.txt` - удалить строки с 3-ей по 6-ую

`$ sed '/pattern/d' filename.txt` - удалить строку, удовлетворяющую условию

`[root@rhel7 ~]# sed G a.txt  ` - вставить пустую строку после каждой строки

`[root@rhel7 ~]# sed '/^$/d;G' a.txt` - удалить все пустые строки, а затем вставить пустую строку после каждой строки

`[root@rhel7 ~]# sed '/love/G' a.txt` - вставить пустую строку после каждой строки, в которой есть любовь
