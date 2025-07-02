# N-te Stufensumme berechnen

$G(n) = 2n+4$

Gemeint ist hier die n-te Stufensummenzahl, nicht die Stufensumme der n-ten Penrose-Treppe.

# Anzahl Penrose-Treppen mit gleichem Stufenzahl-Index

$Q(x) = \frac{1}{2}x^2 + \frac{1}{2}x$

# Direktes Berechnen des Treppenindex aus einer Stufensumme

Die Formel für eine (genaue/näherungsweise) Berechnung des Treppenindex **_n_** der n-ten Penrose-Treppe aus einer gegebenen Stufensumme **_g_** ist:

$n = \frac{1}{48} \cdot g^3 - \frac{1}{4} \cdot g^2 + \frac{11}{12} \cdot g$

wobei gilt, dass wenn sowohl **_g_** als auch **_n_** ganzzahlig sind, damit eine eindeutige Penrose-Treppe bezeichnet wird. Ist nur **_g_** ganzzahlig, dann stellt der erhaltene Fließkomma-Indexwert für **_n_** lediglich eine Näherung dar, welche mit wachsendem **_g_** immer schlechter wird. Das liegt daran, dass es (außer der allerersten Penrose-Treppe mit Index=1, Stufensumme=6) immer mehrere Treppen gibt, die eine bestimmte Stufenzahl **_g_** gemeinsam haben.

![PStairs_n-g-approx_graph1](https://github.com/user-attachments/assets/0142e977-4bae-4d32-a9d3-27b504f4849a)<br>
_Die blauen Punkte zeigen, wo Penrose-Treppen liegen_