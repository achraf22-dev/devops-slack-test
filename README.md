# TP Intégration Slack : Pipeline Jenkins

Pipeline CI/CD reliant GitHub, Jenkins et Slack. Chaque `git push` sur la branche
`SlackPipeLine-AchrafElBadre` déclenche un build Jenkins qui envoie une notification
dans le canal Slack `#all-devops`.

📄 Rapport détaillé : [Rapport_SlackPipeLine_AchrafElBadre.pdf](./Rapport_SlackPipeLine_AchrafElBadre.pdf)

## Captures d'exécution

### Branche et Jenkinsfile sur GitHub
<img width="1542" height="783" alt="image" src="https://github.com/user-attachments/assets/406e826b-f411-4ab8-9598-3f9b661e5ed2" />


### Webhook GitHub : livraisons réussies
<img width="1580" height="677" alt="image" src="https://github.com/user-attachments/assets/497b5356-ce3b-4231-be4c-3f39da76ed64" />


### Console Jenkins : build réussi
<img width="1430" height="840" alt="image" src="https://github.com/user-attachments/assets/a7ade3c2-546e-4fed-9011-b1144f6528c2" />


### Notification Slack reçue
<img width="1372" height="793" alt="image" src="https://github.com/user-attachments/assets/94bef8b2-8ac2-4284-a7c1-994987b989f7" />
