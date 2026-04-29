## Présentation

Nous avons utilisé SonarQube afin d’évaluer la qualité du code du projet Eventify à partir de la quatrième semaine de développement. L'analyse couvre **la couverture de tests, les bugs, les vulnérabilités, les code smells et les duplications**.
Dans notre projet, SonarQube est intégré au pipeline d’intégration continue afin d’analyser automatiquement le code à chaque push.

- **Projet** : `eventify-api`
- **Dashboard** : https://sonar.info.univ-lyon1.fr/dashboard?id=eventify
- **Version** : `0.0.1-SNAPSHOT`

## Évolution des métriques
| Phase|Coverage|Reliability|Security |Duplications |Maintainability 
| ------ | ------ | ------ | ------ | ------ | ------ | 
|23/03|   0.0%     |  C      |      A  |0.0%         |      A  |        
|20/04| 0.0%       |   C     |      A  |     0.0%    |     A   |        
|27/04 |     60.9%   |  C      |   A     |     0.0%    |      A  |  

  
- ### Semaine 4 (23/03)
![sonarWeek4P1](uploads/883b934497aae1674184b35d4b6ae0c1/sonarWeek4P1.jpeg){width=900 height=286}

![sonarWeek4P2](uploads/bc0b708f4d2e322ea9c31a6d0ee8d8bd/sonarWeek4P2.jpeg){width=900 height=350}

- ### Semaine 5 (20/04)
![sonarWeek5](uploads/bc55e06382d23d78ec2a45ef4bf9cd08/sonarWeek5.jpeg){width=900 height=281}

- ### Semaine 6 (27/04)
![sonarWeek6](uploads/08ee35cca363ec773455f91dd65e8bac/sonarWeek6.jpeg){width=900 height=337}

**Note** : On observe une amélioration notable de la couverture de tests en fin de projet, passant de 0 % à 60,9 %, suite à l’ajout de tests unitaires.

**Quality Gate : Failed - conditions non satisfaites**
- Couverture nouveau code : 60.9% < 80.0% requis
- Reliability Rating : C < A requis

