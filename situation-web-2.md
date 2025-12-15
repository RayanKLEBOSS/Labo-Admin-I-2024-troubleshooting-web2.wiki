
# troubleshooting WEB

- Auteur(s) : Kinet Rayan 
- Date : 15 décembre 2025
- Usage des IAGs : aucun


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
<img width="1200" height="750" alt="image" src="https://github.com/user-attachments/assets/0c610ce5-670d-4c62-ad32-1eb7faa7543b" />

- Pour vérifier le bug, faut aller dans le pc de direction et j'utilise la commande links http://www.woodytoys.lab.
<img width="802" height="167" alt="Capture d&#39;écran 2025-12-15 140403" src="https://github.com/user-attachments/assets/ca242601-ddab-4f39-8ef4-34b5b883f217" />

  * le links à échouer.
## 2. Collecte des symptômes

## listes des outils 
- Wireshark
- netstat -nltpu
- ps -A
- links
- nano







## 3. Identification et description du problème





## 4. Proposition de solution
