# Serialize message/rfc822 Attachments as Nested Messages

When Python parses an attached email with `email.policy.default`, a `message/rfc822` part contains another message. Unlike a regular binary attachment, `get_payload(decode=True)` can return `None`. Get the nested message and serialize it instead.

```python
from email import policy
from email.message import EmailMessage
from email.parser import BytesParser

forwarded = EmailMessage()
forwarded["Subject"] = "Meeting notes"
forwarded.set_content("Bring the agenda.")

outer = EmailMessage()
outer.set_content("See the attached message.")
outer.add_attachment(forwarded, filename="notes.eml")

parser = BytesParser(policy=policy.default)
received = parser.parsebytes(outer.as_bytes())
attachment = next(received.iter_attachments())

assert attachment.get_content_type() == "message/rfc822"
assert attachment.get_payload(decode=True) is None

eml = attachment.get_content().as_bytes()
assert parser.parsebytes(eml)["Subject"] == "Meeting notes"
```

This produces a parseable `.eml`, not a byte-for-byte copy of the original. Keep the original bytes if you need exact archival or signature verification.
