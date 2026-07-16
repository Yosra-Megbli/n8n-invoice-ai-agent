# AI Invoice Processing
## Automatisation intelligente du traitement des factures fournisseurs

## 📌 Présentation du projet

AI Invoice Processing est un Proof of Concept (PoC) d'une solution d'automatisation intelligente destinée aux cabinets d'expertise comptable.

L'objectif est de démontrer comment l'intelligence artificielle et l'automatisation peuvent simplifier le traitement quotidien des factures fournisseurs :

- réception et lecture automatique des factures PDF,
- extraction intelligente des informations comptables,
- contrôle automatique des règles métier,
- détection des anomalies avant paiement,
- classement selon le niveau de risque,
- notification des collaborateurs uniquement lorsque cela est nécessaire,
- suivi global via un dashboard décisionnel.

L'objectif n'est pas de remplacer l'expertise comptable humaine, mais de réduire les tâches répétitives et permettre aux collaborateurs de se concentrer sur les opérations à plus forte valeur ajoutée.

---

## 🎯 Objectifs métier

Le système permet de :

✅ Automatiser les factures conformes sans intervention humaine.

✅ Détecter les erreurs potentielles avant traitement :
- incohérence entre HT + TVA et TTC,
- SIRET invalide,
- montant inhabituel,
- informations obligatoires manquantes.

✅ Conserver une traçabilité complète :
- données extraites,
- règles appliquées,
- statut final,
- date de traitement.

✅ Prioriser le travail humain :
- les factures normales sont traitées automatiquement,
- les factures présentant un risque sont remontées aux collaborateurs.

✅ Fournir une vision globale de l'activité grâce à un dashboard de pilotage.

---

## 🏗️ Architecture générale

```
                Facture PDF
                     |
                     ▼
          Extraction du contenu PDF
                     |
                     ▼
         Analyse IA (LLM Extraction)
      Groq Llama 3.3 → Gemini Fallback
                     |
                     ▼
      Normalisation + règles métier JS
                     |
                     ▼
          Détection des doublons
                     |
                     ▼
             Classification

          🟢 OK
          Automatique

          🟠 A_VERIFIER
          Contrôle humain nécessaire

          🔴 BLOQUE
          Correction obligatoire

                     |
                     ▼
            PostgreSQL Database
                     |
                     ▼
          Notifications Email
                     |
                     ▼
           Dashboard Metabase
```

---

## ⚙️ Fonctionnement du workflow

### 1. Réception du document

Le workflow récupère les factures PDF depuis un espace local.

En environnement de production, cette étape peut être connectée à :

- une boîte email professionnelle,
- un dossier partagé,
- un espace cloud sécurisé.

---

### 2. Extraction intelligente

Le document est analysé par un modèle d'intelligence artificielle.

Les informations extraites :

- fournisseur,
- SIRET,
- numéro de facture,
- date,
- pays fournisseur,
- montant HT,
- taux TVA,
- montant TVA,
- montant TTC.

Le système demande une sortie JSON structurée afin de garantir un traitement fiable.

---

### 3. Validation métier automatique

Une couche de règles JavaScript vérifie la cohérence des données.

Contrôles réalisés :

**Vérification mathématique**

```
Total HT + TVA = Total TTC
```

avec une tolérance de quelques centimes.

**Validation SIRET**

Contrôle du format français :

```
14 chiffres obligatoires
```

**Contrôle TVA**

Détection des incohérences potentielles selon le pays fournisseur.

**Analyse du risque financier**

Les montants importants sont automatiquement signalés.

---

### 4. Classification intelligente

Chaque facture reçoit un statut :

**🟢 OK**

Aucune anomalie détectée.

→ Enregistrement automatique.

**🟠 A_VERIFIER**

Une anomalie potentielle existe.

Exemples :
- montant élevé,
- information inhabituelle,
- contrôle complémentaire nécessaire.

→ Enregistrement + notification email.

**🔴 BLOQUE**

Une erreur importante empêche la validation.

Exemples :
- numéro de facture absent,
- incohérence comptable majeure.

→ Blocage + alerte urgente.

---

## 🗄️ Base de données PostgreSQL

Toutes les factures sont enregistrées avec leur historique.

