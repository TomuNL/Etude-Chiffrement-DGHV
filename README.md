# Chiffrement Complètement Homomorphe DGHV

Implémentation et étude du [schéma de chiffrement complètement homomorphe DGHV](https://link.springer.com/chapter/10.1007/978-3-642-13190-5_2) avec démonstrations pratiques sur le traitement d'images chiffrées.

Pour plus d'informations détaillées sur le projet, veuillez consulter le rapport complet dans le répertoire `rapport/`.

## Structure du Projet

```
bigInt/                   # Bibliothèque de calculs sur entiers de taille arbitraire
homomorphic_encryption/   # Client, serveur et utilitaires de chiffrement/déchiffrement
image_display/            # Scripts de visualisation d'images
image_examples/           # Exemples d'images encodées sur 16x16 bits
rapport/                  # Rapport du projet (format Typst)
```

## Démarrage Rapide

### Prérequis

```bash
sudo apt install libgmp3-dev libjson-c-dev python3
```

### Compilation et Exécution

```bash
# Compiler le projet
cd homomorphic_encryption && make && cd ..

# Lancer la démonstration
python3 fun.py
```

Le script de démonstration effectue les étapes suivantes :
1. Génération des clés de chiffrement
2. Chiffrement des images d'exemple
3. Exécution d'opérations homomorphes (inversion, addition, XOR, multiplication, compression)
4. Déchiffrement et affichage des résultats

## Licence

Projet académique - M1 S2

