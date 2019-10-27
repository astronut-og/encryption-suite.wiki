# Salsa20 Usage
## Salsa-20
### Generating a key
`key = salsa20.gen_key()`
### Importing a key
`key = salsa20.import_key("salsa-key.txt")`
### Encrypting a message
`encrypted_message = salsa20.encrypt_plaintext(message, key)`
### Decrypting a message
`decrypted_message = salsa20.decrypt_message(encrypted_message, key)`
