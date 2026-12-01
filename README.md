# À propos d'Edifice Frontend Framework

* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Edifice
* Financeur(s) : Edifice
* Développeur(s) : Edifice
* Description : Edifice Frontend Framework.

## Prerequisites

- `pnpm: >= 9 | 10`
- `node: >= 20 | 22`

## Getting Started

```bash
pnpm install
```

### Build

```bash
pnpm run build
```

### Eslint Lint

```bash
pnpm run lint
```

### Eslint Fix

```bash
pnpm run fix
```

### Prettier

```bash
pnpm run format
```

### Publish (fork CGI `@cgi-learning-hub`)

`pnpm publish` ne build pas automatiquement : il faut builder `packages/bootstrap` et `packages/react` avant de publier, sinon le `dist/` publié peut être périmé.


```bash
# install
docker compose run -e CI=true --rm -u "$(id -u):$(id -g)" node \
  sh -c "pnpm install --no-frozen-lockfile"

# build
docker compose run --rm -u "$(id -u):$(id -g)" node \
  sh -c "cd packages/bootstrap && pnpm run build"
docker compose run --rm -u "$(id -u):$(id -g)" node \
  sh -c "cd packages/react && pnpm run build"

# publish (toujours avec --tag campus, pas latest, pour ce fork)
docker compose run -e NPM_TOKEN=<token> --rm -u "$(id -u):$(id -g)" node \
  sh -c "cd packages/bootstrap && pnpm publish --no-git-checks --tag campus --access public"
docker compose run -e NPM_TOKEN=<token> --rm -u "$(id -u):$(id -g)" node \
  sh -c "cd packages/react && pnpm publish --no-git-checks --tag campus --access public"
```

