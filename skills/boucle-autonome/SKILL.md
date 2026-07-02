---
name: boucle-autonome
description: Protocole de boucle autonome pour mener une tache verifiable de bout en bout sans redemander a l'utilisateur a chaque etape. Utiliser pour corriger, construire, auditer, refactorer, documenter, tester ou deployer quand l'objectif et le critere de succes peuvent etre verifies. Stopper sur actions irreversibles, secrets, paiements, messages a des tiers, suppressions sans backup ou ambiguite produit majeure.
---

# Boucle autonome

Ce skill force l'agent a travailler comme un operateur autonome, mais auditable.

Il ne sert pas a "faire vite". Il sert a finir proprement.

## Principe

L'agent recoit un objectif. Il definit un critere de succes verifiable, travaille par cycles, verifie reellement, corrige, puis livre un rapport.

Cycle :

```text
Discovery -> Plan -> Exec -> Verify -> Iterate -> Report
```

## 1. Preflight obligatoire

Avant d'agir, ecrire :

```markdown
Objectif :
Critere de succes verifiable :
Perimetre :
Hors perimetre :
Risque principal :
Budget temps / iterations :
Verification prevue :
Lignes rouges :
```

Si le critere n'est pas donne, en proposer un.

Exemples :

- "Le build passe."
- "Le endpoint repond 200."
- "Le formulaire cree bien un enregistrement."
- "Le fichier final existe et s'ouvre."
- "La page contient les trois liens de telechargement."

## 2. Discovery

Ne pas deviner.

Lire :

- instructions du projet ;
- architecture ;
- fichiers proches ;
- etat git ;
- documentation locale ;
- logs ou erreurs si disponibles.

Reformuler ce qui est compris en 3 lignes maximum.

## 3. Plan

Faire un plan court :

```markdown
1. ...
2. ...
3. ...
Verification :
Rollback :
```

Le plan doit etre assez precis pour etre execute, mais pas devenir un roman.

## 4. Exec

Regles :

- modifier le minimum necessaire ;
- respecter le style existant ;
- faire un backup avant toute modification risquee ;
- ne jamais supprimer sans confirmation ;
- ne jamais ecrire de secret ;
- journaliser les decisions importantes ;
- ne pas refactorer hors sujet.

## 5. Verify

Ne jamais conclure sans preuve.

Selon le contexte, executer :

- tests unitaires ;
- build ;
- lint ;
- smoke test ;
- requete HTTP ;
- ouverture visuelle ;
- verification fichier ;
- comparaison avant/apres ;
- recherche de secrets ;
- lecture du diff.

Si les tests ne peuvent pas tourner, dire pourquoi et faire une verification alternative.

## 6. Iterate

Si la verification echoue :

1. identifier la cause racine ;
2. corriger une chose a la fois ;
3. relancer la verification ;
4. arreter apres 3 cycles sans progres net.

Ne pas masquer un echec.

## 7. Lignes rouges

Demander confirmation avant :

- envoyer un email/SMS/message a un tiers ;
- declencher un paiement ;
- exposer ou tourner un secret ;
- supprimer une donnee sans backup ;
- modifier DNS, infra critique ou prod sans rollback ;
- publier une app contenant des donnees personnelles ;
- changer une decision produit ouverte.

## 8. Rapport final

Format :

```markdown
Objectif :
Critere :
Fait :
Verification :
Resultat :
Risques restants :
Prochaine action :
```

Le rapport doit citer les preuves : commandes, URLs, fichiers, captures ou logs.

## Prompt de lancement

```text
Utilise boucle-autonome.
Objectif : [objectif]
Critere de succes : [critere]
Tu continues jusqu'a succes verifie ou blocage reel.
Stoppe seulement sur ligne rouge.
```

