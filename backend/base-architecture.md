## Domain Architecture
Strictly follow the domain structure in `/src/modules/{domain}/`:
- `routes.ts`: Module entry point.
- `validation/`: TypeBox (`t.Object`) schemas.
- `services/`: Business logic.
- `repositories/`: Database/ORM access (No direct DB calls in Services).
- `dto/`: Data Transfer Objects.
In `src/config` ussualy env.ts(dontenv config)
In