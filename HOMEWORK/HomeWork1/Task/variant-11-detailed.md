# Вариант 11: решения задач

## Задача 1
**Дано:** $\overline{(X > 2) \vee (X < 2)} \vee (X > 4)$, $X = 1$.
**Решение:**
- $X > 2 \Rightarrow 1 > 2 \Rightarrow \text{ложь}$;
- $X < 2 \Rightarrow 1 < 2 \Rightarrow \text{истина}$;
- $\text{ложь} \vee \text{истина} = \text{истина}$, с чертой сверху: $\overline{\text{истина}} = \text{ложь}$;
- $X > 4 \Rightarrow 1 > 4 \Rightarrow \text{ложь}$;
- $\text{ложь} \vee \text{ложь} = \text{ложь}$.
**Ответ:** $0$.

---

## Задача 2
**Дано:** «Если в треугольнике любая его медиана не является высотой и биссектрисой, то этот треугольник не равнобедренный и не равносторонний».
**Решение:**
- Обозначим: $A$ — «ни одна медиана не является одновременно высотой и биссектрисой», $B$ — «треугольник равнобедренный», $C$ — «треугольник равносторонний»;
- Формула: $A \rightarrow (\overline{B} \wedge \overline{C})$;
- Если треугольник равнобедренный, его медиана к основанию является высотой и биссектрисой, поэтому $A$ ложно и импликация истинна;
- Если треугольник не равнобедренный, то он не равносторонний (равносторонний треугольник — частный случай равнобедренного), значит, правая часть импликации истинна;
- Следовательно, высказывание истинно для любого треугольника.
**Ответ:** $A \rightarrow (\overline{B} \wedge \overline{C})$, утверждение истинно.

---

## Задача 3
**Дано:** $(\overline{Y} \wedge (\overline{X} \wedge \overline{Z})) \rightarrow ((\overline{Z} \wedge \overline{X}) \vee Y)$.
**Решение:**
- $A \rightarrow B = \overline{A} \vee B$;
- $\overline{\overline{Y} \wedge \overline{X} \wedge \overline{Z}} \vee (\overline{Z} \wedge \overline{X}) \vee Y = Y \vee X \vee Z \vee (\overline{Z} \wedge \overline{X}) \vee Y$;
- $Z \vee (\overline{Z} \wedge \overline{X}) = Z \vee \overline{X}$;
- $Y \vee X \vee Z \vee \overline{X} = Y \vee Z \vee (X \vee \overline{X}) = Y \vee Z \vee 1 = 1$.
**Ответ:** $1$ (тождественно истинно).

**Схема:**

![Логическая схема задачи 3](Diagram/variant-11-task-3.svg)

[Открыть схему в Falstad](https://www.falstad.com/s.py?s=dOIIUR).

---

## Задача 4
**Дано:** $(B \vee \overline{A}) \wedge (\overline{B} \vee A) \wedge \overline{B}$.
**Решение:**

По дистрибутивному закону раскрываем скобки, а в конце применяем второй закон де Моргана:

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

# Задача 5: построение таблицы истинности

**Дано:** $((\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{X})) \vee \overline{(X \rightarrow Y)}$

| $X$ | $Y$ | $\overline{X}$ | $\overline{Y}$ | $\overline{X} \wedge \overline{Y}$ | $X \wedge \overline{X}$ | $X \rightarrow Y$ | $\overline{X \rightarrow Y}$ | Результат |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |

**Упрощение:**
- $X \wedge \overline{X} = 0$;
- $\overline{X \rightarrow Y} = \overline{\overline{X} \vee Y} = X \wedge \overline{Y}$;
- $(\overline{X} \wedge \overline{Y}) \vee (X \wedge \overline{Y}) = \overline{Y} \wedge (\overline{X} \vee X) = \overline{Y}$.


**Финальный ответ:** выражение не является тождественно истинным (принимает значение 0 при $Y=1$), упрощённый вид: $\overline{Y}$.
