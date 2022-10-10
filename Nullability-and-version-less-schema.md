Everything except ID is nullable because Evolu CRDT syncs row columns one by one. It's up to the app to handle consistency in runtime. We want to avoid data migration on sync as much as possible because it would be very costly for the client to migrate all its data. We can't fight with nullability, but we can embrace it.

As DB schema evolves, some columns are added while others are considered obsolete or replaced with new ones. Note while we can't remove already defined columns (we can't delete them in the history), we can add a new column anytime later because Evolu creates table columns lazily.

## Added column

After the initial release, an added column must be nullable because the app has to render already created data, and that's OK. It's technically a new feature for new data. The older version of the app is unaffected and can be updated for new data.

## Obsolete column

What if we decide some column is not required anymore? Then we just stop using it. The older version of the app will stop seeing new data because of that missing column, and that's OK. The older version of the app is unaffected and can be updated for new data.

## Replaced column

The last case is replacing a column with a new one or more. Then our application has to handle all existing variations by merging them into a union type, and that's OK. The older version of the app is unaffected and can be updated for new data.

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