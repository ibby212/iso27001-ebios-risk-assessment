# Résumé (français)

> Texte rédigé en français niveau B2, à faire relire par un locuteur natif.

Ce projet applique la méthode **EBIOS Risk Manager** de l'ANSSI et produit une **Déclaration d'applicabilité (SoA) ISO/IEC 27001:2022** pour un cabinet d'expertise comptable fictif de 15 personnes. Son système d'information est modélisé à partir de quatre laboratoires que j'ai construits : SIEM Splunk sur AWS, pare-feu OPNsense avec sonde Suricata, gestion des identités (Keycloak, midPoint) et analyse d'e-mails de phishing. Chaque mesure déclarée « mise en œuvre » renvoie à une preuve réelle (règle de détection, configuration, capture d'écran).

## Résultats

- 6 scénarios de risque analysés, issus de 4 sources de risque (rançongiciel, fraude au virement, attaquant opportuniste, ancien salarié).
- 2 risques critiques aujourd'hui : rançongiciel par phishing et compromission du portail client.
- Après traitement, aucun risque résiduel n'est au-dessus du niveau moyen.
- 93 mesures de l'annexe A : 87 applicables, 6 exclues avec justification. 9 sont mises en œuvre avec preuve, 25 partiellement.

## Constats principaux

- **Détecter ne suffit pas.** Mes détections ont repéré 6 attaques de test sur 6, mais personne ne surveille les alertes la nuit dans un cabinet de 15 personnes. Le risque rançongiciel reste critique sans astreinte et sans sauvegarde restaurée et testée.
- **Les clients sont aussi dangereux que le prestataire informatique.** Ils déposent des fichiers directement sur le portail et leur maturité cyber est faible.
- **L'analyse a révélé une faiblesse dans ma propre règle D1**, qui excluait tout chemin contenant `\lab\`. Corrigé depuis : la règle n'autorise plus qu'un seul script précis, et alerte quand même si sa ligne de commande est encodée ou masquée.
- **La fraude au virement est la moins chère à corriger** : un rappel téléphonique sur un numéro connu avant tout changement de RIB.
