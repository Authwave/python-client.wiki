The client can build a link to the provider's administration pages.

## Administration

```python
admin_uri = str(auth.get_admin_uri())
```

The URI points to `/admin/` on the configured provider. Rendering or redirecting is left to the application. Escape attribute values when rendering HTML. The link does not grant administrative access; the provider checks its own authentication and permissions.

---

Next, see [[API reference]].
