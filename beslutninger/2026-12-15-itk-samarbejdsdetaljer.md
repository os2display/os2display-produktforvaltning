# [ODR] Samarbejds- og leverancemodel mellem OS2display og ITK

- **Dato:** 2026-12-15
- **Status:** Udkast
- **Beslutningstagere:** Styregruppen
- **Beslutningstype:** Operationel

## Kontekst og årsag

OS2display har i 2027 afsat 100.000 kr. til frikøb af medarbejderressourcer hos ITK til rollen som *Steward & Git Maintainer*.

Ansvarsområdet er fastlagt i udlånsaftalen og omfatter følgende opgaver:

- **Releasestyring:** Planlægning og gennemførelse af månedlige releases.
- **Løbende afhængighedsanalyse:** Gennemgang af afhængigheder med henblik på at identificere opdateringsbehov, sikkerhedssårbarheder og forældet (deprecated) funktionalitet.
- **Opdatering af afhængigheder:** Opdatering til relevante minor- og patchversioner, der ikke medfører breaking changes, og som kan løses inden for den aftalte tidsramme.
- **Teknisk rådgivning:** Yde teknisk rådgivning til produktforvaltningen.
- **CI-processer:** Vedligeholde og videreudvikle projektets automatiserede CI-processer med henblik på at sikre løbende validering og test af kodeændringer.
- **Build-processer:** Vedligeholde projektets automatiske build-processer, der bygger, tagger og publicerer container-images (Docker-images), så der sikres en stabil og reproducerbar build- og releaseproces.
- **Teknisk dokumentation:** Vedligeholde teknisk dokumentation, herunder Claude Code project instructions.
- **Teknisk strategi:** Deltage i udvikling af ADRs og teknisk strategi for produktet.


Det fremgår af udlånsaftalen, at leverancerne specificeres, koordineres og godkendes af produktets Product Owner (PO).

Samarbejdsdetaljer og leveranceplan dokumenteres som Operationelle Beslutninger (ODR) i produktets forvaltningsrepository.

Det er desuden aftalt, at:

- Ydelsen afvikles inden for det aftalte månedlige timeantal.
- Arbejdet udføres efter en forud aftalt plan med faste arbejdsdage ugentligt eller månedligt.

Denne ODR beskriver den konkrete arbejdsrytme og organisering af samarbejdet mellem ITK og produktforvaltningen.

## Indstilling

Produktforvaltningen indstiller til styregruppen at godkende den nedenstående tilbagevendende arbejds- og leveranceplan, som er udarbejdet i samarbejde mellem produktforvaltningen og ITK, og som begge parter har tilsluttet sig.

### Fast arbejdsrytme

Arbejdet fordeles på første og anden torsdag i hver måned. Det tilstræbes, at Troels og Ture skiftes til at varetage månedens timer. Det giver større fleksibilitet i forhold til ferie og sygdom og gør samarbejdet mindre personafhængigt og mere robust.

Ferie, helligdage og sygdom kan medføre, at de planlagte arbejdsdage ikke kan gennemføres som aftalt. I disse tilfælde koordinerer ITK og PO en alternativ dato eller aftaler en justering af månedens leverance.

På begge arbejdsdage er ITK og produktforvaltningen tilgængelige på OS2samtale, så der kan kommunikeres løbende om opgaveløsningen.

Viser det sig, at de aftalte opgaver er mere tidskrævende end forventet, kontaktes PO med henblik på en prioritering, så arbejdet holdes inden for det aftalte timeantal.


### Første torsdag i måneden

- **Afhængighedsanalyse:** Gennemgang af afhængigheder med henblik på at identificere opdateringsbehov, sikkerhedssårbarheder og forældet (deprecated) funktionalitet.
- **GitHub issues:** Der oprettes GitHub issues for de identificerede opgaver. Mindre opdateringer, der ikke medfører breaking changes, kan samles i ét issue.
- **Status på develop-branch:** Det vurderes, om der ligger udvikling klar til release i develop-branchen.

**Planlægningsmøde med PO kl. 10.00–10.30**

Der afholdes møde med PO, hvor indholdet af månedens release aftales. Der oprettes en GitHub milestone med tilhørende issues, og tidsforbruget for de aftalte opgaver estimeres.

Hvis der er plads til yderligere opgaver inden for månedens tidsramme, aftales disse med PO. Opgaverne skal ligge inden for ansvarsområdet i udlånsaftalen og være oprettet som GitHub issues.



### Anden torsdag i måneden

Der gennemføres en ny release på GitHub, og den tilhørende milestone lukkes.

**Statusmøde med PO kl. 14.00–14.30**

Der afholdes statusmøde med PO, hvor ITK afrapporterer på månedens opgaver, eventuelle udfordringer og idéer til den kommende måned. Derudover orienteres PO om månedens samlede timeforbrug.



### Akutte sikkerhedssager

Håndtering af akutte sikkerhedshændelser er omfattet af udlånsaftalen.

Da sådanne hændelser ikke kan planlægges, gælder følgende arbejdsgang:

1. ITK forsøger at etablere kontakt til PO via mail, telefon eller OS2samtale med henblik på at orientere om hændelsen og aftale håndtering.
2. Hvis det ikke er muligt at etablere kontakt til PO, kan ITK uden forudgående godkendelse fra PO anvende op til 10 timer på at udbedre sikkerhedsproblemerne.

PO orienteres hurtigst muligt om indsatsen og det anvendte tidsforbrug.

## Effektuering

Samarbejds- og leverancemodellen træder i kraft, når udlånaftalen træder i kraft.

Af hensyn til opstarten kan denne ODR træde i kraft inden styregruppens formelle godkendelse. Styregruppen vil blive forelagt beslutningsforslaget hurtigst muligt og orienteret om det hidtidige forløb.

Produktforvaltningen og ITK koordinerer de konkrete datoer for årets arbejdsdage.

Eventuelle ændringer i den faste arbejdsrytme aftales mellem PO og ITK.

## Risici

**Begrænset tidsramme**

Det månedlige timeantal kan betyde, at ikke alle identificerede vedligeholdelsesopgaver kan gennemføres. Det håndteres gennem løbende prioritering mellem ITK og PO og inddragelse af koordinations- og styregruppe.

**Uforudsete opgaver**

Akutte sikkerhedssager og andre uforudsete forhold kan påvirke den planlagte leverance. I sådanne tilfælde koordineres prioriteringen med PO, så arbejdet fortsat holdes inden for de aftalte rammer.

