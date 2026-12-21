# Mitigeurs céramiques à réglage fin

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Version 0.1.1 · 20 décembre 2026 · Proposition de recherche ouverte (non validée expérimentalement)**

## 1. Objectif

Étudier les matériaux et les traitements de surface des disques coulissants assurant l'étanchéité des cartouches céramiques de mitigeurs à levier unique, afin d'obtenir un réglage plus fin, progressif et reproductible du débit d'eau et de la température. La proposition centrale consiste à étudier la zircone polie (ZrO₂) revêtue de carbone de type diamant (DLC), en la comparant à des solutions pertinentes.

Un réglage fin signifie qu'un faible déplacement volontaire du levier produit une variation faible, prévisible et reproductible de l'eau délivrée, sans blocage, à-coups ni dérive involontaire. Un faible effort de manœuvre ne suffit pas.

## 2. État des connaissances et hypothèses

Ziegler et al. (2023) [1](REFERENCES.md#ref-1) ont étudié des contacts en alumine représentatifs de cartouches de mitigeurs à différentes températures et avec plusieurs lubrifiants. Le résumé publié indique un compromis entre frottement et usure : un mouvement plus facile ne garantit pas une durée de vie supérieure. Oerlikon Balzers (2022) [2](REFERENCES.md#ref-2) a présenté le ta-C pour les disques d'étanchéité de robinets ; une brochure non datée du fabricant (document HQ129EN, code 1905) décrit son revêtement commercial BALINIT® MILUBIA pour les disques de mitigeurs et de thermostats et annonce une baisse de l'effort, de l'usure et des dépôts calcaires [5](REFERENCES.md#ref-5). Ces avantages sont déclarés par le fournisseur, sans confirmation indépendante.

Le projet ne revendique donc l'invention ni des mitigeurs à disques céramiques coulissants ni de leurs revêtements DLC. Sa contribution proposée est un programme de recherche comparative sur la finesse reproductible du réglage et l'hypothèse spécifique de la zircone revêtue de DLC, face à des alternatives pertinentes. Aucune supériorité, nouveauté, liberté d'exploitation, certification de sécurité ou performance mesurée n'est revendiquée ; les sources ne démontrent pas l'efficacité de cette combinaison.

| Candidat | Intérêt et questions ouvertes |
|---|---|
| A — Alumine polie (Al₂O₃), non revêtue | Référence : établir le frottement, l'usure et les fuites avec un lubrifiant approprié. [1](REFERENCES.md#ref-1) |
| B — Zircone polie (ZrO₂), non revêtue | Ténacité potentiellement supérieure ; évaluer le vieillissement en milieu aqueux, l'état de surface, le frottement, l'usure et le coût de la nuance choisie. [6](REFERENCES.md#ref-6) [11](REFERENCES.md#ref-11) |
| C — Carbure de silicium (SiC), non revêtu | Candidat pour la résistance à l'usure ; vérifier le frottement réel, la fabricabilité, l'étanchéité et le coût. [7](REFERENCES.md#ref-7) |
| D — Alumine + DLC | Isoler l'effet du revêtement de celui du changement de substrat. [2](REFERENCES.md#ref-2) [5](REFERENCES.md#ref-5) |
| E — Zircone + DLC | Hypothèse principale : un revêtement compatible pourrait réduire les à-coups par adhérence-glissement, tout en préservant l'étanchéité ; étudier l'adhérence, les débris d'usure, les contraintes résiduelles et le vieillissement. |

Le DLC est une famille de matériaux. [8](REFERENCES.md#ref-8) Documenter sa composition (p. ex. ta-C), son épaisseur, le procédé de dépôt, la couche intermédiaire, la contre-surface, la nuance du substrat, la rugosité, la planéité et les contraintes résiduelles. Essayer des couples de disques revêtus/non revêtus définis, sans généraliser à tous les couples. Comparer les modes de lubrification compatibles avec l'eau potable dans les mêmes conditions.

**H1 :** Un couple de disques en zircone revêtue de DLC qualifié pourrait diminuer le frottement au démarrage et l'écart entre résistance au démarrage et en mouvement, permettant des déplacements reproductibles plus faibles qu'avec A.

**H2 :** La géométrie des orifices et la transmission du levier aux disques pourraient améliorer indépendamment du matériau la résolution hydraulique.

**H3 :** Toute amélioration doit persister après usure, exposition aux caractéristiques chimiques de l'eau et périodes d'inactivité, sans compromettre l'étanchéité, la stabilité du réglage ou la santé. Une hypothèse réfutée constitue un résultat valide.

## 3. Matériaux et résolution hydraulique

Le couple de matériaux, le lubrifiant, la planéité, la précharge et les guidages déterminent l'effort et la continuité du mouvement. La géométrie des orifices chauds et froids, la cinématique du levier, les jeux et les conditions d'alimentation déterminent l'effet sur le débit et le mélange.

Antériorité technique : la demande de brevet britannique publiée GB2108634A (Daniel Meylan, 1983) [9](REFERENCES.md#ref-9) décrit des disques céramiques à orifices interactifs et des mouvements relatifs de rotation et de translation pour régler débit et mélange. Cette publication ne constitue ni une évaluation des droits de brevet ni une preuve de performance.

Relever les coordonnées x (ouverture) et y (mélange) du levier, les débits d'entrée chauds Qh et froids Qc, et la température de sortie T. Débit total Q = Qh + Qc. En mélange idéal stationnaire, avec propriétés de l'eau comparables et pertes thermiques négligeables, T ≈ (Qh·Th + Qc·Tc)/(Qh + Qc), pour Q > 0. Mesurer la température réelle de sortie. Cette expression simplifiée découle de la conservation de la masse et de l'énergie en régime stationnaire ; ce n'est ni un résultat mesuré ni un modèle de cartouche provenant d'un tiers.

Cartographier Q(x,y) et T(x,y) à pressions et températures d'entrée contrôlées. Étudier les petits incréments bidirectionnels, la sensibilité locale, le couplage des réglages, l'hystérésis et les mouvements involontaires. Optimiser les orifices et le mécanisme pour maîtriser les faibles débits et la plage de températures visée, sans sacrifier le débit maximal utile ni la fermeture étanche.

## 4. Protocole expérimental proposé

1. **Prédéfinir :** nuances, couples de contact, lubrifiant, géométrie, précharge, plages de pression et de température, dureté et chimie de l'eau, tolérances, durées d'arrêt, cycles de vie et marges d'acceptation. Dimensionner l'échantillon selon la variabilité d'essais pilotes ; utiliser plusieurs éprouvettes fabriquées indépendamment et randomiser l'ordre. Documenter les incertitudes instrumentales.
2. **Présélectionner :** sous des pressions de contact et vitesses de glissement représentatives, relever frottement initial et en mouvement, adhérence-glissement, usure, modifications de surface, adhérence du revêtement et débris en milieu humide et lubrifié. Les essais sur éprouvettes ne sont qu'un filtrage.
3. **Isoler les matériaux :** comparer A–E dans des cartouches de géométrie identique, avec montage et lubrification contrôlés. Caractériser les différences inévitables de planéité, rugosité et précharge.
4. **Optimiser séparément la géométrie :** comparer orifices et rapports de transmission sur les couples de matériaux qualifiés ; conserver la géométrie d'origine comme témoin.
5. **Tester les cartouches complètes :** sur un banc hydraulique isolé et instrumenté, répéter ouvertures/fermetures et balayages chaud/froid, petits incréments, inversions de sens, faibles débits, plusieurs conditions d'alimentation, arrêts prolongés et cycles d'usure. Répéter après vieillissement, avec dureté d'eau et exposition chimique/de nettoyage représentatives.
6. **Mesurer et publier :** couple maximal de démarrage et couple en mouvement stabilisé (N·m), différence entre les deux, saut apparent et jeu (degrés ou mm), variations minimales de Q (L/min) et T (°C) distinguables de façon fiable, hystérésis, dérive, fuites (mL/min), usure, débris, intégrité du revêtement, pressions/températures et incertitude. Relever les deux sens et les répétitions.
7. **Évaluer :** comparer les estimations et leur incertitude à la référence et aux marges prédéfinies. Ne retenir un candidat que si la résolution utile augmente et si le fonctionnement reste sûr, stable, étanche et suffisamment durable. Considérer le coût de fabrication et la maintenance ; ne pas classer selon le seul frottement.

## 5. Sécurité et limites

Il s'agit d'une proposition de recherche, non d'un produit certifié, d'un plan de fabrication ou d'une instruction de réparation. Ne pas installer les pièces expérimentales dans des installations domestiques ou d'eau potable. Utiliser un banc de laboratoire isolé et protégé ; maîtriser les risques liés à l'eau chaude, à la pression, aux fuites et aux brûlures. Évaluer tout l'ensemble en contact avec l'eau, y compris revêtements, couches intermédiaires, lubrifiants, joints et particules d'usure.

Vérifier les règles applicables au marché visé. L'article 11 de la directive (UE) 2020/2184 [3](REFERENCES.md#ref-3) et NSF/ANSI/CAN 61 [4](REFERENCES.md#ref-4) constituent des points de départ. La conformité ne découle pas de la simple désignation du matériau. Évaluer les migrations, les effets sanitaires pertinents, la croissance microbienne le cas échéant, l'intégrité du revêtement et la sécurité mécanique ; obtenir les évaluations ou certifications requises avant l'utilisation prévue.

Pour les performances mécaniques, EN 817:2024/AC:2025 (voir le domaine d'application de BS EN 817:2024) [10](REFERENCES.md#ref-10) est une référence initiale pertinente pour les essais de type applicables, notamment débit, étanchéité, résistance à la pression et endurance. Elle ne couvre pas les matériaux finaux en contact avec l'eau ; la conformité n'a pas été évaluée.

## 6. Recherche ouverte et reproductibilité

Publier méthodes, étalonnage, observations brutes, analyses, incertitudes, défaillances, résultats négatifs, modifications du protocole et réplications indépendantes. Distinguer observations, hypothèses et conclusions validées. Inviter spécialistes des matériaux, tribologues, ingénieurs sanitaires, fabricants et spécialistes de l'accessibilité à examiner ou reproduire les travaux. Conserver les révisions dans Git. Déclarer les conflits d'intérêts et limitations ; ne pas dissimuler les connaissances ni les résultats défavorables.

Cette première version ne contient aucune donnée expérimentale. Les [références](REFERENCES.md) communes constituent des bases documentaires et réglementaires, et non une preuve de l'hypothèse centrale.

Politique de citation : identifier l'étude originale, l'inventeur, le fabricant ou l'organisme émetteur auprès de chaque affirmation attribuable ; distinguer publication évaluée par les pairs, divulgation de brevet, déclarations du fabricant et textes réglementaires. Ne pas traiter les publications répétées du même fournisseur comme des preuves indépendantes. Préciser les sources effectivement consultées et leurs limites ; ne pas reproduire de tableaux ou figures tiers sans autorisation. Reconnaître les contributions antérieures même lors de la formulation d'une nouvelle hypothèse ou méthode d'essai.

## 7. Licence

La documentation originale est sous [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Attribution : « Precision ceramic mixer taps project contributors », avec le dépôt source et la version si disponibles. Redistribution et adaptation, y compris à des fins commerciales, sont autorisées sous réserve des conditions de la licence. Les sources tierces conservent leurs droits respectifs. CC BY 4.0 n'accorde pas de droits de brevet ou de marque ; aucun plan matériel ni logiciel n'est publié dans cette version. Voir le [texte juridique](https://creativecommons.org/licenses/by/4.0/legalcode.fr).
