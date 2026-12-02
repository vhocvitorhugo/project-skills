# Conteúdo modularizado

- `failed`, `canceled`, `expired`: report
  `jq -r .error.message "$mm_tmp_dir/job.json"` and the job id. The documented
  contract says these terminal states cost nothing, but a cancel is only a
  request: if the provider already made the clip, the job can still succeed
  and be billed.
- Still `queued` or `running` at the deadline: the job may still finish and be
  billed. Give the user the job id and ask whether to keep waiting or to send
  `DELETE` to the job URL. Never start a second job because the first is slow.
  The provider may complete and bill the job even if nobody polls it.

### 6. Download and Verify the Output

Result links are on `api.martllm.com` and need the same key. Image links are
kept about 15 minutes and video files about 3 hours, so download promptly.
Refuse any result URL that is not on `https://api.martllm.com/` so the key is
never sent to another host.

```bash
result_file="$mm_tmp_dir/submit.json"; result_path='.data[0].url'
[ -f "$mm_tmp_dir/job.json" ] && { result_file="$mm_tmp_dir/job.json"; result_path='.results[0].url'; }
output_url=$(jq -er "$result_path" "$result_file")
case "$output_url" in https://api.martllm.com/*) ;; *) echo "unexpected result host" >&2; exit 1 ;; esac

curl --fail --silent --show-error --connect-timeout 10 --max-time 300 \
  --proto =https --location --max-redirs 3 --proto-redir =https \
  "$output_url" --header @- --output "$mm_tmp_dir/output.bin" <<EOF
Authorization: Bearer ${MARTLLM_API_KEY}
EOF

test -s "$mm_tmp_dir/output.bin"
file "$mm_tmp_dir/output.bin"
```

Copy the file into the user-approved directory under a name that does not
already exist, and pick the extension from the detected type (`.png`, `.jpg`,
`.webp`, `.mp4`). With `n` above 1, download every entry of `data`.

### 7. Report the Result

Report the local path, the model that made it (`model` on the answer or job),
the cost (`usage.cost_usd`) and the request or job id. Right after a video job
succeeds, `usage.cost_usd` can be `null` with `"cost_pending": true` for a few
seconds; poll the job once more, or report `estimated_cost_usd` and that the
final cost is at most `max_cost_usd`. Every request is also listed at
`https://martllm.com/dashboard/logs`.

## Examples

```text
User request: Make a 5-second video of a paper boat on a pond with MartLLM.
Inputs: MARTLLM_API_KEY set, output directory ./out
Expected result (illustrative): the agent lists available video models, quotes
"best-price:text-to-video" for 5 seconds, shows the model and price, waits for
approval, starts one job capped at the quoted max_cost_usd, polls it, and saves
./out/paper-boat.mp4 with the model, cost and job id reported.
```

## Failure Handling

| HTTP | `error.code` | What to do |
| --- | --- | --- |
| 401 | `invalid_api_key`, `missing_api_key` | Stop and ask the user to check the key. Do not print it. |
| 402 | `insufficient_credits` | The balance cannot cover the request. The user adds credit at `https://martllm.com/dashboard/credits`. |
| 400 | `max_cost_too_low` | It could cost more than `max_cost`; nothing was charged. Quote again and get approval for the new price. |
| 400 | `quote_mismatch` | The paid request differs from the quote. Restore the quoted body or obtain a new quote and approval. |
| 400 | `quote_expired` | The 15-minute hold expired. Obtain a new quote and approval. |
| 400 | `invalid_request` | The message lists what the model accepts. Rebuild the body from the model's `parameters`. |
| 400 | `image_required` | The model needs a first frame: add `image_url` or pick a text-to-video model. |
| 400 | `wrong_endpoint` | The model is not served on that route; the message names the right one. |
| 404 | `model_not_found` | Pick an id from the live list in step 1. |
| 409 | `idempotency_key_reused` | That key was used for a different request; use a new key only for a new request. |
| 409 | `quote_used` | That quote already started a request. Do not reuse it; a new request needs a new quote. |
| 429 | `rate_limited` | Wait the seconds in `Retry-After`, then send the same request (a video with the same idempotency key). |
| 503 | `no_available_provider` | No seller can take it now. Try later or pick another model. |

A network timeout on a video submit in step 4 is not proof the request failed:
resend it with the same `Idempotency-Key`, never a new one, so an accepted job
is returned rather than started twice.

## Limitations

- This source-only skill provides operational instructions, not an installed
  client, bundled script, queue worker or retry service.
- Models, schemas, prices and retention times change; the live catalog and the
  quote are authoritative.
- A model being listed does not guarantee a prompt or reference picture is
  accepted by the seller that makes it.
- Video jobs are asynchronous and can take several minutes; long or 4K clips
  take longer.
- Basic file checks do not replace human review of quality, rights or safety.
- The account is prepaid; a request fails with `402` when the balance is too low.

## Security & Safety Notes

- Prompts and reference pictures are sent to MartLLM and to the third-party
  seller that makes the result; get user consent and leave out personal or
  confidential data that is not needed.
- Keep the key in `MARTLLM_API_KEY` or an approved secret manager. The snippets
  pass it on standard input (`--header @-`) so it is not in the process list.
- Send the key only to `https://api.martllm.com/`; refuse result URLs on other
  hosts.
- Redact authorization headers from logs and bug reports.
- Never execute downloaded media as code.
- Follow applicable laws, the content rules of the model's maker and
  intellectual-property rights. Leave out models marked `"nsfw": true` unless
  the user asked for one.

## Related Skills

- `@atlas-cloud-media` - Another hosted media API with a schema-first workflow.
- `@video-router` - Decide whether a request should use generated video before
  submitting a billable task.
- `@image-studio` - Plan and review image-production work around generated
  assets.

Docs: `https://martllm.com/docs/media`
