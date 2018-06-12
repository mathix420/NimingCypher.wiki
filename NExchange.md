# Exchange key 🔑 📧 

## How to initialize NExchange

```python
from NimingCypher import NExchange
exchanger = NExchange(2048)
print('Your public key :\n', exchanger.public)
```

## How to prove your identity

```python
your_proof = exchanger.identity_proof("your_username")
print(your_proof) #send this
```

## How to test an identity proof

```python
result = exchanger.verify_identity(received_proof, "emitter_username", "Emitter_Public_Key")
print(result) #Boolean value
```

## How to encrypt a key

```python
crypto = exchanger.encrypt_key("https://YourKey.com","Recipient_Public_Key")
print(crypto)
```

## How to decrypt a key

```python
the_key = exchanger.decrypt_key("crypto")
print(the_key)
```