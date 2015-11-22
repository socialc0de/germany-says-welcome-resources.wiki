Naming schemes:

1. MAIN_URL/{type}/{lookup}/
2. MAIN_URL/{type}/by-{lookup field}/{lookup}/

- faq:
    - faq categories (naming scheme a):
        - type: faqcategories
        - lookup: numeric ID of faq category
    - faq questions (naming schme a):
        - type: faq
        - lookup: numeric ID of faq question
    - faq questions by audience (naming scheme b):
        - type: faq
        - lookup field: audience
        - lookup: numeric id of audience
    - faq questions by county (naming scheme b):
        - type: faq
        - lookup field: county
        - lookup: numeric id of county (amtlicher gemeindeschlüssel)   
-poi:
    - poi categories (naming scheme a):
        - type: poicategories
        - lookup: numeric ID of poi category
    - pois (naming schme a):
        - type: poi
        - lookup: numeric ID of poi
    - pois by audience (naming scheme b):
        - type: poi
        - lookup field: audience
        - lookup: numeric id of audience
    - pois by county (naming scheme b):
        - type: poi
        - lookup field: county
        - lookup: numeric id of county (amtlicher gemeindeschlüssel)
- phrasebook:
        phrasebook categories (naming scheme a):
        - type: phrasecategories
        - lookup: numeric ID of phrasebook category
    - phrases (naming schme a):
        - type: phrasebook
        - lookup: text ID of phrase
                
MAIN_URL of test server is https://gsw.pajowu.de