# AgentDelegationMandateCredential

A user's mandate to one agent: the agent may make `credentialAtomicQueryV3` proofs on the user's behalf, about one credential, for the listed queries only, until the mandate expires. The user's identity issues it to the agent's DID and signs it with the BabyJubJub key of its genesis state; it is in none of the identity's trees. The `AgentDelegationV1` circuit proves it.

# authorizationProfileNonce

profile nonce of the user's DID on whose behalf the agent proves: the DID is the profile of the issuer's genesis identity with this nonce. Non-negative integer, as a decimal string.

```
  "authorizationProfileNonce": "3735928559"
```

# subjectProfileNonce

profile nonce of the delegated credential's subject: the subject is the profile of the issuer's genesis identity with this nonce. Non-negative integer, as a decimal string.

```
  "subjectProfileNonce": "0"
```

# delegatedCredential

the credential the agent may prove, identified by its context, type and core claim hash.

```
  "delegatedCredential": {
    "credentialContext": "https://example.com/citizen.jsonld",
    "credentialType": "CitizenCredential",
    "coreClaimHash": "1234…"
  }
```

# credentialContext

JSON-LD context of the delegated credential.

# credentialType

type of the delegated credential.

# coreClaimHash

hash of the delegated credential's core claim, `Poseidon(Poseidon(claim[0..3]), Poseidon(claim[4..7]))`: the value `credentialAtomicQueryV3` hashes with its link nonce into `linkID`. Non-negative integer, as a decimal string.

# scope

the fields of the delegated credential and the operators on each that the mandate allows, as the user saw them.

```
  "scope": [{ "field": "nationality", "operators": ["$eq"] }]
```

# field

a field of the delegated credential's subject. `credentialSubject`, with the operator `$noop` only, stands for the credential itself: the mandate allows proving that the user holds it, as a query without `credentialSubject` asks.

```
  "scope": [{ "field": "credentialSubject", "operators": ["$noop"] }]
```

# operators

query operators allowed on the field (`$eq`, `$in`, `$lt`, `$sd`, …).

# queryHashes

hashes of every query the mandate allows, each computed as js-sdk's `calculateQueryHashV3` with `verifierID` and `nullifierSessionID` set to 0. Non-negative integers, as decimal strings. `AgentDelegationV1` proves that a query's hash is one of them by opening it in the credential's merklized tree.

```
  "queryHashes": ["1234…", "5678…"]
```
