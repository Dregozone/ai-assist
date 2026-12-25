---
paths:
  - composer.json
---

# General

## Guzzle 8 is fine with Reverb 1.15+
laravel/reverb before 1.15 required guzzlehttp/psr7 ^2.6, which forced Guzzle down to 7.x / psr7 2.x. Reverb 1.15 accepts psr7 `^2.6|^3.0`, so Guzzle 8 / psr7 3 / promises 3 now resolve together. If an older Reverb is ever pinned again, Guzzle has to go back to 7 with it.
