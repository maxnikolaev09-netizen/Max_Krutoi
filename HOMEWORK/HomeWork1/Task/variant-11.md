# Вариант 11: решение задач

## Задача 1

**Дано:** $\overline{(X > 2) \vee (X < 2)} \vee (X > 4)$, $X = 1$.

**Решение:**

- $X > 2 \Rightarrow 1 > 2 \Rightarrow 0$;
- $X < 2 \Rightarrow 1 < 2 \Rightarrow 1$;
- $\overline{0 \vee 1} = \overline{1} = 0$;
- $X > 4 \Rightarrow 1 > 4 \Rightarrow 0$;
- $0 \vee 0 = 0$.

**Ответ:** $0$.

---

## Задача 2

![Условие задачи 2](image-2.png)

Обозначим $A$ — «ни одна медиана не является одновременно высотой и биссектрисой», $B$ — «треугольник равнобедренный», $C$ — «треугольник равносторонний».

Формула: $A \rightarrow (\overline{B} \wedge \overline{C})$.

В равнобедренном треугольнике медиана к основанию также является высотой и биссектрисой, поэтому $A$ ложно. Если треугольник не равнобедренный, он не равносторонний, и правая часть импликации истинна.

**Ответ:** высказывание истинно.

---

## Задача 3

![Формула задачи 3](image.png)

**Дано:** $(\overline{Y} \wedge (\overline{X} \wedge \overline{Z})) \rightarrow ((\overline{Z} \wedge \overline{X}) \vee Y)$.

**Таблица истинности:**

![Таблица истинности задачи 3](image-1.png)

**Упрощение:**

- $A \rightarrow B = \overline{A} \vee B$;
- $\overline{\overline{Y} \wedge \overline{X} \wedge \overline{Z}} \vee (\overline{Z} \wedge \overline{X}) \vee Y = Y \vee X \vee Z \vee (\overline{Z} \wedge \overline{X})$;
- $Z \vee (\overline{Z} \wedge \overline{X}) = Z \vee \overline{X}$;
- $Y \vee X \vee Z \vee \overline{X} = Y \vee Z \vee (X \vee \overline{X}) = 1$.

**Ответ:** $1$.

**Схема:**

![Логическая схема задачи 3](Diagram/variant-11-task-3.svg)

[Открыть схему в Falstad](https://www.falstad.com/s.py?s=dOIIUR).

---

## Задача 4

**Дано:** $(B \vee \overline{A}) \wedge (\overline{B} \vee A) \wedge \overline{B}$.

**Решение:**

По дистрибутивному закону раскрываем скобки, а затем применяем закон де Моргана:

$$
\begin{aligned}
&(B \vee \overline{A}) \wedge (\overline{B} \vee A) \wedge \overline{B} \\
&= ((B \wedge \overline{B}) \vee (\overline{A} \wedge \overline{B})) \wedge (\overline{B} \vee A) && \text{(дистрибутивность)} \\
&= (\overline{A} \wedge \overline{B}) \wedge (\overline{B} \vee A) && \text{(}B \wedge \overline{B} = 0\text{)} \\
&= (\overline{A} \wedge \overline{B} \wedge \overline{B}) \vee (\overline{A} \wedge \overline{B} \wedge A) && \text{(дистрибутивность)} \\
&= \overline{A} \wedge \overline{B} && \text{(} \overline{B} \wedge \overline{B} = \overline{B},\; A \wedge \overline{A} = 0\text{)} \\
&= \overline{(A \vee B)} && \text{(второй закон де Моргана).}
\end{aligned}
$$

**Ответ:** $\overline{A} \wedge \overline{B}$, или $\overline{(A \vee B)}$.

---

## Задача 5

**Дано:** $((\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{X})) \vee \overline{(X \rightarrow Y)}$.

**Таблица истинности:**

![Таблица истинности задачи 5](task5.png)

**Упрощение:**

- $X \wedge \overline{X} = 0$;
- $\overline{(X \rightarrow Y)} = \overline{(\overline{X} \vee Y)} = X \wedge \overline{Y}$;
- $(\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{Y}) = \overline{Y} \wedge (\overline{X} \vee X) = \overline{Y}$.

**Ответ:** $\overline{Y}$.
