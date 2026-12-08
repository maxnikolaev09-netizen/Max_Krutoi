# Вариант 11: решения задач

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

![Условие задачи 2](variant11-task2.png)

- Обозначим $A$ — «ни одна медиана не является одновременно высотой и биссектрисой», $B$ — «треугольник равнобедренный», $C$ — «треугольник равносторонний»;
- Формула: $A \rightarrow (\overline{B} \wedge \overline{C})$;
- Если треугольник равнобедренный, его медиана к основанию является высотой и биссектрисой. Тогда $A$ ложно, поэтому импликация истинна;
- Если треугольник не равнобедренный, он не равносторонний, так как равносторонний треугольник является частным случаем равнобедренного. Значит, правая часть импликации истинна.

**Ответ:** высказывание истинно для любого треугольника.

---

## Задача 3

![Формула задачи 3](variant11-task3-formula.png)

**Дано:** $(\overline{Y} \wedge (\overline{X} \wedge \overline{Z})) \rightarrow ((\overline{Z} \wedge \overline{X}) \vee Y)$.

**Таблица истинности:**

![Таблица истинности задачи 3](variant11-task3-table.png)

**Упрощение:**

- $A \rightarrow B = \overline{A} \vee B$;
- $\overline{\overline{Y} \wedge \overline{X} \wedge \overline{Z}} \vee (\overline{Z} \wedge \overline{X}) \vee Y = Y \vee X \vee Z \vee (\overline{Z} \wedge \overline{X})$;
- $Z \vee (\overline{Z} \wedge \overline{X}) = Z \vee \overline{X}$;
- $Y \vee X \vee Z \vee \overline{X} = Y \vee Z \vee (X \vee \overline{X}) = 1$.

**Ответ:** $1$ (тождественно истинное выражение).

---

## Задача 4

**Дано:** $(B \vee \overline{A}) \wedge (\overline{B} \vee A) \wedge \overline{B}$.

**Решение:**

- $(B \vee \overline{A}) \wedge \overline{B} = (B \wedge \overline{B}) \vee (\overline{A} \wedge \overline{B}) = \overline{A} \wedge \overline{B}$;
- $(\overline{A} \wedge \overline{B}) \wedge (\overline{B} \vee A) = \overline{A} \wedge \overline{B}$.

**Ответ:** $\overline{A} \wedge \overline{B}$.

---

## Задача 5

**Дано:** $((\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{X})) \vee \overline{(X \rightarrow Y)}$.

**Таблица истинности:**

![Таблица истинности задачи 5](variant11-task5-table.png)

**Упрощение:**

- $X \wedge \overline{X} = 0$;
- $\overline{(X \rightarrow Y)} = \overline{(\overline{X} \vee Y)} = X \wedge \overline{Y}$;
- $(\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{Y}) = \overline{Y} \wedge (\overline{X} \vee X) = \overline{Y}$.

**Ответ:** $\overline{Y}$.
