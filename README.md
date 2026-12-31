# VitalDiary

<p align="center"><img src="qr/vitaldiary-qr.png" width="220" alt="QR-Code zu dieser Seite"></p>
<p align="center">Zum Weitergeben: QR-Code mit der Kamera des Smartphones scannen, dann öffnet sich diese Seite.</p>

Hier liegen Testversionen der Android-App „VitalDiary – Ernährung & Gesundheit“ (bis Dezember 2026
„Ernährungstagebuch“, danach kurz „Vitalbuch“) zum Herunterladen.

## App ansehen

- [Klickbare Demo im Browser](https://bmueller77.github.io/VitalDiary/demo/), aus Bildschirmfotos mit erfundenen Daten
- Präsentation: [PDF ansehen](https://bmueller77.github.io/VitalDiary/praesentation/VitalDiary.pdf), [PowerPoint herunterladen](https://bmueller77.github.io/VitalDiary/praesentation/VitalDiary.pptx)

## Aktuelle Version

| Version | Build | Datei | SHA-256 |
|---|---|---|---|
| 1.190.422.186 | 349 | [VitalDiary-1.190.422.186.apk](https://github.com/bmueller77/VitalDiary/raw/main/apk/VitalDiary-1.190.422.186.apk) | `bd0540e7552e18c38cacf0257ebf6fa56e1558154d25746775e41c679062aa38` |

Stand: 31.12.2026

**Gibt es ein Update?** In der App steht unter Mehr › Updates die installierte Build-Nummer. Ist die
Build-Nummer hier oben höher, auf den Dateinamen tippen: Die neue Version wird heruntergeladen. Mit eingeschalteter
Update-Prüfung meldet die App neue Versionen selbst.

### Was ist neu

- Verlauf der Trinkmenge: Grenzen ohne hellen Streifen, hinter den Balken (1.185.407.183, Issue #518)
- Wiegen-Dialog: alle Nährwerte zum Auf- und Zuklappen (1.185.408.183, #515)
- Wiegen-Dialog: Gewicht und Buttons stehen fest, Meldungen verschieben nichts (1.185.409.183, #519)
- Messfenster: Buttons stehen fest, Wirkung ohne Scrollen sichtbar (1.185.410.183, #520)
- Fenster für Blutdruck, Körperwaagen und Gerätesuche: Buttons stehen fest (1.185.411.183, #521)
- Medikamente: Button zeigt die geplante Menge statt „Menge eintragen“ (1.185.412.183, Verbesserung, #522)
- Medikamentenplan: Bereiche wie 5–8 als Orientierung (1.186.412.183, neue Funktion, #523)
- Tagebuch, PIN, Funktionen und Feedback: Buttons bleiben stehen (1.186.413.183, Verbesserung, #524)
- Stuhlgang und Urinfarbe: fünf Stufen mit eigenem Schieberegler (1.187.413.183, neue Funktion, #525)
- Durchsichtigkeit und Zoom im Scanner mit dem Schieberegler der App (1.187.414.183, Verbesserung, #525)
- Rückfragen vor dem Verwerfen und Löschen überall gleich (1.187.415.183, Verbesserung, #526)
- Testkanal: Testversionen vor der Freigabe anbieten (1.188.415.183, neue Funktion, #529)
- Einheitlich 2 von 3: Speichern, Listen, Mengen, Datum und Stufen überall gleich (1.188.416.183, #527)
- Demodaten über ein Jahr mit Essensfotos (1.188.417.183, Verbesserung, #530)
- Foto ohne Text macht den Tag unvollständig (1.188.417.184, Bugfix, #532)
- Vorschau der Tagebuchansichten: Zeilen überlappen bei großer Schrift nicht (1.188.417.185, Bugfix, #533)
- Portionen fertiger Gerichte berichtigt, Lasagne 250 g statt 75 g (1.188.417.186, Bugfix, #531)
- Updates in der App laden, prüfen und installieren (1.189.417.186, #535)
- Dasselbe „+“-Menü im Tagebuch und unter Gesundheit, mit Gewicht, Umfängen und Blutwerten (1.190.417.186, Funktion, #537, #534)
- Einheitlich 3 von 3: Schriftgrößen, Formatierung, Abstände und gemeinsame Kante in Karten (1.188.418.186, #528)
- Buttons bleiben beim Eintragen, bei Diagnosen und unter Mehr stehen (1.190.418.186, #536)
- Zweite Ebene unter „Messwert“ im „+“-Menü, jede Messung direkt wählbar (1.190.420.186, Verbesserung, #537)
- Beim Eintragen rutscht nichts mehr unter dem Finger weg (1.190.421.186, #538)
- Nach dem Speichern ist der Eintrag zu sehen, weitere Buttons stehen fest (1.190.422.186, #539)

## Installieren

Die APK auf dem Smartphone herunterladen und öffnen. Fragt das System nach, die Installation aus dieser Quelle erlauben.
Eine ältere Version wird dabei ersetzt, die eingetragenen Daten bleiben erhalten.

## Prüfen

Alle Versionen sind mit demselben Schlüssel signiert. SHA-256 des Zertifikats:
`e66aa839343780b27a6a3efc3e55ad083948ff8b23b15eeb99ae9c6730b33b94`

Alle Daten bleiben verschlüsselt auf dem Gerät. Internet nutzt die App nur, wenn unter Mehr › Updates die
Update-Prüfung eingeschaltet ist: Dann lädt sie einmal am Tag die Datei `latest.json` aus diesem Repository, mit
„Testversionen anbieten“ auch `latest-test.json`, und sendet keine Tagebuchdaten.

## Lebensmitteltabelle

Zum Prüfen durch die Ernährungsberatung: alle Lebensmittel der App mit Nährwerten, üblicher Einheit
(Auswahlliste) mit Gewicht und Portionen je Gruppe der Ernährungspyramide.
[Lebensmitteltabelle.xlsx herunterladen](lebensmittel/Lebensmitteltabelle.xlsx), Anleitung in
[lebensmittel/README.md](lebensmittel/README.md).

## Markenprodukte

[vitaldiary-markenprodukte.tsv.gz](https://github.com/bmueller77/VitalDiary/raw/main/lebensmittel/vitaldiary-markenprodukte.tsv.gz)
enthält rund 30.000 in Deutschland verkaufte Produkte mit Nährwerten je 100 g und der Gruppe der Ernährungspyramide.
In der App unter Mehr › Lebensmittel › Markenprodukte erst „Herunterladen“, dann „Importieren“ und diese Datei wählen.

Daten: [Open Food Facts](https://world.openfoodfacts.org), lizenziert unter der
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL), einzelne Inhalte unter der
[Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/). Dieser Auszug steht ebenfalls unter
der ODbL. Erzeugt mit `tools/openfoodfacts/kandidaten.py` und `auszug.py` aus dem täglichen Gesamtexport;
die Gruppen sind aus den Angaben von Open Food Facts abgeleitet und nicht amtlich geprüft.

## Frühere Versionen

Im Ordner `apk/` liegen die drei neuesten Versionen. Ältere APKs stehen in der Geschichte dieses Repositorys.

| Version | Build | SHA-256 |
|---|---|---|
| 1.185.406.183 | 348 | `7c3c994367e0fc575f8eb1ef19bbc44cdc2b2d63b99b4e6be3b4e9f424b434df` |
| 1.181.401.179 | 347 | `51907a4bffcb8361e699b4931416a604f6a170904ffe17513f9c6a4f59162f06` |
| 1.172.394.178 | 346 | `820d94b327e9e1e83c8eebdc23f1b99b19c2d60eb8ac4f542aff8faf8b597357` |
| 1.171.394.178 | 345 | `642e57693e34569afa0799c1f438255c8a2594595d278f3d4da931b8a06a643b` |
| 1.169.383.175 | 344 | `fdb52652501d4d051dff7006ef268c0a5bd1a1346674cfcdaecbe21f1ad010fb` |
| 1.167.383.170 | 343 | `fee389193da0083214a8fabf773d2fd5ac176acc465d76c80106a5a267318874` |
| 1.166.383.169 | 342 | `3de451534dc29bb9011f49bd085f1e987c5706dc9139c646b7cda10732465f73` |
| 1.164.383.169 | 341 | `1c24ac8abbc7f41092b44a99b3740214ad0c141c7cf25d3c344f70ea43d1fb97` |
| 1.163.381.169 | 340 | `4ce2c1d4a6235f5cbc166c72f1cd63c59a36314ded9026247dcd63f1c96fe65d` |
| 1.162.379.166 | 339 | `121e09229a91715456245c6bf45d2b4499aa9870a4a565836e2e8aa3a508f130` |
| 1.160.373.161 | 338 | `72dd1d4c98055d14e228ff767c7d2eefc02756dac6ca7475fc163322dceaf65a` |
| 1.160.372.157 | 337 | `fa1fad5a259c53f55da0d77b0fd8a62e5cae8d97185b9f525daa961ffa9efae6` |
| 1.155.343.152 | 336 | `76150d533b4f38833fbddd1c0c9fe35ace2ac8f0c2fd125a621a0d25362da3e8` |
| 1.153.336.149 | 335 | `c8aff8e767fc36f521c4bcbd9d9edf27baf25baaf5f33690781d01454eed06e8` |
| 1.142.325.148 | 334 | `0585b6c99a03e8f90d89632239c44cf7f6ab1f583d5ff1c7e27f41dbfe06d994` |
| 1.142.324.148 | 333 | `1bce7c426779ca388507aa2cb1293e7b91e252161c226c0838cdf9021975af25` |
| 1.140.319.146 | 332 | `4a4428302b633d21d3e41b8b15b6384cf80ead4cf35d4b06585f438c18493b06` |
| 1.140.315.143 | 331 | `5030e2e0ca857038e4bb02f65d0163d5df1fcde4504a98dde2d7d670c41f0e1f` |
| 1.140.313.143 | 330 | `85babea0b588ebb7bb023978cfe7ea3429249b206b9142d7d0559d835f85d79a` |
| 1.137.310.135 | 329 | `1ed28b61bb9d6aecc8680a3a1936b8cb7b4db7e91d74b6aa76488b5900a3606c` |
| 1.133.301.120 | 328 | `7e4643a35d4bfb4b9260b3b6078149c22c42f2167a6627219793507129799883` |
| 1.132.294.117 | 327 | `493d7f282d3dccb807ec87dd2e3b70afacc2bb72e4018c0bbcf32b869bec26d4` |
| 1.130.290.114 | 325 | `45f4bb6ac396f8742709017d7f828c1c29e925110cab9b3476412c9f4c087a29` |
| 1.130.290.110 | 324 | `a1be145f56da3ce4fa4db5cf2f2ff93f593f4b35c46c6479c7357b19aeef3dc7` |
| 1.130.286.103 | 323 | `97b827f00dffb8af7a52012c8d9ed2587f857dfeda4e4cce3fde149e434700cd` |
| 1.130.286.99 | 322 | `064ceac0b08ab34ba3597a6144b2575e1711d6cbffd7e1b5968854759c8a0a06` |
| 1.130.286.98 | 321 | `bbdc2bf16b73adec281e8fcec6537b69e580f29f59de05766633b6ed231df14e` |
| 1.130.286.97 | 320 | `a07d4f958982e86181b97e2bd5aa00914aa7fa0e13b7cd1a86023b47d5b3dc27` |
| 1.130.284.95 | 319 | `63fe8066f18dccaa282929aaebaaf83eb5bb43a4776d05a80c1f1d72725d302a` |
| 1.129.283.95 | 318 | `499209cf768e5badd0486a7864ca5487aa536b00edfcbf9d3149d7946973e462` |
| 1.128.277.94 | 317 | `6d67665ef9f013f71916568f21135748e90ed45471d37e6703d728e2b45b66f4` |
| 1.128.274.94 | 316 | `e6735dd9165b254fc1ac1168f643fb898c6d580f36a2ff76ea33d0bda7a53e21` |
| 1.127.259.86 | 315 | `047cd641c249eff885d3d60e3945815eea1ddecb2aeacf3f7702e4d032b85226` |
| 1.126.257.80 | 314 | `c26223d1dde41b778ad71ab26200d2064febca3fa88f811d466cf8bdc4faa2d1` |
| 1.122.247.78 | 313 | `e0665f6044f69ab55c2d771696a466052aafd4164bdf04b3ed5a0bcc57d1536c` |
| 1.122.246.78 | 312 | `db4334ce64e01ef8a17f8efdd1c3e9d8e64deec615b245cd7dbcc0747f7f36bf` |
| 1.121.240.78 | 311 | `86252d7cbd1ba71347d6aeea0c18317b27750c01ecfce5a609bac8be697a90b7` |
| 1.121.239.78 | 310 | `138f6daf257cdeff7a971a56f47f4164fb80a8e1b63d2bb994c4e9ee829867a8` |
| 1.121.238.78 | 309 | `b1c11979a87c4d62b96a804a15cb780ba1ffe737ae13f94fece11d557a4789a5` |
| 1.121.236.78 | 308 | `8de1daf36758d24b1e389140c9031e908defbd3b02495bf4eb91c6225139f4bb` |
| 1.121.235.78 | 307 | `9ce0dc45b70fcecb5d8dd820b97d00cc4419cac2bf30051ef67c654da324bc95` |
| 1.120.234.78 | 306 | `fd4ceae35986a8573eafe1585ac4c9736392fb3f0c2e0a85581e6cfd3c64a963` |
| 1.120.230.78 | 305 | `6ecc3a97c76e5893ec6b2fea4d1c3cf3bd5054761102dc1f6f6b67965d072236` |
| 1.117.216.76 | 304 | `a1f20155951f1dff4d9409dc3b039f9329c19a283f9b0b98aaa5ce009d190e4a` |
| 1.117.212.76 | 303 | `ee08e6b0198f9ff209a28fcf8408e298c67c555651ea2fb31406a36001a55e6c` |
| 1.116.210.76 | 302 | `f11d8558746821ed6b3e0fb30c96134984f571da240d061c6a39192180f9c608` |
| 1.116.205.76 | 301 | `d2e779b0035798e58d79a82f2e15fb1d78a5a9c140f8c3b25d11013a2d0e4611` |
| 1.115.202.76 | 300 | `4db585b1f6d6189efbd28e15ce03944e821c42c6518aafd02a964184253a51cc` |
| 1.114.201.76 | 299 | `40e1a0e5a757fa713492b286475b6878bb9f853c53bc0e7d7101a89e7649bba1` |
| 1.114.200.75 | 298 | `683565f16cf1a6c412dc926b7a4f45a73f078211a52b49f41f4b4891498d3c13` |
| 1.114.199.75 | 297 | `4e330f7c54a65d73c99583e5b532fbf75db3cdffc4719be6732d54f95beaf8a9` |
| 1.113.198.73 | 296 | `14deb0a36aeb8b34c4c7f82801b3421b5cc39ef20344d4a707675a0dd71688b1` |
| 1.112.198.73 | 295 | `e61faa6c11fe60a792e57bd304a6f1079ac5a843b5a97438aeacef11f457f165` |
| 1.112.197.73 | 294 | `3738b073f6ff68471226e4ea165b873bc72f66c740a90033626e85664b0d8bb7` |
| 1.112.195.73 | 293 | `7d2bcad3dc65314ba30880da0d810db3093c05796e29271d55ca9b5ed5960bf5` |
| 1.112.194.73 | 292 | `2e1df4b49d59db5c1624d3437c3796c7fc7c3a05adfeb2e83dace25cbb76c6e6` |
| 1.112.193.73 | 291 | `b06da2b38c4ae26e6ae25255d3711f41e96510296030d18758130ba35ba0d591` |
| 1.112.190.73 | 290 | `bb98d5b1d361e7a108858566ce667fda19220097fc57a947fa211c1875f3d7c4` |
| 1.111.190.73 | 289 | `e5cc6fa3175a1bdd45cba6b288dd3ef850d2ec878598823dc3664c6bbdd5d316` |
| 1.108.186.72 | 288 | `92e9b6befd1858f2351b60ad851402399eddffd1f99f819028282eccf3b6d8f5` |
| 1.106.184.71 | 287 | `0548e7e0083ff4a5dcac52d434078007caeebfa89abd84c2a2ade3b5409bfef7` |
| 1.102.182.69 | 286 | `2cef52be4a02084278aae5aad80e1872e73650693856ce77405dc5eafdd0bdbd` |
| 1.102.181.69 | 285 | `92ac1fcadb38661ac1860944b97633aa2642920a14d7f92bf07e03c419f1b207` |
| 1.102.180.69 | 284 | `2dd63d1772c0764feac02987e60de38b5d9319a5023fdc7352af03a3347fc63f` |
| 1.102.178.69 | 282 | `7582250fd77e29d020a6f1fe6bed52c2d9d51fab96d493e8181928003bd70677` |
| 1.100.178.68 | 280 | `aa58a18ee233b72a793dbc1eed8ffcbebaff7fc00f1aeb5e9b5d604411e75b37` |
| 1.99.178.68 | 279 | `bcbb93d984531e06b33aee51d89ba4fdca7204457f1985696334d29b19840099` |
| 1.99.178.67 | 278 | `0d146349da95161e18e6246ed1cb0cf829c6790e836c82d777ebd425583f154b` |
| 1.99.177.67 | 277 | `2c80189071964badfbf4d40778c0e68232b4a8dadda35fd5fad0829c76633d6c` |
| 1.99.176.67 | 276 | `25b081323273559def40e0a44ca7654a918498a8dfa46b84c03de18bd14c4ad0` |
| 1.98.174.65 | 275 | `b659d388570cc4e17e8299bbff1d89b8a4559bdffbf2c3fa52f27b4f5b01bdea` |
| 1.97.173.50 | 274 | `e7476ffafaee579945404e78a6a8e9590d27e79495a05df07606e039ab734ce3` |
| 1.96.173.49 | 273 | `76158a4d2b26855fa850e527b4717b5ff9d46d3b122c41bc3ba2a03880c61637` |
| 1.96.172.49 | 272 | `f86e0d2eb8d2c060b0aa1edb2dd8388e2b85c110cb1cd0d635daed914294b526` |
| 1.95.171.49 | 271 | `117c93b45000dd01a04383954e59a815453fec9f29344eaecd5f97104e1778f1` |
| 1.94.171.49 | 270 | `d1ded413d616d2730f94df3bb5099eee0c4e62d509f4b69e0eb97da0ea03fe13` |
| 1.93.171.49 | 269 | `cf59c72290a2d650d1e6d6f992d64a489d04a22cdab20e0774f3113f97f769b8` |
| 1.93.165.49 | 268 | `ab881d0c68a94d9ea764cd17fda6c27e205a1cb0e6c3d9a008b9eac78e7d61d5` |
| 1.93.164.49 | 267 | `68bedf1330b3edcf6ec6ec6c38f7ee8e147b4f8cd370ad5b20343869b2bcf8a4` |
| 1.93.162.49 | 266 | `7a39b856919e4bec608c4ac8a69de9f0f38c07fffe2219fe2ca36fec0da1572d` |
| 1.92.161.49 | 265 | `041c204eb58d16a5c0e5ca80edc37d9e705d39e4fec7976b4e2fafc87f640dd0` |
| 1.91.158.49 | 264 | `b172645928c71072b10c4adc0dcdc1da0bcce5fe070f3164e53b7a73994d68b8` |
| 1.91.157.49 | 263 | `b58d2a74188dde9888ccf2ea7bb66b046232d17fa5d969585c6e0f3abdc4d17e` |
| 1.90.152.49 | 262 | `919133c4cbb2b29ce7a0264d93572fe75a56506fd3cf9b9af8965e094e616a27` |
| 1.89.152.49 | 261 | `2e8283c4d5a9d28ff0c6d066b0708178122ae531f21eb53649988dda7ea7c050` |
| 1.87.152.49 | 260 | `85fe6244c1d9fe4146ef1529bef025c1ff0fdbd3ad3807d5fdeb75e4ecb0f2c3` |
| 1.87.151.48 | 259 | `915f3ac2aa4d26a2bfc59643341be1708dadab427f1166157134c71c912d384a` |
| 1.87.150.48 | 258 | `dba450c3e6ec1c38294c919d3ef0d54ecab9955a5a61b5c5d84f90731b71f24e` |
| 1.86.150.48 | 257 | `b1b5d237d0231555f866c5012e7ef0a90adae36043c1ed4b54289938e5bb3630` |
| 1.86.150.47 | 256 | `f352594505351eef0fb6be87176b78249f351824cd4334705e27bd0e488a23c4` |
| 1.86.150.43 | 255 | `1637216b6dba1351dde95dbe14be9b051533dcc43d0780f8d54db7284c2a8777` |
| 1.85.150.43 | 254 | `f6a06b9088b874c23e1612187c885d986b9789b1aaccff1c887c454a9fe8357b` |
| 1.84.149.42 | 253 | `56545d14ce6b37234141d3a1acab026d753a29a668a7b9ddc65b607737445b03` |
| 1.84.149.41 | 252 | `3b4cbce3683721a7e5a3d3bfcf53bb7eda748ff5dc4816763561c3ac308a61a7` |
| 1.83.147.41 | 251 | `bb466049845aff86f2e9811ae5c35654ee65847af217eb4d57172f57dd9e757d` |
| 1.83.146.41 | 250 | `a8a770601d900fae60ab6554fe12a9365b416425ee7abb470df43c3b39e59ea4` |
| 1.83.145.40 | 249 | `8e66e5f6ccfefe6ef66f14bbd7a690d33e9702550c6e8ca9f68d1bc6bd90853b` |
| 1.82.145.40 | 248 | `bad854a375734179efdf99ed1d7c95260e13243034b3bf8a3d68ac907a079d51` |
| 1.80.142.40 | 247 | `651bf4cbba704af20d1597085a1cac3ad5ebe4a68247f7990bb261d1ca545dc1` |
| 1.80.139.40 | 246 | `f7def0fddb5cabf128ab5b7acff7fdf9266f73ddf55f541a4edc2745bd4933f2` |
| 1.79.139.40 | 245 | `5dc83949f8050e5659f7e0080753c1c6266eb3611fee583dfcf7896cc137c99b` |
| 1.79.138.40 | 244 | `3a06e100cbbfa5b5becdc7b3c88508bab9c8379bc602249370adae365fdcb274` |
| 1.79.137.40 | 243 | `453aefd8372edcc1eec1d91c1f2fa6907cc66fe1456371dd8bee107a5d80d05b` |
| 1.79.136.39 | 242 | `4cdbb1e65ae1359a9ecbe40d440348836cdc827389eea9a2450470dbc6070afa` |
| 1.78.135.39 | 241 | `7989889a97d58b1727e842cdf243ec7a5299b3455543093a5e645c36fd76adf4` |
| 1.77.135.39 | 240 | `7267fc7d3295462d20485b71fdd671853f64658d1106e59dabeb78c49aed2ac4` |
| 1.76.132.39 | 239 | `35e1ac6cfe0242b545bba877a6f413671e1937d9f91043fcf7c9b93bf59940be` |
| 1.76.129.39 | 237 | `e6e640a5309535c06d1c22d6b323b3cff0740a5462e158db32fe0fae62eafa64` |
| 1.76.128.39 | 236 | `925bb31dc083c8b7f6da5b4d1678a916e459ce0c2460bf3cd06a71faecfaa278` |
| 1.76.123.39 | 235 | `00bd0420a0fb29efd51646c7352c1e77e57d04c8e507743cee8730c1ef838fdc` |
| 1.75.121.39 | 234 | `2017ac6ddf08cb8ac285f0d971ab579ccf10bc01aa882ddaa6a5fbfe015b1e43` |
| 1.74.120.39 | 233 | `656ce4d63b35286c64634c163c08ddb6388bf2f29c6ba40eb23cede95e9517e2` |
| 1.73.120.39 | 232 | `01db716c740b8c369ab6458806fa4776d263f93a7c34d66069cf2ab63d97cb9b` |
| 1.72.120.39 | 231 | `84fa0637fc3bd9ffb4371758576181e7f6435b9af1beafeef6322583107d1f06` |
| 1.71.118.39 | 230 | `712010dfdc4b220161eae8d9bd57ce0f456c3b96097e1919ffe7d237fe567192` |
| 1.70.118.39 | 229 | `805663f42b768140eecbd2138a3fc1ae568644392e23ffe898fba1eb61d4c46a` |
| 1.69.118.39 | 228 | `fe211852b9412ed178004066b7c9aacb4cbf223d93dbcd8827d99ef8b2838565` |
| 1.69.117.39 | 227 | `357d88353ea504f2f75f62203cbf9276b95c3213802617b2502534daca59bab1` |
| 1.69.116.39 | 226 | `114c43d16d964c8d344f3976de5feef1fca27ab05c6022650c25533cad3b75de` |
| 1.69.115.39 | 225 | `18ceb27f7b456a85d171cfdef81a94fa57acdf86a83276952ea88acedb1b824e` |
| 1.68.115.39 | 224 | `30f8c1b8ce84494717173fd62a84003e5c957690f11fe9a70d1c6e0945145d59` |
| 1.68.115.38 | 223 | `91328a550c5b476475f155929e277d7a4a74d148e334e8b7537308e864da50bd` |
| 1.68.115.37 | 222 | `fa866681d7c454e80558679ceb4c0f58fe7e41c9a4e5bc8cbc4d1f2776f66427` |
| 1.68.113.37 | 221 | `1a57b47e0824eb461139bae56d68d0e4423eb23ff2df16b07315ad8f321cf7d5` |
| 1.67.113.37 | 220 | `ad7e063401cf2a854ede5118df1279eb10d84f4e120a068cbf6e042623973afa` |
| 1.64.112.35 | 219 | `f7c0f8c6888469af87b6c764b2ad612b8381c3d94c2a1c4460268b0fe09c01b4` |
| 1.62.107.35 | 218 | `856c8813878f02e59d9f63a7565b9eb185faefb85054f9619e1005748a7e69d6` |
| 1.62.106.35 | 217 | `0015eab1b48731587bea8684dd09b31cbaaf9c78a87f96fa7e0ab90e39ff8100` |
| 1.61.106.35 | 216 | `ec127018cebe947c88509251a84c6077abada8f6949a75cd5463ac46d0969acb` |
| 1.59.105.35 | 215 | `358133df71b07dcb3f47ab8e101b0cdc94d95b08df9f2e660927dc8c1793d5b0` |
| 1.59.104.35 | 214 | `3f0f856ac5cb7426d8db22c2c7d6d375a450a4312c1ef892949d8d1495e18424` |
| 1.59.102.35 | 213 | `9ad338ad34b2e91540f5b9c757a9180115f55de731e81ba15a9b73a97af128a2` |
| 1.59.101.35 | 212 | `bde6bcd417c7622450cd558826338bb6c0195b9ce65111ad19a87fcac961ac8b` |
| 1.59.99.35 | 211 | `4927ffceddc55f056fd70ea106ba1f90007bca8e86882ababab77d3a8bf54721` |
| 1.59.94.35 | 210 | `6f7f6e1a98d7a0125a5b1bc03a311fd5cb929a70747383821c28dbc861093a35` |
| 1.58.94.35 | 209 | `70b59013144f0fa0a63b1b6a8b1de40be82b7bc68d8d501da36cd3e9c144380a` |
| 1.58.94.31 | 208 | `a630d9ac43e124923bc0fc195e639c7f3d46a50efdea94c8979456f07c2c1073` |
| 1.57.94.31 | 207 | `d4f6eb6551ae73454663aa7e4e9bd9e845bbbbe7a0a40c7b8d31bf260db2a659` |
| 1.56.94.30 | 206 | `5ff24354d5103ce65c508212b2463605dc3c11d0193e8b26c881647c03097e03` |
| 1.56.93.29 | 205 | `8076ce2f31d6709178db45eab83e43162ce223d22ecc74974121fe938e105093` |
| 1.56.92.29 | 204 | `e6da04d030b764ce5d7572b75c79ee1bd35562bd0fd921ca4aa607b0d922e437` |
| 1.56.91.29 | 203 | `681fddb40a3753fbaea9705706c7ce69aac58657fd233a2095913661020e61db` |
| 1.56.87.29 | 202 | `da613b83c3a72dbc2f7ae713814d89b83a51b123137aa464831187910e2c01f3` |
| 1.55.85.29 | 201 | `8c91f26f12954a74f2df99c52afda141429df3cee9d871f8a760107ed156c96d` |
| 1.54.84.29 | 200 | `c979d4bf2e6609697a47444995e1898433996d4679fd03c3d84bfa5e34abc603` |
| 1.53.84.29 | 199 | `117878e3366480be3a2f3fa03ecf8398b709d366089af29425cf94a80946b049` |
| 1.53.83.29 | 198 | `b68689199d47348ee77f4644a0e8f8201da610a64fcffebd84ae621e2d0c5a70` |
| 1.53.83.26 | 197 | `1bd1c931a86fa95c8004f6815956748ae93cf931b5e0d94cf18c027aa8aabd90` |
| 1.51.82.26 | 196 | `750033e7e1a7b3a2ad4603adf8cf38ed3317dbc658afb988aa34b2cf7d1f027e` |
| 1.49.82.26 | 195 | `64e74b3ea9858fd8bcb7ce7f6ff950e48a1ce302e83eefbb2b99aed09da3a353` |
| 1.48.82.26 | 194 | `58a6489501ce3c9d018408bdc6671c34d07aa85243a0bfd1ccd2c56124f2823a` |
| 1.47.81.26 | 193 | `fc8935eca0701213ed3078cd477963626ee59c38e6f7afe7fea5bc9538f66155` |
| 1.46.69.26 | 192 | `d02d671103f3d92562bd289a8c02b1b959f166ec8cfba2ed105c1a523379a68f` |
| 1.45.65.24 | 191 | `b066ed1c9b7ec23a2b9fe2b20015afdae0b97b3cc36786b9187bdfad2b86c05b` |
| 1.44.59.24 | 190 | `3e652594e329abe701182abe753a443c7f2bd72dbddd2851cad54de890f9f1c8` |
| 1.44.58.24 | 189 | `52ebcf9442d0f0f78d94e7e0f8c6073f591f97d1e8645f73682c39c7d999fe6e` |
| 1.43.55.24 | 188 | `25284f240865daa6ea4389c3026bf101804c6aa2c0f305710c20d3f858956931` |
| 1.43.52.24 | 187 | `40ee18f2c0705975c325c462b35b38504a2d34252af86b6b6edda9852012dfc3` |
| 1.42.50.23 | 186 | `4c7cc3b95c51d2f6dae265fc0b67be3a48b9655da6122088ce21f1b87a421105` |
| 1.41.50.23 | 185 | `92c7882791f19657e737020d52f3b34f6226d139409c4740870cfede206a0f0b` |
| 1.39.49.22 | 184 | `27b0f193567f626fe9e9fc4532e6d85329ca2d9eb05a8783544ad025f15a5e68` |
| 1.38.48.22 | 183 | `8c54447ac6a59d82609e77dcfcafc2176f9ab330189de969be9a2d95b8ffeb18` |
| 1.38.46.22 | 182 | `655bb25f91ec5ec9a5d97739bebc6aa9559b348a978a7ae396b48ff4b67e5457` |
| 1.38.45.22 | 181 | `7f61b83482626cbbb64fc7d5e4e1d9e318fae60ae4e11a1b244818c69dbd7d8a` |
| 1.38.44.22 | 180 | `27e814e28a89c4a0c8eb34dff2d408332d7669cd1d25f73427befbac13ffc970` |
| 1.38.43.22 | 179 | `c1b5e5ec2afff65d24d14620cb05edf907ce75327fe6021412cee628b8c1b4ec` |
| 1.38.42.22 | 178 | `2f415adad7d243f80af071b47e61134c58267c3cc8969f0d20fa94e9328df7b1` |
| 1.38.41.22 | 177 | `c40435029a0acded6246cbd77c4bc48b30f3660abf01ca71442395e2deac578a` |
| 1.38.39.22 | 176 | `f14fa27771f018a8e9fa27c9eab27337df6f1ebf6dec1ea90b705f917a3ed539` |
| 1.38.36.20 | 175 | `a567ca63ec1979468065a82dae3453ffb9f414c6e57c7778181fe30e78061ea1` |
| 1.38.36.19 | 174 | `1fbd2ea9ec821d3150c7f07245403f56e8e02a0d3a819d46d586fc649ddb5b0d` |
| 1.38.36.18 | 173 | `63abc707521c4cc1cf9ae4a03634f0e88f159e306002919a503d9d352fe789eb` |
| 1.36.34.18 | 172 | `85474d760e2d0fe4449af8de83dacc3639e4e28356bb806e7c78f69866ee1ced` |
| 1.33.34.18 | 171 | `359489a02ee34d6365e2a1a6ee46e21adc9cc9e85e97d4ffee0e83f2a13b361f` |
| 1.32.33.18 | 170 | `3f7a53c468f8401600ae8eefc48c3663d4a1ea3f0981d706de0c0b01742a908b` |
| 1.31.33.17 | 169 | `b61f91821e4054dc8626f7cb815d5ebc6c28521e9964d181acaa4d4e3bfe9208` |
| 1.31.33.16 | 168 | `a0b9ddf0348b7518e6546932bf7fb587c62ba7ca9ee24ed70ebb8ee73a6d0b35` |
| 1.30.32.14 | 167 | `7d050e1341e47e863f996ee9c7971929eade0a92dede4868abadcf26c3385073` |
| 1.30.32.13 | 166 | `af23f0dcd03ae3b8c260a507f131af4712249aa4f95d4979e709e22e0f437c2a` |
| 1.29.32.13 | 165 | `bc233320e0d76157123cde6b0390c5f5f0624f9820817e95a707fc369d0c10ff` |
| 1.26.32.13 | 164 | `3bc3228441151e1d243ed6115a06af2c64b660fa9fac014068f1f01cda937935` |
| 1.26.30.13 | 163 | `7e78920f2a28c25ee4ddd162e3f99f5ddc8065021bae138e0f86cd780c4b2ad8` |
| 1.25.30.13 | 162 | `e650c146c4219e00e44fb57dfab7905f87b85838842db59be21a266ca4fa9568` |
| 1.25.29.13 | 161 | `0b7d2df02aae98028c5719fd8e7d60efd16dd7ed9c6dd8cb4d76e67ace419d13` |
| 1.25.28.12 | 160 | `bc2343c49c3b4837bf3fd0eab59defa71d96eaa390e3abfd447b85e7f593db43` |
| 1.23.28.12 | 159 | `773cb1aede10388910a330d21c6639cd11579dd9a4bbe7d74633bb9015dfcfe3` |
| 1.22.28.12 | 158 | `ccea4593a56dd2febeb3863d077ff30f62a3a35f74b676b67ff62a632fd93a92` |
| 1.21.28.12 | 157 | `b8717c5dbab790de7dbfbf7b9f6da3164de2210876edfd0e0d47b6180f2ea52c` |
| 1.21.28.11 | 156 | `01907798c07679dd02c7c86dbf2d138ef4dba80b075c9f0cfb267ecec598eee2` |
| 1.20.28.11 | 155 | `8c009f9dc11d0c4b3388bc014b3e305a4833608f673148e57a9195f4b227e418` |
| 1.20.27.10 | 154 | `543965d06a7c2228bd6e16c93dc6f224f9bec47b056defc87fca5e0c30f5c8b5` |
| 1.17.26.10 | 153 | `217caa065c068ee99cf7912d09d256a0ec717a9ac71cb0399dfafbfb216e0ef9` |
| 1.17.25.10 | 152 | `970dac0ff04dbd7c9500323883a02e0dac49cede9c2fa33087eb0b043a2f22c3` |
| 1.15.23.9 | 151 | `b313f505dc287650fc5513222715daf8e07b53b769a47303094bf62f36eceafc` |
| 1.15.22.9 | 150 | `4e09af985a4ea3d5910a4e3e3788ceffb249e1c8fe3c00763a2e5e49411284b4` |
| 1.15.21.9 | 149 | `12ef298ef734f3b8c754aa7df66601d75ffab0728b0f042b81b6bec40495b0a9` |
| 1.14.21.8 | 148 | `45aa7c2f02a8936ed21131bfac46125fa69bcc7bb749d6b82a5b0912c440d30b` |
| 1.14.20.8 | 147 | `dcbec1724bceef2755a7200e4c512fc6e81cb1573af89a9a45f566cf95bc3eef` |
