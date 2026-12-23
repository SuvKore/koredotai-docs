# Troubleshooting

Use these procedures to diagnose. **simulated** CloudBridge API issues.

## 401 Unauthorized

**Symptom:** An example API client receives `401`.

**Possible causes:** Missing or incorrect bearer token.

**Check:**

1. Confirm the `Authorization` header exists.
2. Confirm the value begins with `Bearer `.
3. Verify the token comes from an approved secret store in a real environment.
4. Retry only after correcting the configuration.

## 404 Not Found

**Symptom:** A resource lookup returns `404`.

1. Check the resource identifier.
2. Confirm the expected API version and path.
3. Check whether the resource exists in the intended environment.

## Documentation build fails

1. Run `python -m mkdocs build --strict` in the project root.
2. Check the reported filename and line.
3. Confirm every page in `mkdocs.yml` exists.
4. Fix broken relative Markdown links.
5. Re-run the build and [validator](../README.md).
