# MPB 4.0 — Prototype technique 2.3

Ce ZIP reprend les modules développés jusqu’au prototype 1.9 et ajoute la gestion multi-magasins et multi-dépôts : emplacements, inventaires localisés, mouvements et transferts de stock.

## Important
Ceci est un **prototype de développement**, pas une version prête pour la production.
Il ne contient pas encore l'interface graphique, les abonnements réels, les modules commerciaux,
les migrations Alembic, les sauvegardes, la vérification d'e-mail, la récupération de mot de passe,
ni les protections opérationnelles nécessaires à une mise en production.

## Prérequis
- Python 3.11 ou plus récent
- SQLite pour démarrer rapidement, ou PostgreSQL pour les tests d'intégration

## Installation locale

```bash
python -m venv .venv
# Windows : .venv\Scripts\activate
# Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Ouvrir ensuite :
- Documentation interactive : http://127.0.0.1:8000/docs
- Vérification : http://127.0.0.1:8000/health

## Parcours de test
1. POST `/auth/register` avec `full_name`, `email`, `password`, `business_name`, `activity`.
2. Copier le token retourné.
3. Cliquer sur Authorize dans `/docs` et saisir `Bearer <token>`.
4. GET `/me`.
5. GET `/businesses`.
6. POST `/businesses` pour créer un autre espace.
7. GET `/businesses/{business_id}/workspace-check` pour vérifier l'accès.

Valeurs d'activité acceptées :
`RESTAURANT`, `CAVE`, `BAR`, `SNACK`, `BOUTIQUE`, `SUPERMARKET`, `HOTEL`, `OTHER`.

## Principes de sécurité déjà amorcés
- Les mots de passe sont hachés, jamais enregistrés en clair.
- Le token d'accès est signé et expire.
- Les appartenances entreprise/utilisateur sont stockées dans une table séparée.
- Un utilisateur ne peut vérifier un espace que s'il en est membre.
- Les identifiants d'entreprise sont générés côté serveur.

## Avant déploiement
- Définir `DATABASE_URL` vers PostgreSQL.
- Définir un `JWT_SECRET_KEY` robuste via les secrets de l'hébergeur.
- Remplacer `Base.metadata.create_all` par des migrations Alembic.
- Ajouter tests automatisés, limitation de débit, vérification e-mail, révocation/rotation des sessions,
  journaux d'audit, politiques PostgreSQL RLS et tests d'isolation.
- Ne pas utiliser de données réelles avant validation sécurité et sauvegardes.


## Interface web prototype 0.2

Dans un deuxième terminal, après avoir démarré l'API :

```bash
python -m http.server 5500 --directory frontend
```

Ouvrir `http://127.0.0.1:5500`.

L'interface permet :
- de créer un compte et une première entreprise ;
- de se connecter ;
- de consulter ses entreprises ;
- de créer une entreprise supplémentaire ;
- de tester l'ouverture autorisée d'un espace.

L'interface est responsive et prévue pour mobile et ordinateur. Le bouton « Ouvrir l'espace »
confirme pour l'instant l'autorisation d'accès ; les écrans de gestion (stocks, caisse, commandes)
seront développés dans les versions suivantes.

Pour un déploiement réel, remplacer l'URL API dans `frontend/app.js` et restreindre CORS
au domaine frontend officiel. Ne pas exposer la clé secrète de développement.


## Prototype 0.3 — Catalogue et stocks

Après connexion, ouvrez une entreprise pour gérer ses catégories, produits et mouvements de stock.
Endpoints ajoutés : GET/POST categories, GET/POST products, POST stock-movements et GET stock-summary sous `/businesses/{business_id}`.
Les sorties qui dépassent le stock disponible sont refusées. Le mouvement ADJUST définit la quantité finale.

Limites : un seul solde de stock par produit et entreprise, sans multi-dépôts; permissions granulaires, migrations Alembic, protections contre les écritures concurrentes et tests automatisés restent à compléter. Prototype uniquement, pas prêt pour des données de production.

## Version 0.4 — ventes et caisse

Cette version ajoute :
- création de ventes avec un ou plusieurs articles via l'API ;
- déduction du stock suivi lors de la création de la vente et création d'un mouvement `OUT` ;
- historique des ventes et consultation du ticket ;
- paiements fractionnés, avec espèces, Orange Money, MTN Mobile Money, virement, carte ou autre ;
- états de paiement `PENDING`, `CONFIRMED` et `FAILED` ; seuls les paiements `CONFIRMED` alimentent les encaissements ;
- distinction entre chiffre d'affaires (total des ventes), encaissements confirmés et soldes restant dus ;
- interface de caisse et reçu imprimable depuis le navigateur.

### Limites importantes de cette version

MPB 4.0 reste un prototype de développement. Les choix Orange Money et MTN Money sont des modes de paiement enregistrables manuellement : aucune passerelle Mobile Money réelle n'est connectée et aucune confirmation opérateur n'est reçue automatiquement. Ne sélectionnez « Confirmé / reçu » que si l'argent a effectivement été reçu. La création de vente et la déduction de stock sont réalisées dans une même transaction SQL, mais le verrouillage concurrent avancé, les clés d'idempotence, les remboursements/annulations, les clôtures de caisse, les factures fiscales, les permissions granulaires et les migrations Alembic doivent encore être développés avant la production. Le reçu actuel est une vue imprimable, pas encore un PDF certifié.

