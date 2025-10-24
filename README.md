# TP2 – Encapsulation et Association en C++

##  Cours : Programmation Orientée Objet (C++)

###  Objectif général
Ce TP a pour objectif de maîtriser les concepts fondamentaux de la **programmation orientée objet**, notamment :
- L’**encapsulation** (protection et accès contrôlé aux données)
- Les **méthodes d’accès** (getters et setters)
- L’**association** entre classes (relation 1 → 1)
- La **structuration** du code C++ avec des classes claires et bien définies.

---

##   Exercice 1 — Gestion d’un Étudiant

###  Objectif pédagogique
Créer une classe `Etudiant` qui encapsule les données d’un étudiant et permet de calculer sa moyenne.

###  Spécifications techniques

**Attributs privés :**
- `std::string nom`
- `std::string cin`
- `float note1`
- `float note2`
- `float note3`

**Méthodes publiques :**
- `void setNom(std::string)` / `std::string getNom()`
- `void setCin(std::string)` / `std::string getCin()`
- `void setNote1(float)` / `float getNote1()`
- `void setNote2(float)` / `float getNote2()`
- `void setNote3(float)` / `float getNote3()`
- `float calculMoyenne()`
- `void afficher()`

---

## Résultat visuel

<div align="center">
  <img src="image/Exercice1.jpg" alt="Résultat Exercice 1" width="1000"/>
  <p><em>Figure 2 — Résultat Exercice 1</em></p>
</div>

##  Exercice 2 — Association : Étudiant et Filière

## Objectif pédagogique

Mettre en œuvre une association 1–à–1 entre les classes Etudiant et Filiere.

## Spécifications techniques
Classe Etudiant

Attributs : nom, cin, note

## Méthodes :

void setNom(string), string getNom()

void setCin(string), string getCin()

void setNote(float), float getNote()

void afficher()

Classe Filiere

Attributs :

std::string nomFiliere

Etudiant etudiant (association)

## Méthodes :

void setNomFiliere(std::string)

void setEtudiant(Etudiant)

void afficher()
## Résultat visuel

<div align="center">
  <img src="image/Exercice2.jpg" alt="Résultat Exercice 2" width="1000"/>
  <p><em>Figure 2 — Résultat Exercice 2</em></p>
</div>
## Concepts clés abordés

Encapsulation : protéger les données avec private et utiliser get/set pour y accéder.

Association : relation entre deux classes (ici, un étudiant appartient à une filière).

Méthodes d’accès : bonnes pratiques pour modifier et lire les attributs.

Lisibilité et modularité du code : séparation des responsabilités par classe.

## Environnement de développement

Langage : C++ (C++11 ou plus récent)

IDE recommandé : Code::Blocks, Visual Studio Code, ou Eclipse CDT
