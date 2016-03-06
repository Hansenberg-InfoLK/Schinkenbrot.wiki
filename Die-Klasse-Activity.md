# Activity

Von der Klasse Activity wird meist in die MainActivity geerbt, um folgende Standardfunktionen nutzen zu können:
* protected void onCreate();
* protected void onStart();
* (protected void onRestart();)
* (protected void onResume();)
* (protected void onPause();)
* protected void onStop();
* protected void onDestroy();

## Die Methoden im Einzelnen

### onCreate()
Startet, sobald die App erzeugt wird. Vor allem für die Erzeugung des Standard Set-Ups (GUI, Listen etc.) genutzt. Auf OnCreate() folgt immer onStart()

### onStart()
Startet, sobald die App aktiv vom User genutzt werden kann/ sichtbar wird. Kann von onResume() oder onStop()  gefolgt werden.

###onStop()
Startet, sobald die App aus dem aktiven Vordergrund zuruck tritt (mögliches Beispiel: Soll die Musik weiter laufen ?). Kann von OnResume() [falls sie wieder aktiviert wird]  oder von onDestroy() [falls die App komplett geschlossen wird]

###onDestroy()
Startet, sobald die App endgültig geschlossen wird (mögliches Beispiel: Automatisches Speichern)Wird von nichts gefolgt, da die App geschlossen ist. 
