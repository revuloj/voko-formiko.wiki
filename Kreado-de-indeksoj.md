La kreado de indeksoj okazas en pluraj paŝoj.

1. La unua paŝo trakuras ĉiujn artikolojn (XML) kaj ekstraktas la informojn bezonatajn por krei indeksojn, t.e. derivaĵoj, sencoj, kapvortoj, tradukoj, fakindikoj kc., kaj kolektas ilin en unu granda dosiero `inx_eltiro.xml`.
La trakurado okazas per Javo-programo en respiro.jar, la ekstraktado per transformskripto `voko-grundo/xsl/inx_eltiro.xsl`. Vi povas okazigi tiun paŝon unuope per

```
  cd revo
  ant -f $VOKO/ant/indeksoj.xml inx-eltiro
```

2. La dua paŝo reordigas la enhavon de inx_eltiro.xml laŭ kategorioj (kapvortoj, fakoj, tradukoj laŭ lingvo, bildoj, mallongigioj, statistiko) kaj metas la rezultojn en alian dosieron `inx_kat.xml`. La transofrmado okazas per `voko-grundo/xsl/inx_kategorioj.xsl`. Vi povas okazigi la unuajn du paŝojn per

```
  cd revo
  ant -f $VOKO/ant/indeksoj.xml inx-kategorioj
```

3. La tria paŝo ordigas la esperantajn vortojn kaj la tradukojn ene de ĉiu kategorio laŭ la reguloj de la respektiva lingvo. Necesas XSLT2 por tio, kiu estas provizata per la transformprogramo `saxon` kune kun la transformreguloj en `voko-grundo/xsl/inx_ordigo2.xsl`. Apartaĵoj de lingvoj kiel lieterordoj, estas agorditaj en `voko-grundo/cfg/ordigo2.xml` kaj ni bezonas por kelkaj malmultaj lingvoj eĉ ordigilon realigitan en Javo. Tiuj enhaviĝas en respiro.jar kaj estas referencitaj en `voko-grundo/xsl/inc/inx_ordigo2.inc`. La rezulto iras en la dosieron inx_ord.xml. Vi povas okazigi la unuajn tri paŝojn per

```
  cd revo
  ant -f $VOKO/ant/indeksoj.xml inx-ordigo
```

4. En la lasta paŝo ĉiuj indeksoj estas kreitaj kiel HTML-dosieroj el `inx_ord.xml`. Vi povas okazigi ĉiujn kvar paŝojn per

```
  cd revo
  ant -f $VOKO/ant/indeksoj.xml inx-html
```

## Cetere

Estas kelkaj specialaj indeksoj, kiuj kreiĝas aparte de la supre priskribita procedo:
- `inx-eraroj`: indekso de strukturaj eraroj (malĝustaj referencoj ks.)
- `inx-relax`: indeksoj de strukturaj eraroj trovitaj per RelaxNG, kiu estas pli strikta ol la dokumenttipdifino (DTD)
- `inx-git`: indeksoj de lastatempaj redaktoj kaj novaj artikoloj

Krome estas du manieroj por limigi la aktualigojn senditajn al la publika servo:
- laŭ la malnova procedo ĉio ruliĝas en servilo, kiu konservas ĉiujn dosierojn. La indeksoj kreiĝas unue en provizora dosierujo kaj fine limige ŝoviĝas al dosierujo el kiu ili poste estas spegulataj al la publika servilo (celo `inx-tuto`).
- lau la nova procedo en Github la indeksoj estas dufoje kreitaj: unufoje en la stato de lasta aktualigo, markita per Git-etikedo `nokta-formiko` (do ordinare tagon pli frue), kaj duan fojon en la plej aktuala stato. Poste pakiĝas kaj sendiĝas nur la diferenco per la programo `tar`.