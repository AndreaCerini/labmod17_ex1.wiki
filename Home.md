# CREAZIONE BASE
### Creare un piano orizzontale, convertirlo in editable poly, applicare un edit poly e spostare i vertici per ottenere metà della forma della base.
![](https://raw.githubusercontent.com/AndreaCerini/labmod17_ex1/master/img/tutorial/1.PNG)
# CREAZIONE PROFILO
### Estrudere gli edges esterni (shift+move) fino all'altezza massima dell'oggetto.
### Passare alla vista TOP e modellare i vertici degli edges estrusi per fargli assumere la forma della parte superiore.
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/2.PNG?raw=true)
### Dalla vista laterale modificare l'altezza (z) dei singoli vertici della parte alta in base al profilo dell'oggetto attivando il comando "constraints edge" per farli scorrere seguendo la traiettoria degli edges.
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/3.PNG)
# CREAZIONE MANICO
### Agire sugli edges come in foto estrudendoli(shift+move), modificandoli, aggiungendo loops e spostando i vertici.
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/4.PNG)
# DETTAGLI
### Agire nella parte interna della base con il comando bevel (valore height 0) o inserendo segmenti con il comando cut per creare due oggetti della stessa forma ma più piccoli del perimetro della base iniziale.
### Estrudere quello più interno come in foto.
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/6.PNG)
### Applicare il comando "Symmetry" e aggiungere 6 swift loops orizzontali nel corpo principale dell'oggetto (uno molto vicino alla base per evitare eccessivo arrotondamento dovuto al turbosmooth).
### Dalla vista laterale, tramite il comando scala, ingrandire ciascuno dei 5 loops, selezionandoli uno alla volta per seguire la curvatura del profilo dell'oggetto che risulta essere leggermente più gonfio nella parte centrale.
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/7.PNG)
# FINITURE
### Applicare il comando "turbosmooth" con 2 "iterations".
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/8.PNG)
### Applicare il comando "shell" (inner amount: 0,4; outer amount: 0,4; segments: 5).
![](https://github.com/AndreaCerini/labmod17_ex1/blob/master/img/tutorial/9.PNG)