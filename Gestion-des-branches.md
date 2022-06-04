![Gestion des branches](C:\CEPPIC\cours\git\illustrations\01 Git branch.svg)
**Créer une branch**    
**git branch**   nom de la nouvelle branche    

Le but de **checkout** est de mettre à jour le répertoire de travail ou de changer de branches.  
**git checkout** nom de la nouvelle branche    
 
Permet de créer une nouvelle branche et se placer directement dessus.   ![Gestion des branches](C:\CEPPIC\cours\git\illustrations\01 Git branch.svg)
**git checkout -b** nom de la nouvelle branche  

**switch** permet de changer de branches    
**git switch** nom de la nouvelle branche    
***


### **Changer de branche avant de faire push**    
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (heure)   
**$ git checkout** main
 
### **Je fusionne avec un merge les deux branch**    
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)    
**$ git merge** heure      

### **On vérifie que l'on est bien placé sur la branch main**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)   
**$ git branch**   
  heure   
* main   

### **Supprimer la branch heure**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)   
**$ git branch -D **heure    
Deleted branch heure (was 69f873a).   

### **Je fais le push bien sur la branch main**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)    
**$ git push**   

### **Vérifier que la branche heure est bien supprimée**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)
**$ git branch** 
* main


***
### **push sur le serveur distant**
**git add ***
**git commit** -m"texte descriptif"
**git push -u origin** nom branch

*** 
### **Récupérer la branche et son contenu**

**$ git checkout** travaux
