1.  `geonature db downgrade <nom_branche>@base`
    
2.  `pip uninstall <nom_module>`
    
3.  Supprimer ligne relative au module dans **gn_commons.t_modules**
    
4.  Supprimer le lien symbolique du module dans le dossier : 
- **geonature/external_modules**
- **geonature/frontend/src/external_assets/**
    
5.  `geonature update-configuration --build false && geonature generate-frontend-tsconfig && geonature generate-frontend-tsconfig-app && geonature generate-frontend-modules-route`
    

* * *

Mettre à jour une branche (module) :
`geonature db upgrade <nom_branche>@head`

Revenir à l'état initial du module :
`geonature db stamp <nom_module>@base`