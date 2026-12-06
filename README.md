# xmip-core-party

The Party: the actor Xmip recognizes, per ADR-0007 and ADR-0008 — a person,
an organization, a system or a service (`PartyKind`) — and its identities,
one registry for both directions. Each `Identity` has a mechanism, a value
and a purpose (ADR-0019 clause 4): `receive`, what the Party is recognized
by when it arrives, and `operate`, a person driving Xmip, each matched and
holding no secret; `process`, what Xmip runs as on its behalf, and `send`, what
Xmip presents reaching the Party, each naming the secret its proof is made
from.

A Party is not where secrets are kept and not a role. Its identities are how
it is recognized; a role is granted separately (ADR-0009), and being a known
Party grants nothing. The vocabulary of an identity lives in `xmip-core`,
because the three gates need it and none of them may depend on the Party.

ADR-0019 governs identity in both directions; `doc/terminology.md`, *Identity,
Party and direction*, is the vocabulary. `architecture.toml` carries the
maturity.
