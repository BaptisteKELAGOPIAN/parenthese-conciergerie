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
> Ce dépôt sert de **vitrine technique et d'exposition architecturale**. Pour des raisons de propriété intellectuelle client, de respect de la confidentialité des données et de sécurité des accès d'administration, le code source original est conservé dans un dépôt privé.  
> 
> L'application est **en ligne et pleinement fonctionnelle** à l'adresse suivante :  
> 🔗 **[https://parenthese-conciergerie.com](https://parenthese-conciergerie.com)**

---

## 📸 Aperçu & Captures d'Écran

| Interface Vitrine Publique | Dashboard Administrateur |
| :---: | :---: |
| *(Ajouter capture vitrine)* | *(Ajouter capture dashboard)* |
| *Catalogue des logements & présentation des services* | *Gestion des annonces, statuts et ordre d'affichage* |

| Calendrier de Disponibilités (Bulk Updates) | Formulaire & Upload d'Images |
| :---: | :---: |
| *(Ajouter capture calendrier)* | *(Ajouter capture formulaire)* |
| *Mise à jour en masse des plages de dates disponibles* | *Upload dynamique multi-photos vers Cloudinary* |

---

## 🏗️ Architecture Technique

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

## 🚀 Défis & Choix Techniques Marquants

### 1. Gestion Atomique des Disponibilités (Bulk Calendar Updates)
- **Problématique** : Un administrateur doit pouvoir ouvrir ou fermer des dizaines de dates simultanément sans générer de requêtes réseau répétitives ni risquer d'incohérence en base de données.
- **Solution** : Implémentation d'une transaction serveur atomique via **`Prisma.$transaction`** ([availability.service.ts](file:///mnt/c/Users/BaptisteKelagopian/Desktop/code/VK/conciergerie-backend/src/availability/availability.service.ts)). Côté frontend, l'UI permet de composer une plage de dates avec prévisualisation ("changements en attente") avant validation en un seul appel réseau.

### 2. Pipeline d'Upload & Optimization Média via Cloudinary
- **Problématique** : Les propriétaires fournissent des photos haute définition lourdes qui risquent de dégrader les temps de chargement du site vitrine.
- **Solution** : Mise en place d'un flux d'upload direct en mémoire via **Multer Buffer Streams** relié au CDN Cloudinary ([uploads.service.ts](file:///mnt/c/Users/BaptisteKelagopian/Desktop/code/VK/conciergerie-backend/src/uploads/uploads.service.ts)). Cloudinary effectue automatiquement le redimensionnement (`1200x800`), la compression de qualité et la conversion au format moderne `WebP`.

### 3. Classement Dynamique & Visibilité des Logements
- **Problématique** : L'administrateur souhaite gérer l'ordre exact d'affichage de ses biens en page d'accueil et masquer temporairement certains logements.
- **Solution** : Ajout des attributs `displayOrder` et `active` dans le modèle PostgreSQL avec boutons d'action instantanés dans l'admin dashboard, synchronisés en direct avec TanStack Query (`invalidateQueries`).

---

## 📋 Fonctionnalités Métier

### 🌐 Espace Public / Visiteurs
- 🏠 **Page d'Accueil Dynamique** : Présentation des 2 services phares (Gardiennage de résidences & Gestion de locations saisonnières).
- 🏘️ **Vitrine Logements** : Affichage trié des biens de location avec détails (capacité, pièces, prix, ville).
- 📅 **Consultation du Calendrier** : Visualisation en direct des disponibilités par logement.
- 📞 **Contact Direct** : Boutons d'action rapides (téléphone, e-mail).

### ⚙️ Espace Administration
- 🔐 **Authentification Sécurisée** : Connexion via JWT.
- 📊 **Tableau de Bord KPI** : Statistiques clés (total d'annonces, tarif moyen par nuitée, villes couvertes).
- 🔀 **Réordonnancement & Statut** : Modification en 1 clic de l'ordre d'affichage (`displayOrder`) et basculement actif/inactif.
- 📆 **Gestionnaire de Disponibilités** : Modal interactif pour définir des plages de dates disponibles/occupées.
- 📝 **CRUD Annonces & Upload Multi-photos** : Formulaire complet de création/édition avec gestion des commodités et téléversement d'images.

---

## 📁 Structure du Projet

```text
VK/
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
