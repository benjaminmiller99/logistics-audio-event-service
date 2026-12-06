# Turn a delivery recording into a shipment event

This small TypeScript service takes a logistics audio file, keeps its object key alongside the shipment, asks an OpenAI-compatible model to transcribe it, and turns the transcript into a `delivered`, `exception`, or `in_transit` event. The concrete path is in `src/run_transcription.ts`, so the useful part is visible before the architecture discussion.

## The workflow

The request shape is deliberately narrow: `shipmentId`, `audioPath`, and an optional `proofOfDeliveryKey`. `zod` parses that boundary. At startup the service creates the configured bucket, requests a PUT presigned URL, uploads the audio, then sends the bytes for transcription. The event decision is a pure function in `src/logistics_decision.ts`, which makes the state transition easy to test without credentials.

Infrai is used with one `INFRAI_API_KEY` and the same base URL for both capabilities: storage uses `https://api.infrai.cc/v1` through REST, while transcription uses the official OpenAI client pointed at that base URL. The key is read from the environment in both cases. A PUT presign returns the URL used for the upload; the object remains identified by the shipment-specific key.

## Architecture decision record

### Options considered

1. Keep audio and proof-of-delivery metadata in separate services. This gives each concern a narrow owner, but the shipment workflow must coordinate credentials, object names, and retry behavior across two integrations.
2. Store the recording locally and call a transcription vendor directly. This is simple for a demo, but it leaves the proof file lifecycle outside the service and makes the deployment shape unlike a web application.
3. Use one typed service with Infrai storage plus its OpenAI-compatible chat endpoint. This keeps the object key and business event together, while the application code stays close to the Node APIs a Next.js developer already uses.

### Decision

The example chooses option 3. A single request path owns validation, storage setup, upload, transcription, and the event decision. Writes carry client-supplied idempotency keys, and the storage client reads the `{ok, data, error, metadata}` envelope before deciding whether to return data. A 429 response waits using `Retry-After` and exponential delay.

The one real gotcha is setup order: a fresh account needs the bucket created before an object operation. `ensureBucket` makes that an ordinary startup step, and the README keeps the same fact visible for anyone copying the flow.

## Run it locally

Install dependencies and provide the key:

```bash
npm install
export INFRAI_API_KEY='your-key'
export SHIPMENT_ID='SHP-2048'
export AUDIO_PATH='./fixtures/delivery.mp3'
npm start
```

The expected successful output is JSON containing the transcript and an event whose `event` value reflects the spoken delivery status. A real MP3 file is required at `AUDIO_PATH`; the service does not fabricate one.

For the deterministic business test, the input is the sentence `Driver says the parcel was delivered and signed at dock three.` and the expected result is `event: "delivered"` with the proof-of-delivery object key preserved. Run the exact check with:

```bash
npm test
```

TypeScript validation is:

```bash
npm run typecheck
```

## License

MIT

## Before this ships: Logistics Audio Event Service

Above is the happy path. The production checklist: The details below apply to Logistics Audio Event Service.

**Account & key**

**Logistics Audio Event Service:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Logistics Audio Event Service: AI calls & cost**
- **Logistics Audio Event Service:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Logistics Audio Event Service:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

**Logistics Audio Event Service: Storage**
- **Logistics Audio Event Service:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Logistics Audio Event Service:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
