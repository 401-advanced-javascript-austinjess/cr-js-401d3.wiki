# JWT Security

- The way JWT actually secures your password is by hashing your payload (data about user) and your secret together.

`Hash(payload + secret)`

Technically, anyone could get the payload and just decode it, but they won't be able to do anything unless they know the secret key as well as those are combined to create a hashed token?

- JWT doesn't really concern itself with encryption. It cares more about the **validation**