---
title: "SIRI"
layout: "miscellaneous"
summary: "comprendre SIRI"
---

**SIRI** (<span lang="en">Service Interface for Real time Information</span>) est un format d'échange permettant de décrire les données dynamiques et temps réel d'une offre de transport public. C'est une norme publiée par le CEN (Comité européen de normalisation) sous la référence [SIRI EN CEN/TS 15531](https://transmodel-cen.eu/index.php/siri/).

La documentation de SIRI se décompose en sept parties :

- Partie 1 : *<span lang="en">Context and framework</span>* (EN 15531-1)
- Partie 2 : *<span lang="en">Communications infrastructure</span>* (EN 15531-25)
- Partie 3 : *<span lang="en">Functional service interfaces</span>* (EN 15531-3)
- Partie 4 : *<span lang="en">Functional service interfaces - Facility Management</span>* (CEN/TS 15531-4)
- Partie 5 : *<span lang="en">Functional service interfaces - Situation Exchange</span>* (CEN/TS 15531-5)
- Partie 6 : *<span lang="en">Functional Service Interfaces: Control Actions</span>* (CEN/TS 15531-6)
- Partie 7 : *<span lang="en">European Real Time Passenger SIRI Information Profile</span>* (CEN/TS 15531-7)

En complément des documents de spécification technique, SIRI fournit également un schéma W3C XML (XSD) qui peut être utilisé directement par les logiciels produisant, validant et utilisant les données structurées en SIRI. Ce schéma est disponible sur [l'espace de travail Github](https://github.com/TransmodelEcosystem/SIRI) du projet, géré par le CEN.

SIRI, comme [NeTEx](/a-placer/netex/) et [OpRa](/a-placer/opra/), est un format qui repose sur **[Transmodel](/a-placer/transmodel/)**, un modèle conceptuel de données qui a pour objectif de définir une syntaxe et un vocabulaire communs pour l'échange de données structurées de transport public.

## Profil français

En France, le profil de SIRI présenté sur ce site indique comment utiliser le format SIRI pour publier les données de transport conformes à la [réglementation en vigueur](/cadre-reglementaire/). Il propose notamment une implémentation des besoins métiers nationaux.

> La version actuellement en vigueur du profil est la version 1.8, publiée le 16 mars 2026.
> 
> [Consulter le profil français de SIRI](/a-placer/siri-fr-1.8/)

Vous pouvez également consulter :

- la [version 1.7 du profil](/a-placer/siri-fr-1.7/), publiée en avril 2024
- le brouillon de la [future version du profil](/a-placer/siri-fr-next/)

## Questions fréquentes

<details>
<summary> Où trouver des données SIRI couvrant le territoire français ?</summary>

De nombreux acteurs français publient leurs données dynamiques au format SIRI. Vous pouvez les retrouver sur le [Point d'Accès National](https://transport.data.gouv.fr/datasets?format=SIRI) en effectuant une recherche par format.

</details>
<details>
<summary>Que peut-on représenter avec SIRI ?</summary>

SIRI peut être notamment utilisé pour :

- Fournir des informations en temps réel sur les prochains départs à un arrêt, à afficher directement sur cet arrêt, sur Internet et via les systèmes de diffusion mobiles
- Diffuser des messages sur les perturbations et l'état de fonctionnement des services
- Échanger les mises à jour des horaires prévues et en temps réel
- Fournir des informations en temps réel sur la progression de chaque véhicule
- Gérer la synchronisation des correspondances garanties entre plusieurs réseaux

</details>
<details>
<summary>Quelle est la différence avec GTFS-RT ?</summary>

GTFS-RT est également un standard pour publier des informations de transport en temps réel.

GTFS-RT est une extension de GTFS et privilégie un modèle simple, utilisé pour la diffusion d’information aux voyageurs.

SIRI est une norme européenne fondée sur [Transmodel](/a-placer/transmodel/), qui s’inscrit dans le cadre des standards européens de référence pour la mise à disposition des données de mobilité, notamment au titre du [règlement européen MMTIS et de sa mise en œuvre en France par la LOM](/cadre-reglementaire/).

SIRI propose un modèle plus détaillé et un ensemble plus large de services, notamment pour les horaires en temps réel, le suivi des véhicules, les perturbations, les équipements et les correspondances. SIRI couvre également les besoins d'échanges opérationels notamment dans le cadre de l'exploitation de l'offre ou la gestion des flottes.

</details>
<details>
<summary>Suis-je obligé(e) d'utiliser SIRI ?</summary>

SIRI est pour le moment une norme volontaire. En savoir plus sur [le cadre réglementaire](/cadre-reglementaire/) entourant la publication des jeux de données de mobilité.

</details>
<details>
<summary>Je n'y comprends rien, qui peut m'aider ?</summary>

Si vous avez des questions ou souhaitez être accompagnés, vous pouvez vous rapprocher du [GT7](/gouvernance/) ou poser des questions sur l'[espace de travail du GT7 sur Github](https://github.com/etalab/transport-profil-siri-fr).

</details>
<details>
<summary>Mon besoin n'est pas couvert, que puis-je faire ?</summary>

SIRI est un format d'échange vivant, qui évolue avec les besoins métiers des acteurs qui l'utilisent.

En savoir plus sur [la communauté et la gouvernance](/gouvernance/) de SIRI.

</details>
