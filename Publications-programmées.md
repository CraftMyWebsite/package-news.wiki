# 📅 Publications Programmées d'Articles

> 🚀 La publication programmée vous permet de choisir exactement quand publier vos articles de blog, pour une stratégie de contenu optimale.

## 📋 Table des matières

- [✨ Qu'est-ce que la publication programmée ?](#-quest-ce-que-la-publication-programmée-)
- [⚙️ Configuration](#️-configuration)
- [🔧 Mise en place des tâches CRON](#-mise-en-place-des-tâches-cron)
- [📝 Exemple avec Webstrator](#-exemple-avec-webstrator)
- [🎁 Offre spéciale](#-offre-spéciale)

---

## ✨ Qu'est-ce que la publication programmée ?

La **publication programmée** est une fonctionnalité puissante qui vous permet de :

- 🕒 **Planifier** vos articles à l'avance
- 📈 **Optimiser** votre stratégie de contenu
- ⏰ **Automatiser** la publication selon votre calendrier
- 🎯 **Cibler** les meilleurs moments pour engager votre audience

---

## ⚙️ Configuration

### Étape 1 : Accéder aux paramètres

1. Connectez-vous à votre **dashboard administrateur**
2. Naviguez vers : `Actualités > Paramètres`

### Étape 2 : Activer les tâches CRON

1. Dans les paramètres, activez l'option : **"Activer les tâches CRON"**
2. ✅ Une fois activé, une URL sécurisée sera générée automatiquement

> ⚠️ **Important** : Ne partagez jamais cette URL ! Elle contient une clé de sécurité unique à votre site.

---

## 🔧 Mise en place des tâches CRON

### 🔐 URL de sécurité

Une fois le paramètre activé, vous obtiendrez une URL similaire à :
```
https://votre-site.com/news/cron/scheduled/publishing?key=abc123def456
```

Cette URL servira à configurer la tâche CRON chez votre hébergeur.

### 🎯 Fréquence recommandée

| Fréquence | Usage recommandé |
|-----------|------------------|
| **15 minutes** | Sites très actifs |
| **1 heure** | Usage standard (recommandé) |
| **4 heures** | Sites avec peu d'articles |

---

## 📝 Exemple avec Webstrator

Voici un guide pas-à-pas pour configurer les tâches CRON avec l'hébergeur **Webstrator** :

### 📍 Étapes de configuration

1. **Accédez à votre panel d'hébergement**
2. **Rendez-vous dans l'onglet "Tâches planifiées"**

<img width="287" height="374" alt="Configuration des tâches planifiées sur Webstrator" src="https://github.com/user-attachments/assets/fc98be82-899b-46c7-86d4-e5f87d1662f6" />

3. **Créez une nouvelle tâche**
   - 🌐 Type : `Appel d'URL`
   - 🔗 URL : Collez votre URL générée depuis le dashboard
   - ⏰ Fréquence : `Une fois par heure` (recommandé)

4. **Validez la configuration** ✅

### 🎉 Résultat

Votre tâche vérifiera automatiquement toutes les heures s'il y a des articles à publier selon votre planning.

> 💡 **Astuce** : La même démarche s'applique à la plupart des hébergeurs (OVH, O2Switch, Hostinger, etc.)

### 🛡️ Sécurité

- ✅ Gardez votre URL CRON confidentielle
- 📊 Surveillez les logs d'exécution

### 🚀 Performance

- 🕐 Évitez les fréquences trop élevées (< 15 min)
- 📈 Monitrez l'impact sur les performances de votre serveur
- 🔧 Ajustez selon vos besoins réels

---

## 🎁 Offre spéciale

### 💸 Réduction Webstrator

> 🎉 **Économisez 10% sur votre hébergement !**
> 
> Utilisez le code promo : **`OVERHEAT10`**
> 
> ✨ Valable sur tous les plans d'hébergement Webstrator

[🔗 Profiter de l'offre](https://webstrator.com)