Les versions précédentes ne sont pas remplacées : ce ZIP est une nouvelle version 0.4. Faites une sauvegarde de votre base avant toute mise à jour. `create_all` crée les nouvelles tables mais ne migre pas automatiquement les colonnes d'une base existante.

## Prototype 0.7 — clients, ardoises et fournisseurs

Cette version ajoute les fonctions suivantes à la 0.4 :

- Répertoire des clients par entreprise : nom, téléphone, e-mail, adresse et notes.
- Création d'une ardoise en associant une vente impayée à un client.
- Règlements partiels ou complets d'une ardoise. Seuls les paiements confirmés diminuent le solde dû.
- Répertoire des fournisseurs par entreprise.
- Enregistrement d'une facture d'achat avec lignes de produits et mise à jour automatique du stock (mouvement d'entrée).
- Suivi des montants payés et des dettes fournisseurs ; paiements complémentaires.
- Interface web pour les formulaires et les listes principales.

### Routes ajoutées

- `GET/POST /businesses/{business_id}/clients`
- `GET/POST /businesses/{business_id}/debts`
- `POST /businesses/{business_id}/debts/{debt_id}/payments`
- `GET/POST /businesses/{business_id}/suppliers`
- `GET/POST /businesses/{business_id}/supplier-purchases`
- `POST /businesses/{business_id}/supplier-purchases/{purchase_id}/payments`
- `GET /businesses/{business_id}/supplier-summary`

### Limites importantes

- Une ardoise est créée explicitement après la vente, en reliant un client à une vente impayée. La vente doit d'abord exister.
- Dans l'interface de cette version, une facture d'achat saisit une ligne de produit à la fois. L'API accepte plusieurs lignes.
- Les passerelles Mobile Money ne sont pas connectées : les modes de paiement sont enregistrés, sans vérification automatique auprès d'Orange ou de MTN.
- Les permissions granulaires, migrations Alembic, verrouillage transactionnel renforcé et tests automatisés complets restent à faire avant la production.
- `Base.metadata.create_all()` crée les nouvelles tables mais ne modifie pas les colonnes des tables existantes. Pour un environnement de test existant, sauvegarder la base puis utiliser une base SQLite neuve ; pour la production, mettre en place des migrations Alembic. Ne jamais supprimer une base contenant des données réelles pour installer cette version.

## Version 0.6 — équipe, permissions, journal et dépenses

Cette version ajoute les fonctions suivantes :

- Création de rôles personnalisés avec permissions par module.
- Catalogue de permissions consultable par entreprise.
- Création de comptes employés et rattachement à une entreprise avec un rôle.
- Suspension/réactivation d'un membre sans supprimer son historique.
- Journal d'audit des créations de rôles, employés, changements de statut et dépenses.
- Saisie et historique des dépenses.
- Tableau financier : chiffre d'affaires, encaissements confirmés, créances clients, dépenses, coût estimatif des ventes et résultat estimatif.
- Interface de gestion de l'équipe, des rôles et des dépenses.

### Endpoints ajoutés

- `GET /businesses/{business_id}/permissions-catalog`
- `GET /businesses/{business_id}/roles`
- `POST /businesses/{business_id}/roles`
- `GET /businesses/{business_id}/employees`
- `POST /businesses/{business_id}/employees`
- `PATCH /businesses/{business_id}/employees/{membership_id}/status?status=suspended`
- `GET /businesses/{business_id}/expenses`
- `POST /businesses/{business_id}/expenses`
- `GET /businesses/{business_id}/audit-logs`
- `GET /businesses/{business_id}/financial-dashboard`

### Permissions et limites importantes

- Le propriétaire (`OWNER`) et l'administrateur (`ADMIN`) disposent de tous les droits dans ce prototype.
- Les autres membres reçoivent uniquement les permissions inscrites dans leur rôle personnalisé pour les nouveaux endpoints de la version 0.6.
- Les modules des versions précédentes doivent encore être migrés vers ce contrôle granulaire avant une utilisation réelle avec plusieurs profils. La seule vérification d'appartenance à l'entreprise ne remplace pas encore partout la vérification de permission.
- Les actions actuellement inscrites au journal d'audit sont celles des nouveaux modules 0.6 ; le journal n'est pas encore exhaustif pour toutes les opérations des versions précédentes.
- Le résultat net et la marge sont estimatifs : le coût des articles vendus est calculé avec le prix d'achat actuellement enregistré sur le produit. Un coût historique par lot et les charges non commerciales restent à intégrer.
- Les comptes employés sont créés avec un mot de passe initial ; un parcours sécurisé d'invitation, de changement obligatoire du mot de passe et de réinitialisation reste à développer.
- Les nouvelles tables sont créées automatiquement dans ce prototype. Avant toute mise à jour d'une base existante en production, il faudra créer et tester des migrations Alembic et une sauvegarde restaurable. `create_all` ne remplace pas une migration de schéma.

**Statut : prototype de développement 0.6, non prêt pour la production.**


## Version 0.7 — Tables, restaurant et commandes

Nouveautés :
- Création et consultation des tables par entreprise.
- Tickets indépendants associés à une table : plusieurs additions peuvent coexister sur une même table.
- Commandes sur place, à emporter et en livraison.
- Déduction du stock lors de la création du ticket (transaction de base de données).
- Paiement d'un ticket via le mécanisme de caisse existant (`POST /businesses/{business_id}/sales/{sale_id}/payments`).
- États de préparation : NEW, PREPARING, READY, SERVED.
- Transfert d'un ticket non réglé vers une autre table.
- Interface dédiée « Tables & commandes ».

Endpoints principaux :
- `GET/POST /businesses/{business_id}/dining-tables`
- `GET/POST /businesses/{business_id}/dining-tickets`
- `PATCH /businesses/{business_id}/dining-tickets/{ticket_id}/preparation`
- `POST /businesses/{business_id}/dining-tickets/{ticket_id}/transfer`

Le transfert est disponible via l'API. L'annulation avec remise en stock n'est volontairement pas autorisée dans ce prototype afin d'éviter une incohérence d'inventaire. Les opérations de paiement Mobile Money restent non connectées aux passerelles officielles.

## Prototype 0.8 — Recettes et fidélité

Nouveautés :
- Recettes par entreprise, associant un produit fabriqué à des ingrédients et quantités par lot.
- Fabrication par nombre de lots : consomme les ingrédients suivis en stock et ajoute la quantité produite au stock du produit final, avec mouvements de stock.
- Programme de fidélité configurable par entreprise : montant par palier, points accordés, seuil de récompense et valeur indicative.
- Comptes et historique de points par client ; attribution automatique uniquement lors d'un paiement `CONFIRMED` d'une vente liée à un client via une ardoise.
- Utilisation de points enregistrée dans le journal de fidélité.

Endpoints ajoutés :
- `POST/GET /businesses/{business_id}/recipes`
- `POST /businesses/{business_id}/recipes/{recipe_id}/produce`
- `GET/PUT /businesses/{business_id}/loyalty/config`
- `GET /businesses/{business_id}/loyalty/accounts`
- `GET /businesses/{business_id}/clients/{client_id}/loyalty`
- `POST /businesses/{business_id}/clients/{client_id}/loyalty/redeem`

Limites connues :
- La création de recette dans l'interface prototype permet actuellement de saisir un ingrédient par recette ; l'API accepte plusieurs ingrédients.
- Les points sont calculés sur chaque encaissement confirmé, par palier entier, et uniquement si la vente a été préalablement associée à un client via le module ardoise.
- La récompense en FCFA est une valeur indicative ; la déduction automatique d'une remise sur une vente sera ajoutée ultérieurement.
- Pas encore de gestion des unités de mesure/conversions, pertes de fabrication, coûts indirects ou coût moyen pondéré.
- `Base.metadata.create_all` sert uniquement au prototype local. Pour une base existante en production, il faut des migrations versionnées (Alembic) ; ne pas supprimer la base pour mettre à jour.
- Les points de fidélité ne constituent pas une intégration WhatsApp ni un portefeuille monétaire.

## Version 0.9 — Boutique en ligne par entreprise

La version 0.9 ajoute une vitrine publique et des commandes en ligne isolées par entreprise.

### Activer une boutique

Après connexion, appeler `PUT /businesses/{business_id}/store/config` avec un jeton Bearer :

```json
{
  "is_enabled": true,
  "description": "Bienvenue dans notre boutique.",
  "delivery_enabled": true,
  "delivery_fee": 1000
}
```

L'URL locale de la vitrine est `http://127.0.0.1:5500/store.html?shop=<slug>`. Le slug est visible dans la liste des entreprises. La page `frontend/store.html` utilise l'API à `http://127.0.0.1:8000` par défaut. Pour changer cette adresse, définir `localStorage.setItem('MPB_API_URL', 'https://adresse-api')` dans le navigateur.

### Routes boutique

- `GET /public/store/{slug}` : catalogue public et disponibilité (aucune quantité exacte n'est exposée).
- `POST /public/store/{slug}/orders` : création d'une commande client sans compte.
- `GET /businesses/{business_id}/store/config` et `PUT .../store/config` : configuration protégée.
- `GET /businesses/{business_id}/store/orders` : liste des commandes reçues.
- `PATCH /businesses/{business_id}/store/orders/{order_id}/status` : traitement d'une commande.

Statuts : `NEW`, `ACCEPTED`, `PREPARING`, `READY`, `COMPLETED`, `CANCELLED`. Le stock est déduit au passage de `NEW` à `ACCEPTED`. Si une commande déjà acceptée/en préparation/prête est annulée, les quantités sont remises en stock. Une commande en attente n'est pas une vente encaissée.

### Limites de la version 0.9

- Le paiement en ligne n'est pas connecté : aucune transaction Mobile Money ou carte n'est simulée comme encaissée.
- Les commandes publiques sont créées en attente ; le stock n'est contrôlé à nouveau et déduit qu'à l'acceptation par un employé. Plusieurs commandes en attente peuvent donc réclamer simultanément le même stock : l'acceptation vérifie à nouveau la disponibilité.
- Les notifications SMS/WhatsApp, comptes clients, suivi public par lien et frais de livraison par zone restent à développer.
- La vitrine est une page autonome de démonstration. Il faut la publier avec le frontend et configurer CORS avec les domaines réels avant mise en ligne.
- Toujours utiliser des migrations de base de données versionnées avant production ; `create_all` est réservé à ce prototype local.

## MPB 4.0 — Prototype 1.0 : Rapports et analyses

La version 1.0 ajoute :
- un rapport filtrable par date de début et de fin (jusqu'à 367 jours) ;
- les ventes, le chiffre d'affaires et les paiements confirmés sur la période ;
- les dépenses, coûts de marchandises et marges estimatives ;
- les ventes quotidiennes, les produits les plus vendus et l'activité par heure ;
- un export CSV compatible avec Excel (séparateur point-virgule, encodage UTF-8 avec BOM).

Routes :
- `GET /businesses/{business_id}/reports?start_date=2026-12-01&end_date=2026-12-17`
- `GET /businesses/{business_id}/reports/export.csv?start_date=2026-12-01&end_date=2026-12-17`

L'accès à ces rapports exige la permission `REPORTS_VIEW` (ou un rôle propriétaire/administrateur). Les marges restent indicatives : elles utilisent le prix d'achat actuellement enregistré, et non une valorisation historique par lot. Le solde restant de la période est une estimation simple, et ne remplace pas un état de créances calculé à la date d'arrêté.

L'export PDF et le fichier Excel XLSX natif ne sont pas encore intégrés ; l'export fourni est un CSV qu'Excel peut ouvrir.

### État de validation 1.0
- Compilation syntaxique Python : réussie.
- Vérification syntaxique JavaScript : réussie.
- Import/démarrage de l'API dans l'environnement de génération : non effectué, car le paquet `python-jose` n'y est pas installé. Installer `requirements.txt` avant le test local.
- Cette version reste un prototype et ne doit pas encore recevoir de données commerciales critiques en production.


## MPB 4.0 — Prototype 1.1 : Super Admin et abonnements

La version 1.1 ajoute une première couche d'administration SaaS :
- rôle plateforme `is_platform_admin`, distinct des rôles d'entreprise ;
- activation contrôlée d'un Super Admin pour un utilisateur déjà inscrit ;
- vue générale des entreprises et de leurs abonnements ;
- suspension/réactivation d'un espace sans supprimer ses données ;
- abonnements `TRIAL`, `MONTHLY`, `ANNUAL`, `CUSTOM` ;
- statuts `TRIAL`, `ACTIVE`, `PAST_DUE`, `SUSPENDED`, `CANCELLED` ;
- essai de 7 jours créé automatiquement à l'inscription d'une entreprise ;
- blocage des espaces dont l'essai ou l'abonnement actif est arrivé à échéance ;
- page d'administration frontend : `frontend/platform.html`.

### Initialiser le Super Admin

1. Créez un compte utilisateur normal depuis l'écran d'inscription de MPB 4.0.
2. Copiez `.env.example` vers `.env` et définissez `MPB_SUPERADMIN_BOOTSTRAP_KEY` avec une clé secrète aléatoire d'au moins 24 caractères.
3. Redémarrez l'API afin que la variable d'environnement soit chargée.
4. Depuis `http://127.0.0.1:5500`, connectez-vous avec le compte choisi. Récupérez le jeton d'accès depuis le stockage local du navigateur (`mpb4_token`) ou utilisez l'outil de connexion API.
5. Ouvrez `platform.html`, collez le jeton, puis appelez la route `POST /platform/bootstrap-super-admin` avec le corps :

```json
{
  "email": "adresse-du-compte@example.com",
  "bootstrap_key": "la-cle-secrete-configuree-dans-env"
}
```

Cette route ne fonctionne pas si la clé n'est pas configurée. Une fois activé, ouvrez `platform.html` et actualisez la vue générale.

### Routes plateforme

- `POST /platform/bootstrap-super-admin` : activation contrôlée du Super Admin (clé secrète requise).
- `GET /platform/overview` : statistiques et liste des entreprises/abonnements.
- `PATCH /platform/businesses/{business_id}/status?status=active|suspended` : suspendre/réactiver un espace.
- `PUT /platform/businesses/{business_id}/subscription` : modifier la formule, le statut, la date de fin, le prix et la référence de paiement.
- `GET /businesses/{business_id}/subscription` : consulter l'abonnement depuis l'espace de l'entreprise.

### Migration d'une base SQLite existante

`create_all` crée les nouvelles tables, mais n'ajoute pas une colonne à une table existante. Si vous réutilisez une base SQLite créée avant la version 1.1, exécutez une seule fois :

```sql
ALTER TABLE users ADD COLUMN is_platform_admin BOOLEAN NOT NULL DEFAULT 0;
```

Sur une base neuve, cette opération n'est pas nécessaire. En production, utilisez des migrations Alembic versionnées et testées ; ne modifiez pas manuellement la base de production.

### Limites et sécurité à terminer avant commercialisation

- Les paiements d'abonnement ne sont pas connectés à Orange Money, MTN Mobile Money ou à une banque ; le champ référence est uniquement un suivi manuel.
- La clé de bootstrap doit être supprimée/rotée après activation du premier Super Admin. Il faut ensuite gérer les administrateurs plateforme par un processus sécurisé.
- La page Super Admin est une interface prototype ; elle doit être protégée par HTTPS, contrôle de session renforcé, journal d'audit plateforme et politique MFA avant production.
- Les plans et tarifs sont administrés manuellement ; la facturation récurrente et les reçus d'abonnement restent à développer.
- Une entreprise suspendue conserve ses enregistrements. La suspension bloque les routes protégées par `require_membership`; une revue de toutes les routes publiques et tâches asynchrones reste requise avant production.
- Essai 7 jours calculé à partir de l'inscription ; les fuseaux horaires et règles de grâce doivent être validés pour la facturation réelle.

### Vérifications 1.1

- Compilation syntaxique Python : à vérifier avec `python -m py_compile app/*.py`.
- Vérification JavaScript : `node --check frontend/platform.js`.
- L'API complète doit être démarrée localement après installation de `requirements.txt` et testée avec un compte de test.
- Prototype uniquement : ne pas y enregistrer des données commerciales critiques avant migrations, sauvegardes, tests de sécurité et tests automatisés.


## Version 1.2 — abonnements et paiement Mobile

Cette version ajoute :
- Une page « Mon abonnement » pour chaque propriétaire/administrateur d'entreprise.
- Demandes de renouvellement mensuel (30 jours) ou annuel (365 jours).
- Un seul moyen affiché : « Paiement Mobile » (sans distinguer MTN et Orange dans l'interface).
- Enregistrement du numéro payeur, montant, facture et statut `PENDING`.
- Historique des demandes et consultation/impression navigateur de la facture.
- Espace Super Admin : liste des demandes en attente, confirmation manuelle avec référence de transaction et tableau des revenus confirmés.
- Activation/renouvellement de l'abonnement uniquement après confirmation par le Super Admin. Les demandes en attente ne sont jamais comptées comme revenus encaissés.

### Routes ajoutées
- `POST /businesses/{business_id}/subscription/payments`
- `GET /businesses/{business_id}/subscription/payments`
- `GET /businesses/{business_id}/subscription/invoices/{invoice_number}`
- `GET /platform/businesses/{business_id}/subscription-payments`
- `POST /platform/subscription-payments/{payment_id}/confirm`
- `GET /platform/subscription-revenue`

### Limites importantes
Le libellé unique de paiement est « Paiement Mobile ». Aucune API opérateur MTN/Orange, aucun agrégateur marchand, aucune notification automatique ni confirmation serveur-à-serveur n'est encore connecté. Le client doit effectuer le paiement par le canal convenu, puis le Super Admin vérifie la transaction et saisit sa référence avant confirmation. Ne confirmez jamais sur la seule déclaration du client. Les factures sont des documents HTML imprimables depuis le navigateur, pas encore des PDF fiscaux certifiés. Les tarifs sont saisis par l'utilisateur au moment de la demande et doivent être fixés/configurés centralement avant commercialisation.

La création des tables utilise encore `Base.metadata.create_all()` pour le prototype. Cela ne migre pas les bases existantes. Sauvegarder toute base avant mise à jour et mettre en place Alembic avant production.


## Version 1.3 — formules commerciales et accès Premium

La version 1.3 ajoute le catalogue des formules Basic, Standard et Premium, administrable depuis l'espace Super Admin.

### Fonctions ajoutées
- Catalogue des formules avec prix mensuel et annuel en XAF.
- Configuration des limites d'utilisateurs et de produits (0 signifie illimité).
- Configuration des fonctionnalités incluses dans chaque formule.
- Le code `director_ai` est automatiquement réservé à Premium : l'API refuse de l'ajouter à Basic ou Standard et l'ajoute à Premium.
- La demande de paiement Mobile choisit une formule et un cycle de facturation ; le montant est calculé côté serveur à partir du tarif configuré, jamais depuis le navigateur.
- Activation et prolongation uniquement après confirmation manuelle d'un paiement réellement reçu.
- Endpoint `GET /businesses/{business_id}/feature-access` pour connaître les droits de l'entreprise ; il renvoie `director_ai: true` uniquement si l'abonnement Premium est actif et non expiré.
- Les limites de création de produits et d'employés sont contrôlées côté API.

### Configuration des tarifs
1. Se connecter avec le compte Super Admin.
2. Ouvrir `frontend/platform.html`.
3. Dans « Configuration des formules commerciales », choisir Basic, Standard ou Premium.
4. Renseigner les tarifs mensuel et annuel, les limites et les modules, puis enregistrer.
5. Vérifier que Premium est commercialisé et que son accès Directeur IA est activé.

Les tarifs sont initialisés à 0 FCFA car ils doivent être définis par l'exploitant de MPB 4.0. Une demande de paiement est refusée tant que le tarif de la formule/cycle n'est pas configuré.

### Contrôle de migration
La table `subscription_plans` est créée automatiquement. Pour les bases SQLite des versions antérieures, le démarrage ajoute la colonne `billing_cycle` manquante à `subscription_payments`. Pour une base PostgreSQL de production, utiliser une migration Alembic versionnée avant déploiement ; ne pas compter sur `create_all` pour modifier les tables existantes.

### Limites connues
- Aucun paiement Mobile Money direct n'est intégré : la vérification reste manuelle par le Super Admin.
- Les limites d'utilisateurs et de produits sont appliquées sur les créations via l'API, mais les quotas doivent encore être harmonisés avec les imports, les commandes publiques et les autres chemins de création avant production.
- Le Directeur IA n'est pas encore programmé dans cette version. La version 1.3 prépare et sécurise son droit d'accès Premium ; le moteur conversationnel et les analyses métier sont prévus dans la version 1.4.
- Les permissions granulaires et la gestion des abonnements doivent faire l'objet de tests de sécurité complets avant commercialisation.

### Vérifications 1.3
- `python -m py_compile app/*.py` : réussi.
- `node --check frontend/subscription.js` : réussi.
- `node --check frontend/platform.js` : réussi.
- L'import/démarrage de l'API n'a pas pu être exécuté dans l'environnement de génération, car `python-jose` n'y est pas installé. Installer `requirements.txt` avant le test fonctionnel.


## Version 1.4 — Directeur IA (Premium)

Cette version ajoute un assistant conversationnel pour l'administrateur de l'entreprise. Il peut répondre sur la base des ventes, encaissements, produits, stocks et dépenses enregistrés dans l'espace sélectionné. Les conversations sont persistées et isolées par entreprise et par utilisateur.

### Configuration du moteur IA

1. Créez/configurez une clé API auprès du fournisseur IA utilisé par votre organisation.
2. Renseignez `OPENAI_API_KEY` dans le fichier `.env` du serveur.
3. Facultativement, configurez `OPENAI_MODEL` (valeur par défaut : `gpt-4.1-mini`).
4. Redémarrez l'API.

Sans clé configurée, l'interface et les endpoints affichent un message explicite de configuration manquante : aucune réponse artificielle n'est inventée. La clé reste exclusivement côté serveur et ne doit jamais être placée dans le JavaScript du navigateur.

### Accès et confidentialité

- Accès réservé à un membre OWNER/ADMIN/ADMINISTRATEUR/PROPRIETAIRE de l'entreprise.
- Abonnement `PREMIUM` avec statut `ACTIVE` obligatoire, et fonctionnalité `director_ai` activée dans le catalogue Premium.
- Chaque requête vérifie l'appartenance à l'entreprise et la propriété de la conversation.
- Le contexte transmis au moteur IA est construit exclusivement à partir des enregistrements de l'entreprise demandée. Les données nominatives des clients ne sont pas transmises.
- Les réponses de l'IA sont des conseils. Le Directeur IA ne peut pas effectuer de paiement, modifier le stock ou lancer une action opérationnelle. Une validation humaine est obligatoire.

### Limites de cette version

- Le moteur IA nécessite une clé API et une connexion Internet côté serveur.
- Les analyses financières ne peuvent pas dépasser la qualité des données saisies. Les marges et bénéfices ne sont pas présentés comme certains lorsque les coûts fiables ne sont pas disponibles.
- Les conversations sont conservées dans la base de données; une politique de rétention et un bouton de suppression devront être ajoutés avant la production.
- Cette version utilise `Base.metadata.create_all` comme les prototypes précédents. Avant production, créer des migrations Alembic, protéger les secrets, limiter les appels/coûts, ajouter des tests automatisés, journaliser les accès et faire un audit de sécurité.
- Aucun test de bout en bout auprès du fournisseur IA ne peut être réalisé sans clé API valide.


## Prototype 1.5 — Directeur IA proactif

Cette version ajoute les indicateurs proactifs, le rapport quotidien, une projection simple des ventes sur 7 jours, des propositions de réapprovisionnement et la dictée vocale via les API vocales du navigateur (selon compatibilité et autorisation microphone). Les fonctions restent réservées à un administrateur d'une entreprise disposant d'un abonnement Premium actif.

Les prévisions sont des extrapolations simples, non garanties. Les propositions d'actions sont enregistrées avec statut `PENDING`; une validation ou un refus est historisé, mais ne déclenche pas automatiquement d'achat, de paiement, de modification de stock ni d'envoi de message. Les actions doivent encore être réalisées dans les modules métier.

La nouvelle table `director_ai_action_proposals` est créée automatiquement dans les bases locales de prototype. Avant production, créer une migration Alembic versionnée, ajouter des tests d'isolation multi-entreprises et de permissions, protéger les journaux et tester les API vocales sur les navigateurs ciblés.

## Prototype 1.6 — Briefing quotidien du Directeur IA

Cette version ajoute `GET /businesses/{business_id}/director-ai/briefing`, protégé par le contrôle Premium et les droits administrateur déjà appliqués au Directeur IA. Le briefing est chargé automatiquement à l'ouverture du module et peut être actualisé manuellement.

Il présente :
- le résumé des ventes, du chiffre d'affaires, des encaissements confirmés et des dépenses du jour ;
- les écarts de rapprochement entre `Sale.amount_paid` et les paiements confirmés associés, à vérifier (ce signal n'est pas une accusation de fraude) ;
- les produits suivis en stock, présents depuis au moins 30 jours, avec stock positif et sans ligne de vente sur les 30 derniers jours ;
- l'activité descriptive par compte créateur de vente sur 30 jours.

Limites : les dates sont calculées en UTC côté serveur ; le fuseau horaire métier n'est pas encore configurable. Les indicateurs d'employés mesurent les ventes enregistrées sous leur compte, pas les heures ni la qualité du travail. Le produit sans vente récente peut être saisonnier ou vendu hors application. Ce briefing ne déclenche aucune action automatiquement.

La version reste un prototype. Prévoir des migrations Alembic, des tests d'intégration et une validation des règles métier avant production.


## Prototype 1.7 — Directeur IA contextuel

Cette version ajoute trois outils Premium au Directeur IA :

- **Mémoire de direction** : l'administrateur peut enregistrer des objectifs, préférences et contraintes durables. Cette mémoire est isolée par entreprise et par administrateur, puis injectée dans le contexte des conversations de ce même espace. Elle peut être modifiée ou effacée depuis l'interface. Il ne s'agit pas d'un apprentissage automatique des données personnelles : l'administrateur contrôle le contenu mémorisé.
- **Comparaison mensuelle** : compare le mois en cours à date avec la même durée du mois précédent (ventes, chiffre d'affaires, encaissements confirmés et dépenses).
- **Rapport hebdomadaire** : présente la dernière semaine complète et la compare à la semaine précédente.

Nouveaux endpoints (tous protégés par le contrôle Premium et les droits administrateur) :

- `GET /businesses/{business_id}/director-ai/memory`
- `PUT /businesses/{business_id}/director-ai/memory` avec `{ "content": "..." }` (5 000 caractères maximum)
- `GET /businesses/{business_id}/director-ai/monthly-comparison`
- `GET /businesses/{business_id}/director-ai/weekly-report`

La mémoire est ajoutée au contexte IA sans mélanger les espaces. Les comparaisons sont descriptives : elles ne démontrent pas à elles seules les causes des variations. Les périodes sans historique sont signalées comme telles.

**Compatibilité base existante :** SQLAlchemy `create_all` crée la nouvelle table `director_ai_memories` lors du démarrage local. Pour PostgreSQL en production, créer une migration Alembic versionnée avant déploiement.


## Prototype 1.8 — Bons de commande automatiques

Cette version ajoute la préparation de bons de commande à partir des produits dont le stock est **strictement inférieur** au seuil minimum. La fonctionnalité est réservée aux abonnements **Basic et Premium actifs** ; elle est explicitement refusée pour Standard côté API.

Fonctionnement :
- Associer chaque article à un fournisseur (un fournisseur principal par article).
- Consulter les articles en dessous du seuil et les quantités proposées.
- Générer un bon distinct pour chaque fournisseur, regroupant ses articles.
- La quantité proposée vise un stock cible égal au seuil minimum multiplié par le coefficient choisi (2 par défaut).
- Imprimer le bon ou l'enregistrer en PDF depuis la fenêtre d'impression du navigateur.
- Si le fournisseur a une adresse e-mail, préparer un message avec le détail du bon via le logiciel de messagerie de l'utilisateur.
- Marquer manuellement le bon comme envoyé après son envoi effectif.

La génération ne crée pas une facture d'achat et ne modifie pas le stock : le stock n'augmente qu'à la réception des marchandises via l'enregistrement de la facture d'achat. L'envoi automatique d'e-mails n'est pas activé ; la version prépare un e-mail via `mailto`. Les nouvelles tables sont créées par `create_all` dans ce prototype ; avant production, créer une migration Alembic versionnée et tester la migration sur une copie de la base.


## Prototype 1.9 — Suivi des approvisionnements

- Cycle de vie des bons : brouillon, envoyé, confirmé par le fournisseur, réception partielle, réception complète ou annulé.
- Réception partielle ou totale par ligne de commande.
- Le stock augmente uniquement à la réception réelle, jamais à la génération ou à l'envoi du bon.
- Chaque réception crée une trace, un mouvement d'entrée de stock et une facture fournisseur correspondant aux quantités reçues.
- Contrôle serveur des quantités restantes pour empêcher les sur-réceptions.
- Historique des réceptions par bon de commande.
- Fonction réservée aux abonnements Basic et Premium actifs ; Standard reste exclu.

Cette version ajoute les tables `purchase_order_receipts` et `purchase_order_receipt_items`. `create_all` crée les nouvelles tables dans une base neuve. Pour une base de production existante, appliquer une migration Alembic versionnée avant déploiement.


## Prototype 2.0 — Gestion multi-magasins et multi-dépôts

Cette version ajoute une gestion des stocks par emplacement au sein d’une même entreprise :

- Création d’emplacements de type magasin, entrepôt, dépôt, kiosque ou autre, avec code unique, adresse et responsable renseigné.
- Création automatique d’un **Magasin principal** lors du premier accès au module. Les quantités historiques du stock global sont reprises dans ce magasin principal, sans supprimer ni écraser les anciennes données.
- Inventaire indépendant par emplacement : quantités, seuils, statut de stock faible et valorisation au prix d’achat.
- Entrées, sorties et ajustements localisés, avec mouvements horodatés et utilisateur à l’origine.
- Transferts entre emplacements : contrôle du stock source, sortie et entrée correspondantes, historique de transfert. Le transfert ne modifie pas le stock total de l’entreprise.
- Le stock global historique est recalculé comme la somme des stocks localisés. Les anciens flux de vente, achats, réception, fabrication et commandes restent rattachés au Magasin principal lorsqu’un module multi-site est initialisé.
- Un emplacement non principal ne peut être désactivé que lorsque son stock est nul. Le magasin principal ne peut pas être désactivé.

Endpoints ajoutés :

- `GET/POST /businesses/{business_id}/stock-locations`
- `PATCH /businesses/{business_id}/stock-locations/{location_id}`
- `GET /businesses/{business_id}/stock-locations/{location_id}/inventory`
- `POST /businesses/{business_id}/stock-locations/{location_id}/movements`
- `POST /businesses/{business_id}/stock-transfers`
- `GET /businesses/{business_id}/stock-transfers`

Toutes les routes vérifient l’appartenance à l’entreprise et filtrent les données par `business_id`. Le transfert est enregistré dans une transaction de base de données.

**Limites à traiter avant production :** les ventes et commandes existantes utilisent encore le Magasin principal par défaut ; le choix explicite d’un emplacement de vente ou de préparation devra être ajouté dans les écrans de caisse, tables et boutique. Le champ responsable est informatif : l’affectation des employés et les permissions limitées à un emplacement ne sont pas encore appliquées. Il faut ajouter des migrations Alembic versionnées, des verrous/concurrence renforcés sur les mouvements, des tests de charge et des sauvegardes avant toute mise en production.


## Prototype 2.2 — ergonomie et navigation
- Refonte visuelle responsive : navigation des modules persistante, panneaux harmonisés, formulaires plus lisibles, tableaux plus faciles à parcourir et affichage mobile amélioré.
- Correction de la navigation entre tous les modules : changer de rubrique masque désormais correctement les autres vues, y compris magasins/dépôts, recettes/fidélité, rapports et Directeur IA.
- Libellés des permissions traduits en français pour faciliter la création de rôles personnalisés.
- Libellés de paiement mobile harmonisés dans le formulaire des dépenses. Les valeurs techniques historiques restent compatibles avec l'API.

Cette version est une amélioration de l'interface et de la navigation du prototype 2.0. Elle ne constitue pas encore l'activation de permissions isolées par magasin ni une validation de mise en production.


## Prototype 2.2 — protection et réinitialisation des données
- Sauvegarde JSON des données d'une entreprise (`GET /businesses/{id}/data/backup`).
- Remise à zéro des quantités de stock et suppression des mouvements/transferts, avec conservation du catalogue, des catégories et des emplacements (`POST /businesses/{id}/data/reset-stock`).
- Réinitialisation des données d’activité (ventes, paiements, clients, ardoises, achats, dépenses, commandes, recettes, fidélité et stocks) tout en conservant le catalogue, les fournisseurs et les emplacements (`POST /businesses/{id}/data/reset-activity`).
- Retrait d'un produit du catalogue actif (désactivation logique ; les anciens tickets et factures sont conservés) (`DELETE /businesses/{id}/products/{product_id}`).
- Suppression définitive d'une entreprise et de ses données liées (`DELETE /businesses/{id}`). Le compte utilisateur MPB est conservé.
- Les actions destructives sont réservées au rôle OWNER et exigent le mot de passe du propriétaire ainsi que la saisie exacte du nom de l'entreprise.
- La sauvegarde JSON est à télécharger et conserver avant toute suppression. Cette sauvegarde est une archive de données pour consultation/restauration assistée ; aucun import automatique de restauration n'est encore fourni.

## Prototype 2.3 — navigation clarifiée et stock initial

Cette version conserve les fonctions et les identifiants de formulaires de la 2.2, tout en ajoutant une barre d'accès direct aux sous-fonctions Clients, Ardoises, Fournisseurs, Approvisionnement, Équipe, Dépenses, Recettes et Fidélité. Les formulaires ne sont pas dupliqués : chaque fonction conserve un seul emplacement de saisie.

Le formulaire produit distingue désormais la **quantité initiale** (stock réellement disponible à la création) du **stock minimum** (seuil d'alerte). La création du stock initial génère aussi un mouvement d'entrée d'inventaire. Si le suivi de stock est désactivé, la quantité initiale est ignorée.

Les options de paiement mobile sont regroupées sous « Paiement Mobile » dans les listes concernées. Cette version reste un prototype de test. Faites une copie de sauvegarde de votre base avant toute mise à jour ; `create_all` ne remplace pas les migrations de schéma nécessaires en production.

## Correctif sécurité employés — Prototype 2.4

- Les routes `/businesses/{business_id}/...` vérifient désormais côté serveur que le compte est actif et que son adhésion à l'entreprise est encore au statut `active`.
- Une adhésion suspendue est refusée même si l'employé conserve un ancien jeton de connexion.
- La connexion est refusée si un compte non administrateur de plateforme ne possède plus aucune adhésion active.
- Les rôles personnalisés sont contrôlés sur les appels API selon le module et le type d'opération (lecture ou modification). Les rôles OWNER et ADMIN conservent leurs privilèges d'administration.
- Les données métier ne sont pas réinitialisées par ce correctif. Aucune migration destructive n'est exécutée.

Après déploiement, tester avec un compte employé dédié : autoriser uniquement un module, vérifier qu'un autre module renvoie HTTP 403, suspendre l'employé puis vérifier que son ancien jeton renvoie HTTP 403 sur l'espace suspendu.
