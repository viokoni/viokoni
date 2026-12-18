# vioKoni translations

The app's English texts and their translations. Anyone can suggest a better wording or a new language.

**Just reading?** [`languages/de.md`](languages/de.md) (German), [`languages/fr.md`](languages/fr.md) (French), [`languages/es.md`](languages/es.md) (Spanish), [`languages/it.md`](languages/it.md) (Italian), [`languages/pt-BR.md`](languages/pt-BR.md) (Brazilian Portuguese), [`languages/pt-PT.md`](languages/pt-PT.md) (European Portuguese), [`languages/nl.md`](languages/nl.md) (Dutch), [`languages/pl.md`](languages/pl.md) (Polish), [`languages/tr.md`](languages/tr.md) (Turkish), [`languages/sv.md`](languages/sv.md) (Swedish), [`languages/cs.md`](languages/cs.md) (Czech), [`languages/da.md`](languages/da.md) (Danish), [`languages/nb.md`](languages/nb.md) (Norwegian), [`languages/fi.md`](languages/fi.md) (Finnish) and [`languages/el.md`](languages/el.md) (Greek) show all texts as a table, grouped by part of the app. The [glossary](glossary.md) lists the fixed terms.

## Found a bad translation?

[Open an issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml): which text, what it says now, what it should say, and where in the app you saw it. A screenshot helps a lot — most bad translations come from missing context.

## Want to fix it yourself?

1. Open the file of your language in [`languages/`](languages), e.g. [`languages/de.json`](languages/de.json), [`languages/fr.json`](languages/fr.json), [`languages/es.json`](languages/es.json), [`languages/it.json`](languages/it.json), [`languages/pt-BR.json`](languages/pt-BR.json), [`languages/pt-PT.json`](languages/pt-PT.json), [`languages/nl.json`](languages/nl.json), [`languages/pl.json`](languages/pl.json), [`languages/tr.json`](languages/tr.json), [`languages/sv.json`](languages/sv.json), [`languages/cs.json`](languages/cs.json), [`languages/da.json`](languages/da.json), [`languages/nb.json`](languages/nb.json), [`languages/fi.json`](languages/fi.json) or [`languages/el.json`](languages/el.json).
2. Each line is `"English text" : "translation"`. Change only the right-hand side. An empty `""` means "not translated yet" (the app then shows English). Texts with a number in Polish have plural forms in the app; the file shows the form for 5 and more, so describe changes to those in an issue.
3. Open a pull request.

### Placeholders

Texts like `%@`, `%lld` or `%1$@` are filled in by the app (a name, a number, a date). Keep every placeholder of the English text, same number, same kind. If your language needs them in a different order, number them: `%1$@ fell from %2$@ to %3$@` → `%1$@ fiel am %4$@ von %2$@ auf %3$@`. `%%` is a literal percent sign. Translations with wrong placeholders can't be taken over.

### Style

See the [glossary](glossary.md): fixed terms, names that stay as they are, and the tone (German uses the informal *du*). Keep it short — on Apple TV a button has little room. The `.md` table next to each `.json` shows where a text appears in the app.

Every suggestion is checked in context before it goes into the app; you'll get an answer on your issue or pull request.

## A new language

