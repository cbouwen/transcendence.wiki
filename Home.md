# .env file
```
# postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=postgres
POSTGRES_HOST=$POSTGRES_DB
POSTGRES_PORT=5432

APPS="accounts tetris pong chat chat2"

# 42 API
FT_OAUTH_CLIENT_ID = "u-s4t2ud-106ab599e58a35bf00e2a4e2a3f6af8f27a450ca5e30e1c6643e1f78b68d65ae"
FT_OAUTH_CLIENT_SECRET = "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"
FT_OAUTH_AUTHORIZE_URL = "https://api.intra.42.fr/oauth/authorize"
FT_OAUTH_TOKEN_URL = "https://api.intra.42.fr/oauth/token"
FT_OAUTH_USERINFO_URL = "https://api.intra.42.fr/v2/me"
FT_OAUTH_REDIRECT_URI =    "https://${HOSTNAME}:8000"


JS_API_PATH = "/api"
JS_STATIC_DIR = "/static"


DJANGO_SECRET_KEY = "6RWWKkdi^WB3jejDfszGsNLCEDplW4ivT*3136T1pJt1k5XlSZd^wrPbRt*CKaIm"
```


# Project structuur (outdated)

In de weergave hieronder is opzettelijk een hoop weggelaten om het overzichtelijk te houden.

```mermaid
flowchart TB
    subgraph repository:
        subgraph transcendence/
                subgraph templates/
                    indextemplate[index.html]
                end
            subgraph pong/
                PS[ static/* ]
            end
            subgraph tetris/
                TS[ static/* ]
            end
            subgraph chat/
                CS[ static/* ]
            end
            subgraph accounts/
                AS[ static/* ]
            end
            subgraph static/
                Sjs[ script.js ]
                Scss[ styles.css ]
            end
            subgraph api/
                apiViews[ views.py ]
            end
        end
    end
    subgraph webserver paths:
        WS[ static/*]
        Wapi[ api/* ]
        index[ /* ]
    end
    VS[/ virtual static folder /]

    static/ -- combines to --> VS
    PS -- combines to --> VS
    TS -- combines to --> VS
    CS -- combines to --> VS
    AS -- combines to --> VS

    VS -- gets served --> WS
    indextemplate -- renders to --> index
    apiViews -- handles --> Wapi
```
Je kunt deze structuur zelf navolgen door `transcendence/transcendence/urls.py` te openen en vanaf daar alle routes te volgen.


## Chronologisch overzicht

1. Je surft naar het adres van het project (`localhost:8000`)
2. De browser krijgt `index.html` (de enige pagina die de browser op zal halen)
3. Als je klikt op een link (bijvoorbeeld `/pong`) naar een andere "pagina" dan pikt de `router()` functie dit op en zorgt ervoor dat:
    1. Er geen nieuwe pagina browser wordt opgehaald, maar in plaats daarvan ...
    2. ... doet hij dat binnen javascript doormiddel van de `fetch()` functie
    3. De opgehaalde HTML wordt geplakt binnenin het HTML element waarvan `id="content"`
4. Dynamische data uit de database kan worden opgehaald via de API (onder `/api`) en met javascript op de pagina worden gezet. Hiervoor zijn de functies `apiRequest()` en `queryAndReplace()` tot je beschikking.


# "Pagina" toevoegen

1. Voeg `.html`-bestand toe aan een van de static folders (zie diagram)
2. Voeg route toe aan `script.js` in de `router()` functie
3. Zorg ervoor dat de desbetreffende javascript van je pagina goed geladen wordt ([linkje](https://www.pietschsoft.com/post/2024/03/22/javascript-include-file-in-another-javascript-file))

# API endpoint toevoegen

Dit doe je in `transcendence/api/views.py`. Om de boel ordentelijk te houden zou je vanuit hier code binnen de betreffende app kunnen callen, maar kijk maar wat je logisch lijkt. (Ik denk dat dit bestand heel groot gaat groeien, maar dat is niet per se een probleem op zichzelf)
