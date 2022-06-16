1. `geonature install-packaged-gn-module --build false <path/to/local/module/folder> <MODULE_CODE>`

Si le dossier Node_modules existe dans le frontend du module, ça bloque pour réinstaller le module en question, il faut le supprimer !

5. `geonature update-configuration --build false && geonature generate-frontend-tsconfig && geonature generate-frontend-tsconfig-app && geonature generate-frontend-modules-route`

6. `geonature update-module-configuration <MODULE_CODE>`

* * *

Mettre à jour une branche (module) :
`geonature db upgrade <nom_branche>@head`

Revenir à l'état initial du module :
`geonature db stamp <nom_module>@base`