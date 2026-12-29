# Lähemale

Kaardimäng kahele täiskasvanule. Kaardid tulevad sinu enda CSV-failist.

Ava `index.html` brauseris, vali CSV-fail ja alusta. Paigaldada pole midagi vaja ja mäng töötab ka internetita.

## CSV vorming

```csv
tase;tegevus;aeg;kes;sugu
1;Räägi oma lemmikmälestusest teist kahest.;;kordamööda;
1;Õpeta partnerile üks tantsusamm.;60;kordamööda;N
1;Näita partnerile oma lemmikfotot temast.;;kordamööda;M
2;Tantsige ühe loo ajal koos.;180;koos;
```

| Veerg | Sisu |
|---|---|
| `tase` | täisarv alates 1, tasemeid võib olla ka rohkem või vähem kui neli |
| `tegevus` | kaardi tekst; kui selles on semikoolon, pane tekst jutumärkidesse |
| `aeg` | taimer sekundites või tühi |
| `kes` | `kordamööda` või `koos` |
| `sugu` | kes kaardi saab: `N` naine, `M` mees, tühi mõlemad; `koos` kaartidel jäta tühjaks. Veerg võib failist ka puududa |

Excelis salvesta fail kujul "CSV UTF-8". Vigased read näidatakse laadimisel reanumbriga ja neid mängus ei kasutata.

## Mängu käik

- Kaardid tulevad taseme sees juhuslikus järjekorras.
- Kaart valitakse selle järgi, kelle kord on: naine ei saa mehe kaarte ega vastupidi. Kui alles on ainult ühe mängija kaardid, läheb kord temale.
- Vahele jäetud kaart samas mängus enam ei kordu.
- Iga 7 tehtud kaardi järel pakub mäng järgmist taset. Edasi saab ainult siis, kui mõlemad nõustuvad. Arvu saab muuta: `OFFER_AFTER` failis `index.html`.
- Pausilt saab minna tagasi eelmisele tasemele või mängu lõpetada.

## Privaatsus

Mäng ei saada midagi võrku. Kaardid ja nimed püsivad ainult avatud vahekaardil, et lehe värskendamine mängu ei katkestaks. `.gitignore` hoiab kõik CSV-failid peale `naidis.csv` repost väljas.
