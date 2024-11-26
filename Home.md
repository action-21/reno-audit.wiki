Bienvenu sur le Wiki du projet Simulateur DPE-Audit. Si ce n'est pas encore fait, commencez par lire la [description du projet](https://github.com/renolab/audit).

Pour contribuer:

- Vous pouvez poser vos questions, proposer vos idées ou faire vos remarques dans la partie discussion.
- Les modalités de contributions techniques à la base de codes seront détaillées prochainement.

## Questions fréquentes

### Pourquoi un nouveau modèle de données DPE-Audit ?

Le modèle de données actuellement disponible souffre d'un manque de lisibilité du fait de sa conception à des fins de contrôle de cohérence. Ce projet repart du besoin des usagers et propose un modèle de données orienté métier : l'état de performance énergétique connu d'un bâtiment ou d'un logement.

### Pourquoi un moteur de performance commun ?

La méthode conventionnelle 3CL détermine les résultats attendus des différents calculs de performance énergétique. 

Par exemple, si la méthode détermine qu'une valeur $Resultat$ est la somme de $a$ et $b$, une donnée DPE-Audit ne peut être valide que si $Resultat = 2$ pour $a = 1$ et $b = 1$. Garantir la fiabilité et la cohérence des données DPE-Audit suppose donc de comparer les données transmises avec les données attendues, et par conséquent d'appliquer les calculs de la méthode 3CL.

Pour le moment seules les données d'entrée sont contrôlées par l'observatoire. Pour reprendre notre exemple, une donnée DPE-Audit est jugée cohérente si $Resultat = 3$ pour $a = 1$ et $b = 1$.

Disposer d'un moteur de calcul commun est tout simplement le seul moyen d'assurer la cohérence des données d'entrée et calculées d'un DPE-Audit.

### Le modèle PCL intègre-t-il les scénarios de travaux ?

Intégrer les scénarios de travaux n'apporte plus d'intérêt dès lors que l'évaluation des performances est centralisée. Pour N scenarios de travaux, nous aurons N simulations des performances mais toujours un seul audit de référence : celui qui atteste du dernier état énergétique connu du bâtiment.

### Le modèle PCL est-il compatible avec les données de l'observatoire DPE-Audit ?

Le modèle PCL enrichit le modèles DPE-Audit, et est par conséquent compatible avec ce dernier.

A l'inverse, certaines données du modèle PCL n'étant pas intégrées dans le modèle DPE-Audit, un travail de reconstitution des données doit être réalisé. 
