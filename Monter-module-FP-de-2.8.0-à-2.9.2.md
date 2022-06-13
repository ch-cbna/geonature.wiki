1. Installer le module packagé : 
`geonature install-packaged-gn-module --build false /home/choarau/workspace/geonature/flore_sentinelle/flore_prioritaire gn_module_flore_prioritaire`

2. Si le module existe déjà : `geonature db stamp <ID revision>` , ex : acf3b4dbdbdc
(/home/choarau/workspace/geonature/flore_sentinelle/flore_prioritaire/backend/gn_module_flore_prioritaire/migrations/acf3b4dbdbdc_create_branch_flore_prioritaire.py)

3. Relancer l'installation : 
`geonature install-packaged-gn-module --build false /home/choarau/workspace/geonature/flore_sentinelle/flore_prioritaire gn_module_flore_prioritaire`

4. Rajouter dans le .gitignore : 
```
frontend/node_modules/
frontend/tsconfig.json
```

5. Ajouter dans package.json dans le paramètre "devdependencies" les dépendances (dependencies + devdependencies) du package.json de geonature pour avoir l'autocomplétion dans VSCode.

6. Si dossier Node_modules existe déjà dans module, ça bloque pour réinstaller le module en question, il faut le supprimer du frontend (module) !

7. Créer un lien symbolique
`ln -s path/to/module external_module/{MODULE_CODE}` (pour activer le frontend)
	
