## Bottle

Öll síðann notar bottle frameworkið. Allar síður sem þú sérð eru tpl skrár sem eru sóttar með bottle. (fyrir utan js leikinn) Bottle.py er í main file-structureinu á github og þú getur fundið alla bottle notkunina í skjalinu [app.py](https://github.com/BenediktSexyMan/Vef1Lokaverk/blob/master/app.py)

## Json

er notað til að sækja leaderboards og update-a þau hraðar

## Gagnasafnanotkun

Síðann okkar er byggð í kringum mikla gagnasafnsnotkun.
Öll notendanöfn eru geymd í gagnasafni og password eru encryptuð og geymd þar líka.
Þegar þú ýtir á submit takkann sendir þú allar upplýsingar frá leiknum inní gagnasafn og svo sækir leaderboards síðann og user síðann allar upplýsingar til að geta sýnt skemmtilegar tölur um allt sem þú hefur gert.
[Hér](https://github.com/BenediktSexyMan/Vef1Lokaverk/blob/master/gogn.sql) er main sql skjalið.

## Templates

Allt HTML sem þú finnur á síðunni er frá Template skjölum.
[Hér]([https://github.com/BenediktSexyMan/Vef1Lokaverk/blob/master/views/leaderbox.tpl) er dæmi um tpl skjalið sem sýnir öll submittuð scores. Öll tpl skjöl má finna inn í directoryinu "views"

## CSS

við búum til allt CSSið með SCSS og compilum það í CSS með prepros. CSS er á öllum templates.
[Hér](https://github.com/BenediktSexyMan/Vef1Lokaverk/blob/master/static/style.css) er CSS skjalið frá main síðunni okkar. Það er ekki formattað mjög lesanlega þar sem þetta var gert í SCSS. lesanlega útgáfan má finna [Hér](https://github.com/BenediktSexyMan/Vef1Lokaverk/blob/master/static/style.scss) með því að opna SCSS útgáfuna.
Öll css og scss skjöl má finna í directoryinu "static"

## Heroku

Síðann okkar er hostuð með Heroku.
Linkurinn á síðunna okkar er: [https://lokaverkefni.herokuapp.com](https://lokaverkefni.herokuapp.com/)
Linkurinn á Heroku verkefnis-síðunna er: [https://dashboard.heroku.com/apps/lokaverkefni](https://dashboard.heroku.com/apps/lokaverkefni)

## Cookies

Síðan er með login kerfi og við notum cookies til að muna hvort þú sért logged in eða ekki.

## Routing

Mikið af routing allstaðar, notum líka iframes til að loada nokkrum síðum í einu

## Dynamic Routing

Það er hægt að skrifa /u/username til að fá upp userpage hjá hvaða user sem er. Ef userið er ekki til færðu 404 page í staðinn.

## Post requests

notum forms og javascript leik til að byðja um user input

## Get requests

Mjög, mjög mikið

## XSS protection

Allt user text input er með protection, það leyfir ekki að nota til dæmis > og <