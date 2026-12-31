[← Terug naar hoofdpagina](../README.md)

# Definition

*Sensepad | Wave 1 | december 2026*

## Doelstellingen

In deze fase onderzochten we of Sensepad blinde en slechtziende gebruikers meer overzicht en controle kan geven bij het navigeren door digitale interfaces. De belangrijkste onzekerheid was hoe informatie over de positie, grenzen en betekenis van interactieve elementen zonder visuele feedback kan worden overgebracht. Daarom vergeleken we voelbare hoogteverschillen, trillingen en auditieve feedback, met aandacht voor hun mogelijke combinatie.

De onderzoeksvragen waren:

1. **Feedbackvorm:** Welke tactiele en auditieve signalen maken interface-elementen het best herkenbaar?
2. **Intensiteit:** Hoe sterk moet de tactiele feedback zijn om duidelijk maar niet storend te zijn?
3. **Accuraatheid:** Kunnen gebruikers knoppen nauwkeurig lokaliseren en is extra geleiding wenselijk?

Deze vragen vormen de basis voor de design requirements van de volgende prototype-wave.

## Materiaal & methoden

We voerden kwalitatieve, individueel begeleide gebruikerstesten uit bij vier respondenten met uiteenlopende gradaties en vormen van slechtziendheid. De sessies vonden thuis plaats op 9, 15 en 17 december 2026. Een onderzoeker begeleidde de opdrachten; observaties, hardop denken en nabesprekingen leverden de data. De prototypes waren verkennend en deels manueel aangestuurd (Wizard of Oz).

### Prototypes en onderzoekskoppeling

| Prototype | Wat werd getest? | Link met ontwerpbeslissing |
|---|---|---|
| **1. Tactiel hoogteprototype** | Een fysieke hoogtekaart met een beweegbare pin die knoppen en grenzen voelbaar maakt. Er werden twee varianten van het hoogteverschil verkend. | Voelbare pin, voldoende uitslag, herkenbare knopgrenzen en hulp bij centreren. |
| **2. Trilprototype** | Een beweegbare cilindervormige knop met manueel aangestuurde trilmotor. | Nagaan of trillingen als primaire feedback of als aanvullend grenssignaal bruikbaar zijn. |
| **3. Auditief prototype** | Een Figma-model van een mailinterface dat elementen op basis van cursorlocatie voorleest. | Verstaanbare schermlezer en controle over het moment van voorlezen. |

![Testopstelling met tactiel prototype](../img/Foto%20van%20de%20testopstelling%20(.jpg).jpg)

*Figuur 1. Foto van de tactiele testopstelling*

### Testverloop en analyse

De respondenten verkenden de prototypes en voerden opdrachten uit, waaronder knoppen herkennen en lokaliseren, grenzen onderscheiden en de indeling van de interface beschrijven. De onderzoekers vroegen naar voelbaarheid, intensiteit, gebruiksgemak en de meerwaarde van gecombineerde feedback. Ze gebruikten een observatiechecklist (zonder moeite / met moeite / niet gelukt), een *just-about-right*-beoordeling (te zwak / goed / te sterk) en open nabesprekingen.

De antwoorden werden per testonderdeel gegroepeerd en aan de hypotheses gekoppeld. Als een bevinding bij meer dan de helft van de vier respondenten voorkwam, werd die als patroon beschouwd. De resultaten zijn indicatief, niet statistisch representatief.

**Volledige methode:** [Testprotocol Wave 1](<../reports and protocols/Testprotocol_Wave_1.pdf>)

## Resultaten

### Overzicht van de belangrijkste bevindingen

