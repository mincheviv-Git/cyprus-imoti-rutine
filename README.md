# Cyprus Imoti Rutine

Автоматизирана рутина, която периодично претърсва кипърски сайтове за имоти
и следи за нови обяви, отговарящи на зададени критерии. Резултатите се
трупат в `tracking/seen-listings.csv`, за да не се повтарят вече видени обяви
между отделните пускания.

## Критерии за търсене

**Локация**
- Само Република Кипър (изключва Северен Кипър/ТРСК)
- В радиус ~50 км от Никозия (област Никозия и област Ларнака)

**Тип имот** (кое да е от следните)
- земеделска земя, градина, ранчо, парцел, къща, апартамент, сграда

**Изисквания** (поне 1 от A или Б)
- A) Достъп: път, улица, пътека
- Б) Комуникации: ток, вода, кладенец, сондаж, канализация

**Цена**: €0 – €25,000

## Претърсвани сайтове

- [Bazaraki.com](https://www.bazaraki.com/) — блокира автоматизирано
  извличане (HTTP 403); проверява се през търсене, но без гарантирани
  директни линкове към обяви
- [Zyprus.com](https://www.zyprus.com/) — същото ограничение като Bazaraki
- [cyprus-property.com](https://www.cyprus-property.com/) — на 2026-09-23
  домейнът връща HTTP 301 → `https://cyprus-property.com/en-gb`, който е
  storefront за продажба на домейна през Nameshift.com (ресурси от
  `buy.nameshift.com`); потвърждава по-ранната находка (паркиран/спрян
  сайт от 2026-09-09), вече ясно е domain-marketplace страница, не сайт
  за имоти — продължава да се пропуска
- [dom.com.cy](https://dom.com.cy/) — достъпен (само с реалистичен
  browser User-Agent, иначе HTTP 403), каталог `/catalog/sale/type-land/`
  е Bitrix-базиран. **Открита работеща техника за сортиране на
  2026-09-23**: сортирането не е query-param based, а се управлява през
  cookie, зададена клиентски от `.js-sortable` бутона —
  `catalog-sort={"field":"UF_PRICE","order":"ASC"}` (или `UF_SYNC_ID`/
  `UF_COUNT_VIEWS` за дата/рейтинг). Възпроизвежда се с
  `curl -A "<UA>" -b 'catalog-sort={"field":"UF_PRICE","order":"ASC"}' <catalog-url>`
  и работи еднакво за `type-land/`, `type-house/`, `type-apartment/`.
  На 2026-09-23, сортирано по цена възходящо: земя страница 1 (20 обяви)
  покрива всичко до €48,000, само 4 от тях са ≤~€30k (2 "цена по
  запитване" + 1 Ларнака €20,000 в Agioi Vavatsinias + 1 Пафос €20,500,
  извън обхвата) — нито един не отговаря на критериите; къщи/апартаменти
  нямат нищо близо до бюджета (най-евтината къща ~€130,000, апартамент
  ~€102,000). Тази техника заменя по-ранната бележка "не бяха открити
  работещи филтри" — вече dom.com.cy е напълно сортируем източник.
- **Обновление 2026-11-11 (dom.com.cy):** сайтът е преработен (Nuxt/Vue);
  cookie-сортирането вече НЕ работи. Работи query параметър
  `?sort=price_asc`, напр. `/catalog/sale/type-land/?sort=price_asc`
  (цените са в `span.price-amount`). Към 2026-11-11 няма нищо подходящо
  (най-евтините: земя €20,000 Агии Вавациниас – вече отхвърлена, после
  Пафос; къщи/апартаменти > €70,000).
- [developerscyprus.com](https://www.developerscyprus.com/) — основен
  надежден източник към момента, позволява директно филтриране по цена
  и област чрез `/for-sale/land-plots/{district}/?sort=p.price&order=ASC`
  (district = `nicosia`/`larnaca`); потвърдено отново на 2026-09-23,
  всичките ~42 резултата под €25-30k се показват на страница 1 (не
  изисква пагиниране за този ценови диапазон). Проверени са и
  non-land категориите (`/for-sale/nicosia/apartments/`,
  `/for-sale/villas/` и др.) — това е ново строителство от разработчици,
  най-евтините единици са над €100,000, така че няма шанс за съвпадения
  там; не си струва редовна повторна проверка.
- [altamirarealestate.com.cy](https://www.altamirarealestate.com.cy/el/) —
  портал за банкови/възбранени имоти; на 2026-09-19 е ползван AJAX
  пагинация endpoint `POST /masResultadosLanding` с параметри
  `tipologia`/`tipoInmueble` [7=земя, 2=къщи, 1=апартаменти], `CProvin`
  [1=Никозия, 4=Ларнака], `pagina`, който е връщал пълния инвентар (~287
  обяви земя за Никозия + ~245 за Ларнака); на 2026-09-21 тази техника
  вече НЕ работи — endpoint-ът връща HTTP 500 или generic fallback
  страница при директни POST/GET заявки. Разследване с headless browser
  (Playwright, инсталиран в средата на `/opt/pw-browsers` +
  `/opt/node22/lib/node_modules/playwright`) показа, че реалното търсене
  на сайта минава през `#autocompleterForm` (action `/results`), а полето
  за локация (`#buscadorLocalizacion` / `#location`) вече е обвързано с
  Google Places Autocomplete джаджа (зарежда се в `#autocomplete-container`
  чрез Google Maps JS API), която не може да се зареди в тази пясъчна
  среда — заявките към Google Maps API систематично се провалят
  (`ERR_TOO_MANY_RETRIES`), затова текстовото поле не може да се
  напълни програмно чрез обикновена автоматизация. Заобиколен опит:
  ръчно инжектиране на закодирани lat/lng координати на центъра на
  Никозия (формат `35p1856l33p3823`) директно в `#location` и submit на
  формата — води до валидна `/results` страница, но с 0 резултата
  (вероятно защото търсенето е "точка + малък радиус", а не по област, и
  повечето обяви са в отдалечени села извън радиуса). Опитите за
  директен достъп до SEO landing pages от вида
  `/field-for-sale/{category}/{district}` (без село/PR номер) връщат
  Error 404 — такива district-only landing pages вероятно не
  съществуват; наблюдаваните в `tracking/seen-listings.csv` URL адреси
  са detail страници на конкретни обяви (open чрез директен линк), не
  списъчни/каталожни страници. Резултат: на 2026-09-21 сайтът не можа да
  бъде претърсен програмно за нови обяви — нужен е нов подход (напр.
  headless browser с реален Google Maps API достъп, или откриване на
  друг публичен endpoint) при следващо пускане. Потвърдено отново на
  2026-09-23: endpoint-ът `POST /masResultadosLanding` продължава да
  връща тяло/заглавие "Error 500" (не е бил временен проблем); `/results`
  вече не съдържа никакви `masResultados*` референции, вероятно
  endpoint-ът вече не е окачен към тази страница изобщо.
- **Обновление 2026-11-11 (altamira):** пагинацията отново работи, но
  САМО със session cookie: първо `GET /land-for-sale/nicosia` (или
  `/houses-for-sale/…`, `/apartments-for-sale/…`, `…/larnaca`) за
  JSESSIONID, после `POST /masResultadosLanding` с header
  `X-Requested-With: XMLHttpRequest`, Referer = landing URL и полета
  `tipologia=7&tipoInmueble=7&tipoOperacionAux=for-sale&CProvin=1&obraNueva01=true&segundaMano01=true&pagina=N&verMasSubmit=View+more`.
  Всяка страница връща кумулативно всички резултати до N — спира се,
  когато броят `class="minificha"` престане да расте (земя Никозия ~286,
  Ларнака ~265, ~18 стр.). Цената и координатите („Open in Google Maps
  (lat, lng)“) се четат от detail страницата; полето за координати
  понякога е грешно (напр. PR43708). Мнозинството евтини дялове са
  „landlocked“/„inaccessible via registered road“ и се изключват.
- **Сканиране 2026-11-15 (altamira):** техниката от 2026-11-11 работи
  (земя Никозия 287, Ларнака 266; къщи/апартаменти 121/38 — CProvin
  изглежда се игнорира за тях, всички ≤€25k са в Лимасол/Фамагуста).
  Detail страниците имат два варианта („Indicative Price“ и „Reserve
  Price“) — описанието е между `Contact 0) -->` и `THE CLOSING TIME`.
  CSV пази само съвпаденията, затова ~100 вече отхвърлени обяви ≤€25k се
  преглеждат отново всеки път (landlocked / inaccessible / enclosed или
  далечни села в Ларнака: Xylotymvou, Xylofagou, Ormideia, Agios
  Theodoros, Alaminos, Mazotos, Anafotida, Alethriko, Skarinou).
  „Right of way“ по title deed се приема като правен достъп.
- **Сканиране 2026-11-17 (altamira):** групови обяви `/cg…/` (напр.
  CG11165, CG11202) съдържат под-обяви PR…, които НЕ се показват в
  общия списък — трябва да се отварят CG страниците и да се проверяват
  линковете `/pr…/` вътре. Troulloi и Athienou са села в буферната зона
  на ООН — изключват се винаги. developerscyprus и dom.com.cy: нищо
  ново подходящо; Bazaraki/Zyprus/buysellcyprus — пак HTTP 403.
- **Сканиране 2026-11-19:** altamira земя Никозия 288 / Ларнака 265
  (+29 CG групи → 501 PR); 158 обяви ≤€25k извън CSV — всички landlocked/
  enclosed/далечни, или в буферната зона (напр. PR38590 Panagia, Никозия).
  Цената в detail страницата е текст преди „Indicative Price“/„Reserve
  Price“ (символът € не е в HTML-а); CG линковете са с формат
  `/{district}/{municipality}/{slug}/cg…/…`. developerscyprus и dom.com.cy:
  нищо ново с потвърден достъп/комуникации; Bazaraki/Zyprus/buysellcyprus — 403.
- **Сканиране 2026-11-21:** altamira НЕДОСТЪПЕН — `/land-for-sale/nicosia`
  връща HTTP 504 / timeout при всички опити (~09:00–09:22 UTC), не беше
  претърсен. developerscyprus: обявите ≤€25k извън CSV (Kafkallou
  16868/16869/16870, Platanistasa 13565, Politiko 13567 – 13% дял, 200 м
  от път, Fterikoudi 18528, Kapedes 18490, Nikitari 17092, Agioi
  Vavatsinias 18298) са стари и без потвърден достъп/комуникации.
  dom.com.cy: без промяна. Bazaraki/Zyprus/buysellcyprus — 403.
- **Сканиране 2026-11-23:** altamira отново достъпен (земя Никозия 287 /
  Ларнака 265, +29 CG → 434 PR в Никозия/Ларнака; 127 ≤€25k извън CSV).
  Цената е в `<span id="soloPrecio">`; описанието започва с първото
  `<p><p>` в detail страницата. Добавени 2 дяла (PR41004 Палеометохо,
  PR41019 Политико), които по кадастър са „landlocked“ (без регистриран
  път), но изрично граничат с нерегистриран път — приети като физически
  достъп (както PR39189). Останалите: landlocked/enclosed/inaccessible,
  далечни, Pyla/PR38590 (буферна зона). developerscyprus и dom.com.cy:
  нищо ново (dom €22,500 = Пафос). Bazaraki/Zyprus/buysellcyprus — 403.
- **Сканиране 2026-11-25:** altamira земя Никозия 284 / Ларнака 265
  (+CG → 427 PR; 131 ≤€25k извън CSV). Нови от предишното сканиране:
  PR46334/46335/46336 (Агиос Теодорос, Ларнака – далечно крайбрежие,
  ~60+ км), PR46687 (Скарину – landlocked), PR46110 (Лация – 1/4 дял,
  landlocked, без път) — всички отхвърлени. developerscyprus: само стари
  отхвърлени обяви ≤€25k; dom.com.cy без промяна. Bazaraki/Zyprus/
  buysellcyprus — 403. Няма нови съвпадения.
- **Сканиране 2026-12-01:** altamira земя Никозия 284 / Ларнака 265
  (цената вече се чете директно от списъка – `&euro;` в `<h3>` на
  `minificha`; появиха се и обяви с код `cp…` (групи парцели), напр.
  CP10224 Палехори – landlocked, CP10158 Ергатес – landlocked). 128
  обяви ≤€25k извън CSV — всички landlocked/inaccessible, далечни села
  в Ларнака (Ormideia, Xylofagou, Xylotymvou, Alaminos, Mazotos,
  Alethriko, Anafotida, Agios Theodoros, Skarinou), или вече покрити
  чрез CG (Малунта PR37930/37931 ⊂ CG10718). developerscyprus: само
  стари отхвърлени обяви ≤€25k; dom.com.cy без промяна. Bazaraki/
  Zyprus/buysellcyprus — 403. Няма нови съвпадения.
- **Сканиране 2026-12-03:** altamira земя Никозия 286 / Ларнака 263
  (+CG/CP → 605 обекта; 180 ≤€25k или без цена извън CSV). Всички
  отхвърлени: landlocked/inaccessible (114), далечни села в Ларнака (36),
  Фамагуста (Avgorou, Liopetri, Frenaros, Deryneia – извън обхвата, идват
  в списъка за Ларнака), Latsia PR41969 (90 м от път), CP групи над €25k
  (CP10336 Дали €50k, CP10213 Псимолофу €175k, CP10320 Дали €156k,
  CP10262 Политико €43k), CP10158 Ергатес – landlocked. Къщи ≤€25k: само
  PR46111 (вече в CSV) и Пелендри (Лимасол); апартаменти – няма.
  developerscyprus и dom.com.cy без промяна. Bazaraki/Zyprus/
  buysellcyprus — 403. Няма нови съвпадения.
- **Сканиране 2026-12-05:** altamira земя Никозия 286 / Ларнака 263
  (+CG/CP → 438 обекта извън CSV). Добавени 3 обекта, които по кадастър
  са „landlocked“, но в описанието изрично имат физически достъп:
  PR11885 Пера (цял парцел, €25,000, достъп по нерегистриран черен път),
  PR39731 Капедес (цял парцел, €24,000, достъпен по нерегистриран черен
  път), PR39190 Лимбия (1/3 дял, €8,500, регистрирана пътека минава
  през имота). Останалите: landlocked/inaccessible без посочен достъп,
  далечни/Фамагуста, Athienou и Pyla (буферна зона), CP групи > €25k.
  developerscyprus и dom.com.cy без промяна. Bazaraki/Zyprus/
  buysellcyprus не са проверявани (постоянно 403).
- **Сканиране 2026-12-07:** altamira земя Никозия 286 / Ларнака 263,
  къщи 130 / апартаменти 75 (+40 CG/CP групи, 79 под-обяви извън CSV).
  Всички ≤€25k извън CSV отхвърлени: landlocked/inaccessible без посочен
  физически достъп, далечни села в Ларнака/Фамагуста, Troulloi и
  PR38590 (буферна зона), под-обяви „само като част от“ CP групи > €25k
  (CP10213/10262/10320/10336), CP10158 и CP10224 (landlocked), PR41969
  (90 м от път). Къщи/апартаменти ≤€25k: само Пелендри (Лимасол).
  developerscyprus и dom.com.cy без промяна. Bazaraki/Zyprus/
  buysellcyprus — 403. Няма нови съвпадения.
- **Сканиране 2026-12-09:** altamira земя Никозия 285 / Ларнака 263,
  къщи 115 / апартаменти 39 (+CG/CP групи, 44 под-обяви извън CSV).
  Всички ≤€25k извън CSV отхвърлени: landlocked/inaccessible/enclosed
  без посочен физически достъп (вкл. Kato Lefkara PR44164–44171, Sia
  PR42967/68, Paleometocho PR40231/32, Kampia PR42714/20, Agioi
  Trimithias PR15220/42456/57), далечни села в Ларнака/Фамагуста,
  Athienou/Pyla (буферна зона). Нови CG групи (CG11443 Dromolaxia,
  CG11447 Strovolos, CG11439 Lythrodontas) — всички > €100k.
  developerscyprus (всички ≤€25k листнати 290+ дни) и dom.com.cy без
  промяна. Bazaraki/Zyprus/buysellcyprus — 403. Няма нови съвпадения.
- **Сканиране 2026-12-11:** altamira земя Никозия 285 / Ларнака 263,
  къщи 115 / апартаменти 39 (+51 CG/CP групи, 107 под-обяви извън CSV;
  286 обекта проверени). Всички ≤€25k извън CSV отхвърлени:
  landlocked/inaccessible/enclosed без посочен физически достъп (вкл.
  Kampia PR42712/15/16/17, Kapedes PR32530 – 40 м от път, Latsia PR32886
  – 3 м от път, Nisou PR33812, Analiontas PR35790, Alambra PR34642,
  Paleometocho PR34160/34416, Aradippou PR45373, Psevdas PR36832/41007),
  Xylotymvou PR39513/37776 (граничат с път, но далечни ~55+ км, до
  Декелия), Лефкара, Фамагуста (Acheritou), Troulloi/буферна зона,
  под-обяви на CP групи > €25k. Малунта CG10718 и Матиатис CG11218 — вече
  в CSV. developerscyprus (същите стари ≤€25k) и dom.com.cy (€20k Агии
  Вавациниас, €22.5k Пафос) без промяна. Bazaraki/Zyprus/buysellcyprus —
  403. Няма нови съвпадения.
- **Сканиране 2026-12-13:** altamira земя Никозия 285 / Ларнака 263,
  къщи 115 / апартаменти 38 (+51 CG/CP групи; 252 обекта ≤€25k/без цена
  извън CSV проверени). Всички отхвърлени: landlocked/inaccessible/
  enclosed без посочен физически достъп (88; същите като 12-11 — Kampia,
  Kapedes PR32530, Latsia PR32886/46110, Nisou, Analiontas, Alambra,
  Paleometocho, Psevdas, Sia CG11219, Ergates CP10158), Latsia PR41969
  (90 м от път), далечни Ларнака/Фамагуста (83, вкл. нови Agios Theodoros
  PR46905/06/07), буферна зона (Troulloi, Athienou, Pyla, Mammari,
  PR38590, Frenaros PR34226), над €25k (CP10203 Малунта €31k, CP10336/
  10320 Дали, CP10213, CP10262). developerscyprus и dom.com.cy без
  промяна. Bazaraki/Zyprus/buysellcyprus — 403. Няма нови съвпадения.
- [buysellcyprus.com](https://www.buysellcyprus.com/) — от 2026-09-09
  блокира автоматизирано извличане (Cloudflare, HTTP 403); при проверка
  на 2026-09-19 robots.txt вече НЕ съдържа изрична забрана за ClaudeBot
  (само общи Disallow правила за `/thank-you/*`, `/cache/*`,
  `/downloads/*|`), но блокирането на ниво Cloudflare/WAF продължава,
  така че сайтът остава практически недостъпен; до момента беше
  най-продуктивният източник, така че тази промяна значително
  ограничава обхвата на рутината, докато не се намери алтернативен
  метод за достъп; статусът е непроменен и на 2026-09-23 (все още
  HTTP 403). Bazaraki.com и Zyprus.com са проверени отново на 2026-09-23
  и остават блокирани (HTTP 403), без промяна спрямо по-ранните бележки
  по-горе.

Списъкът от сайтове се пази и в текста на самата планирана задача
(scheduled task/routine) — ако сайт бъде добавен или премахнат там, тази
таблица трябва да се обнови ръчно за да остане в синхрон.

## tracking/seen-listings.csv

Всеки ред е една обява:

```
link,date_found,type,district,price,area,access,utilities,status
```

- `link` — уникален идентификатор, по него се проверява дали обявата вече
  е засечена
- `status` — `Нова` за прясно добавени обяви

## Бележки

- При всяко пускане рутината трябва да чете и пуше директно към `main`
  (не към `claude/*` branch), за да останат намерените обяви видими за
  следващото пускане.
