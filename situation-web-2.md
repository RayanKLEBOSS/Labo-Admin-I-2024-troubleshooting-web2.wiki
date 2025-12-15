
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
<img width="1850" height="870" alt="image" src="https://github.com/user-attachments/assets/0c610ce5-670d-4c62-ad32-1eb7faa7543b" />


## 2. Collecte des symptômes






## 3. Identification et description du problème





## 4. Proposition de solution
