## Лабораторная работа №1

Предложение: повар варит суп

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab1/model.png)

Предложение после: Повар готовит суп по заказу из картошки, курицы, морковки, перца, соли и риса с помощью кухонных принадлежностей

Диаграмма классов:

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab1/Class.png)

Диаграмма прецедентов:

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab1/usecase1.png)

## Лабораторная работа №2

# IDEF0 diagram

*Контекстная:*

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab2/contecstnaya.png)

На диаграмме показан процесс деятельности ресторана.

*Средний уровень:*

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab2/mediumlvl.png)

*Блок A1:* Менеджер получает  отзывы от клиентов, на выходе выдает заказы и получает деньги.

*Блок A2:* Повар  получает необходимые ресурсы и заказ в виде инструкций, а на выходе подготавливает ингредиенты и кухонные принадлежности для шеф-повара.

*Блок A3:* Шеф-повар получает необходимые инструменты и ингредиенты от повара и, руководствуясь заказом, готовит суп.

*Блок A4:* Клиент получает свое блюдо (суп), после приема пищи он оставляет грязные приборы и отзыв.

*Блок "Управлять":*

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab2/dfd.png)

Менеджер получает отзыв в виде оценок трех показателей: вкус, подача и скорость готовки (оценки 1-5) и заносит полученные данные через специальную форму в базу данных.

## Usecase diagram:

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/Lab2/plantum.png)

## Лабораторная работа №3

## Диаграмма последовательности:

*[Текст](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/plantuml.txt) и [рисунок](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/plantuml.png) диаграммы последовательности.*

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/plantuml.png)

Менеджер отправляет заказ повару через приложение, отображение заказа производится в виде рецепта блюда. Повар подтверждает получение заказа.

## ER - диаграмма:

*[Текст](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/ER.txt) и [рисунок](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/ER.png) диаграммы классов.*

![None](https://github.com/aeprmnv/aeprmnv.github.io/blob/master/lab3/ER.png)

Заказ является записью в Базе Данных, которая относится к информационным потокам; состоит из рецепта, отзыва и еды.