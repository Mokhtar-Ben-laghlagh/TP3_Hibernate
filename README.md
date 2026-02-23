# 🏢 Hibernate JPA - Gestion des Réservations de Salles

Projet Java démontrant l'utilisation de **Hibernate / JPA** pour la persistance d'entités avec relations **OneToMany**, **ManyToOne** et **ManyToMany**, opérations en cascade et suppression orpheline sur quatre entités : `Utilisateur`, `Salle`, `Reservation` et `Equipement`.

---

## 📋 Prérequis

- Java JDK 8+
- Maven 3.6+
- Base de données H2 (embarquée)

---


## ✅ Fonctionnalités

### Relations entre entités
- Lier `Utilisateur` ↔ `Reservation` (OneToMany / ManyToOne)
- Lier `Salle` ↔ `Reservation` (OneToMany / ManyToOne)
- Lier `Salle` ↔ `Equipement` (ManyToMany via table de jointure)

### Cascade & Suppression orpheline
- Propagation automatique des opérations (`CascadeType.ALL`)
- Suppression automatique des réservations orphelines (`orphanRemoval = true`)
- Gestion des relations bidirectionnelles avec méthodes utilitaires

---

## 🗂️ Structure du projet

```
src/
├── main/
│   ├── java/com/example/
│   │   ├── App.java
│   │   └── model/
│   │       ├── Utilisateur.java
│   │       ├── Salle.java
│   │       ├── Reservation.java
│   │       └── Equipement.java
│   └── resources/META-INF/
│       └── persistence.xml
pom.xml
```

---

## 🧩 Modèle de données

```
┌─────────────────────┐          ┌─────────────────────┐
│     Utilisateur     │          │        Salle        │
├─────────────────────┤          ├─────────────────────┤
│ id       BIGINT  PK │          │ id       BIGINT  PK │
│ nom      VARCHAR    │          │ nom      VARCHAR    │
│ prenom   VARCHAR    │          │ capacite INTEGER    │
│ email    VARCHAR    │          │description VARCHAR  │
└────────┬────────────┘          └──────┬──────────────┘
         │                              │
         │        reservations          │
         │  ┌─────────────────────┐     │
         └──│ utilisateur_id  FK  │     │
            │ salle_id        FK  │─────┘
            │ date_debut          │
            │ date_fin            │
            │ motif               │
            └─────────────────────┘

┌─────────────────────┐    salle_equipement    ┌─────────────────────┐
│        Salle        │◄──────────────────────►│     Equipement      │
│                     │   salle_id             │                     │
│                     │   equipement_id        │ id       BIGINT  PK │
└─────────────────────┘                        │ nom      VARCHAR    │
                                               │description VARCHAR  │
                                               └─────────────────────┘
```

---

## 📸 Résultats d'exécution

---

### 🏗️ 1. Création automatique des tables (DDL Hibernate)

<img width="927" height="761" alt="Capture d&#39;écran 2026-02-23 203528" src="https://github.com/user-attachments/assets/a366117a-cfc5-426d-bc5d-c079a656e83d" />

<img width="1005" height="653" alt="Capture d&#39;écran 2026-02-23 203539" src="https://github.com/user-attachments/assets/fea4ce3f-8e29-421e-a81a-b3a5d2fa73c7" />

<img width="828" height="531" alt="Capture d&#39;écran 2026-02-23 203547" src="https://github.com/user-attachments/assets/868844d0-b527-433c-81aa-aa831af86915" />


---

### 🔗 2. Test des relations et des opérations en cascade

<img width="583" height="206" alt="Capture d&#39;écran 2026-02-23 203554" src="https://github.com/user-attachments/assets/d8cdcfce-d04a-4c95-89d6-c3e03d7148a0" />

---

### 🗑️ 3. Test de la suppression orpheline

<img width="852" height="646" alt="Capture d&#39;écran 2026-02-23 203653" src="https://github.com/user-attachments/assets/36c1c487-8458-4a58-a50e-f3c73b483346" />

<img width="969" height="884" alt="Capture d&#39;écran 2026-02-23 203721" src="https://github.com/user-attachments/assets/2e61d3e9-55c4-4197-aa5b-a7d9daf36735" />

<img width="970" height="304" alt="Capture d&#39;écran 2026-02-23 203737" src="https://github.com/user-attachments/assets/565b5ab1-0856-4bfe-b3e0-bcae2326594a" />


---

### 🔀 4. Test de la relation ManyToMany avec Équipement

<img width="957" height="656" alt="Capture d&#39;écran 2026-02-23 203906" src="https://github.com/user-attachments/assets/8c5ed12d-f614-4dcd-a8d5-db3d0ab848b9" />

<img width="759" height="816" alt="Capture d&#39;écran 2026-02-23 203925" src="https://github.com/user-attachments/assets/0a97769d-0651-42b0-a64e-c0de48f0e2ea" />

<img width="690" height="651" alt="Capture d&#39;écran 2026-02-23 203937" src="https://github.com/user-attachments/assets/45401849-29e2-476b-80af-8403f47b78e8" />

<img width="746" height="643" alt="Capture d&#39;écran 2026-02-23 203946" src="https://github.com/user-attachments/assets/404ceb5d-f5f3-46cf-917e-4535d8e60c8e" />

<img width="932" height="799" alt="Capture d&#39;écran 2026-02-23 203959" src="https://github.com/user-attachments/assets/38f9e3b6-02e9-4edd-b971-aa27fb8599b6" />

<img width="860" height="869" alt="Capture d&#39;écran 2026-02-23 204007" src="https://github.com/user-attachments/assets/ac015fd6-3380-4669-9fa6-dfe89149fae5" />


---

## Concepts clés


### Cascade
Propage automatiquement les opérations (persist, merge, remove…) de l'entité parente vers ses enfants.

```java
@OneToMany(mappedBy = "utilisateur", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Reservation> reservations = new ArrayList<>();
```

### orphanRemoval
Quand une `Reservation` est retirée de la collection d'un `Utilisateur`, elle est **automatiquement supprimée** de la base sans appel explicite à `em.remove()`.

```java
utilisateur.removeReservation(reservation); // → DELETE automatique en BD
```

### ManyToMany et suppression
Retirer un `Equipement` d'une `Salle` supprime uniquement la ligne dans `salle_equipement` — l'équipement **reste en base** et reste associé aux autres salles.

---

