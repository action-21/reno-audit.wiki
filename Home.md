Bienvenu sur le Wiki du projet Simulateur DPE-Audit. Si ce n'est pas encore fait, commencez par lire la [description du projet](https://github.com/renolab/audit).

Pour contribuer:

- Vous pouvez poser vos questions, proposer vos idées ou faire vos remarques dans la partie discussion.
- Les modalités de contributions techniques à la base de codes seront détaillées prochainement.

## Publics concernés

- Propriétaires
- Etudiants
- Auditeurs énergétiques et diagnosticiens
- Accompagnateurs de la rénovation énergétique
- Services de l'État
- Editeurs de logiciels DPE-Audit

## Sources de référence

### Méthode

- [Arrêté du 8 octobre 2021 modifiant la méthode de calcul et les modalités d'établissement du diagnostic de performance énergétique](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000044202205)

  - [Notice explicative](https://www.ecologie.gouv.fr/sites/default/files/documents/notice_DPE.pdf)
  - [Guide à l'attention des diagnostiqueurs](https://rt-re-batiment.developpement-durable.gouv.fr/IMG/pdf/v3_guidedpe.pdf)

- [Arrêté du 31 mars 2021 relatif au diagnostic de performance énergétique pour les bâtiments ou parties de bâtiments à usage d'habitation en France métropolitaine](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000043353335)

- [Arrêté du 15 septembre 2006 relatif au diagnostic de performance énergétique pour les bâtiments existants proposés à la vente en France métropolitaine](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000788395)

#### Arrêtés réseau de chaleur

- [Arrêté du 5 juillet 2024 modifiant l'arrêté du 15 septembre 2006 relatif au diagnostic de performance énergétique pour les bâtiments ou parties de bâtiment autres que d'habitation existants proposés à la vente en France métropolitaine](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000049925781)

- [Arrêté du 16 mars 2023 modifiant l'arrêté du 15 septembre 2006 relatif au diagnostic de performance énergétique pour les bâtiments ou parties de bâtiment autres que d'habitation existants proposés à la vente en France métropolitaine](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000047329716)

- [Arrêté du 21 octobre 2021 modifiant l'arrêté du 15 septembre 2006 relatif au diagnostic de performance énergétique pour les bâtiments existants proposés à la vente en France métropolitaine](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000044336238)

### Modèle

- [Modèle Dpe Audit](https://gitlab.com/observatoire-dpe/observatoire-dpe)

- [Observatoire Dpe Audit](https://observatoire-dpe-audit.ademe.fr/)

- [DPE Logements existants (depuis juillet 2021)](https://data.ademe.fr/datasets/dpe-v2-logements-existants)

- [Audits énergétiques logement existants (depuis le 1 septembre 2023)](https://data.ademe.fr/datasets/audit-opendata)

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

### Le moteur de performance respecte-t-il la méthode 3CL ?

La méthode PCL est une **extension de la méthode 3CL** dans le sens ou elle est une implémentation de l'arrêté du 8 octobre 2021 modifiant la méthode de calcul et les modalités d’établissement du diagnostic de performance énergétique.

Cependant, la méthode 3CL souffre de quelques imprécisions et incohérences auxquelles nous proposons des solutions intégrées au moteur de calcul.