# Draqula

**GraphQL client for React apps that don’t need everything.**

Draqula is a tiny, fast and flexible GraphQL client built specifically for React. It
provides simple `useQuery`/`useMutation` hooks, automatic cache invalidation, and
zero configuration in most cases. If you don’t need a full‑blown client such as Apollo
or Relay, Draqula gives you just what you need and nothing you don’t.

---

## 🔧 Installation

```bash
npm install draqula graphql graphql-tag
# or
# yarn add draqula graphql graphql-tag
```

> Draqula uses `graphql-tag` to parse queries. Be sure to install it
> (and `graphql` as a peer dependency) along with Draqula.

---

## 🚀 Quick Start

```jsx
import React from 'react';
import {render} from 'react-dom';
import {Draqula, DraqulaProvider, useQuery} from 'draqula';
import gql from 'graphql-tag';

const client = new Draqula('https://my-graphql-server.com/graphql');

const TODOS_QUERY = gql`
  {
    todos {
      id
      title
    }
  }
`;

function Todos() {
  const {data, isLoading, error} = useQuery(TODOS_QUERY);

  if (isLoading) return <span>Loading…</span>;
  if (error) return <span>Error: {error.message}</span>;

  return (
    <ul>
      {data.todos.map(todo => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  );
}

render(
  <DraqulaProvider client={client}>
    <Todos />
  </DraqulaProvider>,
  document.getElementById('root')
);
```

See [Getting Started](docs/getting-started) in the documentation for more details.

---

## 🔍 Queries (`useQuery`)

Draqula executes queries through the `useQuery` hook. Queries must be defined
outside components and wrapped with the `gql` tag from `graphql-tag`:

```js
import {useQuery} from 'draqula';
import gql from 'graphql-tag';

const TODOS_QUERY = gql`...
`;
```

`useQuery` returns an object containing:

- `data` – server response or `undefined` when loading
- `isLoading` – boolean flag for initial load (cache hits do **not** set this to
  `true`)
- `error` – network or GraphQL error
- `refetch` – function to manually re‑execute the query

**Variables:** pass an object as the second argument to `useQuery`:

```js
const {data} = useQuery(TODOS_QUERY, {page: 1});
```

Changing variables automatically refetches and resets `data`.

**Caching:**

Draqula caches results per query + variable set. A cached response is returned
immediately while a background refetch is performed. Cache can be disabled
globally or per‑query via the `cache` option.

```js
const client = new Draqula(url, {cache: false});
// or
useQuery(TODOS_QUERY, vars, {cache: false});
```

Cache invalidation is aggressive: any mutation that returns a type used by a
query triggers a refetch of that query.

**Refetch:** the `refetch` callback does not clear existing data or set
`isLoading`; it simply re‑runs the query silently.

```js
const {refetch} = useQuery(TODOS_QUERY);
<button onClick={refetch}>Refresh</button>;
```

Other options such as `signal`, `retry`, and `timeout` are available (see
`Draqula` constructor below).

---

## ⚡ Mutations (`useMutation`)

Use `useMutation` to send mutations. As with queries, define the GraphQL
operation outside your component:

```js
const {mutate} = useMutation(CREATE_TODO_MUTATION);

await mutate({title: 'Buy milk'});
```

Variables are passed to `mutate` rather than the hook itself.

**Caching & invalidation:** After a successful mutation, Draqula examines the
returned data, collects all `__typename` values and refetches any active queries
that contain those types. This mechanism requires no normalization or manual
cache manipulation.

If you need to refetch additional queries that Draqula cannot infer, specify
them with `refetchQueries`:

```js
useMutation(UPDATE_USER, {
  refetchQueries: [USER_LIST_QUERY],
  waitForRefetchQueries: true
});
```

Set `refetchQueries` to `false` to disable automatic refetching entirely.

---

## 🔧 Client Options

When creating a `Draqula` instance you can pass an options object:

```ts
interface DraqulaOptions {
  retry?: boolean | number | {
    retries?: number;
    factor?: number;
    minTimeout?: number;
    maxTimeout?: number;
    randomize?: boolean;
  };
  hooks?: ky.Hooks;
  timeout?: number;
  cache?: boolean;
}
```

- `retry` – enable automatic retries on network errors. Accepts a boolean or
  options (leverages [p-retry](https://github.com/sindresorhus/p-retry)).
- `hooks` – pass custom [ky](https://github.com/sindresorhus/ky) hooks.
- `timeout` – request timeout in milliseconds.
- `cache` – global toggle for the internal query cache.

Each query/mutation also supports a subset of these options (see
`QueryOptions` and `MutateOptions` types).

---

## 🛑 Error Handling

Draqula throws two custom error types:

- `GraphQLError` – wraps GraphQL errors returned in the `errors` field.
- `NetworkError` – thrown when the HTTP request fails (non‑2xx response,
  timeout, etc.).

Both types are exported from the package. You can inspect them, show
different UI, or retry logic based on `error.name` or instance checks.

```js
import {GraphQLError, NetworkError} from 'draqula';

try {
  await mutate(...);
} catch (err) {
  if (err instanceof GraphQLError) {
    console.log(err.errors);
  }
}
```

See [Error Handling](docs/error-handling) in the documentation for more
details.

---

## 🧪 Testing & Contributing

The repository contains tests written using [AVA](https://avajs.dev/) and helper
utilities in the `test/` directory. To run the complete test suite:

```bash
npm install
npm test
```

Linting is performed with [XO](https://github.com/xojs/xo) and
`prettier`. Pre‑commit hooks format staged files automatically.

Contributions are welcome! Open an issue or pull request on the
[GitHub repository](https://github.com/vadimdemedes/draqula).

---

## 📄 License

[MIT](LICENSE)
