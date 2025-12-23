# Erreur dans android studio donc pas de screen !!!!
# Android SOAP Client - SOAPCompteApp

Application Android en Kotlin pour gérer des comptes bancaires via un service SOAP.

## Prérequis

- Android Studio
- JDK 8 ou supérieur
- Android SDK (API 21 minimum)
- Service SOAP backend en cours d'exécution sur `localhost:8082`

## Dépendances principales

- **Material Components** (1.4.0) - Interface utilisateur moderne
- **ksoap2-android** (3.6.4) - Communication SOAP
- **Kotlin Coroutines** - Opérations asynchrones

## Structure du projet

```
app/src/main/java/ma/projet/soapclient/
├── beans/
│   ├── Compte.kt           # Modèle de données pour un compte
│   └── TypeCompte.kt       # Énumération des types de comptes
├── ws/
│   └── Service.kt          # Client SOAP
├── adapter/
│   └── CompteAdapter.kt    # Adapter RecyclerView
└── MainActivity.kt         # Activité principale
```

## Fonctionnalités

- ✅ Affichage de la liste des comptes
- ✅ Création de nouveaux comptes
- ✅ Suppression de comptes
- ✅ Gestion d'erreurs avec messages Toast
- ✅ Interface Material Design

## Configuration

L'URL du service SOAP est configurée dans `Service.kt`:
```kotlin
private val URL = "http://10.0.2.2:8082/services/ws"
```

**Note**: `10.0.2.2` est l'adresse de l'hôte depuis l'émulateur Android. Pour un appareil physique, utilisez l'adresse IP de votre machine.

## Installation et exécution

1. Ouvrir le projet dans Android Studio
2. Attendre la synchronisation Gradle (cliquer sur "Sync Now" si demandé)
3. S'assurer que le service SOAP backend est en cours d'exécution
4. Lancer l'application sur un émulateur ou appareil physique

## SOAP Backend

Le service SOAP doit exposer les méthodes suivantes:
- `getComptes()`: Retourne la liste des comptes
- `createCompte(solde: Double, type: String)`: Crée un nouveau compte
- `deleteCompte(id: Long)`: Supprime un compte

Namespace: `http://ws.soapAcount/`

## Développeur

Projet TP14 - Application SOAP Client Android
