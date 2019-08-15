## Release v7.1: Internal Refactoring
### Optimizations
1. Algorithm bootstrapping time is reduced by 60%.
### Internal changes
1. IndexedDB is used in place of LocalStorage for catalog data.
2. The `All` property now stores sections ids rather than section indices.
3. Section instances are created through `Object.create` and are unique in memory. They are never copied.