# MLOps Lab 1 – From Notebook to Production-Ready Mini System

# Les étapes :

### Étape 1 : Initialiser la structure du projet

- Crée les dossiers et fichiers de travail :

<img width="792" height="332" alt="etape 1 - 1" src="https://github.com/user-attachments/assets/92490c32-03ed-4885-9432-acd69925dc41" />

<img width="752" height="870" alt="etape 1 - 2" src="https://github.com/user-attachments/assets/a37fef6d-871f-437d-84d6-d5898f9b33af" />

<img width="935" height="662" alt="etape 1 - 3" src="https://github.com/user-attachments/assets/8eab6b7f-5eed-433c-9b23-390e05aa5ddb" />


### Étape 2 : Préparer l'environnement Python

- Création d’un environnement Python reproductible:

<img width="931" height="178" alt="etape 2 - 1" src="https://github.com/user-attachments/assets/1ff6257d-e5ef-41cd-b38f-6f087676e6df" />

- Mise a jour Installation :
<img width="923" height="513" alt="etape 2 - 2" src="https://github.com/user-attachments/assets/65f716bf-b8b4-4b4a-9aba-d3d12b5e7b25" />


### Étape 3 : Générer le dataset

Génération d’un dataset synthétique pour l’entraînement et les tests du modèle.

- le code : generate_data.py
  <img width="622" height="581" alt="etape 3 - data" src="https://github.com/user-attachments/assets/8c57ea3a-e001-483f-91d9-c6e43b1eb177" />


<img width="936" height="417" alt="etape 3 " src="https://github.com/user-attachments/assets/cebe9ee7-6a4b-42a0-9ca4-abeb0ee9ad44" />


### Étape 4 : Préparer les données + Quality Checks

Nettoyage, transformation et validation des données :

- le code prepare_data.py :
  
<img width="695" height="635" alt="etape 4 - prepare" src="https://github.com/user-attachments/assets/d95e9fef-b5ca-4395-b6b3-909fcee53ae4" />


<img width="928" height="497" alt="etape 4" src="https://github.com/user-attachments/assets/46cfe9ba-8d34-4663-95e7-3252c826ca52" />


### Étape 5 : Entraîner, versionner et valider le modèle
- le code train.py :
<img width="696" height="636" alt="etape 5 - train" src="https://github.com/user-attachments/assets/80fd85d1-d847-4452-a207-2d84bd14c5d7" />

<img width="943" height="581" alt="etape 5" src="https://github.com/user-attachments/assets/7b8e5f20-8c51-4205-8fcc-c0c7a712abe8" />


### Étape 6 : Inspecter la registry et le modèle courant

- le code evaluate.py
<img width="655" height="727" alt="etape 6 - eval" src="https://github.com/user-attachments/assets/3f9200cd-a23c-4547-a520-2b6eae279eb7" />
<img width="942" height="657" alt="etape 6" src="https://github.com/user-attachments/assets/cd77fdf4-0d8d-4f3e-a0aa-ef81eb6e2896" />


### Étape 7 : Créer une API /predict qui utilise le modèle courant

- le code api.py
  <img width="725" height="736" alt="etape 7 - api" src="https://github.com/user-attachments/assets/2bffecf6-7b8f-41f6-9abb-53ef125b5bfa" />

- predict 1 :
 <img width="921" height="636" alt="etape 7 - predict 1" src="https://github.com/user-attachments/assets/dd311389-bb4f-4325-88b7-1a5e723f6519" />
- predict 2 :
  <img width="933" height="645" alt="etape 7 - predict 2" src="https://github.com/user-attachments/assets/06c8ae2e-949e-446d-ab08-ec8c34aa45ae" />

- API responses :
  <img width="941" height="332" alt="etape 7 - api responses" src="https://github.com/user-attachments/assets/49fe6a9c-8b44-42db-aeec-266055518652" />

- le Log file :
  <img width="1107" height="487" alt="etape 7 - logfile" src="https://github.com/user-attachments/assets/8b2ec9fc-cf5f-4454-bb26-467b062d0bbc" />


### Étape 8 : Détecter une dérive des données via les logs

- Analyse des logs evec le code : 
<img width="863" height="695" alt="etape 8 - drift" src="https://github.com/user-attachments/assets/8c58ec69-148e-4ea8-9751-8ac50211cf21" />

- résultat : aucun drift 

<img width="955" height="241" alt="etape 8 " src="https://github.com/user-attachments/assets/7c3a70b1-8322-4126-a7b1-a0559b6c33b4" />


### Étape 9 : Gérer les versions du modèle et revenir en arrière

- reentainement :
  <img width="943" height="607" alt="etape 9 - retrain " src="https://github.com/user-attachments/assets/c4426fea-fab7-4c5a-87bc-0bd47c7ae80f" />

- le code rollback.py
 <img width="968" height="740" alt="etape 9 - rollback" src="https://github.com/user-attachments/assets/750b9663-2d2b-4796-922b-d5ded8f7b84c" />

- resultat :
  <img width="937" height="178" alt="etape 9" src="https://github.com/user-attachments/assets/53586003-ca87-45f0-be32-180e0c305982" />


- Capacité à :

* changer le modèle actif
* revenir à une version précédente
* assurer la continuité du service

## Résultat du TP:

À la fin de ce lab, nous disposons :

* d’un modèle ML versionné
* d’une API fonctionnelle
* d’un système capable de détecter la dérive
* d’un mini pipeline MLOps prêt pour la production


## Made by:

**Salma Lidame**
AI Engineer
