# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité
Présent au cours du 11 Décembre à 14h

Nom et prénom : Sihali Makikilia
Adresse e-mail (université) : makikilia.sihali@etu.univ-tlse2.fr
Année : [x] M1    [ ] M2
Groupe de TD (si connu) :

## 2. Parcours
Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : Licence Informatique, option Intelligence Artificielle, INU Champollion (Albi), 2026
Parcours précédent en informatique (formation, stages, alternance) : Licence informatique (programmation, algorithmique, bases de données, IA, programmation fonctionnelle en OCaml). Stage de data analyst (mai à août) : analyse de données, tableaux de bord. Alternance actuelle dans le cadre du Master.
Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [ ] Oui    [x] Non
Si oui, durée et type de poste : Pas de poste de développeuse à proprement parler ; mon expérience en entreprise porte sur la data et l'outillage (scripts, tableaux de bord, automatisation).
Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : Grand groupe industriel, service de transformation digitale.
Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? : Pas de contrainte particulière. Les supports et exercices disponibles sur le dépôt m'aident à rattraper pendant les périodes en entreprise.

## 3. Langages et outils

Niveau par domaine. Indiquez votre niveau dans chaque domaine : 0 = jamais utilisé, 1 = notions, 2 = pratique régulière, 3 = à l'aise, je peux enseigner.
Domaine	Niveau (0-3)	Commentaire
Programmation orientée objet	2	Vue en licence (Java, Python)
Java	2	Vu en licence
C# / .NET	0	
TypeScript / JavaScript	1	Notions ; projet de transpileur Python vers JavaScript
Python	2	Pandas, NumPy, Scikit-learn, scripts data
Tests unitaires	1	Notions (JUnit)
TDD (développement piloté par les tests)	1	Notions
Git et travail en équipe	2	GitHub, GitLab, projets en binôme
Docker / conteneurs	1	Notions
API REST / HTTP	1	Notions
UML et modélisation	2	Diagrammes de classes et de cas d'utilisation en licence ; modèle en étoile
Bases de données relationnelles	2	SQL, modélisation
Messagerie (RabbitMQ, Kafka, ou équivalent)	0	
Cloud (AWS, Azure, GCP, ou équivalent)	1	Formation AWS en cours
Autres langages ou outils. Ajoutez ceux que vous utilisez.
Langage ou outil	Niveau (0-3)	Commentaire
SQL	2	Requêtes, jointures, modélisation
Power BI (DAX, Power Query)	2	Tableaux de bord, ETL, modèle en étoile
OCaml	2	Programmation fonctionnelle, typage, projet de transpileur (Menhir, Dune)

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… |      peu                         |   cours licence                          |
   | Injection de dépendances / inversion de contrôle                           |        peu                       |    cours licence                         |
   | Architecture en couches, MVC                                               |        oui                       |      projet en licence                       |
   | Monolithe modulaire                                                        |                               |                             |
   | Architecture hexagonale (ports et adaptateurs)                             |                               |                             |
   | Vertical Slice Architecture                                                |                               |                             |
   | CQRS                                                                       |                               |                             |
   | Event sourcing                                                             |                               |                             |
   | Architectures événementielles, bus de messages                             |                               |                             |
   | Principes SOLID                                                            |                               |                             |
   | Clean code                                                                 |                               |                             |
   | Pyramide de tests, tests d'architecture                                    |                               |                             |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
Réponse : En licence, j'ai co-développé un transpileur qui convertit du Python annoté en JavaScript (analyse syntaxique avec Menhir, typage, génération de code avec PPrint).
Langage :
Réponse : OCaml.
Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
Réponse : Quelques milliers de lignes, projet en binôme.
Ce qui vous a posé problème :
Réponse : Organiser le code en plusieurs étapes (analyse, typage, génération) et le tester correctement au fur et à mesure.

## 6. Usage de l'IA

Cochez les cases avec un x ([x]). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
[ ] Jamais
[ ] Parfois
[ ] Souvent
[x] Tous les jours
Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
Réponse : Pour comprendre : me faire réexpliquer une notion de cours autrement, ou m'expliquer un message d'erreur. Le travail rendu, je le fais moi-même.
Dans le développement logiciel, que faites-vous avec l'IA ?
[ ] Compléter du code
[ ] Générer des fonctions ou des classes
[ ] Écrire des tests
[ ] Refactorer
[x] Expliquer du code existant
[ ] Déboguer
[ ] Utiliser un agent de codage autonome
[ ] Rien de tout cela
Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
Réponse : Oui. Un outil d'IA est fourni en interne et il y a des règles de confidentialité : on ne met pas de données internes dans des outils non autorisés.
Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
Réponse : Je ne reprends pas de code généré par une IA. Je m'en sers seulement pour comprendre du code ou une notion, et je vérifie l'explication avec le cours ou la documentation officielle.
Un exemple où l'IA vous a fait gagner du temps :
Réponse : Pour comprendre plus vite un message d'erreur ou un morceau de code que je ne connaissais pas.
Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
Réponse : Quand son explication ne correspondait pas à la version de l'outil utilisée en TP : j'ai dû revérifier dans la documentation.
Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
Réponse : Une partie du code « standard » sera générée. Le travail se déplacera vers la conception, la relecture, les tests et la validation de ce que produit l'IA, ainsi que vers la compréhension du besoin métier.
Quelles compétences deviennent plus importantes, lesquelles moins ?
Réponse : Plus importantes : architecture, tests, relecture de code, sécurité, esprit critique, compréhension du métier. Moins importantes : écrire à la main du code répétitif et retenir la syntaxe par cœur.
Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
[x] Oui
[ ] Non
[ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 :
  - Attente 2 :
  - Attente 3 :
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse :
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse :
- Un sujet que vous voudriez éviter :
  - Réponse :
- Préférez-vous des exercices plutôt :
  - [ ] en binôme
  - [ ] seul
  - [ ] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse :
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse :

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
