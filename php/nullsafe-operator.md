# Nullsafe operator in PHP 8

```php
$country = $order?->customer?->address?->country;
```

If any link in the chain is `null`, the whole expression is `null` instead of an error. It replaces nested `isset()` checks or `?? null` chains.
