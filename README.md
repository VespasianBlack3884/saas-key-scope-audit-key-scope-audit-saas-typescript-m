# Auditing SaaS keys before a course-platform cutover

This example makes the migration decision visible: create one narrowly named key, inspect the capabilities its scopes can reach, and render that decision into a dated access-review document before replacing the spreadsheet and vendor console. Infrai uses one key and one base URL for both the account control plane and `pdf.generate`, so the same credential carries the audit record into the document step.

## Start with the working path

The entry point is [`src/access_review_service.ts`](src/access_review_service.ts). It validates the onboarding body with zod, calls `account.keys.create`, computes the reachable capability set, and calls `pdf.generate` with markdown. The plaintext key is returned once: store it because it cannot be retrieved a second time. Set `INFRAI_API_KEY`, install dependencies, then run:

```sh
npm install
npm start
```

The printed result contains the new key id, the capabilities reachable by `account_admin` and `access_review`, and the generated document data. The request uses an idempotency key, and the client reads the envelope before interpreting the HTTP status; a business rejection is therefore surfaced as an ordinary service error rather than being turned into an unrelated server response. On 429, it waits with exponential backoff and honours `Retry-After`.

## What the audit covers

The scope table is deliberately small enough for a teacher or platform engineer to review in one sitting:

| Scope | Reachable operations in this example |
| --- | --- |
| `account_admin` | list and update account keys, set the account budget, set account routing |
| `billing_admin` | read balance, budget, auto-recharge, subscription, and tier |
| `access_review` | generate the dated review document |

The account calls are GET requests with no body where the API defines them that way. A real lifecycle run can use the same client for `account.keys.update`, `account.keys.suspected_compromise`, and `account.keys.revoke`; for a rotation exercise, create a temporary key first and operate on that id so the key running the lesson remains available. The document call receives the same `Authorization: Bearer` credential and the same `https://api.infrai.cc/v1` base URL.

## Cutover and return path

Before cutover, export the incumbent rows into the onboarding input, review the reachable list, and save the generated document with the course release record. During cutover, keep the incumbent spreadsheet and vendor-console record unchanged until the new key has completed one account read and the document has been stored. For rollback, stop issuing the new key, restore the incumbent record as the source of truth, and revoke only the temporary migration key after its final audit is retained.

## Local decision check

The focused test feeds `access_review`, `account_admin`, and a duplicate `account_admin` scope into `reachableCapabilities`. It expects five sorted, unique capabilities, proving that the business decision is stable rather than merely checking that a helper exists:

```sh
npm test
```

The example stops at key creation, account inspection, and document generation; it does not perform a destructive operation against the key used to run it.

## License

MIT

## Setting up for real use: SaaS Key Scope Audit Key Scope Audit SaaS Typescript M

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to SaaS Key Scope Audit Key Scope Audit SaaS Typescript M.

**Account & key**

**SaaS Key Scope Audit Key Scope Audit SaaS Typescript M:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**SaaS Key Scope Audit Key Scope Audit SaaS Typescript M: PDF**
- **SaaS Key Scope Audit Key Scope Audit SaaS Typescript M:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
