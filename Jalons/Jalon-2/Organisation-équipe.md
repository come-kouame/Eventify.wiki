---
title: Organisation de l'équipe
---
# Rôles des membres de l'équipe
| Rôle | Membre de l'équipe |
| --------------------------|
| **Front, UX-UI, design** | MOREL Louis |
| **VM, Intégration continue, Back-end** | KOUAME Côme |
| **Base de donnée, Back-end** | LORTON Alexis |
| **Sonarqube** | BELKACEMI Kamelia |
| **User Stories, cas d'utilisation et diagrammes UML** | BOURBITA FEDI |
| **Testing** | AMOURA Lidia |  

# Organisation interne de l'équipe
On travaille dans une version simplifiée de la méthode agile (c'est-à-dire qu'on ne suit pas strictement les modalités de cette méthode).

Nos communication se font principelement en présentiel, mais si il y a besoin de travailler en distanciel on se sert du [groupe de discussion](https://chat.info.univ-lyon1.fr/mif10-2025/channels/g16) de Mattermost.

On utilise l'[Issue Board](https://forge.univ-lyon1.fr/mif10-g16-2025-2026/mif10-g16-2025-2026-eventify/-/boards) de gitlab pour garder une trace des tâches à faire/en cours/terminées.

Sur Gitlab, on travaille sur différentes branches :
- La branche main qu'on ne touche pas la plupart du temps sauf en cas de nécessité de corrections immédiates. C'est la version qui est envoyée sur la VM.
- La branche dev qui sert à créer les branches pour chaque tâche. Pour chaque ajout ou modification qu'on souhaite faire on crée une nouvelle branche à partir de la branche dev et on fait un merge de celle-ci une fois que le travail a été reviewé et approuvé.
- On fait un merge de la branche dev à la branche main quand on a une version dev suffisamment propre ou fonctionnelle (ce qu'on décide en réunion).