[Open an issue](https://github.com/viokoni/viokoni/issues/new?template=language.yml), or copy [`template.json`](template.json) to `languages/<code>.json` (e.g. `fr.json`, `pt-BR.json`) and open a pull request. Partial translations are welcome: anything left empty shows in English.

## License

By contributing a translation you agree that it is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (public domain), so it can be used in the app without restrictions.

## Français

Une traduction maladroite ? Signalez-la par une [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), idéalement avec une capture d'écran et l'endroit dans l'app. Tous les textes sont lisibles dans [`languages/fr.md`](languages/fr.md), les termes fixes dans le [glossaire](glossary.md). Pour corriger vous-même : [`languages/fr.json`](languages/fr.json) par pull request — ne modifiez que la partie droite et gardez les marqueurs comme `%@` et `%lld`.

## Español

¿Una traducción poco acertada? Avísanos con una [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), a ser posible con una captura de pantalla y el lugar de la app. Todos los textos se pueden leer en [`languages/es.md`](languages/es.md) y los términos fijos en el [glosario](glossary.md). Para corregirlo tú: [`languages/es.json`](languages/es.json) mediante pull request; cambia solo la parte derecha y conserva marcadores como `%@` y `%lld`.

## Italiano

Una traduzione poco riuscita? Segnalala con una [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), meglio se con uno screenshot e il punto dell'app. Tutti i testi si leggono in [`languages/it.md`](languages/it.md), i termini fissi nel [glossario](glossary.md). Per correggere tu stesso: [`languages/it.json`](languages/it.json) tramite pull request; cambia solo la parte destra e mantieni i segnaposto come `%@` e `%lld`.

## Português (Brasil)

Achou uma tradução ruim? Avise por uma [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), de preferência com uma captura de tela e o lugar no app. Todos os textos podem ser lidos em [`languages/pt-BR.md`](languages/pt-BR.md) e os termos fixos no [glossário](glossary.md). Para corrigir você mesmo: [`languages/pt-BR.json`](languages/pt-BR.json) por pull request; altere só a parte da direita e mantenha marcadores como `%@` e `%lld`.

## Nederlands

Een slechte vertaling gevonden? Meld het via een [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), het liefst met een schermafbeelding en de plek in de app. Alle teksten staan leesbaar in [`languages/nl.md`](languages/nl.md), de vaste termen in de [woordenlijst](glossary.md). Zelf verbeteren: [`languages/nl.json`](languages/nl.json) via een pull request; wijzig alleen de rechterkant en laat plaatshouders zoals `%@` en `%lld` staan.

## Português (Portugal)

Encontrou uma tradução pouco feliz? Avise-nos através de uma [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), de preferência com uma captura de ecrã e o sítio na app. Todos os textos podem ser lidos em [`languages/pt-PT.md`](languages/pt-PT.md) e os termos fixos no [glossário](glossary.md). Para corrigir: [`languages/pt-PT.json`](languages/pt-PT.json) através de um pull request; altere só a parte da direita e mantenha marcadores como `%@` e `%lld`.

## Türkçe

Kötü bir çeviri mi buldunuz? Bir [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml) ile bildirin, mümkünse bir ekran görüntüsü ve uygulamadaki yeriyle. Tüm metinler [`languages/tr.md`](languages/tr.md) dosyasında okunabilir, sabit terimler [sözlükte](glossary.md). Kendiniz düzeltmek için: [`languages/tr.json`](languages/tr.json) dosyasında bir pull request açın; yalnızca sağ tarafı değiştirin ve `%@`, `%lld` gibi yer tutucuları koruyun.

## Deutsch

Eine schlechte Übersetzung meldest du über ein [Issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), am besten mit Screenshot und der Stelle in der App. Zum Lesen gibt es alle Texte als Tabelle in [`languages/de.md`](languages/de.md), die festen Begriffe im [Glossar](glossary.md). Selbst korrigieren kannst du sie in [`languages/de.json`](languages/de.json) per Pull Request: nur die rechte Seite ändern, Platzhalter wie `%@` und `%lld` behalten.

## Svenska

Har du hittat en dålig översättning? Rapportera den i ett [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), gärna med en skärmbild och var i appen texten finns. Alla texter går att läsa i [`languages/sv.md`](languages/sv.md), de fasta termerna finns i [ordlistan](glossary.md). Vill du rätta själv: öppna en pull request för [`languages/sv.json`](languages/sv.json); ändra bara högersidan och behåll platshållare som `%@` och `%lld`.

## Čeština

Našel jsi špatný překlad? Nahlas ho v [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), nejlépe se snímkem obrazovky a místem v aplikaci, kde se text zobrazuje. Všechny texty si můžeš přečíst v [`languages/cs.md`](languages/cs.md), pevné termíny jsou ve [slovníčku](glossary.md). Chceš-li opravit sám: otevři pull request pro [`languages/cs.json`](languages/cs.json); měň jen pravou stranu a zachovej zástupné symboly jako `%@` a `%lld`.

## Dansk

Har du fundet en dårlig oversættelse? Meld den i et [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), gerne med et skærmbillede og hvor i appen teksten står. Alle tekster kan læses i [`languages/da.md`](languages/da.md), de faste termer står i [ordlisten](glossary.md). Vil du rette selv: åbn en pull request til [`languages/da.json`](languages/da.json); ret kun højre side, og bevar pladsholdere som `%@` og `%lld`.

## Norsk bokmål

Har du funnet en dårlig oversettelse? Meld den i et [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), gjerne med et skjermbilde og hvor i appen teksten står. Alle tekster kan leses i [`languages/nb.md`](languages/nb.md), de faste begrepene står i [ordlisten](glossary.md). Vil du rette selv: åpne en pull request til [`languages/nb.json`](languages/nb.json); endre bare høyre side, og behold plassholdere som `%@` og `%lld`.

## Suomi

Löysitkö huonon käännöksen? Ilmoita siitä [issuena](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), mieluiten kuvakaappauksen ja tekstin sijainnin kanssa. Kaikki tekstit voi lukea tiedostosta [`languages/fi.md`](languages/fi.md), vakiintuneet termit [sanastosta](glossary.md). Jos haluat korjata itse: avaa pull request tiedostoon [`languages/fi.json`](languages/fi.json); muuta vain oikeaa puolta ja säilytä paikkamerkit, kuten `%@` ja `%lld`.

## Ελληνικά

Βρήκατε κακή μετάφραση; Αναφέρετέ τη ως [issue](https://github.com/viokoni/viokoni/issues/new?template=translation.yml), κατά προτίμηση με στιγμιότυπο οθόνης και το σημείο του κειμένου. Όλα τα κείμενα θα τα βρείτε στο [`languages/el.md`](languages/el.md), τους σταθερούς όρους στο [γλωσσάριο](glossary.md). Αν θέλετε να το διορθώσετε μόνοι σας: ανοίξτε pull request στο [`languages/el.json`](languages/el.json)· αλλάξτε μόνο τη δεξιά πλευρά και κρατήστε τα σύμβολα κράτησης θέσης όπως `%@` και `%lld`.
