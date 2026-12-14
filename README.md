# Ribolovec – clickable prototype (Android)

Ribolovec ("the fisherman") is an app that helps older adults recognise phishing and smishing messages.



**Prototype before implemented changes:** https://novakzara.github.io/ribolovec-prototip/

**Prototype with implemented changes:** https://novakzara.github.io/ribolovec-prototip/index_update.html

## Persona

Marija, 71, retired. She is fairly confident in her abilities to recognise online threats, gets suspicious SMS messages, does not trust AI and often asks her grandson Luka to help. Luka installed Ribolovec for her and is her trusted contact.

When she gets a suspicious message her instinct is to ignore it, the problem is the messages that she is unsure about or that don't look suspicious. Then she turns to the app to tell her whether the message is trustworthy or not. Marija wants Ribolovec to be easy to use as she often feels lost when encountering new technologies.

Currently she just deletes the message or asks her grandson Luka if she is unsure. For her to turn to the app, it has to be trustworthy and easier to use than contacting her grandson or some other younger relative.

## Task for the tester (in Slovene)

> Na telefon dobite SMS z neznane številke. Z Ribolovcem ugotovite, ali je sporočilo varno. Ker niste povsem prepričani, se posvetujte z nekom, ki mu zaupate. Na koncu poskrbite, da sporočilo ne predstavlja grožnje vam, in ga prijavite.

## Scenario

Marija receives the SMS "Zivjo mama telefon mi je padel v vodo, imam novo stevilko…" (a real example from our interview practice round). Ribolovec rates it **9/10 – very likely a scam** and explains why. She is still unsure, so she calls her grandson Luka, who does not answer (the "No" branch). She calls the Ribolovec help line, where the volunteer Nina confirms the scam and asks two separate questions: did Marija reply (exposure) and did she send money, a code or card details (victimisation). Marija deletes and reports the message. The first report fails because there is no internet (error state); the second attempt works.

## Requirements

1. The persona text in the side panel is identical to the persona in our report, in English.
2. Slovene grammar checked: correct declension ("Pokličite Luko", "Pošljite Luki sporočilo"), polite form (vikanje) on all buttons, gender-neutral buttons.
3. When Luka does not answer, the screen shows only "Luka se ne oglasi", with no guess about why.
4. Exposure and victimisation are two separate questions: "Did you reply or write on WhatsApp?" and "Did you send money, a code or card details?". The answers lead to three outcomes: delete and report; stop replying and block the number; urgent steps.
5. Text size (three levels) and screen zoom (two levels), from the **Aa** button on every tab and in *Pomoč*.
6. Screen sharing works on both paths: while sharing, every message shows a **Preverite to sporočilo** button; Ribolovec reads it and sends a notification with the score.
7. Any message can be checked, not only the scam: the pharmacy message gets 2/10 and Luka's message 1/10, shown in green with reasons.
8. The follow-up steps depend on which message is being checked (for example, the text sent to Luka and the volunteer's call).
9. *Lekcije* tab: six short lessons about common scams, each ending with a test of four messages. All four correct earns a cartoon fish for the collection. The fish already caught are shown in every lesson and on the result screen.
10. Lesson pages start directly with "Primer … prevare" (example of the scam), without an introduction.
11. Ribolovec does not know the user's bank, so it never pretends to call it. It tells the user to call the number on the back of their bank card.
12. Safe-message advice is conversational ("Vse je v redu. Zdravilo lahko mirno prevzamete.").
13. The AI note says the score can be wrong, so the user can always call their trusted contact or our volunteers.
