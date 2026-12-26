# CONTEXT — 🦋 Fluturașii — portalul părinților

> Citește-l la începutul fiecărui chat despre acest repo; actualizează-l la final.

## Ce e
Portalul părinților pentru grupa mică B „Fluturașii” (Grădinița 246): evenimente, lista de necesare a grupei, plăți (hrană, dans, engleză etc.) și fondul grupei, administrat de Adelina. Include și pagina mos-craciun.html.

- **Adresă:** https://fluturasii.vercel.app
- **Repo:** proiecteade/fluturasii (branch main) — mutat din hellomeri/fluturasii pe 12 noiembrie 2026

## Structură
`index.html` (aplicația, PWA), `mos-craciun.html`, `api/` (funcții Vercel: `push.js` pentru notificări web-push, `keepalive.js`), `img/`, `manifest.webmanifest`, `sw.js`, `vercel.json` (cron zilnic /api/keepalive la 06:00 UTC), iconițe.

## Unde stau datele
Toate datele sunt în Supabase (citite direct din index.html cu supabase-js). Cheile secrete pentru notificări stau în variabilele de mediu din Vercel, nu în repo.

## Zile de naștere
- `copii.data_nasterii` (date). Părinții o completează prin funcția `seteaza_zi_nastere` (pe Acasă sau din numele de sus). La doamne se păstrează doar ziua și luna (anul 1904 = „fără an”).
- Pe Acasă: „La mulți ani!” în ziua respectivă și lista celor din următoarele 14 zile. Tab nou „Zile de naștere” (#zile): calendar pe 12 luni, începând mereu cu luna curentă.

## Notificări
- Același abonament pe telefon (tabelul `push_abonamente`): `email` completat = dispozitiv de administratoare (primește noutățile de la părinți, ca înainte); `copil_id` completat = notificări de părinte. Pe telefonul Adelinei sunt amândouă.
- Părinții: portalul le cere pornirea la prima vizită (și din nou după 7 zile dacă amână); toate tipurile pornite implicit; le opresc sau debifează din numele de sus. Categorii: `alege` (item nou), `plata` (strângere, comandă, lună de opțional), `zile` (doar în ziua respectivă; cele din următoarele 14 zile apar doar pe site).
- Fluxul: triggerul `push_nou` pune noutățile în `push_coada`; `push_proceseaza()` rulează la 2 minute (pg_cron, job „fluturasii-push”), le adună, sare peste ce a fost șters și trimite doar între 8:00 și 21:00 (ora României). Cine a adăugat ceva nu primește notificare pentru el.
- Trimiterea fizică: /api/push pe Vercel (cheile vin din tabelul `secrete`).

## Cum se publică
Vercel publică automat din branch-ul main. Hellomeri.go.ro nu e implicat (pagina /gradinita vine din repo-ul separat proiecteade/gradinita).

## Administrare fără cod (din portal, logată ca administratoare)
- **✏️ Texte** (bara de admin): pune chenar punctat pe titluri, subtitluri, mesaje, file și tot ghidul; apeși și schimbi. Se salvează în tabelul `texte` (cheie → valoare); dacă o cheie lipsește, se folosește textul din cod. „Vezi toate textele” = listă cu căutare. Mini-format: rând gol = paragraf, **îngroșat**, [[buton]].
- **⚙️ Mai mult**: plată nouă cu produse (`comenzi`, cu „ascunsă” / „închisă” / „un singur pachet” / „pentru toți”), opțional nou (cu „banii merg direct la grădiniță” = `optionale.direct`), lună nouă fără Excel (ședințe pe zile sau pe zile de prezență), strângere de bani, anul școlar (`setari.an_scolar`; dacă e gol se folosește cel din cod), anunț/copii/doamne + răspunsul de la intrare (`texte` cheia `intrare.raspuns`, mai multe răspunsuri separate prin virgulă).
- La opționale, administratoarea apasă pe buline (prezent/absent) sau pe „N zile ✏️”.
- Codul nu mai are nimic „bătut” pentru ChatGPT (acum `comenzi.ascuns`) sau hrană (acum `optionale.direct`).

## „Am făcut”
- `inscrieri.facut_la`; funcția `marcheaza_facut(id, copil, on)` — o poate apăsa părintele copilului ales pe telefon sau administratoarea. Apare la înscrieri (Preiau / Mă înscriu) și la lunile „Pe rând, lunar”; pe Acasă trece din „Ce ai tu de făcut” în „Gata”. Administratoarea primește notificare.

## Unde sunt cheile (fără valori)
- Cheile Supabase și cheile pentru notificări (web-push / VAPID): în Vercel → proiectul fluturasii → Settings → Environment Variables; unele sunt și în tabelul `secrete` din Supabase (exclus intenționat din backup).
- Parola bazei de date Supabase: în Supabase → proiectul fluturasii → Settings → Database.
- Tokenul serverului (Hermes, read-only pe proiecteade, expiră 27 oct 2027): pe server, `~/.config/proiecteade/token`.
- Recomandare: toate cheile de mai sus și parolele conturilor (GitHub, Vercel, Supabase) într-un manager de parole.

## Backup
- Baza de date Supabase: săptămânal, în repo-ul privat `proiecteade/backup` (`supabase/fluturasii/`).

## Cum lucrăm
- Proiectul Claude: **🦋 Fluturașii** — chatul 🛠 Features pentru cod/design, chatul 📝 Conținut doar pentru date.
- Claude face tot git-ul (commit, push) și verifică pagina live după publicare. Adelina nu urcă nimic manual.
- La finalul fiecărei sesiuni, Claude adaugă o linie în „Jurnal” mai jos.

## Jurnal
- 2026-11-12: repo mutat în organizația proiecteade; creat CONTEXT.md și HERMES.md.
- 2026-11-12: decis — fără copie pe hellomeri.go.ro/fluturasii (doar Vercel).
- 2026-11-12: adăugat „Unde sunt cheile” și „Backup”.
- 2026-11-14: Poze Atelierul Moșului — adăugat în descriere termenul de alegere a pachetului (25 noiembrie, inclusiv). Doar date în Supabase.
- 2026-11-15: zile de naștere (completare, „La mulți ani!”, calendar anual) + notificări pentru toți părinții.
- 2026-11-15: fără notificare cu 2 săptămâni înainte de zilele de naștere (doar pe site); notificare doar în ziua respectivă.
- 2026-11-15: calendarul zilelor de naștere pornește cu luna curentă (12 luni); scos mesajul de sub câmpul de dată.
- 2026-11-15: adăugat evenimentul „Sărbătorim Moș Nicolae” (4 dec., figurine Decorella, strângerea vine mai târziu); la „Cadouri împachetate și etichetate” — mențiunea că toți copiii primesc același cadou. Doar date în Supabase.
- 2026-11-15: reparat cardurile din „Evenimente următoare”: rândurile noi din descriere se păstrează, linkurile se pot apăsa și nu mai ies din chenar.
- 2026-11-17: adăugată plata obligatorie „Figurine de pictat · Moș Nicolae” (30 lei/copil, până pe 25 nov., cont ING) la De plată. Cod: plățile obligatorii se văd acum (doar ChatGPT rămâne ascuns); eticheta „Pentru toți” la plățile obligatorii.
- 2026-11-22: reconciliere cu extrasul ING 1–22 nov.: confirmate în portal 11 plăți la poze, 16 la figurine, engleza oct. pentru Ilieș. Rămase de lămurit: transferurile de 300 (17 nov.) și 318 lei (19 nov.), cerneala imprimantă 183,96 lei (nu e în buget), cadoul domnișoarei Raluca (598 lei, nu e în portal), 20 lei rămași la caiete EDU.
- 2026-11-22: trecută în buget cheltuiala „Cerneală imprimantă” 183,96 lei (16 nov., cont). Transferurile 300 + 318 lei = cadoul domnișoarei Raluca (nu se ține în portal).
- 2026-11-22: totul editabil din portal (✏️ Texte, ⚙️ Mai mult: plăți cu produse, opționale, luni fără Excel, an școlar, doamne, răspunsul de la intrare); butonul „Am făcut” la înscrieri și la lunile pe rând.
- 2026-11-22: intrat în buget restul de 8 lei de la cadoul domnișoarei Raluca (cu partea lui Vlad, 28 lei, socotită plătită de Adelina).
- 2026-11-22: Vlad (Pîrvu) — plătite figurine și poze (glob); cadoul inclus.
- 2026-11-22: evenimentele pot avea interval de date (`sectiuni.data_pana`, câmpul „Până pe” la editare); rămân la „următoare” până trece ultima zi, cu „În desfășurare, până pe …”.
- 2026-11-24: Moș Crăciun ales — Cum Vă Place, ora 17:00, 500 lei; itemul „Moș Crăciun de închiriat” marcat rezolvat.
- 2026-11-24: la „Moș Crăciun de închiriat” trecută familia Pavel ca responsabilă; plată nouă la De plată „Moș Crăciun · Serbarea de Crăciun” — 23 lei/copil, pentru toți (506 lei; restul de 6 lei intră în buget când plătesc toți).
- 2026-11-24: stare nouă la itemi: „⏸ În pauză” (nu mai apare în „de făcut”/termene; card gri). Baza de date: permisă starea `pauza` în tabelul stari.
- 2026-11-24: plată ascunsă „Cadou de Crăciun · jocuri Orchard” (`cadou-craciun`): 27 de jocuri Orchard 2–3 ani de la Gameology (fără extensiile Shopping List), cu preț −15%; fiecare părinte alege un joc. Cod: produsele pot avea poză (`img`) → alegerea apare ca grilă cu poze și link „Vezi jocul”; câmp „Poză” în formularul de produse; texte „joc” în loc de „pachet” când sunt poze.
- 2026-11-24: modul „Cadouri” la plăți (`comenzi.cadouri`): fără „Nu vreau niciun joc”, fiecare joc ales are 🛒 comandă comună / 🏠 comand eu acasă, frați/surori (max 6) cu joc din listă sau „aducem noi cadoul” (`comenzi_copii.detalii`, salvate prin funcția `comanda_detalii`); totaluri „Alese până acum” și „Comanda comună” (doar ce intră la grup). Produsele pot avea `grup` (titluri în grilă). Cadou de Crăciun: 48 de jocuri (27 Orchard 2–3 ani + 6 Gameology propuse, −15%; 15 Smart Games de pe De-a joaca), încă ascunsă.
- 2026-11-25: cadou de Crăciun — șterse alegerile de test ale lui Vlad; jocurile sunt în 2 secțiuni: Gameology (toate, crescător după prețul cu −15%) și De-a joaca (Smart Games, crescător).
- 2026-11-25: cadou Crăciun — termen alegere și plată 30 nov. (comenzile pe 1 dec.), plata în contul ING, codul MOMS4MOMS la Gameology; încă ascunsă.
- 2026-11-25: cadou Crăciun — pusă live pentru părinți (nu mai e ascunsă).
- 2026-11-25: „De plată” reorganizat: bandă cu totul de plată al copilului, secțiunea „🔁 Lunare” (cardurile opționalelor, detaliul dedesubt) și „🧾 Alte plăți” (comenzile, cu „Încheiate” strânse). Strângerile de bani nu mai apar la De plată, doar în Bugetul grupei.
- 2026-11-25: cadouri — statistici noi: câți copii din 22 au ales + frați/surori; comanda comună pe magazine (Gameology / De-a joaca) cu număr, sumă și jocuri ×bucăți.
- 2026-11-25: strângerile de bani s-au mutat la De plată → „Alte plăți” (deschise în listă, închise la „Încheiate”); butonul „+ Strângere” e acolo. Bugetul grupei arată doar soldul, totalurile și mișcările. Linkurile vechi #buget/<strângere> duc la De plată.
- 2026-11-25: De plată se deschide strâns (doar carduri și rânduri); detaliul apare la tap și se închide la al doilea tap. Linkurile directe (#deplata/<id>) și banda de sus deschid direct plata respectivă.
- 2026-11-25: pe Acasă, lista „✓ Gata” e strânsă; se deschide la tap.
- 2026-11-25: pe Acasă, la plățile tip „Cadouri” (alegere obligatorie) nu mai scrie „sau Nu luăm”.
- 2026-11-25: reconciliere extras ING 22–25 nov.: confirmate poze (+7, total 19), figurine (+4, total 21), Moș Crăciun 23 lei (12 plătiți), perdele 135 lei (9 plătiți, în buget). Plățile pentru „cadou de Crăciun” de azi (684,49 lei, 8 familii) se returnează — nu sunt trecute în portal.
- 2026-11-25: renunțat la cadoul comun — fiecare familie cumpără cadoul singură; pungile de cadou la fel pentru toți, cumpărate de Adelina, se iau de la dulap. Actualizat itemul „Cadouri” de la Serbarea de Crăciun; plata `cadou-craciun` rămâne ascunsă.
- 2026-12-02: reconciliere extras ING 25 nov.–2 dec.: perdele +10 (20/22, lipsesc Cărbunescu, Niculae), Moș Crăciun +7 (20/22, lipsesc Niculae, Sabbagh); în buget: ieșire 3000 lei perdele (27 nov.), dobândă 2,33 lei. Ieșiri care nu țin de fond: 2000 lei cash ședința foto (26 nov.), 660 lei figurine (2 dec.), 684,49 lei returnări cadouri (25 nov.).
- 2026-12-02: cei 3000 lei de la perdele = transfer cont → cash (la educatoare); din cash: 2300 lei perdele și draperii, 20 lei prize USB pentru perdelele de lumini; restul de 680 lei rămâne cash la educatoare. Solduri: cont −165,03, cash 2303,67.
- 2026-12-02 (corecție): cei 3000 lei din 27 nov. sunt transfer cont → cash (dați doamnei Raluca); din ei 2300 lei perdele și draperii + 20 lei prize USB, restul cash la educatoare.
- 2026-12-02 (seara): reconciliere extras ING 2 dec.: perdele +2 (Niculae, Cărbunescu → 22/22), Moș Crăciun Niculae (21/22, lipsește Sabbagh 23 lei); 5 lei în plus de la Cărbunescu → fond („rest sumă extra”); 1300 lei cash de la doamna Raluca depuși în cont (transfer cash → cont, pentru o cumpărătură). Solduri: cont 1409,97, cash 1003,67. Următorul extras: de pe 2 dec. inclusiv.
- 2026-12-02 (noaptea): arhivate strângerile „ChatGPT · noiembrie 2026” (neplătit doar Toader, 5 lei) și „Cadou de Crăciun · jocuri” (renunțat la cadoul comun). „Moș Crăciun · Serbarea” rămâne activă: Sabbagh Farouk mai are de plătit 23 lei.
- 2026-12-03: adăugată hrana pe noiembrie (hrana-2026-11, 27 lei/zi) după lista grădiniței: zilele = suma/27 pentru fiecare copil. La Sabbagh lista are 837 lei „oct + nov” (297 oct. + 540 nov.), deși oct. e bifat plătit în portal (22 nov.) — Adelina a confirmat: octombrie trecut înapoi ca neplătit (Sabbagh are de dat 837 lei hrană oct.+nov.).
- 2026-12-04: importate prezențele pe noiembrie din Excel-urile educatoarelor: Dans (dans-2026-11, 8 ședințe, total 1010 lei), Engleză (engleza-2026-11, 8 ședințe, 1000 lei), Dezvoltare personală (dezvoltare-2026-11, 3 ședințe, 450 lei), 10 lei/ședință. Totalurile din portal = totalurile din Excel. Fișierele redenumite „<OPȚIONAL> - noiembrie 2026.xlsx” sunt în fișierele proiectului (optionale/).
- 2026-12-05: reconciliere extras ING 2–5 dec.: opționale noiembrie plătite de Sabbagh (190), Voicu (150), Ilieș (100), Șerban (120), Stroe (130) — bifate în portal. Tranzacțiile din 2 dec. deja trecute nu s-au dublat. Lămurit: 55,40 lei perdele de lumini și 1.467,16 lei boxă (cheltuieli din cont, 2 dec.); microfoane 210 lei plătite de Adelina din banii ei (sursa adelina) — de returnat din cont. Următorul extras: de pe 5 dec. inclusiv.
- 2026-12-05: Bugetul grupei reorganizat: sus „Fondul grupei · total” (= fondul din cont + cash la educatoare; banii pentru comenzi și opționale nu intră), dedesubt „din care în cont” și „din care cash la educatoare” („cash la Adelina” apare doar dacă nu e 0). Contul pe minus (−112,59, boxa plătită din cont din banii festivalului ținuți cash) are acum explicația „plătit din cont în avans… se echilibrează când se depune cash-ul”. Textele noi se pot schimba din ✏️ Texte (chei buget.total, buget.total.nota, buget.din.*, buget.cont.minus).
- 2026-12-09: reconciliere extras ING 5–9 dec.: opționale noiembrie bifate plătite pentru Paraschiva, Prună, Banea, Dumitru, Ilie, Constantin, Niță, Pîrvu (plătit de Adelina). Pungi de cadou 140 lei (Jumbo) = cheltuială din cont; Ilieș 20 „revista” și Stroe 20 „Rafa Girafa” = plăți greșite către Adelina, nu țin de fond. Cont fond: −252,59. Următorul extras: de pe 9 dec. inclusiv.
- 2026-12-09: termen de plată la opționale (nu la cele „direct”, ca hrana): coloana `optional_luni.termen_plata`, pusă automat de triggerul `luna_termen` la 7 zile după adăugarea lunii; se poate schimba din „Editează luna” (cel mult 7 zile de la adăugare). Apare pe Acasă, pe cardul opționalului la De plată și sub titlul lunii. Reminder: în `push_proceseaza()`, o dată pe zi de la 9:00 (push_stare „termen”), notificare „Mâine e termenul de plată” doar copiilor cu sumă neplătită și nebifată „Am plătit” (categoria `plata`). Lunile existente (noiembrie) nu au termen.
- 2026-12-09: plățile „de confirmat” din clopoțelul de admin nu mai includ plățile cu produse arhivate (ex. Cadou de Crăciun · jocuri, 7 bifate „am plătit”, banii returnați).
- 2026-12-15: reconciliere extras ING 9–15 dec.: opționale noiembrie plătite Toader (120), Balaban (100). Cadou doamne 100 lei/copil (13–14 dec.): 16 familii, 1.600 lei — fără strângere în portal (ca la cadoul domnișoarei Raluca); lipsesc Cărbunescu, Niculae, Paraschiva, Pîrvu, Sabbagh, Voicu. 40 lei „reviste stroe si ilies” scoși de Adelina (nu țin de fond). Următorul extras: de pe 15 dec. inclusiv.
- 2026-12-15: termen de plată la opționalele pe noiembrie (dans, engleză, dezvoltare): azi, 15 dec., la cererea Adelinei. Din decembrie se aplică regula automată (7 zile de la adăugarea lunii + notificare cu o zi înainte).
- 2026-12-15: opționale noiembrie achitate integral furnizorilor azi: dans 1010, engleză 1000, dezvoltare 450 (2460 lei); 570 lei încă neprimiți de la 6 familii, acoperiți temporar din cont.
- 2026-12-15: bonuri la cheltuieli: coloana `financiar.bon` (link). În Bugetul grupei, numele cheltuielii devine link 🧾 care deschide bonul într-o filă nouă. Pozele cu bonuri trimise de Adelina se pun în repo la `img/bonuri/<data>-<nume>.jpg` (micșorate, ~1600 px) și linkul `/img/bonuri/...` se scrie în rândul din `financiar`. Se poate pune și manual din „Editează mișcarea” → „Bon”.
- 2026-12-15: puse 5 bonuri (Jumbo 16 sept., Pepco 17 și 18 sept., Jumbo 16 oct., pungi 8 dec.). Deschise: Jumbo 16 sept. bon 234,67 vs buget 284,67; pungi bon 139,72 vs 140; bonuri Jumbo 23 nov. (201,20) și 8 dec. (196,67) încă netrecute în buget (fișierele sunt în img/bonuri/).
- 2026-12-15: lămurit bonul Jumbo 16 sept.: e același bon, totalul e 284,67 (produsele însumate dau 284,67; rest 15,33 din 300) — bugetul era corect. Pungi corectate la 139,72. Trecute din cash la educatoare, cu bon: Jumbo 23 nov. 201,20 și Jumbo 8 dec. 196,67 (decorațiuni de Crăciun). Solduri: cont −252,31, cash 505,80, total 253,49.
- 2026-12-15: facturi atașate (adresa Adelinei acoperită cu negru): cerneală ITGalaxy 183,96 și boxa JBL eMAG (factura 1.469,15 vs buget 1.467,16). Factura microfoanelor (209,90, eMAG Marketplace) e în img/bonuri/2026-12-07-microfoane-emag.jpg, de legat când se trec microfoanele în buget.
- 2026-12-15: perdele de lumini: factura Trendyol 99,88 e fără reduceri; plătit 55,40 (buget corect), factura legată cu notă. Șorțuri Sinsay: dovada plății 479,76 din 22 oct. (card și referințe ascunse) legată de transferul de 480 lei către doamna Raluca din 24 oct.
- 2026-12-15: microfoane 209,90 lei (eMAG, 7 dec.) trecute ca cheltuială din cash-ul doamnei Raluca, cu bonul. Cash: 195,90 lei. Rămâne: transfer 200 lei cash → cont (rest festival pentru boxă).
- 2026-12-15 (seara): reconciliere extras 15 dec.: opționale noiembrie plătite de toți (ultimii: Lăcătușu, Ciufu, Pavel, Mircea, Martiș, Niculae); Moș Crăciun 22/22 (Sabbagh), 6 lei rest în fond. Cadou doamne 19/22 (lipsesc Cărbunescu, Sabbagh, Voicu). Paraschiva 105 = cadou 100 + 5 lei în fond.
- 2026-12-15 (seara): rândul automat „Rest Moș Crăciun … (după plata abonamentului)” (6 lei) redenumit în „Rest strângere Moș Crăciun: 22 copii × 23 lei = 506 lei, Moșul costă 500 lei”.
- 2026-12-18: prelungitoare 166,70 lei (Kaufland 16 dec) trecute ca cheltuială din cash-ul doamnei Raluca, bon img/bonuri/2026-12-16-kaufland-prelungitoare.jpg. Cash rămas în portal: 29,20 (+ 209,90 microfoane datorate Adelinei).
- 2026-12-21: extras 16–21 dec: cadou doamne 22/22 (2.200 virați Adelinei pt. cadou), 260,41 virați Adelinei pt. Moș (contul golit). Adelina are de recuperat 239,59 (Moș) + 209,90 (microfoane) = 449,49; doamna Raluca zice că are ~100 cash (portal: 239,10). Diferență cont portal vs bancă 1,72 lei, de lămurit.
- 2026-12-21: buget arată cât datorează grupa Adelinei (sursa „adelina”, tile „din care datorăm Adelinei”): Moș 239,59 + microfoane 209,90 = 449,49. Corecție +1,72 în cont. Cont 0, cash doamna 239,10 în portal (ea zice ~100, de lămurit).
- 2026-12-21 (corecție): fără căsuță separată pentru Adelina; datoria de 449,49 apare ca minus în cont (microfoane pe sursa cont). Cash doamna 239,10 până vin bonurile.
- 2026-12-21: strângere nouă „Fond grupă · decembrie”, 50 lei/copil (colecta fond-decembrie).
- 2026-12-22: evaluare UX/UI (doc „Fluturașii: evaluare UX/UI și propuneri”, cu tabel „Facem?”). Publicate propunerile rapide: Acasă începe cu „Ce ai tu de făcut”/„Unde e nevoie de ajutor”, evenimentele doar dacă există, calendarul la final; buget fără roșu, la minus „Plătit în avans; se acoperă din strângerea în curs” (cheie texte buget.avans); sume cu 2 zecimale; butonul „Am făcut” neutru (verde doar „Făcut”); pe telefon meniul jos (fixed bottom, --navh 0); iconiță bancnotă la De plată; fără „Preiau” la itemii în pauză; fila activă lipită de conținut pe desktop (.tabwrap). Restul propunerilor așteaptă alegerea Adelinei.
- 2026-12-26: publicate propunerile UX 8–14: antet compact pe telefon, bară admin strânsă, „Vezi ca părinte”, clopoțel cu 2 bule (de confirmat + noutăți), buget grupat pe luni cu filtru și notă internă (financiar.nota), termen de plată la strângeri (colecte.termen, reminder cu o zi înainte în push_proceseaza), Zile de naștere cu listă „Urmează” + calendar strâns, fără emoji în titluri, „Am făcut” ascuns la lunile viitoare.
- 2026-12-26: redesign publicat (ales de Adelina din machete): meniu cu 5 file (Acasă, De adus, Calendar, Plăți, Buget); Calendar unic cu filtre Toate/Evenimente/Zile libere/Zile de naștere (#zile duce la filtrul de zile, #calendar la tot); Acasă B (câte lucruri ai de făcut, Următoarele 7 zile, Poți ajuta?; 2 coloane pe desktop); buget nou (card mare închis, lună intrat·ieșit, titlu scurt din descriere până la paranteză, bon ca iconiță). Machete: https://claude.ai/artifact/6wbM4EosAgFZgsfboU3WZB, analiză: https://claude.ai/artifact/SnhvHiCJ9U4rRdKMjRwHtK
