Les ressources de type ficher (incluant les photographies et images) présentées sur la plateforme et rattachées aux diverses entitées de la base de données sont gérées à travers un espace de stockage distinct, à l'aide de la fonction « Storage » de Supabase. Les documents y sont organisés selon la structure suivante:

```
Supabase Storage
│
├── Bucket "users"
│   │
│   └── Folder "avatars"
│
├── Bucket "projects"
│   │
│   ├── Folder "images"
│   │
│   └── Folder "ressources"
│   
├── Bucket "organisations"
│   │
│   └── to do
│   
└── Bucket "actors"
    │
    └── to do
```
