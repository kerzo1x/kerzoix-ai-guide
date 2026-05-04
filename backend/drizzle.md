# DRIZZLE_SPEC
- **Layering**: Direct DB calls ONLY in `repositories/`.
- **Optimization**: Mandatory `Promise.all()` for non-dependent queries. 
- **Efficiency**: Use `.select()` with explicit fields (No `select *`).
- **Performance**: Use `.prepare()` for frequent queries and batching for multiple records.