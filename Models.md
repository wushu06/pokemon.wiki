## Scope
<details>
<summary>how to register local scope in model and how to use it?</summary>

> in model

```
  public function scopeActive($query)
    {
        return $query->where('active', 1);
    }
```
> using it
```
$users = User::popular()->active()->orderBy('created_at')->get();
```
</details>  

<details>
<summary>how to use dynamic scope that can accept argument?</summary>

> in model

```
 public function scopeOfType($query, $type)
    {
        return $query->where('type', $type);
    }
```

> using it

```
$users = User::ofType('admin')->get();
```
</details>  
