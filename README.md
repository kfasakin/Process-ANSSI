# 🛡️ Active Directory Hardening & Security Q&A

> Une liste de questions techniques couvrant le Hardening AD, le modèle de Tiering, MITRE ATT&CK et la sécurité défensive.

## 📋 Table des matières
1. [Hardening & Architecture AD](#1-hardening--architecture-ad)
2. [Bastion & Infrastructure](#2-bastion--infrastructure)
3. [Surveillance, MITRE & Outils](#3-surveillance-mitre--outils)
4. [Technique & Configuration](#4-technique--configuration)

---

### 1. Hardening & Architecture AD

<details>
<summary><b>1. Quelle est la principale fonction du hardening Active Directory ?</b></summary>
<br>
La fonction principale est la <b>réduction de la surface d'attaque</b>. Cela consiste à sécuriser les configurations par défaut (souvent permissives), limiter les privilèges (Moindre Privilège) et désactiver les fonctionnalités obsolètes pour empêcher les compromissions et l'escalade de privilèges.
</details>

<details>
<summary><b>2. Dans le modèle de Tiering AD, combien de niveaux (Tiers) sont généralement définis ?</b></summary>
<br>
Le modèle standard de Microsoft définit <b>3 niveaux principaux</b> :
<ul>
<li><b>Tier 0 :</b> Contrôleurs de domaine et gestion des identités (Zone la plus critique).</li>
<li><b>Tier 1 :</b> Serveurs d'application et de données (Serveurs membres).</li>
<li><b>Tier 2 :</b> Postes de travail et périphériques utilisateurs.</li>
</ul>
</details>

<details>
<summary><b>3. Quel logon type représente une connexion interactive directe sur une machine ?</b></summary>
<br>
Il s'agit du <b>Logon Type 2</b> (Interactive). C'est ce qui est généré lorsqu'un utilisateur se connecte physiquement au clavier/écran de la machine.
</details>

<details>
<summary><b>4. Quelle GPO permet de configurer les stratégies de mots de passe dans un domaine ?</b></summary>
<br>
C'est traditionnellement la <b>Default Domain Policy</b>.<br>
<i>Note : Pour cibler des groupes spécifiques (ex: admins), on utilise les <b>FGPP (Fine-Grained Password Policies)</b> via l'Active Directory Administrative Center.</i>
</details>

<details>
<summary><b>12. Quelle pratique de hardening AD est recommandée pour les comptes administrateurs ?</b></summary>
<br>
L'utilisation de <b>comptes dédiés</b> (distincts du compte bureautique quotidien), protégés par une authentification forte (MFA/Smart Card) et restreints au Tier spécifique qu'ils administrent.
</details>

<details>
<summary><b>14. Quelle est une vulnérabilité courante exploitée lors du hardening insuffisant d'AD ?</b></summary>
<br>
Les protocoles <b>LLMNR/NBT-NS</b> activés par défaut (attaques de type Poisoning/Responder) ou le <b>Kerberoasting</b> (comptes de service avec mots de passe faibles).
</details>

<details>
<summary><b>17. Quel principe du Tiering Model interdit les connexions de Tier 0 vers Tier 2 ?</b></summary>
<br>
Le principe de <b>prévention de la contamination croisée</b> (Clean Source). Un administrateur Tier 0 ne doit jamais exposer ses identifiants sur une machine de moindre confiance (Tier 2).
</details>

<details>
<summary><b>20. Pourquoi est-il recommandé d'utiliser LAPS dans le hardening AD ?</b></summary>
<br>
<b>LAPS (Local Administrator Password Solution)</b> génère un mot de passe administrateur local unique et aléatoire pour chaque machine, empêchant ainsi les mouvements latéraux via l'utilisation d'un même mot de passe local sur tout le parc.
</details>

---

### 2. Bastion & Infrastructure

<details>
<summary><b>6. Quel est l'objectif principal d'un bastion (serveur de rebond) ?</b></summary>
<br>
Isoler l'administration et servir de point de contrôle unique. Il permet de tracer, enregistrer et filtrer les connexions vers les infrastructures critiques.
</details>

<details>
<summary><b>7. Qu'est-ce qu'une rupture protocolaire dans le contexte d'un bastion ?</b></summary>
<br>
Le bastion termine la session entrante (ex: RDP) et initie une nouvelle session vers la cible. Cela empêche le tunneling direct d'exploits à travers le protocole.
</details>

<details>
<summary><b>8. Dans le Tiering Model, quel Tier contient les DC ?</b></summary>
<br>
Les contrôleurs de domaine (DC) appartiennent au <b>Tier 0</b>.
</details>

<details>
<summary><b>15. Quel avantage offre la rupture protocolaire dans un bastion ?</b></summary>
<br>
Elle garantit l'<b>étanchéité</b> entre le poste admin et le serveur cible, empêchant par exemple le mappage automatique des disques locaux ou du presse-papier (vecteurs de propagation de malwares).
</details>

---

### 3. Surveillance, MITRE & Outils

<details>
<summary><b>5. Dans MITRE ATT&CK, que signifie TTP ?</b></summary>
<br>
<b>Tactics, Techniques, and Procedures</b>. Cela décrit le comportement de l'attaquant.
</details>

<details>
<summary><b>9. Quelle commande PowerShell permet de lister toutes les GPO d'un domaine ?</b></summary>
<br>
<code>Get-GPO -All</code>
</details>

<details>
<summary><b>10. Dans MITRE ATT&CK, quelle tactique décrit l'objectif d'obtenir un accès initial ?</b></summary>
<br>
<b>TA0001 : Initial Access</b>.
</details>

<details>
<summary><b>11. Quel logon type est utilisé lors d'une connexion via RDP ?</b></summary>
<br>
<b>Logon Type 10</b> (RemoteInteractive).
</details>

<details>
<summary><b>13. Dans CTI, à quoi sert la matrice MITRE ATT&CK ?</b></summary>
<br>
Elle sert de base de connaissances commune pour mapper les comportements des attaquants, analyser les lacunes défensives et attribuer les attaques (Threat Intelligence).
</details>

<details>
<summary><b>18. Dans MITRE ATT&CK, quelle technique correspond à 'Pass-the-Hash' ?</b></summary>
<br>
Sous-technique <b>T1550.002</b> (Use Alternate Authentication Material: Pass the Hash).
</details>

<details>
<summary><b>19. Quel outil Microsoft permet d'analyser et de détecter les faiblesses de hardening AD ?</b></summary>
<br>
<b>Microsoft Defender for Identity</b> (surveillance continue) ou le <b>Best Practices Analyzer (BPA)</b>. Dans l'industrie, <b>PingCastle</b> est également un standard pour l'audit.
</details>

---

### 4. Technique & Configuration

<details>
<summary><b>16. Dans une GPO, où configure-t-on les scripts de démarrage de machine ?</b></summary>
<br>
<code>Configuration ordinateur > Stratégies > Paramètres Windows > Scripts (démarrage/arrêt)</code>
</details>

<details>
<summary><b>21. Quel attribut d'un DC permet de savoir s'il est défini comme irrécupérable?</b></summary>
<br>
Le système se base sur la durée définie par l'attribut <code>tombstoneLifetime</code>. Si un DC ne réplique pas au-delà de cette durée, il est considéré comme obsolète (risque de <i>Lingering Objects</i>).
</details>
