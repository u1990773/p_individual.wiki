Treball Individual

Introducció:

En aquesta part hem hagut de crear un nou mode de Joc on el joc es infinit i té un sistema de punts infinits. 

Descripció del disseny del joc:

Bàsicament, com el professor ens donava el mdoe de Joc 1 fet, l'idea era copiar el sistema de joc però en comptes de tenirne tres dificultats, que la dificultat sigui el propi nivell i que totes les variables estiguin declarades per el nivell en el que estàs.

Descripció de les parts més rellevants de la implementació:

Hee hagut de crear un nou, scene.js, config.js, phasergame html, memory.js i el score per els rankings de puntuació.
Com he dit abans, totes les variables (pairs, penalty, time) estan inicialitzades per el nivell en el que estàs així que quan declares en quin nivell vols començar a les Opcions, directament et fa la formula amb el nivell (t'ho calcula) i et toca just el time, pairs i penalty que son per aquell nivell

Problemes:

Al prinicipi no entenia res perquè al fer el windows reload s'em borrava tot però després vaig descubrir que la part esencial del treball era el local storage i basicament tot ho guardo all'a abans de fer el window reload i després ho recupera.
No he fet la part de carregar partida perquè no la entenia ben bé.