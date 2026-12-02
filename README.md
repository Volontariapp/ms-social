# ms-social

Social graph service of the Volontariapp platform: follows, blocks, likes, event participation and wishes, and post to event links, stored in Neo4j and exposed over gRPC.

## Overview

- Stores the social graph in **Neo4j**: `SocialUser`, `SocialPost` and `SocialEvent` nodes and the relations between them, queried with Cypher. Graph traversal serves the feed, follower lists and event recommendations.
- Also uses a PostgreSQL database (`ms_social`) for the transactional outbox (`jobs_outbox`, `event_queue`, `job_audit`) and the `social_edge` table, a relational mirror of the graph relations.
- Headless service: it only exposes gRPC endpoints (contracts from `proto-registry`, consumed through `@volontariapp/contracts` and `@volontariapp/contracts-nest`), called by the `api-gateway` with a signed internal token and by other services (`ms-user`, `ms-post`, workers and post-processors).
- Business logic and repositories live in the shared package `@volontariapp/domain-social` (in `npm-packages`).
- Publishes domain events through the outbox, relayed to Redis Streams by `outbox-runners`.

## gRPC API

Each module exposes a command service and a query service (`src/modules/<module>/controllers/`):

| Module | Purpose | Examples of methods |
| :--- | :--- | :--- |
| `user-node` | User nodes in the graph | `createUserNode`, `deleteUserNode`, `getUserNode` |
| `relationship` | Follows and blocks | `postFollowUser`, `deleteFollowUser`, `postBlockUser`, `getMyFollows`, `getMyFollowers`, `getMyBlocks`, `getWhoBlockedMe`, `getIsFollowing` |
| `publication` | Post nodes, authorship and feed | `createPostNode`, `postUserOwn`, `getUserPosts`, `getFeed` |
| `interaction` | Post likes | `postLikePost`, `deleteLikePost`, `getUserLikes`, `getPostLikers`, `GetPostsLikeSummary` |
| `participation` | Event nodes, participation, wishes, attendance, recommendations | `createEventNode`, `postUserParticipateEvent`, `postUserWishEvent`, `setEventAttendance`, `getEventParticipants`, `getEventAttendees`, `CountEventParticipants`, `GetRecommendedEventIds`, `GetSearchExclusions` |
| `event-post-link` | Links between posts and events | `linkPostToEvent`, `unlinkPostFromEvent`, `getEventRelatedToPost`, `getEventPosts`, `GetEventsRelatedToPosts` |

Most write and read methods also have an `admin*` variant. The full list is in the controllers and in the `.proto` files of `proto-registry`.

## Events

Written to `event_queue` by `@volontariapp/domain-social`:

| Event | When |
| :--- | :--- |
| `post.liked`, `post.unliked` | A user likes or unlikes a post |
| `event_social.wished`, `event_social.unwished` | A user adds or removes an event from their wishes |
| `event_social.attendance_set` | An organizer records attendance for a participant |

## Neo4j and `social_edge`

- On startup, `Neo4jSchemaInitializer` (`src/providers/database/neo4j-schema.initializer.ts`) creates the unique constraints on `SocialUser.userId`, `SocialPost.postId` and `SocialEvent.eventId` (`IF NOT EXISTS`).
- After a Neo4j restart, a warm-up runs (`src/providers/warmup/`); while it runs, the readiness probe (`GET /health`) answers 503 so Kubernetes keeps traffic away from the pod.
- In `sync` write mode (the only mode wired so far), every relation written to Neo4j is mirrored into the PostgreSQL `social_edge` table by `SocialEdgeMirrorService`. A mirror failure is logged and does not fail the RPC; the backfill script reconciles the table:

```bash
yarn build
yarn backfill:social-edge                 # dry run: counts, writes nothing
node dist/scripts/backfill-social-edge.js --apply --batch-size=1000 --kinds=LIKE,FOLLOW,WISH,PARTICIPATE
```

## Getting started

### Prerequisites

