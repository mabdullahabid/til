# Refresh a Django Instance After Another Copy Writes It

Two Django model instances loaded from the same database row are still two Python objects. If a helper loads and saves its own copy, the caller’s copy keeps the old field values. That is how a successful write can be followed by a response showing the old state.

For a `Ticket` model with a `status` field:

```python
ticket = Ticket.objects.create(status="open")
other_copy = Ticket.objects.get(pk=ticket.pk)
other_copy.status = "closed"
other_copy.save(update_fields=["status"])

assert ticket.status == "open"

ticket.refresh_from_db(fields=["status"])
assert ticket.status == "closed"
```

Refresh after the helper writes and before you render the response. Pass `fields` when you only need specific fields, or omit it for a normal refresh. Refreshing issues another read and overwrites the refreshed fields, including unsaved local changes to them. It is not a substitute for locks or transaction isolation.
