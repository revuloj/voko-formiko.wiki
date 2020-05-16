Necesas relative malofte forigi artikolon, do estas nur duon-aŭtomatigita procedo el du paŝoj:

1) Forigu la artikolon el la Git-arĥivo.
   La formiko-celo art-git-forigoj, poste zorgas, ke forigitaj artikoloj enlistiĝas kaj la akceptanta servo
   forigos dosierojn (artikolojn, XML kaj historiojn) laŭ la listo en la publika servo.

2) Vi devas forigi ĉian enhavon pri la artikolo el la datumbazo. 
   Por tio necesas konektiĝi ĉe la datumbaz-administrilo je http://212.72.183.155/phpmyadmin kaj
   procedi:
```
call forigu_art(
'<dosier>'
) 
```

Anstataŭ `<dosier>` metu la dosiernomon sen la finaĵo, ekz `art` por la artikolo pri arto en `art.xml`.

(Necesas scii la salutnomon kaj pasvorton de la datumbazo, kiun havas la administrantoj de Revo.)