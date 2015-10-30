# Создание консольного приложения в Visual Studio 2013

## Внимание
После перезагрузки компьютера, все изменения на диске **C** (в т.ч. папки: Рабочий стол, Мой документы и т.д.) аннулируются.

Чтобы сохранить информацию, следует создать рабочую папку на диске **D** и сохранять туда необходимую информацию. 

## Создание папки

1. Зайти в папку “Мой компьютер” и выбрать диск D.
1. Папку назвать латинскими буквами следующим образом: <pre>Фамилия наименование дисциплины</pre> (вместо пробелов - знак подчеркивания “_”).

Например:
Ivanova_Summer_Teacher_School

## Создание проекта

1. Из меню “Пуск” запускаем программу Microsoft Visual Studio 2013

1. В открывшемся окне нажимаем **Файл (File) -> Создать (New) -> Проект (Project)**
![Menu File] (https://github.com/TeachersSchool/CPP/blob/master/Pics/create_project_1.jpg)

1. В диалоговом окне New Project выбираем: **Шаблоны(Templates) -> Visual C++ -> Пустой проект (Empty Project)**
1. Задаем имя проекта, имя решения и расположение (выбрать папку, которая была создана на предыдущем этапе). 
1. Нажимаем ОК.
![New Project window] (https://github.com/TeachersSchool/CPP/blob/master/Pics/create_project_2.jpg)

## Где писать код?

1. В обозревателе решений (Solution explorer) нажимаем правой кнопкой мыши на папку Файлы исходного кода (Source Files). Затем в появившемся меню выбираем Добавить (Add) -> Создать элемент (New Item).
![Add new item context menu] (https://github.com/TeachersSchool/CPP/blob/master/Pics/create_project_3.jpg)

1. Выбираем Файл С++ (File C++), задаем его имя и нажимаем на кнопку Добавить (Add).
![Add new item dialog window] (https://github.com/TeachersSchool/CPP/blob/master/Pics/create_project_3.jpg)
***

Помощь по созданию приложения в Visual Studio 2010 [презентация](https://docs.google.com/presentation/d/1rOfIyegRSJiONsTpbFbr7zErOopIT-09wy7LnooHj6c/edit#slide=id.p)

## Добавление проекта в существующее решение
### Способ 1

1. В главном окне нажимаем **Файл (File) -> Создать (New) -> Проект (Project)**
1. В появившемся диалоговом окне Создать проект (New Project) появившемся выбираем: 
Visual C++ -> Общие (General) -> Пустой проект (Empty Project). 
1. Задаем имя, расположение и выбираем опцию “Добавить в решение”
1. Нажимаем ОК.
![New Project To Existing Solution window] (https://github.com/TeachersSchool/CPP/blob/master/Pics/create_project_5.jpg)

### Способ 2
1. В обозревателе решений (Solution explorer) нажимаем на правой кнопкой мыши Решение “имя_решения” (Solution "solution_name"). 
1. Затем Добавить (Add) -> Создать проект (Create Project). 
1. Выполняем те же самые действия, что и ранее (создаем пустой проект, добавляем файлы исходного кода)

> Чтобы проект запускался необходимо сделать его запускаемым. Для этого необходимо правой кнопкой мыши нажать на нужный проект и в появившемся меню нажать **Назначить запускаемым проектом** (Set as StartUp Project). Запускаемый проект в обозревателе решений (solution explorer) выделяется **жирным** шрифтом.

***

_Материалы по созданию консольных приложений в Visual Studio подготовлены студенткой образовательной программы "Программная инженерия" факультета компьютерных наук НИУ ВШЭ Гордиенко Марией_ [email: mkgordenko _at_ edu _dot_ hse _dot_ ru]