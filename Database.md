### Using Transaction

### Using LazyCollection

### useDB::listen and cursor

- lazyCollection wraps an iterator, call model `Project::cursor()` will use a generator, `useDB::listen` with close r`eturns $query->sql` to see what happens behind scenes, the cursor is using yield under the hold,
