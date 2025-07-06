_"Es gibt keinen Zweig der Mathematik, so abstrakt er auch sein mag, der nicht eines Tages auf Phänomene der realen Welt angewendet werden kann."_
<br>_‒ Nikolai Iwanowitsch Lobatschewski_

# N-te Stufensummenzahl berechnen

$G(n) = 2n+4$

Das Ergebnis ist die n-te Stufensummenzahl, nicht die Stufensumme der n-ten Penrose-Treppe.

# Anzahl Penrose-Treppen aus bestimmtem Stufensummen-Index berechnen

$Q(x) = \frac{1}{2}x^2 + \frac{1}{2}x$
 
<table>
  <tr>
    <td>Stufensummen-Index <b><i>x</i></b></td>
    <td>Stufensumme <b><i>g</i></b></td>
    <td>Vorkommen <b><i>Q(x)</i></b></td>
  </tr>
<tr>
    <td>1</td>
    <td>6</td>
    <td>1</td>
  </tr>
<tr>
    <td>2</td>
    <td>8</td>
    <td>3</td>
  </tr>
<tr>
    <td>3</td>
    <td>10</td>
    <td>6</td>
  </tr>
<tr>
    <td>4</td>
    <td>12</td>
    <td>10</td>
  </tr>
<tr>
    <td>...</td>
    <td>...</td>
    <td>...</td>
  </tr>
</table>

# Startindex einer beliebigen Stufensumme berechnen

Berechnung der jeweils ersten Penrose-Treppe mit dem Index **_n_**, welche die Stufensumme **_g_** aufweist:

$n = \frac{1}{48} \cdot g^3 - \frac{1}{4} \cdot g^2 + \frac{11}{12} \cdot g$

Definitionsbereich: $g \ge 6$

wobei gilt, dass nur wenn sowohl **_g_** als auch **_n_** ganzzahlig sind, auch tatsächlich eine Penrose-Treppe mit der gegebenen Stufensumme existiert. Ist nur **_g_** ganzzahlig, dann gibt es zu der gegebenen Stufensumme keine Penrose-Treppe.

![PStairs_n-g-approx_graph1](https://github.com/user-attachments/assets/0142e977-4bae-4d32-a9d3-27b504f4849a)<br>
_Die blauen Punkte zeigen, wo Penrose-Treppen liegen_

# Anzahl Penrose-Treppen mit gleicher Stufensumme berechnen

Berechnet wieviele Penrose-Treppen es gibt, die eine bestimmte Stufensumme gemeinsam haben.

$Q(g) = \frac{1}{8} \cdot g^2 - \frac{3}{4} \cdot g + 1$

Definitionsbereich: **_g_** muss eine gerade Ganzzahl größer oder gleich 6 sein.
