# 🏡 Parenthèse Conciergerie — Plateforme Web & Dashboard Administrateur

[![Next.js](https://img.shields.io/badge/Next.js-16_App_Router-black?logo=next.js)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?logo=prisma)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-DB-4169E1?logo=postgresql)](https://www.postgresql.org/)

> **Plateforme web complète sur-mesure de gestion de conciergerie locale & locations saisonnières** développée pour la société [Parenthèse Conciergerie](https://parenthese-conciergerie.com), basée à Châtillon-en-Diois (Drôme).

---

## 🔒 Note de Confidentialité & Propriété Client

> [!IMPORTANT]
> **Projet Réel en Production.**  
> Ce dépôt sert de **vitrine technique et d'exposition architecturale**, le code source original est conservé dans un dépôt privé.  
> 
> L'application est **en ligne et pleinement fonctionnelle** à l'adresse suivante :  
> 🔗 **[https://parenthese-conciergerie.com](https://parenthese-conciergerie.com)**

---

## Aperçu & Captures d'Écran

| Interface Vitrine Publique | Dashboard Administrateur |
| :---: | :---: |
| ![Interface Vitrine Publique](./assets/vitrine.png) | ![Dashboard Administrateur](./assets/dashboard.png) |
| *Catalogue des logements & présentation des services* | *Gestion des annonces, statuts et ordre d'affichage* |

| Calendrier de Disponibilités (Bulk Updates) | Édition & Formulaire de Logement |
| :---: | :---: |
| ![Calendrier de Disponibilités](./assets/calendrier.png) | ![Édition & Formulaire de Logement](./assets/editLogement.png) |
| *Mise à jour en masse des plages de dates disponibles* | *Formulaire complet de création/édition d'un bien* |

---

## Architecture Technique

Le projet repose sur une **architecture complètement découplée (SPA + API RESTful)** offrant une haute réactivité côté client, un référencement (SEO) optimal et une modularité poussée côté serveur.

```mermaid
graph TD
    User([🌐 Visiteur / Administrateur]) -->|HTTPS| Frontend["Frontend Next.js 16 (App Router)"]
    Frontend -->|API REST / JWT| Backend["Backend API NestJS 11"]
    
    subgraph "Infrastructure Server Side"
        Backend -->|Prisma ORM| Database[(PostgreSQL Database)]
        Backend -->|Stream Buffer / Multer| Storage[(Cloudinary Image CDN)]
    end
```

### Détails du Découplage

- **Frontend (Client Web / App Router)** : Développé sous **Next.js 16**, **React 19**, **TailwindCSS v4** et la suite **Shadcn / Radix UI**. La gestion de l'état serveur et la réactivité de l'interface reposent sur **TanStack React Query v5**, combiné à **Zustand** pour la persistance locale de la session utilisateur authentifiée (JWT).
- **Backend (API RESTful)** : Conçu avec **NestJS 11** en **TypeScript**. Il garantit une validation stricte des requêtes via DTOs (`class-validator`), une architecture modulaire propre, et un contrôle d'accès sécurisé par jetons JWT (Guard Passport).
- **Couche de Données** : Gérée via **Prisma ORM** couplé à une base **PostgreSQL**. Comporte des index composites de performance, des contraintes d'unicité et des suppressions en cascade.

---

## 🛠️ Stack Technique Détaillée

### **Frontend (`conciergerie-frontend`)**
- **Framework** : Next.js 16 (App Router) & React 19
- **Design & UI** : TailwindCSS v4 + Composants Shadcn / Radix UI + Lucide React Icons
- **Data Fetching & Cache Sync** : TanStack React Query v5 + Axios (Intercepteurs JWT)
- **Gestion d'État Client** : Zustand avec persistance `localStorage` (`authStore`)
- **Formulaires & Validations** : React Hook Form + Zod Validations

### **Backend (`conciergerie-backend`)**
- **Framework** : NestJS 11 (Architecture modulaire)
- **ORM** : Prisma 5.22
- **Base de Données** : PostgreSQL
- **Authentification & Sécurité** : Passport.js + `@nestjs/jwt` (JWT Auth Guards), Hachage `bcrypt`, Pipes de validation globaux (`class-validator`)
- **Gestion des Médias** : Cloudinary Node SDK (Upload en continu par Buffer Streams avec Multer)

---

## Fonctionnalités Métier

### Espace Public / Visiteurs
- **Page d'Accueil Dynamique** : Présentation des 2 services phares (Gardiennage de résidences & Gestion de locations saisonnières).
- **Vitrine Logements** : Affichage trié des biens de location avec détails (capacité, pièces, prix, ville).
- **Consultation du Calendrier** : Visualisation en direct des disponibilités par logement.
- **Contact Direct** : Boutons d'action rapides (téléphone, e-mail).

### Espace Administration
- **Authentification Sécurisée** : Connexion via JWT.
- **Tableau de Bord KPI** : Statistiques clés (total d'annonces, tarif moyen par nuitée, villes couvertes).
- **Réordonnancement & Statut** : Modification en 1 clic de l'ordre d'affichage (`displayOrder`) et basculement actif/inactif.
- **Gestionnaire de Disponibilités** : Modal interactif pour définir des plages de dates disponibles/occupées.
- **CRUD Annonces & Upload Multi-photos** : Formulaire complet de création/édition avec gestion des commodités et téléversement d'images.

---

## 📁 Structure du Projet

```text
├── conciergerie-backend/     # API NestJS 11 & ORM Prisma
│   ├── prisma/                # Schéma PostgreSQL & migrations
│   ├── src/
│   │   ├── auth/              # Authentification JWT & Guards
│   │   ├── availability/      # Service & Controller des disponibilités
│   │   ├── listings/          # Service & Controller des logements
│   │   ├── uploads/           # Intégration Cloudinary & Multer
│   │   └── users/             # Gestion des utilisateurs & rôles
│   └── package.json
│
└── conciergerie-frontend/    # App Next.js 16 & UI React
    ├── src/
    │   ├── app/               # Routes App Router (Public + /admin)
    │   ├── components/        # UI Shadcn & Composants métier (Calendar, Forms)
    │   ├── lib/               # Instance Axios, TanStack Query & Stores Zustand
    │   └── types/             # Interfaces TypeScript partagées
    └── package.json
```

---

## 📩 Contact & Liens

- **Site Web en Production** : [parenthese-conciergerie.com](https://parenthese-conciergerie.com)
