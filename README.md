# 🛡️ SOC open source pour une ambassade

> Conception et validation sur maquette d'un Security Operations Center 100 % open source :
> **détecter · corréler · répondre automatiquement · assister par une IA locale.**

Projet académique (cas fictif) — Master 2 Cybersécurité & IA, EFREI.
**Mon rôle : cheffe de projet SOC** (coordination, planning, livrables, risques, politiques et pondération des alertes). Travail réalisé en équipe de quatre.

## Le problème

Une ambassade à Paris n'a **aucun SOC, aucun budget dédié** et manipule des données diplomatiques hautement sensibles. Comment la surveiller et réagir vite, **sans aucune licence commerciale** et **sans qu'aucune alerte ne quitte le site**, y compris vis-à-vis de l'IA ?

## Principe directeur

> **Wazuh bloque en moins d'une seconde, l'IA explique, l'humain décide.**

- Le **blocage est déterministe** : il ne dépend ni d'un score ni de l'IA.
- L'**IA est hébergée en local** : elle rédige un ticket qualifié mais n'a **aucun pouvoir d'action**.
- Le **déblocage** passe par un lien signé (HMAC), à usage unique, validé par un administrateur nommément tracé.

## Les 5 risques couverts

| ID | Scénario |
|---|---|
| R01 | Exfiltration par clé USB |
| R02 | Exfiltration par FTP |
| R03 | Exfiltration par messagerie |
| R04 | Accès à un site Internet interdit |
| R05 | Malware |

## Architecture (chaîne en 4 temps)

| Étape | Outils |
|---|---|
| **Collecter** | Agent Wazuh, Sysmon, journaux Windows, Suricata, Squid |
| **Analyser** | Wazuh Manager + règles personnalisées, YARA, ClamAV |
| **Répondre** | Wazuh Active Response, scripts PowerShell, pare-feu de la passerelle, orchestration **n8n** |
| **Assister** | IA locale **Ollama / Qwen3:8b** (résumé, gravité proposée, ticket enrichi) |

Maquette sous **Proxmox** : une VM Ubuntu (passerelle + serveur SOC) et une VM Windows 10 (poste utilisateur).

## Résultats de la validation sur maquette

- ✅ **5 risques sur 5** démontrés (alerte → réaction automatique → ticket enrichi par l'IA)
- ⏱️ Délai détection → confinement observé : **44 ms** (R04), **≈ 0,4 s** (R02), **≈ 0,9 s** (R03)
- 🔎 **43 alertes R04 pour 43 coupures Internet** journalisées (réponse exhaustive sur la période observée)
- 🧾 **Traçabilité complète** : détection, réaction, analyse IA et levée de blocage, jusqu'au nom de l'administrateur

## Limites assumées

La maquette remplace pfSense par nftables et Exchange/Outlook par Thunderbird ; la quarantaine est réalisée par suppression du fichier ; les indicateurs MTTD restent à mesurer sur des cas réels.
**Feuille de route :** bastion d'administration, pare-feu nouvelle génération avec segmentation fine, durcissement de Docker, maintien en condition opérationnelle des détections.

## Compétences mobilisées

`SIEM` `Wazuh` `détection` `corrélation` `SOAR` `n8n` `YARA` `Suricata` `Sysmon` `MITRE ATT&CK` `IA locale` `Ollama` `gestion de projet`

<!-- À AJOUTER : 1 à 3 captures d'écran de la maquette (schéma d'architecture, dashboard Wazuh, ticket n8n) dans un dossier /images, puis les afficher ici avec ![légende](images/nom.png) -->
