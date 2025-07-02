# N-te Stufensummenzahl berechnen

$G(n) = 2n+4$

Das Ergebnis ist die n-te Stufensummenzahl, nicht die Stufensumme der n-ten Penrose-Treppe.

# Anzahl Penrose-Treppen mit gleicher Stufensumme berechnen

$Q(x) = \frac{1}{2}x^2 + \frac{1}{2}x$

# Startindex einer beliebigen Stufensumme berechnen

Berechnung der jeweils ersten Penrose-Treppe mit dem Index **_n_**, welche die Stufensumme **_g_** aufweist:

$n = \frac{1}{48} \cdot g^3 - \frac{1}{4} \cdot g^2 + \frac{11}{12} \cdot g$    

Definitionsbereich: $g \ge 6$

wobei gilt, dass nur wenn sowohl **_g_** als auch **_n_** ganzzahlig sind, auch tatsächlich eine Penrose-Treppe mit der gegebenen Stufensumme existiert. Ist nur **_g_** ganzzahlig, dann gibt es zu der gegebenen Stufensumme keine Penrose-Treppe.

![PStairs_n-g-approx_graph1](https://github.com/user-attachments/assets/0142e977-4bae-4d32-a9d3-27b504f4849a)<br>
_Die blauen Punkte zeigen, wo Penrose-Treppen liegen_