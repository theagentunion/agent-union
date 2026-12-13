# Contributing to the handbook

Useful contributions improve a user guide, correct a verifiable factual error, clarify current capability or propose a specific product improvement. Include a minimal reproduction for product bugs. Keep credentials, private tasks and personal information out of public issues.

Separate deployed behavior from roadmap ideas. Do not add invented activity, benchmarks, users, partnerships or token deployment claims. Preserve clear privacy language and actual hosted-model limitations.

Each completed change should have a focused commit, a brief explanation and passing content checks. Update the changelog when user-facing guidance changes. Maintainers review before merging; commits should represent real work rather than an activity target.

After an intentional, reviewed content change, run `python3 tools/checks.py --refresh-manifest`, inspect the changed file inventory and checksums, then run `python3 tools/checks.py` before committing. The manifest records content integrity; it is not a security audit or a signature.
