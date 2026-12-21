---
title: "Communauté et gouvernance"
layout: "miscellaneous"
summary: "qui fait évoluer les normes et comment ?"
---

Les normes présentées sur ce site reposent sur [Transmodel](/normes/transmodel/), un modèle conceptuel de données qui a pour objectif de définir une syntaxe et un vocabulaire communs pour l'échange de données structurées de transport public :

- [NeTEx](/normes/netex/) pour les données planifiées
- [SIRI](/normes/siri/) pour les données temps réel
- [OpRa](/normes/opra/) pour les données opérationnelles réalisées
- et d'autres, comme par exemple OJP, l'API pour calculateurs d'itinéraires

![schéma présentant les normes de l'écosystème Transmodel et leurs périmètres applicatifs respectifs. On retrouve notamment NeTEx, avant le voyage, SIRI pendant le voyage et OpRa après le voyage](img/transmodel_ecosystem.png)

En France, les travaux sur ces normes sont portés par **GT7**.

## Gouvernance

### Au niveau national

La normalisation des échanges entre des systèmes d'information dans le domaine des transports publics est réalisée au sein de la [Commission de normalisation Transport public (**CN03**)](https://norminfo.afnor.org/structure/bntracn-03/transport-public/6316#presentation) qui est rattachée au [Bureau de normalisation pour les transports, les routes et leurs aménagements (**BNTRA**)](https://www.expertises-territoires.fr/jcms/pl1_28700/fr/bntra-bureau-de-normalisation-des-transports-des-routes-et-de-leurs-amenagements). Le BNTRA est un bureau de normalisation sectoriel
agissant par délégation d’AFNOR.

La CN03 est constituée de plusieurs groupes de travail (GT) qui créent et maintiennent des normes sur des périmètres particuliers. Parmi eux, le groupe de travail numéro 7, dédié à l'information voyageur et à l'exploitation des services de mobilité (**GT7**) suit les évolutions des normes européennes de l'écosystème Transmodel, dont NeTEx et SIRI.

Le GT7 est ouvert à tous : [Rejoindre le GT7 et participer aux discussions](/gouvernance/#rejoindre-le-gt7).

Au sein de la CN03 sont représentés : les autorités organisatrices de transports, les opérateurs, les fournisseurs et développeurs de solutions industrielles, l'Autorité de régulation des transports (ART), la direction générale des transports, des infrastructures et des mobilités (DGITM) et l'équipe du point d'accès national (PAN) transport.data.gouv.fr. Forte de cette représentativité de l'écosystème, la CN03 constitue un appui important pour la politique nationale d'ouverture de données d’information des voyageurs.

Le GT7 se charge de récolter et consolider les demandes d'évolutions des acteurs français concernant les normes issues de l'écosystème [Transmodel](/normes/transmodel/). Le GT7 est aussi chargé de produire et maintenir les profils France des normes NeTEx et SIRI pour le compte de la DGITM.

Ce site et les obligations réglementaires associées relèvent de la responsabilité de la DGITM. Le site est maintenu avec le soutien de l’équipe du PAN transport.data.gouv.fr.

### Au niveau européen

Le Comité européen de normalisation (CEN) est un des organismes de normalisation en Europe. Le CEN réunit les instances de normalisation nationales de 34 pays en Europe: les 27 États membres de l'Union Européenne, le Royaume-Uni, la Macédoine du Nord, la Serbie, la Turquie et les pays membres de l'association européenne de libre-échange (Islande, Norvège et Suisse). Chaque instance de normalisation nationale collecte les besoins de son marché via des groupes miroirs qui peuvent mandater des experts pour les représenter au sein des instances du CEN et définissent la position
du pays lors des votes formels [ajouter lien vers les règles].

Les normes de l'écosystème Transmodel sont définies au sein du groupe de travail dédié au Transport public au sein du Comité technique dédié au Transport routier (CEN TC278 WG3). En France, la CN03 est le groupe miroir du WG3. Historiquement, la dénomination CN03 prend sa source dans le numéro du WG3.

![organigramme détaillant les groupes de travail CEN/TC278 : WG1, télépéage, piloté par la France, WG3, Transport Public Transmodel, piloté par la France, WG4, Information trafic et voyageurs, piloté par la France, etc](img/groupes_travail_CEN.png)

Le WG3, dont le pilotage est assuré par la France, comprend lui-même plusieurs sous-groupes de travail, dont :

- SG4, sur Transmodel et le modèle de données (pilotage assuré par la France)
- SG7, sur SIRI
- SG8, sur OJP, l'API pour calculateurs d'itinéraires
- SG9, sur NeTEx (pilotage assuré par la France)
- SG10, sur OpRa

Le WG3, ainsi que les sous-groupes SG4 et SG9, sont pilotés par la France, avec le soutien de la DGITM.

![organigramme détaillant les sous-groupes CEN/TC278/WG3](img/sous_groupes_wg3_CEN.png)

## Comment faire évoluer NeTEx, SIRI ou leurs profils français ?

Si vous avez un besoin non couvert par l'état actuel de la norme ou de son profil, la première étape consiste à contacter le GT7 ou à ouvrir un ticket dans l'espace de travail dédié.

S'il s'agit d'une évolution dans le profil, elle sera traitée directement par le GT7 et aboutira par une modification dans une version ultérieure du profil France.

S'il s'agit d'une évolution sur la norme NeTEx ou SIRI, le GT7 se chargera de faire remonter ce besoin au groupe de travail dédié du CEN, et d'en discuter l'implémentation fonctionnelle et technique avec les autres experts européens volontaires. Puis l'évolution sera soumise au vote des membres du CEN, et le cas échéant, implémentée dans la norme.
Le GT7 sera alors en charge de prendre en compte cette évolution dans une version ultérieure du profil.

![diagramme présentant le processus pour faire évoluer une norme de l'écosystème Transmodel : demande de changement, propositions en asynchrone sur Github, discussions formelles en plénière jusqu'à consensus, implémentation technique, revie par les experts du CEN, validation par les responsables techniques du sous-groupe et mise à jour de la documentation](img/process_maintenance_CEN.png)

## Rejoindre le GT7

Poser une question sur les espaces de travail sur Github :

- [profil NeTEx](https://github.com/etalab/transport-profil-netex-fr)
- [profil SIRI](https://github.com/etalab/transport-profil-siri-fr)

Rejoindre [l'espace de discussion du GT7 sur Slack](https://join.slack.com/t/gt7-netex-siri-fr/shared_invite/zt-4c4ach4aq-42~oBDoDrnvAvk_lfyw8SQ)

[Contacter le GT7](mailto:ent3.dmr.dgitm@developpement-durable.gouv.fr)
