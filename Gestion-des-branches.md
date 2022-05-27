**changer de branche avant de faire push**    
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (heure)   
$ git checkout main
 
**je fusionne avec un merge les deux branch**    
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)    
$ git merge heure      

**on vérifie que l'on est bien placé sur la branch main**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)   
$ git branch   
  heure   
* main   

**supprimer la branch heure**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)   
$ git branch -D heure    
Deleted branch heure (was 69f873a).   

**je fais le push bien sur la branch main**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)    
$ git push   

**vérifier que la branche heure est bien supprimée**   
Ceppic@peuplier02 MINGW64 /c/xampp/htdocs/php_cours (main)
$ git branch 
* main


***
**push sur le serveur distant**
git add *
git commit 
git push -u origin nom branch

*** 
**récupère la branche et son contenu**

$ git checkout travaux