- Node.js 24 (the version used by the `Dockerfile`)
- Yarn 4 (`corepack enable`)
- Neo4j (Bolt, default `localhost:7687`) and PostgreSQL; the shared local stack is provided by [`ci-tools`](https://github.com/Volontariapp/ci-tools)
- The internal token public key referenced by `auth.internalPublicKeyPath` (`certs/internal.pub` by default)

### Install and run

```bash
yarn install

# Run the PostgreSQL migrations (outbox tables and social_edge)
yarn migration:run:local

# Start with hot reload (NODE_ENV=local, or start:dev for NODE_ENV=development)
yarn start:local
```

The process serves gRPC on `microServices.msSocialUrl` (default `localhost:5004`) and an HTTP server on `port` (default `3004`) for the health endpoint.

### Tests and lint

```bash
yarn test        # unit and integration tests (*.spec.ts under src/)
yarn test:cov
yarn lint
```

End-to-end tests run in CI through the shared `ci-tools` E2E orchestrator.

### Migrations

```bash
yarn migration:generate
yarn migration:run:<local|dev|test|prod>
yarn migration:revert:<local|dev|test|prod>
```

`src/migrations/common/` holds the outbox and job audit tables shared across services; `src/migrations/domain/` holds `social_edge`.

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/*.config.json` (selected by `NODE_ENV`) and validated against `CustomConfig` (`src/config/base-config.ts`). Environment variables override values through `config/custom-env-vars.json`:

| Variable | Config key | Purpose |
| :--- | :--- | :--- |
| `PORT` | `port` | HTTP port (health) |
| `NEO4J_SCHEME`, `NEO4J_HOST`, `NEO4J_PORT`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`, `NEO4J_AUTH_SCHEME`, `NEO4J_REALM` | `neo4j.*` | Neo4j connection |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | `db.*` | PostgreSQL connection |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | `logger.*` | Logging |
| `AUTH_INTERNAL_PUBLIC_KEY_PATH` | `auth.internalPublicKeyPath` | Verifies the internal token minted by the gateway |
| `MS_USER_URL`, `MS_POST_URL`, `MS_EVENT_URL`, `MS_SOCIAL_URL`, `MS_WS_URL` | `microServices.*` | gRPC addresses (own listen address and peers) |
| `SOCIAL_WRITE_MODE` | `socialWriteMode` | `sync` (default) or `async`; `async` is not wired yet and falls back to `sync` |

## Project structure

```text
src/
├── main.ts                 # Bootstrap: config, logger, gRPC microservice
├── app.module.ts
├── config/                 # CustomConfig, TypeORM data source
├── grpc/                   # gRPC client registrations
├── migrations/             # common/ (outbox) and domain/ (social_edge)
├── providers/
│   ├── database/           # Neo4j driver, schema initializer, TypeORM module
│   └── warmup/             # Neo4j warm-up and readiness middleware
├── scripts/                # social_edge backfill
└── modules/                # user-node, relationship, publication, interaction,
                            # participation, event-post-link, social-edge
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the split between this service and `@volontariapp/domain-social`.

## CI/CD

`.github/workflows/ci.yml` calls the reusable workflows of `ci-tools` (lint, tests, Docker image, E2E) and, on `main`, updates the submodule in the `deploy` repository (GitOps with ArgoCD).

## Related repositories

- [api-gateway](https://github.com/Volontariapp/api-gateway): REST entry point that calls this service
- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/domain-social` and the shared packages
- [proto-registry](https://github.com/Volontariapp/proto-registry): gRPC contracts
- [ms-user](https://github.com/Volontariapp/ms-user), [ms-post](https://github.com/Volontariapp/ms-post): services that query the graph
- [outbox-runners](https://github.com/Volontariapp/outbox-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner)
- [ci-tools](https://github.com/Volontariapp/ci-tools), [deploy](https://github.com/Volontariapp/deploy)
- Organization: https://github.com/Volontariapp
