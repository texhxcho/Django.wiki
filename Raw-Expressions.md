Raw SQL expressions  

class RawSQL(sql, params, output_field=None)[source]  
Sometimes database expressions can’t easily express a complex WHERE clause. In these edge cases, use the RawSQL expression. For example:

~~~~
from django.db.models.expressions import RawSQL  
queryset.annotate(val=RawSQL("select col from sometable where othercol = %s", (someparam,)))
~~~~