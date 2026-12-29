# Document counts

Migrated here after I lost access to my college email upon graduation and could no longer access the original project. Only the project title survived.

## New Python exercise

Count invoices regardless of capitalization. Save the example as `exercise.py` and run `python exercise.py` with Python 3.8 or later.

```python
def count_invoices(labels):
    return sum(label.lower() == 'invoice' for label in labels)

assert count_invoices([]) == 0
print(count_invoices(['Invoice', 'memo', 'invoice']))
```

Expected output is `2`.
