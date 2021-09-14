Die Animationen in der Anwendung werden genutzt, um den Nutzer zu besteistern. 

[[assets/poll_anim.gif|width=300px]]

Neben den kleinen Spielereien, dienten Animationen auch dazu die versteckten Händlerinformationen schnell und praktisch anzuzeigen. Die Darstellung der Animation hat praktischer Weise ohne eine zusätzliche Einbindung einer Bibliothek mit den Android gegebenen Animationen funktioniert. Dafür musste die Visability des einen Elements auf visible und des überlappenden Elements auf gone gesetzt werden. Anschließend werden beim 'Klicken' auf das Element die Visabilities getauscht und die neuen Sub-Elemente gesetzt.

<!--``` android:visibility="visible" ```-->

[[assets/vednor_anim.gif|width=300px]]

