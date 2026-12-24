# design-system-design-cases

Nine classic system-design cases, each reduced to one runnable Java file that checks the core invariant, with the back-of-envelope estimate written in a comment next to the code. The cases use a tiny Orders-style domain where it fits.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`url-shortener`](./url-shortener) | Counter to base62 IDs and an LRU cache in front of the store | `java Main.java` |
| [`notification-service`](./notification-service) | Channel preference order, exponential backoff, dead letter | `java Main.java` |
| [`file-upload-presigned`](./file-upload-presigned) | HMAC-signed upload URL checked for signature, expiry and size | `java Main.java` |
| [`scheduler-delayed-jobs`](./scheduler-delayed-jobs) | Min-heap by due time with lease-based redelivery | `java Main.java` |
| [`double-entry-ledger`](./double-entry-ledger) | Zero-sum transactions, idempotency keys, derived balances | `java Main.java` |
| [`audit-log`](./audit-log) | Hash-chained append-only log that detects edits and deletions | `java Main.java` |
| [`feed-fan-out`](./feed-fan-out) | Fan-out on write versus on read, with write amplification counted | `java Main.java` |
| [`search-autocomplete`](./search-autocomplete) | Trie with a precomputed top-3 list per prefix | `java Main.java` |
| [`rate-limited-public-api`](./rate-limited-public-api) | Per-key token bucket with a Retry-After value | `java Main.java` |

Run each command from inside its folder. Each prints a line starting with `OK` and exits with an error if a check fails.

### Run all nine cases

From the repository root:

```bash
for d in */; do (cd "$d" && java Main.java) || echo "FAILED: $d"; done
```

Each case should print one `OK <case-name>` line (some add numbers, for example `OK double-entry-ledger cash=7500`). A failed check throws an `AssertionError` with the name of the broken invariant, and the loop prints `FAILED: <folder>`.

## Repository layout

```
.
├── README.md                  this index
├── LICENSE                    MIT
├── <case>/                    one folder per case (nine in total)
│   ├── Main.java              the whole case: code, checks and the estimate in a comment
│   └── README.md              goal, expected output, what it proves, trade-offs, when not to use it
```

Every case README uses the same sections (Goal, Run it, What it proves, Trade-offs, When not to use it), so cases are easy to compare.

## Prerequisites

- Java 21 (single-file source launch, no build tool, no containers).

## How to read it

Start with `url-shortener`, then open any folder you like; they are independent. Redis and Postgres are replaced by in-memory maps, and the comments name what would replace them in production. Nothing here was run against a real Redis or Postgres.

## Notes

- `Main.java` has no `package` line and no dependencies beyond the JDK, so `java Main.java` compiles and runs it in memory without leaving class files behind.
- The "What it proves" sections list only what the checks in the code assert; the load estimates are comments, not measurements.

## License

MIT, see [`LICENSE`](./LICENSE).
