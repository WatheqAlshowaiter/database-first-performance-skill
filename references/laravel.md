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
// before: PHP groupBy + sort over all listings
```
```php
// after: window function, deterministic tie-breaker
$latest = DB::table('vehicle_listings')
    ->select('*', DB::raw('ROW_NUMBER() OVER (PARTITION BY vin ORDER BY seen_at DESC, id DESC) rn'));
DB::query()->fromSub($latest, 't')->where('rn', 1);
```

## Dynamic identifiers

```php
$q->orderBy($request->sort);                                   // before: injection
$q->orderBy(in_array($request->sort, $allowed, true) ? $request->sort : 'id');   // after
```

Bind values with `?`/named parameters; allowlist column names and sort directions — they cannot be bound.
