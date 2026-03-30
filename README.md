# 🍇 Berrys Cash — MVP Fintech App

## Architecture Technique

```
Flutter (Frontend) ─── Firebase (Backend) ─── CinetPay (Paiements)
```

### Stack
- **Frontend** : Flutter 3.x (Android & iOS)
- **Auth** : Firebase Authentication (Email + Phone)
- **Base de données** : Cloud Firestore
- **Notifications** : Firebase Cloud Messaging (FCM)
- **Paiements** : CinetPay API (MTN MoMo, Airtel Money, Orange Money, Bancaire)
- **Fonctions backend** : Firebase Cloud Functions (Node.js)

---

## Structure Firestore

```
/users/{userId}
  - uid: string
  - name: string
  - email: string
  - phone: string
  - role: "personal" | "entrepreneur"
  - kycStatus: "pending" | "verified"
  - walletBalance: number
  - createdAt: timestamp

/savings/{savingsId}
  - userId: string
  - mode: "pointage" | "bloque"
  - goalAmount: number
  - currentAmount: number
  - dailyTarget: number (mode pointage)
  - frequency: "daily" | "weekly" | "monthly"
  - lockDuration: number (mois)
  - startDate: timestamp
  - endDate: timestamp
  - status: "active" | "completed" | "withdrawn"
  - checkIns: Map<string, boolean> (date -> checked)

/tontines/{tontineId}
  - name: string
  - adminId: string
  - members: array<MemberRef>
  - contributionAmount: number
  - frequency: "weekly" | "monthly"
  - currentRound: number
  - totalRounds: number
  - isPublic: boolean
  - status: "open" | "active" | "closed"
  - nextBeneficiary: string
  - pendingRequests: array<userId>

/loans/{loanId}
  - borrowerId: string
  - lenderId: string (null si pas encore financé)
  - amount: number
  - interestRate: number
  - duration: number (mois)
  - purpose: string
  - status: "published" | "funded" | "active" | "repaid" | "defaulted"
  - contractUrl: string
  - repaidAmount: number
  - nextPaymentDate: timestamp

/transactions/{txId}
  - userId: string
  - type: "deposit" | "withdrawal" | "transfer" | "savings" | "tontine" | "loan"
  - amount: number
  - currency: "XAF" | "EUR" | "USD"
  - status: "pending" | "success" | "failed"
  - reference: string (CinetPay ref)
  - metadata: Map
  - createdAt: timestamp
```

---

## Installation & Setup

### 1. Prérequis
```bash
flutter --version  # 3.10+
dart --version     # 3.0+
```

### 2. Créer le projet Flutter
```bash
flutter create berrys_cash
cd berrys_cash
```

### 3. Remplacer les fichiers
Copier tous les fichiers de ce dossier dans votre projet Flutter.

### 4. Firebase Setup
```bash
npm install -g firebase-tools
firebase login
flutterfire configure --project=YOUR_PROJECT_ID
```

### 5. CinetPay Setup
- Créer un compte sur https://cinetpay.com
- Récupérer votre `API_KEY` et `SITE_ID`
- Les mettre dans `lib/config/app_config.dart`

### 6. Lancer l'application
```bash
flutter pub get
flutter run
```

---

## Comptes de Test

| Rôle | Email | Mot de passe |
|------|-------|--------------|
| User normal | test@berrys.app | Test1234! |
| Entrepreneur | entrepreneur@berrys.app | Test1234! |
| Admin | admin@berrys.app | Admin1234! |

---

## Mobile Money de Test (CinetPay Sandbox)
- MTN MoMo : `+22507000000` (CI)
- Orange Money : `+22608000000` (CI)
- Montant test : n'importe quel montant

---

## Modules implémentés

- [x] Authentification (Email + Téléphone)
- [x] Dashboard principal
- [x] Épargne Mode Pointage
- [x] Épargne Mode Bloqué
- [x] Tontines (création + rejoindre)
- [x] Prêts P2P (publication + financement)
- [x] Intégration CinetPay (dépôt/retrait)
- [x] Notifications Push
- [x] Historique des transactions
