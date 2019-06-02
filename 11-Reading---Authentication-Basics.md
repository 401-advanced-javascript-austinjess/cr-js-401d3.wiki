## JSON Web Token Introduction (JWT)

- A compact and self-contained wayfor securely transmitting information between parties as a JSON object
- Digitally signed

**When would you want to use JWT?**
1. Authorization
2. Information Exchange

### JWT Structure
1. Header
2. Payload
3. Signature

ex. `xxxxx.yyyyy.zzzzz`

**Header**
1. the type of the token (JWT)
2. signing algorithm

**Payload**
- Claims: Statements about an entity. _Typically the user_
  - Registered, Public, Private

**Signature**
- To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that

- The signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is

