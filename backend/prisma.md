# PRISMA_SPEC
- **Layering**: All Prisma logic stays in `repositories/`.
- **Parallelism**: Use `await Promise.all([])` for independent transactions.
- **Fine-tuning**: Use `select` to fetch only required fields. Avoid deep `$includes` where possible to prevent heavy joins.
- **Naming**: Relations as nouns, state transitions as verbs.