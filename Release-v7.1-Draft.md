## Release v7.1: Internal Refactoring
### New Features
1. Waitlist number is available on section/course modal.
2. Events will be highlighted on mouse hover.
3. Events now can be copied.
### Optimizations
1. Algorithm bootstrapping time is reduced by 60%, resulting from the optimization of string-similarity.
### Internal changes
1. IndexedDB is used in place of LocalStorage for catalog data.
2. The `All` property now stores sections ids rather than section indices.
3. Section instances are created through `Object.create` and are unique in memory. They are never copied.
4. Vuetify is removed to reduce code bundle size and style conflicts. Components are replaced with their Bootstrap counterparts.
5. Documentation update