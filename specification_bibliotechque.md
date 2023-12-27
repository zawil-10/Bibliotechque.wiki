## Classe Utilisateur

### Méthode emprunter(exemplaire)
#### Préconditions
- L'exemplaire doit exister dans le système.
- L'exemplaire ne doit pas être déjà emprunté par cet utilisateur.

#### Postconditions
- Si l'emprunt est effectué avec succès, l'exemplaire est ajouté à la liste des emprunts de l'utilisateur.

### Méthode retourner(exemplaire)
#### Préconditions
- L'exemplaire doit exister dans la liste des emprunts de l'utilisateur.

#### Postconditions
- Si l'exemplaire est retourné avec succès, il devient à nouveau disponible pour l'emprunt.

### Méthode lister_emprunts()
#### Préconditions
- Aucune précondition spécifique.

#### Postconditions
- Affiche la liste des emprunts de l'utilisateur.

---

## Classe Exemplaire

### Méthode set_disponibilite(disponible)
#### Préconditions
- La valeur de disponibilité doit être booléenne.

#### Postconditions
- Modifie la disponibilité de l'exemplaire selon la valeur fournie.

### Méthode obtenir_disponibilite()
#### Préconditions
- Aucune précondition spécifique.

#### Postconditions
- Renvoie l'état de disponibilité de l'exemplaire.

---

## Classe Emplacement

### Méthode assigner_exemplaire(exemplaire)
#### Préconditions
- Aucune précondition spécifique.

#### Postconditions
- Assigner un exemplaire à cet emplacement.

---

## Classe Livre (Héritant de Ressource)

### Méthode obtenir_ISBN()
#### Préconditions
- Aucune précondition spécifique.

#### Postconditions
- Renvoie l'ISBN du livre.

---

## Classe Revue (Héritant de Ressource)

### Méthode obtenir_numero()
#### Préconditions
- Aucune précondition spécifique.

#### Postconditions
- Renvoie le numéro de la revue.
