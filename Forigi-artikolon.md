Necesas relative malofte forigi artikolon, do estas nur duon-aŭtomatigita procedo el du paŝoj:

1) Forigi la artikolon el la Git-arĥivo.
   La formiko-celo art-git-forigoj, zorgas, ke forigitaj artikoloj listiĝas kaj la akceptanta servo
   forigos dosierojn (artikolojn, XML kaj historiojn) laŭ la listo en la publika servo.

2) Oni devas forigi ĉian enhavon pri la artikolo el la datumbazo. 
   Por tio oni konektiĝu kun la datumbaz-administrilo ĉe http://212.72.183.155/phpmyadmin kaj
   procedu:
```
call forigu_art(
'<dosier>'
) 
```

Anstataŭ `<dosier>` metu la dosiernomon sen la finaĵo, ekz `art` por la artikolo pri arto en `art.xml`.

(Necesas scii la salutnomon kaj pasvorton de la datumbazo, kiun havas la administrantoj de Revo.)