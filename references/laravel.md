# Laravel before/after

Illustrative. Adapt to the actual schema, engine and semantics. Verify the replacement preserves nulls, soft deletes, casts, timestamps, model events and tenant scoping.

## Collection aggregation after full load

```php
// before: hydrates every order
$total = Order::where('status', 'paid')->get()->sum('amount');
$count = $user->orders->count();
```
```php
// after
$total = Order::where('status', 'paid')->sum('amount');
$count = $user->orders()->count();           // or withCount('orders') on the parent query
```

## N+1 and per-row aggregates

```php
// before
foreach (User::all() as $user) {
    $user->order_total = $user->orders->sum('amount');
}
```
```php
// after
$users = User::withSum('orders', 'amount')->get();   // orders_sum_amount
```

Use `withCount`, `withSum`, `withExists` for aggregates; `with()` only when the related rows are actually rendered.

## Existence check

```php
if ($user->orders->count() > 0) {}       // before: loads all rows
if ($user->orders()->exists()) {}        // after: SELECT EXISTS
```

## Per-row writes

```php
// before
foreach ($ids as $id) {
    Post::find($id)->update(['published' => true]);
}
```
```php
// after: one UPDATE; no model events, no observers, no casts
Post::whereIn('id', $ids)->update(['published' => true, 'updated_at' => now()]);
```

Bulk update skips `updated_at`, so set it explicitly when the column exists. If observers or audit trails must run, keep the loop or dispatch the domain event once for the set.

## Read-modify-write race

```php
// before
$item = Inventory::find($id);
if ($item->quantity > 0) { $item->decrement('quantity'); }
```
```php
// after: atomic, check affected rows
$ok = Inventory::whereKey($id)->where('quantity', '>', 0)->decrement('quantity') === 1;
```

Back it with a `CHECK (quantity >= 0)` constraint on supported engines.

## Find-or-create race

```php
// before
$row = Tag::where('slug', $slug)->first() ?? Tag::create([...]);
```
```php
// after: needs a real unique index on slug
Tag::upsert([['slug' => $slug, 'name' => $name]], ['slug'], ['name']);
```

`upsert` does not fire model events and does not set timestamps unless included in the payload.

## Accessor over same-row fields

```php
// before
protected function totalPrice(): Attribute {
    return Attribute::get(fn () => $this->price * $this->quantity);
}
```
```php
// after: filterable and sortable in SQL
$table->decimal('total_price', 14, 2)->storedAs('price * quantity');
```

Treat the column as read-only: exclude from `$fillable`, and re-fetch after save when the value is needed.

## High-offset pagination

```php
Order::orderBy('id')->paginate(50);          // before: slow at page 2000
Order::orderBy('id')->cursorPaginate(50);    // after: keyset, needs stable unique ordering
```

## Processing large tables

```php
foreach (Order::all() as $order) {}                       // loads everything
foreach (Order::lazyById(1000) as $order) {}              // streams, stable under writes
Order::select(['id','amount'])->chunkById(1000, $fn);     // fewer columns
```

Never use `chunk()` while modifying the column being ordered on; use `chunkById`/`lazyById`.

## Latest row per group

```php
// before: PHP groupBy + sort over every row
```
```php
// after: window function, deterministic tie-breaker
$latest = DB::table('readings')
    ->select('*', DB::raw('ROW_NUMBER() OVER (PARTITION BY account_id ORDER BY recorded_at DESC, id DESC) rn'));
DB::query()->fromSub($latest, 't')->where('rn', 1);
```

## Dynamic identifiers

```php
$q->orderBy($request->sort);                                   // before: injection
$q->orderBy(in_array($request->sort, $allowed, true) ? $request->sort : 'id');   // after
```

Bind values with `?`/named parameters; allowlist column names and sort directions — they cannot be bound.

## Detecting N+1 instead of hoping it's gone

```php
// AppServiceProvider::boot()
Model::preventLazyLoading(! app()->isProduction());
Model::preventSilentlyDiscardingAttributes(! app()->isProduction());
Model::preventAccessingMissingAttributes(! app()->isProduction());
```

`preventLazyLoading` throws `LazyLoadingViolationException` the moment code touches an unloaded relationship in development, instead of leaving the N+1 query to be found later in production monitoring. Customize the failure with `Model::handleLazyLoadingViolationUsing(...)` if a gradual rollout is needed.

## Eager loading with a column list keeps the join keys

