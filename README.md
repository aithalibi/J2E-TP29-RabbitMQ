# TP29 — Messagerie asynchrone avec RabbitMQ

Mise en place d'un **broker RabbitMQ** et d'un circuit de messagerie complet (exchange → binding → queue → consommateur), piloté uniquement depuis la **console d'administration web**. Aucun code applicatif : l'objectif est de comprendre le modèle AMQP en le manipulant à la main, message par message.

## Objectif du TP

| Étape | Ce qu'on vérifie |
|---|---|
| 1. Exchange | l'exchange `2iteExchange` existe et est de type `direct` |
| 2. Binding | une liaison exchange → queue redirige bien les messages |
| 3. Publish | un message publié avec la bonne routing key atterrit dans la bonne queue |
| 4. Queue | la file `2iteQueue` se remplit et consomme correctement |
| 5. Queued message | le message reste **persistant** tant qu'aucun consommateur ne l'acquitte |
| 6. Get message | un get manuel (`ack` explicite) retire le message de la file |

## Rappels AMQP

| Concept | Rôle |
|---|---|
| **Producer** | publie un message sur un **exchange**, jamais directement dans une queue |
| **Exchange** | aiguille le message selon son type et sa *routing key* |
| **Binding** | règle de routage entre un exchange et une queue |
| **Queue** | file d'attente qui stocke les messages |
| **Consumer** | lit et **acquitte** (`ack`) les messages ; sans `ack`, le message reste en file |

Un exchange `direct` route vers les queues dont la *binding key* est **strictement égale** à la *routing key* du message. C'est le type utilisé ici : il rend le routage prévisible et donc facile à vérifier à l'écran.

## Environnement

- RabbitMQ avec la **management UI** activée (image Docker officielle `rabbitmq:4-management`)
- Console accessible sur `http://localhost:15672` (port publié ici en **15673** sur l'hôte)
- Identifiants : `guest` / `guest` (compte par défaut, à ne jamais exposer hors `localhost`)

```bash
docker run -d --name rabbitmq \
       -p 5672:5672 -p 15673:15672 \
       rabbitmq:4-management
```

La console répond alors sur `http://localhost:15673`. Le port `5672` est celui du protocole AMQP, utilisé par les clients (pas nécessaire pour ce TP 100 % web).

## 1. Création de l'exchange

Onglet **Exchanges** → le formulaire de création renseigne le nom `2iteExchange` et le type `direct`.

![Exchange 2iteExchange créé en type direct](images/01-exchange-2iteExchange.png)

L'exchange apparaît ensuite dans la liste des exchanges déclarés, avec son type et le nombre de bindings associés. Sans binding, un exchange ne fait que **jeter** les messages : il les compte dans `message_stats` mais ne les stocke nulle part. C'est la première erreur à écarter quand « le message a été publié » mais qu'aucune queue ne le reçoit.

## 2. Binding exchange → queue

On associe `2iteExchange` à la queue `2iteQueue` avec une clé de liaison explicite.

![Binding de l'exchange vers la queue](images/02-binding.png)

Le binding est **uni-directionnel** et **cumulable** : une queue peut être liée au même exchange par plusieurs clés. Le routage se fait au moment de la publication — modifier un binding n'a aucun effet rétroactif sur les messages déjà stockés.

## 3. Publication d'un message

Onglet **Publish message** de l'exchange : le champ *Routing key* reprend la clé du binding, et le corps du message contient la chaîne à transmettre.

![Publication d'un message depuis l'exchange](images/03-publish-message.png)

Deux pièges classiques sont visibles à cette étape :

- **Clé erronée** → le message est compté comme publié mais **perdu** (aucune file ne correspond). Toujours vérifier le graphe de routage, pas seulement l'accusé de publication.
- **Persistence** → un message non persistant disparaît au redémarrage du broker. La livraison durable exige *à la fois* un message `persistent` **et** une queue `durable`.

## 4. La queue et son contenu

Onglet **Queues** → `2iteQueue` affiche ses messages en attente (`Ready`) et les consommateurs branchés.

![La queue 2iteQueue et ses messages en attente](images/04-queue.png)

Le compteur `Ready` représente les messages **livrables mais pas encore consommés**. Un compteur `Unacked` non nul, à l'inverse, signale des messages *livrés* à un consommateur qui n'a jamais renvoyé d'`ack` : ils restent immobilisés jusqu'à la fermeture de la connexion (retour en `Ready`) ou la fin du timeout de livraison.

## 5. Message en attente (queued)

En cliquant sur la queue, la console liste les messages stockés et permet d'en inspecter un.

![Détail d'un message en file d'attente](images/05-queued-message.png)

Ce que la console expose pour chaque message :

| Champ | Signification |
|---|---|
| `delivery_mode` | `2` = message persistant (survit au redémarrage) |
| `payload` | le contenu, en octets |
| `exchange` / `routing_key` | la trace du routage effectué à la publication |
| `state` | `ready` tant que personne ne l'a pris |

Le message n'est **pas** perdu s'il n'y a pas de consommateur : c'est tout l'intérêt d'une file — découpler le producteur du consommateur et absorber les pics de charge.

## 6. Consommation avec `Get message`

Le bouton **Get message** de la console agit comme un consommateur manuel : il retire le message de la file. Deux options déterminent le comportement :

| Option | Effet |
|---|---|
| `Ack message requeue false` | acquittement → le message est **supprimé définitivement** |
| `Nack message requeue true` | rejet avec remise en file → le message repasse en `Ready` |

![Consommation du message via Get message](images/06-get-message.png)

En fin de manipulation, le nombre de messages restants diminue d'autant : chaque `Get` acquitté retire un message. C'est le même cycle qu'un client AMQP réel, mais déclenché à la main — ce qui rend visible chaque transition `ready → unacked → (ack) supprimé` ou `→ (nack + requeue) ready`.

## Ce que le TP démontre

1. Un exchange **n'est pas** une queue : sans binding, aucune donnée n'est conservée.
2. Le routage est décidé par la **routing key** au moment de la publication, pas à la consommation.
3. Une queue **stocke** : producteur et consommateur n'ont pas besoin d'être actifs en même temps.
4. L'acquittement (`ack`) est ce qui fait réellement disparaître un message ; sans `ack`, il reste en `Unacked` puis revient en file.

## Bonnes pratiques issues du TP

- Préférer un exchange `direct` avec des clés explicites à un `fanout` quand le routage doit être vérifiable.
- Déclarer les **queues durables** et publier en `persistent` si la perte de message n'est pas acceptable.
- Ne jamais travailler en `guest`/`guest` hors `localhost` : créer un utilisateur dédié avec les seules permissions nécessaires.
- Surveiller `Ready` **et** `Unacked` : une file vide avec beaucoup d'`Unacked` traduit un consommateur bloqué, pas une absence de trafic.

## Structure

```
.
├── README.md
└── images/
    ├── 01-exchange-2iteExchange.png   # création de l'exchange direct
    ├── 02-binding.png                 # liaison exchange -> queue
    ├── 03-publish-message.png         # publication d'un message
    ├── 04-queue.png                   # file 2iteQueue, messages Ready/Unacked
    ├── 05-queued-message.png          # détail d'un message stocké
    └── 06-get-message.png             # consommation manuelle et acquittement
```

Stack : RabbitMQ 4.x · management plugin · port AMQP `5672` · console web `15672` (`15673` via Docker)
