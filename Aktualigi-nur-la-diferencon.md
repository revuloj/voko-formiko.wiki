## diurna aktualigo

([`ant/redaktoservo-docker.xml`](https://github.com/revuloj/voko-formiko/blob/master/ant/redaktoservo-docker.xml), celo `srv-servo-github-diurne`)

Dum diurna aktualigo, ni nur aktualigas tiujn dosierojn, kiu ŝanĝiĝis de la lasta fojo. (Enpaki kaj sendi ĉiujn al la publika servilo estus tro ampleksa!)

Ĉar la aktualigo funkcias per Github-agoj, kiuj lanĉas nur efemeran servilon, ni ne povas konservi la lastan staton. Nur la arĥivo `revo-fonto` povas memori, de kie lastfoje ni aktualigis (`git tag nokta-formiko`). La eltrovo kaj aktualigo de la diferenco do funkcias tiel:

1. Ni prenas el la arĥivo (per `git checkout`) la staton de la antaŭa aktualigo kaj elkalkulas ĉiujn dosierojn de la kadro, indekso kaj tezaŭro. La rezulton ni ŝovas al dosierujo `tmp/revo/` kaj memoras la tempon per flago-dosiero `tgz/.reftempo`.

2. Ni prenas el la arĥivo la nunan staton kaj rekalkulas ĉiujn dosierojn. La rezulto nun estas en `revo/` kaj ni povas kompari.

3. La diferenco estas eltrovata en [`ant/spegulo.xml`](https://github.com/revuloj/voko-formiko/blob/master/ant/spegulo.xml) per la celo `revo-diferenco` en du paŝoj:
   - En la unua paŝo ni uzas la programon `rsync` kun la ŝaltilo `--checksum` por sinkronigi ĉiujn dosierojn, 
     kiu enhave diferencas inter `tmp/revo/` kaj `revo/`. Rezulte dosieroj, kiuj estas enhave samaj havas pli 
     malnovan dosier-tempon ol `tgz/.reftempo`. (protokolo en `tar-revo-<dato>_<tempo>.log.rsync`)
   - Tion ni eluzas en la dua paŝo por enpaki per la programo `tar` kun la ŝaltilo `--newer tgz/.reftempo` ĉiujn 
     pli novajn dosierojn. Nun ni havas la diferencajn en unu pakaĵo. (protokolo en `tar-revo-<dato>_<tempo>.log`)  

    Ĉar ni konservas la du protokolojn eblas poste vidi, kiuj dosieroj diferencis (en la `rsync`-protokolo) kaj 
    kiuj restis enhave samaj (en la `tar`-protokolo).

4. Tiun pakaĵon ni ŝovas al la publika servilo kaj tie malpakas.

## tuja aktualigo

([`ant/redaktoservo-docker.xml`](https://github.com/revuloj/voko-formiko/blob/master/ant/redaktoservo-docker.xml), celo `srv-servo-github-art`)

La tuja aktualigo post akcepto de artikolŝanĝoj funkcias laŭ alia maniero, sed ankaŭ uzante arĥivo-markon (`git tag hora-formiko`). Per la git-protokolo ni eltrovas, kiuj artikoloj ŝanĝiĝis post tiu marko, transformas ilin al HTML, aktualigas la historio-dosierojn kaj sendas la triopojn el artikol-fonto, -historio kaj prezento-paĝo   pakite al la publika servo ([`ant/spegulo.xml`]((https://github.com/revuloj/voko-formiko/blob/master/ant/spegulo.xml), celo `revo-tar-art-hst`).