```php
// before: silently empty relation if the FK/owner key is dropped from the select
$users = User::with(['posts' => fn ($q) => $q->select('id', 'title')])->get();
```
```php
// after: belongsTo needs the FK on the parent query and the owner key on the related query;
// hasMany needs the parent's local key and the related FK
$users = User::with(['posts:id,user_id,title'])->get();
```

A `select()` or column-list eager load that omits the relationship's join column doesn't error — it just returns an empty relation for every row.

## A single related value without a row-duplicating join

```php
// before: JOIN duplicates the parent row once per related row, or needs a GROUP BY
```
```php
// after: correlated subquery, one row per user
User::query()->addSelect(['last_login_at' => Login::select('created_at')
    ->whereColumn('user_id', 'users.id')
    ->latest()->take(1),
])->withCasts(['last_login_at' => 'datetime'])->get();
```

`withCasts()` is easy to skip and easy to miss: without it, `last_login_at` is a raw string, not a `Carbon` instance. The same subquery works in `orderByDesc(...)` to sort by a related value without a join.

## Scalar aggregates without model hydration

```php
// before: hydrates a model just to read a count
Feature::where('status', 'requested')->get()->count();
```
```php
// after: skips hydration, keeps the model's table/connection
Feature::toBase()
    ->selectRaw("count(case when status = 'requested' then 1 end) as requested")
    ->first();
```

## Conditional counts in one query

```php
Post::withCount([
    'comments',
    'comments as approved_comments_count' => fn ($q) => $q->where('approved', true),
])->get();
```

## EXISTS vs IN — measure both, don't assume

```php
$q->whereHas('company', fn ($q) => $q->where('name', 'like', $term));                 // EXISTS
$q->whereIn('company_id', Company::where('name', 'like', $term)->select('id'));       // IN (subquery)
$q->whereRelation('company', 'name', 'like', $term);                                  // shorthand for whereHas with one condition
```

Neither loads rows into PHP. Which one the planner prefers depends on indexes and cardinality on the actual data — check both with `EXPLAIN` rather than defaulting to one.

## Avoiding the inverse-direction N+1

```php
// before: accessing $comment->feature inside the loop re-queries per comment
$feature->load('comments.user');
```
```php
// after: the parent is already in memory, so give it back without a query
$feature->load('comments.user');
$feature->comments->each->setRelation('feature', $feature);
```

## Bulk operations on an already-loaded collection

```php
$users->toQuery()->update(['active' => false]);   // instead of whereIn('id', $users->modelKeys())
```

Requires a non-empty, single-model-type collection. Same caveat as other bulk writes: no individual Eloquent model events.

## cursor() vs lazy() vs lazyById()

`cursor()` runs one query and yields one model at a time with the lowest PHP memory footprint, but **cannot eager-load relationships**, and some database drivers (notably MySQL/PDO in buffered mode) still load the full result set at the driver level regardless. `lazy()` issues chunked queries and *can* eager-load per chunk, but paginates by offset. `lazyById()` paginates by a unique key (keyset) and is the only one of the three that stays stable while the underlying rows are being written.

## Locking: lockForUpdate needs a transaction; Cache::lock doesn't touch the database

```php
DB::transaction(function () use ($id) {
    $item = Inventory::where('id', $id)->lockForUpdate()->first();   // row lock — must be inside a transaction
    // ...
});
```

`lockForUpdate()`/`sharedLock()` release immediately if not wrapped in `DB::transaction()` — the lock does nothing on its own. For cross-process coordination that doesn't need a database row at all, `Cache::lock('key', $seconds)->block(5, fn () => ...)` is a separate mechanism; give the lease a longer duration than the callback could ever take, since an expired lease lets a second process in while the first is still working.

## Database defaults don't appear on an unsaved model

A migration's `->default('pending')` is invisible to `new Order()->status`, which is `null` until the row is saved and re-fetched. Mirror the default into `protected $attributes = ['status' => 'pending']` only if code needs to read it before saving; keep both in sync by hand.

## Adding a NOT NULL/UNIQUE column to a populated table

```php
$table->string('slug')->unique();   // unsafe directly on a populated table
```

Stage it instead: add the column nullable → deploy application code that tolerates both states → backfill in a bounded, restartable job (not inside the migration) → add the `NOT NULL`/`UNIQUE` constraint in a follow-up migration once the backfill is confirmed complete.
