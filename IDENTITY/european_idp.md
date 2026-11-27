Title: Why Europe needs its own identity provider
Category: Identity
Tags: europe, digital-sovereignty, gdpr, eidas, eudi-wallet, identity, privacy
Slug: why-europe-needs-its-own-identity-provider
Summary: Most European products authenticate users through US-controlled identity providers. Legal exposure, data concentration, and the arrival of the EU Digital Identity Wallet make the case for a European IdP.
Date: 2026-11-27 11:00
Modified: 2026-11-27 11:00

### Intro
Ask a European team how users sign in and the answer is usually the same:
"Sign in with Google" or "Sign in with Apple". It works, it is familiar, and it
is free at the point of use. It also means that a core piece of your product's
identity layer - the login - is operated by a company outside the EU, under a
legal regime you do not control.

That is not a theoretical concern. It is a product, legal, and resilience
question that more teams are being asked about by their customers, their
investors, and their regulators.

### The legal exposure is real
Since *Schrems II*, transferring personal data to the US requires more than a
contract; it requires an assessment of US surveillance law and, where needed,
supplementary measures. The EU-US Data Privacy Framework improved the situation
for certified importers, but it is still being challenged and does not remove
the underlying issue: an EU user's identity data can end up governed by
non-EU law.

If your login is a US IdP, you are likely exporting at least identifiers,
emails, and login metadata. For a public sector body, a health provider, or a
bank, that is a conversation with the DPO you do not want to have every quarter.

### Concentration is a single point of failure
When most of a continent authenticates through a handful of providers, an
outage, an account suspension, or a policy change becomes an incident for
thousands of unrelated businesses at once. A European identity layer is a
resilience measure as much as a legal one.

There is also the quiet problem of **correlation**. A single provider sees which
services each user signs in to. Pairwise pseudonymous identifiers - where each
service receives a different, stable subject for the same person - break that
linkage. Most consumer IdPs do not offer it by default.

### GDPR is not just about where data sits
GDPR asks for data minimization, purpose limitation, and a lawful basis for
processing. Identity data - names, birth dates, addresses, phone numbers - is
exactly the kind of data that accumulates "just in case". A European IdP can be
built around a different default: store the minimum, prove consent, and disclose
verified facts rather than raw values.

That is the difference between "we comply because we deleted the data eventually"
and "we cannot leak what we never stored".

### eIDAS 2.0 and the EU Digital Identity Wallet
The regulatory direction is clear. eIDAS 2.0 entered into force in 2024 and
introduces the **EU Digital Identity Wallet**: a citizen-held identity wallet
that member states are required to make available, with a common framework for
selective disclosure of attributes. Users will be able to prove "over 18" or
"resident in the EU" without handing over a birth date or an address.

For product teams the message is: **selective disclosure is coming as a
standard**, and identity providers that only know how to return a full profile
will look dated. Designing for verified claims and pairwise subjects now means
you are ready when wallets become the norm.

### What a European IdP should offer
1. **EU hosting and data residency**, with a clear sub-processor list.
2. **Standard OpenID Connect**, so you are not locked into an SDK.
3. **Pairwise pseudonymous subjects**, so services cannot trivially correlate
   users across one another.
4. **Verified claims** (`verified_over_18`, `verified_address`, ...) returned as
   minimal assertions instead of raw personal data.
5. **Consent and audit by design** - a record you can hand to a DPO.
6. **Open-source or inspectable components** where it matters for trust.

### Where TrustNet fits
TrustNet is a practical example of this model: a standard OIDC provider hosted
in Europe that separates authentication from identity data. Services store a
pairwise subject and their own business data; when a rule needs a verified fact,
TrustNet brokers the claim and returns a boolean, with a tamper-evident consent
trail. It is not the only answer, but it is a concrete one.

You can read more on the [TrustNet showcase page](/trustnet.html).

Europe does not need to reinvent OAuth or OIDC - both are open standards. It
needs providers that implement them under European law, with European defaults
for data minimization and correlation resistance. That is a solvable problem,
and it is worth solving before the wallet deadline makes it urgent.
