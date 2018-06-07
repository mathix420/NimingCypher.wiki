# Welcome to the NimingCypher wiki!

Here you can learn how to use NimingCypher properly !

## How to install NimingCypher

Only type this on your terminal :

    $ pip install NimingCypher

# Encrypt or decrypt data

## How to initialize NimingCypher

```python
from NimingCypher import NCrypter
crypter = NCrypter("https://YourKey.com")
if crypter.result == False:
    print("Error when getting the key!")
```
## How to encrypt text

```python
encr_text = crypter.crypt_text("Your clear text")
print(encr_text)
```
## How to decrypt text

```python
decr_text = crypter.decrypt_text(encr_text)
print(decr_text)
```
## How to encrypt a file

```python
clear_sum_sha256, encrypted_bytes = crypter.crypt_file("Path_of_the_file")
print(clear_sum_sha256)
#at this point you can send the encrypted bytes instead of save them
foo = open("Encrypted_file_path","wb+")
foo.write(encrypted_bytes)
foo.close()
```

## How to decrypt a file

```python
decrypted_sum_sha256 = crypter.decrypt_file(encrypted_bytes, "Path_of_decrypted_file", True)
#True mean the file will be open at the end of decryption (optional False by default)
print(decrypted_sum_sha256) #normally the same as clear file
```
    
## How to change key

```python
result = crypter.setkey("https://NewKey.com")
if result == False:
    print("Error when getting the key!")
```

# Exchange key

## How to initialize NExchange

```python
from NimingCypher import NExchange
exchanger = NExchange(2048)
print('Your public key :\n', exchanger.public)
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