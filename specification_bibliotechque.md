# Spécifications des Méthodes

---

## Classe `Utilisateur`

### Méthode `emprunter(exemplaire)`

**Préconditions :**
- `exemplaire` doit être une instance de la classe `Exemplaire`.

**Postconditions :**
- **Si** `exemplaire` est disponible :
    - L'exemplaire est marqué comme emprunté par l'utilisateur.
    - L'exemplaire est ajouté à la liste d'emprunts de l'utilisateur.
    - La disponibilité de l'exemplaire est mise à False.
    - Un message indique que l'utilisateur a emprunté l'exemplaire.
- **Sinon** :
    - Aucune action n'est effectuée.
    - Un message indique que l'exemplaire n'est pas disponible.

### Méthode `retourner(exemplaire)`

**Préconditions :**
- `exemplaire` doit être une instance de la classe `Exemplaire`.

**Postconditions :**
- **Si** `exemplaire` est dans la liste d'emprunts de l'utilisateur :
    - L'exemplaire est marqué comme disponible.
    - L'exemplaire est retiré de la liste d'emprunts de l'utilisateur.
    - Un message indique que l'utilisateur a retourné l'exemplaire.
- **Sinon** :
    - Aucune action n'est effectuée.
    - Un message indique que l'exemplaire n'est pas emprunté par cet utilisateur.

---

## Classe `Exemplaire`

### Méthode `set_disponibilite(disponible)`

**Préconditions :**
- `disponible` doit être de type booléen.

**Postconditions :**
- La disponibilité de l'exemplaire est mise à la valeur de `disponible`.

---

## Classe `Emplacement`

### Méthode `assigner_exemplaire(exemplaire)`

**Préconditions :**
- `exemplaire` doit être une instance de la classe `Exemplaire`.

**Postconditions :**
- L'emplacement est associé à l'exemplaire spécifié.
