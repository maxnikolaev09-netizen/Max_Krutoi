# вариант 11

### 1.
х = 1:
(1 > 2) = 0
(1 < 2) = 1
(1 > 4) = 0

$\overline{(0 \lor 1)} \lor 0 = \overline{1} \lor 0 = 0 \lor 0 = 0$

ответ: 0


### 2.
A - медиана высота
B - медиана биссектриса
C - треугольник равнобедренный
D - треугольник равносторонний

$(\overline{A} \land \overline{B}) \rightarrow (\overline{C} \land \overline{D})$


### 3.
$(Y \land (\overline{X} \land \overline{Z})) \rightarrow (\overline{(Z \land \overline{X})} \lor Y)$

$\overline{(Y \land \overline{X} \land \overline{Z})} \lor \overline{Z} \lor X \lor Y$

$\overline{Y} \lor X \lor Z \lor \overline{Z} \lor X \lor Y = 1$

| $X$ | $Y$ | $Z$ | $\overline{X}$ | $\overline{Z}$ | $\overline{X} \land \overline{Z}$ | $Y \land (\overline{X} \land \overline{Z})$ | $Z \land \overline{X}$ | $\overline{(Z \land \overline{X})}$ | $\overline{(Z \land \overline{X})} \lor Y$ | Итог |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | **1** |
| 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | **1** |
| 0 | 1 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | **1** |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | **1** |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | **1** |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | **1** |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | **1** |

ответ: 1


### 4.
$(B \lor \overline{A}) \land (\overline{B} \lor A) \land \overline{B}$

$(\overline{B} \lor A) \land \overline{B} = \overline{B} \lor A \land \overline{B} = \overline{B} \land (1 \lor A) = \overline{B}$

$(B \lor \overline{A}) \land \overline{B} = B \land \overline{B} \lor \overline{A} \land \overline{B} = 0 \lor \overline{A} \land \overline{B} = \overline{A} \land \overline{B}$

| $A$ | $B$ | $\overline{A}$ | $\overline{B}$ | $B \lor \overline{A}$ | $\overline{B} \lor A$ | $(B \lor \overline{A}) \land (\overline{B} \lor A)$ | Итог |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | **1** |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 | **0** |
| 1 | 0 | 0 | 1 | 0 | 1 | 0 | **0** |
| 1 | 1 | 0 | 0 | 1 | 1 | 1 | **0** |

ответ: $\overline{A} \land \overline{B}$



### 5.
$((X \land Y) \lor (X \land \overline{X})) \lor \overline{(X \rightarrow Y)}$

$(X \land Y \lor 0) \lor \overline{(\overline{X} \lor Y)} = (X \land Y) \lor (X \land \overline{Y}) = X \land (Y \lor \overline{Y}) = X \land 1 = X$

| $X$ | $Y$ | $\overline{X}$ | $X \land Y$ | $X \land \overline{X}$ | $(X \land Y) \lor (X \land \overline{X})$ | $X \rightarrow Y$ | $\overline{(X \rightarrow Y)}$ | Итог |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | **0** |
| 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | **0** |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | **1** |
| 1 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | **1** |

ответ: X
