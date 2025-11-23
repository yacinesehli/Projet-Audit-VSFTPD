#  Audit de Sécurité : Exploitation de VSFTPD (Metasploitable 2)

**Auteur :** Yacine SEHLI  
**Type :** Test d'Intrusion (Penetration Testing) / Boîte Grise  
**Cible :** Metasploitable 2 (VM)  
**Vulnérabilité :** VSFTPD v2.3.4 Backdoor (CVE-2011-2523)

---

##  Description du Projet
Ce projet documente l'exploitation d'une vulnérabilité critique de type **Backdoor** présente dans le service FTP de la machine Metasploitable 2. L'objectif était de démontrer la faisabilité d'une intrusion et d'obtenir une élévation de privilèges jusqu'au niveau **Root**.

Ce laboratoire a été réalisé dans un environnement virtuel sécurisé et isolé.

##  Outils Utilisés
* **Attaquant :** Kali Linux (VirtualBox)
* **Cible :** Metasploitable 2 (VirtualBox)
* **Scanner :** Nmap
* **Framework d'Exploitation :** Metasploit Framework
* **Rapport :** LaTeX

##  Méthodologie (Résumé)
1.  **Préparation :** Configuration d'un réseau *Host-Only* pour isoler les machines.
2.  **Reconnaissance :** Scan Nmap révélant le port 21 ouvert et la version `vsftpd 2.3.4`.
3.  **Exploitation :** Utilisation du module `exploit/unix/ftp/vsftpd_234_backdoor` de Metasploit.
4.  **Post-Exploitation :** Obtention d'un shell Root et extraction de preuves (`/etc/passwd`).

##  Contenu du Dépôt
* `Rapport_Audit_VSFTPD.pdf` : Le rapport complet et détaillé généré en LaTeX.
* `src/` : Le code source LaTeX du rapport.
* `evidence/` : Les captures d'écran prouvant l'exploitation.

##  Disclaimer (Avertissement Éthique)
Ce projet a été réalisé à des fins purement **éducatives** dans un environnement de laboratoire isolé et légal. L'utilisation de ces techniques sur des systèmes sans autorisation explicite est illégale.

---
*Projet réalisé dans le cadre de mon apprentissage en Cybersécurité.*