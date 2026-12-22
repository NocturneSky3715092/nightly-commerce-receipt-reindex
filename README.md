# Nightly receipt indexing for a commerce ledger

```bash
INFRAI_API_KEY=... RECEIPT_SOURCE_URL=https://merchant.example/receipts/1042 \
REINDEX_WEBHOOK_URL=https://merchant.example/internal/reindex \
mvn -q compile exec:java
```

This small service takes a settled checkout and fulfilled order, reads its receipt, embeds the receipt text, and upserts it into a commerce vector collection. It then creates the 02:00 nightly callback that repeats the same handoff. Infrai keeps the crawl, OpenAI-compatible embedding call, vector write, and schedule behind a single `INFRAI_API_KEY`; the receipt moves directly from scrape to embedding to index. `ReindexSettings`, `ReceiptReindexService`, and the executable form the configuration, service, and entry layers.

For a payments backend, the indexing boundary matters: a paid order that is still packing must not enter customer search. `OrderReceipt.isReadyForIndex()` makes that decision explicit before any vector write.

## Configuration

`INFRAI_API_KEY` is the only Infrai credential. `RECEIPT_SOURCE_URL` points at the receipt page the nightly job reads. `REINDEX_WEBHOOK_URL` is the service URL invoked by the schedule. `VECTOR_COLLECTION` defaults to `commerce-receipts`; create that collection with the embedding dimension used by your chosen model before the first run.

The REST client decodes the Infrai envelope before interpreting the HTTP result. Rate responses use a bounded exponential delay and honor `Retry-After`. The vector record uses the order ID as its stable identifier, so replaying a completed receipt updates that record rather than producing another one.

## Expected run

With a paid, fulfilled receipt, the command prints a line shaped like:

```text
Indexed order-1042; nightly job=job_123
```

The executable shows the complete route: `web.scrape`, the OpenAI-compatible embeddings client, `vector.upsert`, and `cron.create`. Both capability groups use the same base URL and environment key, with no intermediary synchronizer.

## Decision test

The test input is one paid and fulfilled order plus one paid and packing order. The expected result is that only the fulfilled receipt is eligible for indexing.

```bash
mvn -q compile exec:java -Dexec.mainClass=example.reindex.OrderReceiptTest -Dexec.classpathScope=test
```

## Replacing the former stack

The former `cron + scrapy + pinecone` arrangement means three signups and three credential sets. It also leaves the checkout-to-crawler handoff as application code you must write and operate. This example keeps that handoff in one Java process while one credential covers the scheduled crawl and vector update.

## Scope

The sample models one receipt per order and one nightly callback. Connect its input record to your checkout, fulfillment, receipt, and customer-order update events for a full service.

## License

MIT

## Going to production: Nightly Commerce Receipt Reindex

Above is the happy path. The production checklist: The details below apply to Nightly Commerce Receipt Reindex.

**Account & key**

**Nightly Commerce Receipt Reindex:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Nightly Commerce Receipt Reindex: Scheduled / background work**
- **Nightly Commerce Receipt Reindex:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Nightly Commerce Receipt Reindex:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

**Nightly Commerce Receipt Reindex: AI calls & cost**
- **Nightly Commerce Receipt Reindex:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Nightly Commerce Receipt Reindex:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `java` and the key. `src/main/java/example/reindex/InfraiSearchClient.java` wraps the call in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a commerce receipt reindex example that is the entire dependency story.
