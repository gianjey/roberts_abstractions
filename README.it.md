# Programming Abstractions in C: A Second Course in Computer Science

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo è un fork di [mblair/roberts_abstractions](https://github.com/mblair/roberts_abstractions): gli appunti e gli esercizi che Matt Blair ha scritto nell'ottobre 2010 leggendo *Programming Abstractions in C: A Second Course in Computer Science* di Eric S. Roberts, insieme alla libreria del libro. Il lavoro si ferma all'inizio del capitolo 2; il README originale descrive lo stato in cui è stato lasciato.

Cosa contiene il repository:

- `book_code/`: la libreria `cslib` distribuita con il libro, di Eric Roberts (versione 3.1 secondo il suo file `VERSION`), nell'implementazione per Unix/X Windows: la cartella `unix-xwindows` ha 25 file, con `genlib`, `simpio`, `strlib`, `random`, `exception`, la libreria grafica per X11 e un `Makefile` che compila `cslib.a`. Il `Makefile` è stato modificato dall'autore del repository per compilare con `clang`.
- `roberts_clang`: uno script di shell che sostituisce il wrapper `gccx` del libro. Compila un programma con `clang` e lo collega con `cslib.a`, `-lX11` e `-lm`. Il percorso della libreria è scritto nello script come percorso assoluto sulla macchina dell'autore, quindi va modificato prima dell'uso.
- `ch1/as_i_read/`: 10 piccoli programmi C scritti durante la lettura del capitolo 1.
- `ch1/exercises/`: le soluzioni di 12 esercizi del capitolo 1 (da `ex1.c` a `ex12.c`).
- `ch1/review_questions.md`: le risposte alle 29 domande di ripasso del capitolo 1.
- `ch2/as_i_read/`: un programma sui tipi enumerati (`enums.c`).

Il README originale dice come compilare: eseguire prima `make` in `book_code/unix-xwindows`, poi compilare gli esempi con `roberts_clang`.

Verifica di compilazione (29 dicembre 2026, MinGW gcc 15.2 su Windows, dove clang e X11 non sono installati). Su quella macchina `cslib.a` non si può compilare: `xdisplay.c` richiede gli header di X11 e `xmanager.c` usa chiamate di sistema Unix. Gli altri otto sorgenti della libreria (`genlib`, `exception`, `strlib`, `simpio`, `random`, `glibrary`, `graphics`, `xcompat`) compilano con `gcc -std=gnu89`; con lo standard predefinito di gcc 15 (C23) `genlib.h` non compila, perché `bool` è diventata una parola chiave. Tutti i 23 programmi di `ch1` e `ch2` compilano, si collegano e vengono eseguiti; i due che usano la libreria sono stati collegati con `genlib` e `simpio`. Per arrivarci, in questo fork sono state corrette le righe `#include` di `ch1/as_i_read/powertab.c` e `ch1/as_i_read/simple_io.c`, da `../book_code/...` a `../../book_code/...`: non erano state aggiornate quando i file sono stati spostati in `as_i_read`. Il `Makefile` e `roberts_clang` non sono stati eseguiti.

Il README originale, in inglese, si trova in [README.md](README.md), dopo la sezione in inglese che corrisponde a questa.
