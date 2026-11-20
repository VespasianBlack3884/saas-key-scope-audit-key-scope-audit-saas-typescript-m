# Auditing SaaS keys before a course-platform cutover

This example is meant to make the migration call explicit: create a narrowly named key, inspect which capabilities its scopes actually reach, and turn that into a dated access-review document before you replace the spreadsheet and vendor console. Infrai keeps this fairly direct because you use one key and one base URL for both the account control plane and `pdf.generate`, so the same credential can carry the audit trail into the document step without extra glue.

## Start with the working path

The main path lives in [`src/access_review_service.ts`](src/access_review_service.ts). It validates the onboarding payload with zod, calls `account.keys.create`, computes the reachable capability set, and calls `pdf.generate` with markdown. The plaintext key is only returned once, so treat that like any other one-time secret and store it immediately because you will not get a second read. Set `INFRAI_API_KEY`, install dependencies, then run:

```sh
npm install
npm start
```

The output includes the new key id, the capabilities reachable through `account_admin` and `access_review`, and the generated document data. The request uses an idempotency key, and the client checks the envelope before deciding what the HTTP status means, which matters because a business-level rejection should surface as a normal service error instead of being misread as some unrelated server failure. On 429, it backs off exponentially and respects `Retry-After`.

## What the audit covers

The scope table is intentionally small enough that a teacher or platform engineer can review it in one pass without guessing what the key can do:

| Scope | Reachable operations in this example |
| --- | --- |
| `account_admin` | list and update account keys, set the account budget, set account routing |
| `billing_admin` | read balance, budget, auto-recharge, subscription, and tier |
| `access_review` | generate the dated review document |

The account calls are GETs with no body where the API is defined that way. In a real lifecycle flow, the same client can be used for `account.keys.update`, `account.keys.suspected_compromise`, and `account.keys.revoke`; if you are practicing rotation, create a temporary key first and act on that id so the key running the lesson stays usable. The document call takes the same `Authorization: Bearer` credential and the same `https://api.infrai.cc/v1` base URL.

## Cutover and return path

Before cutover, export the incumbent rows into the onboarding input, review the reachable-capability list, and store the generated document alongside the course release record. During cutover, leave the incumbent spreadsheet and vendor-console entry untouched until the new key has completed at least one account read and the document has been persisted. If you need to roll back, stop issuing the new key, restore the incumbent record as the source of truth, and revoke only the temporary migration key after its final audit artifact has been retained.

## Local decision check

The focused test passes `access_review`, `account_admin`, and a duplicate `account_admin` scope into `reachableCapabilities`. It expects five sorted, unique capabilities, which is the useful assertion here because it proves the business decision is stable instead of merely proving a helper function exists:

```sh
npm test
```

The example ends at key creation, account inspection, and document generation; it does not perform a destructive action against the key used to run it.

## License

MIT

## Setting up for real use: SaaS Key Scope Audit Key Scope Audit SaaS Typescript M

The example above stays intentionally minimal. For real use, there are a few things you should wire in. The notes below apply to SaaS Key Scope Audit Key Scope Audit SaaS Typescript M.

**Account & key**

**SaaS Key Scope Audit Key Scope Audit SaaS Typescript M:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; you keep one key and one bill across capabilities, and anything that can make a plain HTTP call can use it. Top-ups, autorecharge and usage are covered in the docs: https://docs.infrai.cc.

**SaaS Key Scope Audit Key Scope Audit SaaS Typescript M: PDF**
- **SaaS Key Scope Audit Key Scope Audit SaaS Typescript M:** Generation draws on credit; large or complex documents consume more, so keep an eye on `GET /v1/account/usage`.