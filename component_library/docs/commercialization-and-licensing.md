# Commercialization and Licensing Notes

The target is a commercial product, so each component must track:

- Whether it is allowed in production.
- Whether it is allowed in a commercial product.
- Whether terms review is required.
- Whether attribution is required.
- Whether copyleft/share-alike obligations may apply.
- Whether the implementation should be a direct dependency, API call, reimplementation, reference-only use, benchmark-only use, or blocked.

## Recommended use modes

```text
direct_dependency  = include library/data directly in product
api_call           = call external API under reviewed terms
reimplementation   = implement internally from general method/specification
reference_only     = learn from source, do not copy code
benchmark_only     = use for comparison/validation only
blocked            = do not use
unknown            = not yet reviewed
```

For commercial work, do not let agents automatically select `unknown`, `blocked`, high copyleft-risk, or terms-unreviewed components for production pipelines unless the policy explicitly permits them.
