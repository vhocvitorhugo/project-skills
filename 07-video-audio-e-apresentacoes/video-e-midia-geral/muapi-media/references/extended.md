# Conteúdo modularizado

```bash
curl --fail --silent --show-error --connect-timeout 10 --max-time 60 \
  "https://api.muapi.ai/api/v1/models" \
  | jq -r '.models[] | [.name, .category, .endpoint] | @tsv'
```

### One text-to-video request

```text
1. Discover a current Text to Video model.
2. Fetch its detailed input_schema and confirm that prompt and the requested
   duration/resolution fields are accepted.
3. Obtain approval, submit one POST with MUAPI_API_KEY, and save request_id.
4. Poll the result endpoint at most 120 times.
5. Download the HTTPS output without the API key and validate the video file.
```

## Best Practices

- Treat the live model catalog and detailed schema as authoritative.
- Keep each generation request explicit and obtain approval before billable
  work.
- Submit one POST per task; retry only bounded, idempotent GET polling.
- Use a finite polling deadline and preserve the request ID on failure.
- Keep API keys in the environment or an approved secret manager.
- Use temporary files with restrictive local permissions and remove sensitive
  response data after the workflow finishes.
- Validate HTTPS output URLs, size, content type, and basic image/video decode
  before handing media to another tool.
- Respect prompt rights, model restrictions, and the user's consent for any
  uploaded reference media.

## Limitations

- This is an instruction-only skill; it does not install an SDK or background
  worker.
- Models, schemas, prices, output retention, and supported fields can change;
  the live catalog is authoritative.
- Generation is asynchronous and may take minutes or fail after submission.
- Output URLs can expire and may not be reusable as permanent asset links.
- A successful HTTP response does not guarantee a valid or usable media file.
- This skill does not replace human review of media quality, rights, safety, or
  provider policy compliance.

## Security & Safety Notes

- Treat prompts and reference media as data sent to a third party; obtain
  consent and avoid unnecessary personal or confidential information.
- Never log, echo, commit, or include `MUAPI_API_KEY` in JSON payloads or
  process arguments; pass authenticated curl headers through protected stdin or
  a protected config file.
- Do not forward the API key to output hosts, redirects, browser URLs, or
  user-controlled domains.
- Do not use this workflow for bulk generation, file hosting, or unrelated
  network transfers without explicit authorization.
- Keep generated media in a controlled output directory and inspect it before
  opening or sharing it.

## Common Pitfalls

- **Problem:** The API returns a validation error.
  **Solution:** Fetch the selected model's current schema and rebuild the
  payload from its required fields and allowed values.
- **Problem:** A timeout occurs immediately after POST.
  **Solution:** Preserve the request ID if available and poll it before
  considering any resubmission.
- **Problem:** The output is HTML, JSON, or an empty file.
  **Solution:** Check the HTTPS URL, response status, content type, file size,
  and basic media decode before treating it as generated output.
- **Problem:** A download request would send the API key to a CDN.
  **Solution:** Create a fresh header-free download request and validate every
  redirect destination.

## Additional Resources

- [MuAPI API reference](https://muapi.ai/docs/api-reference) for authentication,
  request lifecycle, and endpoint details.
- [MuAPI AI video API](https://muapi.ai/ai-video-api) for current video
  capabilities and model-oriented discovery.
