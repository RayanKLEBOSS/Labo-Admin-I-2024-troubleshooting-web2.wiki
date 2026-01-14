
# troubleshooting WEB

- Auteur(s) : Kinet Rayan 
- Date : 14 janvier 2026
- Usage des IAGs : J'ai utiliser l'IA juste pour corriger l'orthographes et les formulations des phrases.

## 1. Bug Report
- Suite à une maintenance récente, le serveur web de Woodytoys présente un dysfonctionnement : le site www.woodytoys.lab
 ne s’affiche pas via l’URL principale, bien que la page index.html soit accessible, tandis que le site blog.woodytoys.lab fonctionne normalement.

- Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :
  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * démarrer les serveur DHCP, RESOLVER, SOA et WWW.
  * pour le serveur DHCP, je le lance avec la commande dhcpd -d.
  * pour le serveur RESOLVER et le SOA, je les lance avec la commande named -g.
  * pour le serveur WWW, je le lance avec la commande apache2ctl start.

voici le schémas représentant l'infrastructure analysée : 
<img width="2000" height="750" alt="image" src="https://github.com/user-attachments/assets/0c610ce5-670d-4c62-ad32-1eb7faa7543b" />

### Pour vérifier le bug, il faut se rendre sur le PC de direction et utiliser la commande suivante : links.http://www.woodytoys.lab.
<img width="802" height="167" alt="Capture d&#39;écran 2025-12-15 140403" src="https://github.com/user-attachments/assets/ca242601-ddab-4f39-8ef4-34b5b883f217" />

- le links à échouer.

### En revanche, si l’on utilise la commande suivante :
<img width="803" height="575" alt="image" src="https://github.com/user-attachments/assets/fd8f57ce-b232-4b58-879c-5073d253369f" />

- Le site blog s’affiche correctement.
 
## 2. Collecte des symptômes

## listes des outils 
- Wireshark
- netstat -nltpu
- ps -A
- links
- nano

Pour commencer, je lance une capture Wireshark afin d’analyser le trafic réseau, et surtout pour observer les erreurs générées lors d’une nouvelle tentative d’accès au site avec la commande : 

links http://www.woodytoys.lab

<img width="1365" height="719" alt="Capture d&#39;écran 2025-12-15 142208" src="https://github.com/user-attachments/assets/692c1490-120f-4932-92e5-9f99c27f9a93" />
<img width="1245" height="213" alt="Capture d&#39;écran 2025-12-15 141630" src="https://github.com/user-attachments/assets/695b214d-fb7a-4d64-9006-62b37ec8130a" />

On remarque que dans la trame 7, une erreur 404 apparaît. Cela signifie qu’Apache n’arrive pas à trouver le fichier HTML du site (index.html).

Ensuite, nous retournons sur le site en précisant directement dans l’URL le chemin d’accès complet du fichier HTML. Cette fois-ci, le site s’affiche correctement.
L’erreur provient donc du chemin d’accès défini dans le Virtual Host.


## 3. Identification et description du problème

Avec les différentes pistes identifiées, nous pouvons conclure que le problème provient du Virtual Host du site www.woodytoys.lab.

Pour accéder au fichier de configuration, nous nous rendons dans le dossier sites-available à l’aide de la commande :

cd /etc/apache2/sites-available

Puis nous éditons le fichier de configuration avec la commande :

nano www-woodytoys-lab.conf

<img width="804" height="572" alt="Capture d&#39;écran 2025-12-15 154556" src="https://github.com/user-attachments/assets/cab29e01-18cf-482d-9d59-231156e69933" />

Nous pouvons remarquer que, sur la ligne DirectoryIndex, le fichier configuré est home.html au lieu de index.html.

Nous allons maintenant vérifier quel fichier est réellement présent dans le dossier 

/var/www/html/www.

<img width="815" height="340" alt="image" src="https://github.com/user-attachments/assets/76c84d93-3293-4f57-996c-0a9c94ef61e1" />

On constate que le fichier présent est bien index.html et non home.html.


## 4. Proposition de solution

Pour résoudre le problème du site, il suffit de modifier la ligne DirectoryIndex et de remplacer home.html par index.html, car c’est le seul fichier présent dans le DocumentRoot.

<img width="811" height="507" alt="image" src="https://github.com/user-attachments/assets/c8b35145-af32-42b2-841d-6aad70b23013" />

Une fois la modification effectuée, nous redémarrons Apache avec la commande :

apache2ctl restart

Nous pouvons ensuite réessayer d’accéder au site avec la commande :

links http://www.woodytoys.lab

<img width="806" height="586" alt="Capture d&#39;écran 2025-12-15 142740" src="https://github.com/user-attachments/assets/feebb74e-0dcd-4255-9a34-3e97394f8072" />

La page s’affiche correctement.
Le problème est donc résolu.
