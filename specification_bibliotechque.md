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
#### Postconditions
- Renvoie l'état de disponibilité de l'exemplaire.
