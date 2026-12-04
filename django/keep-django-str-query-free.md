# Keep Django Model Labels Query-Free

Django can call `__str__()` once per row when it renders a model-choice field. If the label performs a lookup, rendering the choices can quietly add a query per row. Build the label from fields the queryset already loaded.

```python
from django.db import models

class Project(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name
```

Put the fetch outside the query-count assertion so the test measures label rendering, not setup:

```python
from django.test import TestCase

class ProjectLabelTests(TestCase):
    def test_rendering_the_label_does_not_query(self):
        saved = Project.objects.create(name="Example")
        project = Project.objects.only("name").get(pk=saved.pk)
        with self.assertNumQueries(0):
            self.assertEqual(str(project), "Example")
```

A scalar is only query-free if it is loaded. If the queryset uses `defer("name")`, the first access to `name` fetches it. A lazy relation can do the same. Keep those lookups out of `__str__()` and check the queryset that supplies the labels.
