Tenants are the backbone to multi-tenancy. This starter kit works using a single database approach, meaning that for each tenanted resource it has an associated `tenant_id` attribute. When querying a `tenant_id` query scope is added to ensure that only the data for that tenant can be accessed.

In order to make a resource multi tenanted, ensure that it has a `tenant_id` column within the migration for that database table. Then for the model, simply add the `Tenantable` trait. This ensures that when querying the query scope is used. For example:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;
use SaaS\Database\Tenantable;

class Client extends Model
{
    use Tenantable;

    //
}
```