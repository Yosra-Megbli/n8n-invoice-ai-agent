# 📄 AI Invoice Processing — Traitement intelligent des factures

Pipeline automatisé qui reçoit des factures PDF, en extrait les données via IA (Groq / Gemini en fallback), applique des règles métier de validation, classe chaque facture (`OK` / `A_VERIFIER` / `BLOQUE`), l'enregistre en base PostgreSQL, envoie des alertes email ciblées, et alimente un dashboard Metabase orienté décision.
## Valeur métier

- **Automatisation totale** pour les factures conformes (aucune intervention humaine)
- **Détection d'anomalies financières** avant paiement : incohérences de calcul, SIRET invalides, montants atypiques
- **Traçabilité complète** : chaque décision IA est horodatée, justifiée et conservée pour audit
- **Résilience** : bascule automatique sur un second modèle IA en cas de panne, alerte immédiate en cas d'échec
- **Priorisation intelligente** : les factures à risque sont classées par montant, l'humain traite d'abord ce qui compte le plus
- **Pilotage en temps réel** via un dashboard décisionnel unique
- **Gain de temps estimé** : plusieurs heures/semaine de saisie manuelle évitées (à valider avec le volume réel d'Antoine)
## Architecture

```
Facture PDF
    │
    ▼
Extract from File (n8n)
    │
    ▼
Extraction IA (Groq llama-3.3-70b-versatile → fallback Gemini 2.0 Flash)
    │
    ▼
Normalisation + validation métier (Code JS)
    │
    ▼
Détection doublon (Postgres)
    │
    ▼
Switch statut
    ├── OK          → Insertion Postgres
    ├── A_VERIFIER  → Insertion Postgres → Email alerte ⚠️
    └── BLOQUE      → Insertion Postgres → Email alerte 🔴
    │
    ▼
Résumé KPI du jour (attend les 3 branches) → Email récapitulatif 📊
    │
    ▼
Dashboard Metabase (temps réel)
```

## Stack technique

| Composant | Rôle |
|---|---|
| **n8n** | Orchestration du workflow |
| **Groq API** (`llama-3.3-70b-versatile`) | Extraction principale des données de facture |
| **Gemini API** (`gemini-2.0-flash`) | Fallback en cas d'erreur/rate limit Groq |
| **PostgreSQL 16** | Stockage des factures traitées |
| **Metabase** | Dashboard de pilotage |
| **SMTP** | Notifications email par statut |
| **Docker** | Conteneurisation (n8n, postgres, metabase) |

## Règles métier

Une facture est classée selon :

- **OK** — aucune anomalie détectée
- **A_VERIFIER** — anomalie mineure (montant élevé > 5000€, TVA inhabituelle, SIRET suspect...) mais insérée en base avec alerte
- **BLOQUE** — champ obligatoire manquant ou incohérence `HT + TVA ≠ TTC`

Contrainte d'unicité en base : `(fournisseur, numero_facture)` — les doublons sont ignorés (`ON CONFLICT DO NOTHING`) après vérification explicite en amont du workflow.

## Structure du dépôt

```
.
├── n8n/
│   └── workflow.json          # Export du workflow n8n (import direct)
├── metabase/
│   └── create_dashboard.py    # Script de création automatique du dashboard
├── sql/
│   └── schema.sql             # Structure de la table `factures`
└── README.md
```

## Installation

### 1. Prérequis
- Docker + Docker Compose
- Une clé API [Groq](https://console.groq.com) et une clé [Gemini](https://ai.google.dev)
- Un compte SMTP pour l'envoi des emails

### 2. Base de données

```sql
CREATE TABLE factures (
    id               SERIAL PRIMARY KEY,
    fournisseur      TEXT,
    siret            TEXT,
    numero_facture   TEXT,
    date_facture     TEXT,
    pays_fournisseur TEXT,
    total_ht         NUMERIC(12,2),
    tva_taux         NUMERIC(5,2),
    tva_montant      NUMERIC(12,2),
    total_ttc        NUMERIC(12,2),
    statut           TEXT,
    alertes          JSONB,
    date_traitement  TIMESTAMP DEFAULT NOW(),
    traite_le        TIMESTAMP,
    CONSTRAINT unique_facture UNIQUE (fournisseur, numero_facture)
);
```

### 3. Import du workflow n8n

1. Ouvrir n8n → **Import from File** → sélectionner `n8n/workflow.json`
2. Configurer les credentials : Postgres, Groq (Header Auth), Gemini (Header Auth), SMTP
3. Déposer les PDF à traiter dans `/home/node/.n8n-files/factures/`
4. Exécuter le workflow (`Execute workflow`)

### 4. Dashboard Metabase

```bash
export METABASE_URL="http://localhost:3001"
export METABASE_USER="ton_email_admin"
export METABASE_PASSWORD="ton_mot_de_passe"
pip install requests --break-system-packages
python3 metabase/create_dashboard.py
```

Crée automatiquement 8 cartes (factures traitées, volume financier, TVA, taux d'automatisation, temps économisé estimé, répartition des décisions IA, factures à risque, activité quotidienne) et le dashboard complet, prêts pour une démo.

## Notifications email

| Statut | Email envoyé |
|---|---|
| OK | Aucun |
| A_VERIFIER | ⚠️ Alerte + facture quand même insérée |
| BLOQUE | 🔴 Alerte urgente, correction manuelle requise |
| Tous | 📊 Récapitulatif quotidien cumulé (montants, TVA, répartition) |

## Statut du projet

- [x] Pipeline IA (Groq + fallback Gemini)
- [x] Validation métier et classification
- [x] Insertion PostgreSQL propre (`RETURNING *`, pas de doublon)
- [x] Emails par statut avec les bonnes données
- [x] KPI quotidien synchronisé (Merge avant calcul)
- [x] Dashboard Metabase scriptable
- [ ] Filtre de date global sur le dashboard
- [ ] Historique de vérification manuelle (colonne `verifie_le`)

## Licence

Projet privé — usage interne.
