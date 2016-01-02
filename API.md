Naming schemes:

1. MAIN_URL/{type}/{lookup}/
1. MAIN_URL/{type}/by-{lookup field}/{lookup}/

- faq:
    - faq categories (naming scheme 1):
        - type: faqcategories
        - lookup: numeric ID of faq category
    - faq questions (naming schme 1):
        - type: faq
        - lookup: numeric ID of faq question
    - faq questions by audience (naming scheme 2):
        - type: faq
        - lookup field: audience
        - lookup: numeric id of audience
    - faq questions by county (naming scheme 2):
        - type: faq
        - lookup field: county
        - lookup: numeric id of county (amtlicher gemeindeschlüssel)   
    - faq questions by category (naming scheme 2):
        - type: faq
        - lookup field: category
        - lookup: numeric id of category
    - faq create new entry:
        - type: MAIN_URL/faq/
        - post request containing: "translations" array with entry for each language which contains an array with the key "questions", a "county" and a "name" of the questioning person (optional)
-poi:
    - poi categories (naming scheme 1):
        - type: poicategories
        - lookup: numeric ID of poi category
    - pois (naming schme 1):
        - type: poi
        - lookup: numeric ID of poi
    - pois by audience (naming scheme 2):
        - type: poi
        - lookup field: audience
        - lookup: numeric id of audience
    - pois by county (naming scheme 2):
        - type: poi
        - lookup field: county
        - lookup: numeric id of county (amtlicher gemeindeschlüssel)
- phrasebook:
        phrasebook categories (naming scheme 1):
        - type: phrasecategories
        - lookup: numeric ID of phrasebook category
    - phrases (naming schme 1):
        - type: phrasebook
        - lookup: text ID of phrase

MAIN_URL of test server is https://gsw.pajowu.de