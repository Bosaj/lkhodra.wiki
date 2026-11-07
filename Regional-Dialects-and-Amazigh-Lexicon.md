# Moroccan Regional Dialects & Amazigh Botanical Lexicon 🗣️🇲🇦

One of the defining cultural features of **LKHODRA (الخضرة والغلة)** is its documentation of how fruit and vegetable names shift across Morocco's **4 major dialectal zones** (**Oriental**, **Chamal / North**, **Centre / Dakhil**, and **Sud / Souss & Sahara**) as well as **Amazigh (*Tamazight / Tashelhit / Tarifit*)**.

---

## 🗣️ Comparative Dialect Matrix Across Morocco

| Botanical Species | Centre (Casa / Rabat / Fès / Marrakech) | Oriental (Oujda / Berkane / Nador) | Chamal (Tangier / Tetouan / Chefchaouen) | Sud & Souss (Agadir / Tiznit / Tafilalet) | Amazigh (Tamazight / Tashelhit) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Prickly Pear (*Opuntia ficus-indica*)** | الهندية / الكرموس النصارى (`L-Hendiya`) | الهندية (`L-Hendiya`) | الهندية (`L-Hendiya`) | أكناري / تاكناريت (`Aknari`) | ⵜⴰⴽⵏⴰⵔⵉⵜ (`Taknarit / Aknari`) |
| **Red Pumpkin (*Cucurbita maxima*)** | القرعة الحمراء / الرتيلة (`L-Gar3a L-7amra / Rtila`) | الكابويا (`L-Kabouya`) | القرعة الحمراء (`L-Gar3a L-7amra`) | تاكسايت (`Taksayt`) | ⵜⴰⴽⵙⴰⵢⵜ (`Taksayt`) |
| **Watermelon (*Citrullus lanatus*)** | الدلاح (`D-Della7`) | الدلاع (`D-Della3`) | الدلاح (`D-Della7`) | الدلاح د زاكورة (`Della7`) | ⵜⴰⴷⵍⵍⴰⵃⵜ (`Tadlla7t`) |
| **Sweet Orange (*Citrus × sinensis*)** | الليمون (`L-Limoun`) | اللتشين (`L-Letchin`) | اللشين (`L-Lchin`) | الليمون ن سوس (`Alimun`) | ⴰⵍⵉⵎⵓⵏ / ⵜⴰⵍⵜⵛⵉⵏⵜ (`Alimun / Taltchint`) |
| **Lemon (*Citrus limon*)** | الحامض (`L-7amed`) | اللي م / القارص (`L-Lim / L-Qares`) | الليمون (`L-Limoun`) | الحامض البلدي (`L-7amed`) | ⴰⵃⴰⵎⴹ (`A7amd`) |
| **Artichoke (*Cynara cardunculus*)** | القوق (`L-Qouq`) | القنارية / القوق (`L-Qannariya`) | القوق (`L-Qouq`) | تاغا (`Tagha`) | ⵜⴰⵖⴰ (`Tagha`) |
| **Jerusalem Artichoke (*Helianthus tuberosus*)** | البطاطا القصبية (`Btata Qasbiya`) | البطاطا القصبية (`Btata Qasbiya`) | البطاطا الحلوة القصبية | تيسكارت (`Tiskart`) | ⵜⵉⵙⴽⴰⵔⵜ (`Tiskart`) |
| **Loquat (*Eriobotrya japonica*)** | المزاح (`L-Mza7`) | البوصاع / المزاح د زكزل (`L-Boussa3`) | المزاح (`L-Mza7`) | المزاح (`L-Mza7`) | ⵍⵎⵣⴰⵃ (`Lmza7`) |
| **Fig (*Ficus carica*)** | الكرموس / الباكور (`L-Karmouss / L-Bakour`) | الكرموص (`L-Karmouss`) | التين / الكرموس (`L-Karmouss`) | تازارت (`Tazart`) | ⵜⴰⵣⴰⵔⵜ (`Tazart`) |
| **Carob (*Ceratonia siliqua*)** | الخروب (`L-Kharoub`) | الخروب (`L-Kharoub`) | الخروب (`L-Kharoub`) | تيكيدا (`Tikida`) | ⵜⵉⴽⵉⴷⴰ (`Tikida`) |
| **Wild Asparagus (*Asparagus albus*)** | السكوم (`S-Sekkoum`) | السكوم (`S-Sekkoum`) | السكوم (`S-Sekkoum`) | أزكوم (`Azzkoum`) | ⴰⵣⵣⴽⵓⵎ (`Azzkoum`) |
| **Desert Truffle (*Terfezia boudieri*)** | الترفاس (`T-Terfess`) | الترفاس د ظهرة (`Terfess d Dahra`) | الترفاس (`T-Terfess`) | تيرفاس (`Tirfas`) | ⵜⵉⵔⴼⴰⵙ (`Tirfas`) |

---

## 🔊 Web Speech Audio Pronunciation Engine (`src/lib/speech.ts`)
Every card and modal in LKHODRA includes a one-click audio button powered by `speakDarija()`, which selects the best installed Arabic (`ar-MA`, `ar-SA`, `ar`) or French/English voice on the user's device so learners and travelers can hear authentic Moroccan souk pronunciation.
