1.  geonature db downgrade <nom_branche>@base
    
2.  pip uninstall <nom_module>
    
3.  Supprimer ligne t_modules
    
4.  Supprimer le lien symbolique dans dossier external_modules
    
5.  geonature update-configuration --build false && geonature generate-frontend-tsconfig && geonature generate-frontend-tsconfig-app && geonature generate-frontend-modules-route
    

* * *

Màj d'une branche (module) :
`geonature db upgrade priority_flora@head`

Revenir à l'état initial du module :
`geonature db stamp priority_flora@base`