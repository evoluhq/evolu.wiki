Everything except ID is nullable. The reason is that Evolu CRDT syncs row column values one by one, so we can and will have unsynced rows. The idea is it's up to the app to handle consistency in runtime.

The problem we are dealing with is that with local-first data, we want to avoid data migrations as much as possible because migrations are possible only in the client, and that's very costly because it's data duplication (we can't delete in CRDT). In other words, we don't want to change already created data, yet we have to render them.

As app schema evolves, some columns are added while others are considered obsolete. Imagine the address string column being replaced with the addressId foreign key column. Evolu adds columns (and tables) lazily as they are defined in `createHooks` function, so it's OK to add new ones, but we have to render both models, the previous and the current. Note while we can't remove already defined columns (we can't delete them in the history), we can just stop using them. We can't fight with nullability, but we can embrace it.

Imagine this initial code to ensure only loaded rows:

```tsx
<ul>
  {rows.map(
    ({ id, title, address }) =>
      title != null &&
      address != null && (
        <TodoItem key={id} title={title} address={address} />
      )
  )}
</ul>
```

Later, we will add `addressId` column.

```tsx
<ul>
  {rows.map(
    ({ id, title, address, addressId }) =>
      title != null &&
      (address != null || addressId != null) && (
        <TodoItem key={id} title={title} ... />
      )
  )}
</ul>
```

We have to do some transformation to merge both models into one. I believe this is the right approach and Evolu will provide some DX helper for that, probably in useQuery Hook, once common use cases emerge.


