# Hardening & Infrastructure as Code (IaC) : Déploiement Hybride Sécurisé

Projet d'architecture, d'automatisation et de durcissement (*hardening*) d'une infrastructure d'entreprise mixte Windows/Linux[cite: 1]. Ce dépôt rassemble le code d'orchestration Ansible, les politiques de contrôle d'accès Active Directory (IAM), la sécurisation cryptographique locale et les schémas d'assurance résilience Veeam Backup & Replication[cite: 1, 2].

---

## 🏗️ Architecture Réseau Réduite (Sandbox d'Audit)

L'environnement de simulation et d'audit repose sur un adressage statique dans le sous-réseau `192.168.10.0/24`[cite: 1] :
* **Nœud de Contrôle Ansible** (`SRV-ENTERPRISE-ANSIBLE` - `192.168.10.20`) : Serveur Ubuntu LTS pilotant le déploiement multi-plateforme[cite: 1].
* **Contrôleur de Domaine & Stockage** (`SRV-ENTERPRISE-AD` - `192.168.10.10`) : Windows Server hébergeant AD DS, DNS, DHCP, les partages administratifs SMB et le serveur Veeam Backup & Replication v12[cite: 1].
* **Stations Clients** : Parc hétérogène composé de machines Windows 11 Professionnel (`CLT-WIN` - `192.168.10.30`) et Ubuntu (`CLT-UBUNTU` - `192.168.10.40`)[cite: 1].

---

## 🛡️ Hardening, IAM & Orchestration (IaC)

### 1. Identity & Access Management (AD DS)
* **Modèle AGDLP** : Implémentation stricte via Ansible[cite: 1]. Les collaborateurs sont isolés dans des Groupes Globaux (GG) par pôle métier, imbriqués dans des Groupes de Domaine Local (DL) porteurs des privilèges techniques[cite: 1].
* **Règle du Moindre Privilège NTFS** : Désactivation de l'héritage NTFS et purge complète du groupe "Tout le monde" sur les partages réseau sensibles[cite: 1]. L'accès est verrouillé par défaut (*Deny by Default*) et accordé de manière exclusive aux groupes `DL_` requis[cite: 1].
* **Fine-Grained Password Policy (FGPP)** : Déploiement d'un objet PSO (Password Settings Object) dissocié de la politique globale pour durcir la baseline de sécurité[cite: 1]. Il impose une longueur minimale de 12 caractères complexes, l'interdiction du chiffrement réversible et une rotation forcée tous les 120 jours[cite: 1].
* **Mitigation Brute-Force** : Seuil de verrouillage de compte paramétré à 5 tentatives infructueuses sur une fenêtre d'observation de 15 minutes pour casser la viabilité des attaques automatisées de type *Password Spraying*[cite: 1].

### 2. Automatisation (Ansible Core)
* **Modularité et Idempotence** : Utilisation d'un rôle structuré en tâches atomiques (`01_ad_bootstrap.yml`, `02_user_provisioning.yml`, `03_share_management.yml`, `04_agdlp_permissions.yml`) pour faciliter la maintenance et l'audit continu[cite: 1].
* **Hardening Ansible Vault** : Protection au repos des variables sensibles (mots de passe de provisionnement, secrets d'administration WinRM/SSH) via chiffrement symétrique AES-256 intégré au cycle d'exécution IaC[cite: 1].
* **Sondes de Conformité Déployées** :
  * *Sonde Windows (PowerShell)* : Analyse de registre (`HKLM:\Software\Microsoft...`) pour identifier les binaires hors périmètre métier et export CSV immédiat vers un partage d'audit restreint[cite: 1].
  * *Sonde Linux POSIX (Python)* : Évaluation d'intégrité par masquage binaire et opérations logiques bit à bit (`os.stat().st_mode & stat.S_IROTH`) sur les fichiers système critiques (`/etc/shadow`, clés SSH privées) afin de lever des alertes sur les dérives de privilèges[cite: 1].

### 3. Protection Cryptographique des Données sensibles (At-Rest)
* **Chiffrement Transparent Zero-Knowledge** : Stockage des actifs critiques sur un volume réseau chiffré via Cryptomator (AES-256 et HMAC-SHA256 pour prévenir l'altération de métadonnées)[cite: 1]. Même en cas de compromission complète de l'hôte AD ou d'exfiltration physique de disque, les données de la voûte restent hermétiques[cite: 1].
* **Gestion Avancée des Mots de Passe Maîtres** : Centralisation des secrets d'infrastructure dans un coffre KeePass hors-ligne renforcé par l'algorithme de dérivation de clé Argon2id (dimensionné pour résister aux attaques massives par GPU/ASIC)[cite: 1].

---

## 💾 Résilience & Sauvegarde (Veeam B&R v12)

Le plan de continuité d'activité s'appuie sur une politique d'isolation réseau et l'application stricte de la règle de sauvegarde 3-2-1 pour couvrir une volumétrie cible de 42 To[cite: 2].

### 1. Vecteurs de Transport et Isolation des Flux
* **Flux VSS Windows** (Ports TCP 135 / SMB 445) : Interaction avec le Volume Shadow Copy Service local en mode *Application-Aware* pour assurer la cohérence transactionnelle à chaud de la base de données Active Directory (`ntds.dit`)[cite: 2].
* **Flux SSH POSIX** (Port TCP 22) : Lecture directe au niveau bloc du système de fichiers Ext4 de l'orchestrateur Linux via le module d'extraction Veeam Data Mover[cite: 2].
* **Flux Référentiel Isolé** (SMB 445) : Écriture des clichés dédupliqués et compressés vers un stockage isolé accessible uniquement via un compte de service dédié[cite: 2].

### 2. Plan de Rétention et Niveaux de Service (SLA)[cite: 1, 2]
| Typologie de Données | Emplacement Source | Volume Cible | Criticité | RPO / Stratégie de Sauvegarde |
| :--- | :--- | :--- | :--- | :--- |
| **Code Source & Shaders** | `DEV$`, `CRYPTOVAULT$` | 5 To | Extrême | Incrémentielle continue (toutes les 4 heures)[cite: 1, 2] |
| **Assets Graphiques 4K / Mocap** | `GRAPH$`, `CRYPTOVAULT$` | 30 To | Haute | Quotidienne (Incrémentiel synthétique de nuit)[cite: 1, 2] |
| **Assets Audio** | `MARKETING$` | 5 To | Moyenne | Quotidienne (Nuit)[cite: 1, 2] |
| **Système & Active Directory** | `SRV-ENTERPRISE-AD`, `IT$` | 2 To | Critique | Quotidienne (Sauvegarde d'image Bare-Metal)[cite: 1, 2] |

---

## 📂 Organisation des Livrables du Répertoire

```text
.
├── 01_active_directory_exports       # Exports CSV d'audit (validation de l'arborescence AD provisionnée)
├── 02_ansible_config                 # Configuration d'environnement Ansible, inventaire et templates YAML de secrets
├── 03_ansible_iac                    # Logique de déploiement (Rôle Active Directory & Playbooks d'audit système)
├── 04_veeam_backup_evidence          # Preuves de configuration de l'orchestrateur Veeam (jobs, filtres d'exclusion, schedules)
├── 05_at_rest_encryption_evidence    # Captures de configuration d'accès Cryptomator et durcissement KeePass (Argon2id)
└── 06_technical_documentation         # Rapports d'Architecture Technique (DAT) et Plans de Reprise d'Activité (PRA)
```