Table principale : `factures`

Champs principaux :

| Champ | Description |
|---|---|
| fournisseur | Nom du fournisseur |
| siret | Identifiant entreprise |
| numero_facture | Référence facture |
| date_facture | Date du document |
| pays_fournisseur | Pays |
| total_ht | Montant HT |
| tva_taux | Taux TVA |
| tva_montant | TVA |
| total_ttc | Montant TTC |
| statut | OK / A_VERIFIER / BLOQUE |
| alertes | Justifications des anomalies |
| date_traitement | Historique du traitement |

Une contrainte d'unicité empêche le traitement multiple d'une même facture :

```
(fournisseur, numero_facture)
```

---

## 🔐 Sécurité et fiabilité

Le projet intègre plusieurs bonnes pratiques :

- Credentials API séparés du workflow.
- Clés sensibles non exposées.
- Requêtes SQL paramétrées.
- Traçabilité des décisions.
- Gestion des erreurs API.
- Système de fallback IA en cas d'indisponibilité du modèle principal.

---

## 📊 Dashboard Metabase

Le dashboard permet un pilotage simple de l'activité.

Indicateurs disponibles :

**Volume de traitement**
- Nombre total de factures traitées.
- Évolution quotidienne.
- Montant financier traité.

**Qualité automatique**
- Nombre de factures validées automatiquement.
- Nombre de factures nécessitant une vérification.
- Nombre de factures bloquées.

**Analyse financière**
- Total TTC traité.
- TVA totale.
- Factures à risque.

**Performance**
- Taux d'automatisation.
- Réduction des tâches répétitives.

---

## 🛠️ Stack technique

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration du workflow |
| Groq API | Extraction IA principale |
| Gemini API | Modèle de secours |
| PostgreSQL 16 | Stockage sécurisé |
| Metabase | Dashboard décisionnel |
| SMTP | Notifications email |
| Docker | Déploiement local |

---

## 📂 Structure du projet

```
.
├── n8n/
│   └── workflow.json
│
├── metabase/
│   └── create_dashboard.py
│
├── sql/
│   └── schema.sql
│
└── README.md
```

---

## 🚀 Installation

### Prérequis

- Docker + Docker Compose
- Clé API Groq
- Clé API Gemini
- Configuration SMTP

### Base de données

Créer la table :

```sql
CREATE TABLE factures (
    id SERIAL PRIMARY KEY,
    fournisseur TEXT,
    siret TEXT,
    numero_facture TEXT,
    date_facture TEXT,
    pays_fournisseur TEXT,
    total_ht NUMERIC(12,2),
    tva_taux NUMERIC(5,2),
    tva_montant NUMERIC(12,2),
    total_ttc NUMERIC(12,2),
    statut TEXT,
    alertes JSONB,
    date_traitement TIMESTAMP DEFAULT NOW(),
    traite_le TIMESTAMP,
    CONSTRAINT unique_facture UNIQUE (fournisseur, numero_facture)
);
```

---

## 📧 Notifications

| Situation | Action |
|---|---|
| Facture OK | Traitement automatique |
| Facture A_VERIFIER | Email d'alerte |
| Facture BLOQUE | Email urgent |
| Traitement quotidien | Rapport KPI |

---

## ✅ État actuel du projet

✔ Pipeline complet PDF → IA → Validation → Base de données

✔ Extraction intelligente des données

✔ Classification automatique des factures

✔ Détection des anomalies

✔ Détection des doublons

✔ Notifications email

✔ Dashboard Metabase

✔ Fallback IA Groq → Gemini

✔ Déploiement Docker local

---

## 🔮 Évolutions possibles

Cette base peut évoluer vers une solution intégrée :

- connexion aux logiciels comptables existants,
- réception automatique par email,
- OCR avancé pour documents scannés,
- validation humaine avec historique,
- système RAG pour interroger les règles internes du cabinet.

---

## Conclusion

Ce Proof of Concept démontre comment l'intelligence artificielle peut devenir un assistant opérationnel pour un cabinet comptable :

**Automatiser ce qui est répétitif, sécuriser ce qui est critique, et laisser l'expert se concentrer sur la décision.**