| Onderdeel | Waarneming | Interpretatie |
|---|---|---|
| **Herkenbaarheid** | **4/4** respondenten herkenden de knoppen en konden interactieve elementen lokaliseren. | Tactiele informatie is een bruikbare basis. |
| **Hoogtefeedback** | **3/4** gebruikten het hoogteprototype zonder moeite; **1/4** had meer moeite en wenste een duidelijkere pin. | Hoogteverschillen werken goed, maar pinhoogte en -diameter vragen verfijning. |
| **Trillingen** | Meerdere respondenten vonden de trillingen te sterk of onaangenaam; **3** werden bij het trilprototype als *met moeite* geregistreerd. | Geen voorkeur als primaire feedback; eventueel zacht en optioneel inzetten. |
| **Auditieve feedback** | Een respondent meldde onvoldoende volume en een onduidelijk accent; een andere vond voortdurend voorlezen storend. | Spraak moet verstaanbaar en regelbaar of op aanvraag zijn. |
| **Lokalisatie** | Gebruikers waardeerden vrije beweging én ondersteuning om op een knop te blijven. | Combineer vrije navigatie met gerichte centreerhulp. |

Een respondent beschreef een volledige voelbare 3D-kaart als een **“ideale oplossing”**. Tegelijk bleek dat de behoefte aan feedback sterk verschilt: waar sommige gebruikers voldoende hadden aan een subtiele pin, wilde een andere een duidelijker signaal. Ook auditieve ondersteuning is niet voor iedereen op hetzelfde moment nuttig.

### Toetsing van de hypotheses

| Hypothese | Conclusie uit Wave 1 |
|---|---|
| **H1: Knoppen tactiel herkennen** | Ondersteund door de vier respondenten. |
| **H2: Hoogte boven trilling** | Overwegend ondersteund; trilling blijft mogelijk als extra signaal. |
| **H3: Tactiel + auditief is beter** | Gedeeltelijk ondersteund; te veel spraak kan hinderlijk zijn. |
| **H4: Lichtere feedback volstaat** | Genuanceerd: de gewenste sterkte verschilt per gebruiker. |
| **H5: Zelfstandig nauwkeurig lokaliseren** | Gedeeltelijk ondersteund; extra centreerhulp blijft wenselijk. |

**Volledige resultaten, observaties en verdere bespreking**: [Research Report Wave 1](<../reports and protocols/Onderzoeksrapport_Wave_1.pdf>)

## Conclusies & implicaties

De eerste wave wijst tactiele hoogtefeedback met een fysieke pin aan als de meest geschikte basis voor Sensepad. Een schermlezer kan aanvullende informatie geven over de betekenis van elementen, maar de gebruiker moet de hoeveelheid gesproken feedback kunnen bepalen. De diversiteit aan visuele beperkingen maakt aanpasbaarheid belangrijk; het vervolgontwerp neemt gebruik zonder restzicht als uitgangspunt.

De resultaten leiden tot de volgende prioriteiten volgens **MoSCoW**:

| Prioriteit | Design requirements voor het vervolg |
|---|---|
| **Must have** | Voelbare pin bij interactieve elementen; ondersteuning om op knoppen te blijven; schermlezer; linker- en rechtermuisknop op de bediening; fysieke schermgrens. |
| **Should have** | Verdere verkenning van intelligente ondersteuning bij het voorlezen en vinden van elementen; in de uitwerking ook aandacht voor verstaanbaarheid en gebruikerscontrole. |
| **Could have** | Zachtere, optionele trilling voor secundaire signalen, zoals een schermrand. |
| **Won't have (voorlopig)** | Geen harde, voortdurend actieve trilling als primaire feedbackvorm. |

In Wave 2 verfijnen we de pinhoogte en -vorm, de knopgeleiding en de fysieke schermgrens. Ook de verstaanbaarheid en instelbaarheid van auditieve feedback worden opnieuw getest. Daarbij meten we onder meer taakuitvoering, lokalisatiepogingen, benodigde hulp en feedbackvoorkeuren. Zo evolueert Sensepad van een eerste concept naar een beter onderbouwde Proof of Concept.
[← Discovery](discovery.md) · [Conclusie →](conclusie.md)   
