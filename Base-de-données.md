## Utilisateurs et profils

Un utilisateur qui se crée un compte sur Nplex recevra automatiquement un nouveau profil ainsi qu'un rôle qui déterminera ses permissions et accès aux données à travers la plateforme. Le rôle attribué par défaut est celui du moindre privilège: `visitor` (voir plus bas).

## Projets

Les fiches-projet de Nplex sont composées de diverses métadonnées recueillies et gérées selon deux modes:

1. Des données entrées directement sur Nplex par les éditeurs de fiches; 
2. Des informations complémentaires inférées au moment de consultation de la fiche (côté-client, sans rétention dans la base de données) en croisant ces premières données avec des jeux de données de sources externes (Ville de Montréal, Gouvernement du Québec, etc.).

Du premier groupe de données, certaines sont de nature plutôt "libre" (ex.: `description`, `location_geometry`, etc.) alors que d'autres sont cadrées plus strictement, basées sur des listes contrôlées de descripteurs pré-définis par les administrateurs et éditeurs de contenu.

```mermaid
flowchart TB
  src1[(Base de données Nplex)]
  src2[(Données API externes)]
```

### Les descripteurs de projet

Les descripteurs de projets (ou `projects_descriptors`) sont une collection de listes contrôlées et statiques établies au sein de la base de données afin de permettre une description normalisée de certaines caractéristiques de base des projets. Ces listes sont les suivantes:

#### Catégorie de projet (`project_category`)

#### Type de projet (`project_type`)

##### Association des types de projets aux grandes catégories

#### Propriété du site de projet (`project_site_ownership`)

## Organisations

## Acteurs

## Types enumérés

Outre les listes contrôlées, la base de données de Nplex met en place un ensemble de types énumérés (_enums_) servant à typer des métadonnées selon des critères qui ne sont pas prévus d'évoluer (ou qui évolueront très rarement).

### Rôle d'utilisateur

Il est possible d'explorer Nplex en tant qu'utilisateur non-authentifié (sans compte) et en tant qu'utilisateur authentifié (avec compte). Le système d'utilisateurs authentifiés de la plateforme s'appuie sur un ensemble de 4 rôles complémentaires:

- `nplex`
  
  Ce rôle doit en tout temps être attribué à __un seul et unique__ profil (cette attribution se fait automatiquement lors du premier enregistrement de compte). Il dénote un compte administrateur au statut particulier et à usages variés:
  - Le profil avec ce rôle se fait relégué automatiquement les droits d'auteur pour les fiches dont l'auteur d'origine décide de supprimer sont compte. Cela évite ainsi de perdre le travail fait. Si un utilisateur désire supprimer ses fiches, il doit le faire avant de supprimer son compte.
  - Les publications « officielles » de la plateforme (les guides, les nouvelles, etc.) devraient être attribuées à ce profil. Pour ce faire, les utilisateurs `admin` auront l'option d'attribuer au dit profil les publications qu'ils créent. Cependant les modifications subséquentes des données devraient être rattachées au utilisateurs qui en sont à l'origine.

- `admin`

  Les administrateurs représentent des comptes individuels des membres du noyau de l'équipe, qui détiennent un ensemble de permissions nécessaires pour gérer les listes contrôlées, le statut de publication des fiches, la révocation ou la modification des rôles d'autres utilisateurs, etc.

- `editor`

  Les utilisateurs éditeurs sont les principaux créateurs de contenu et détiennent les permissions requises pour publier leur propres fiches.

- `visitor`

  Le rôle de visiteur est celui attribué par défaut aux nouveaux utilisateurs, au moment de la création de leur compte. Ces utilisateurs peuvent créer leur propres fiches, mais doivent passer par un processus de soumission et d'approbation s'ils désirent de publier celles-ci. Ils ne détiennent pas les doit requis pour modifier les listes contrôlées.

### Statut de publication

Comme nous voulons permettre aux utilisateurs-visiteurs de proposer l'ajout de nouvelles fiches à la base de données en même temps que de permettre au créateurs de contenus de _dé-publier_ dynamiquement leur fiches, nous définissons un type décrivant les statuts de publication possibles.

- `unpublished`

  Par défaut, toute fiche créée sur nplex détient un statut de « non-publication », c'est à dire qu'elle ne sont pas diffusées publiquement. Toutefois, ces fiches demeurent accessibles à l'utilisateur `nplex`, aux `admin`, à l'auteur de la fiche, ainsi qu'aux utilisateurs collaborateurs invités par l'auteur.

- `pending_approval`

  Ce statut de publication correspond à une demande en attente d'approbation et s'applique uniquement aux fiches créées par des utilisateurs de rôle `visitor`.

- `rejected_approval`

  Une publication rejetée signifie une publication ayant fait objet d'une demande de publication (par un utilisateur visiteur) et ayant été refusée par un `admin` lors de sont processus d'approbation. Ces fiches demeurent accessibles aux auteurs et utilisateurs qui en sont collaborateurs et peuvent être resoumise pour publication après modification.

- `published`

  Toute fiche portant ce statut sera accessible publiquement sur le site, tant aux utilisateurs authentifiés qu'aux utilisateurs sans compte.