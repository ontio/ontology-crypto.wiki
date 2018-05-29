Asymmetric cryptography, also named public key cryptography, is widely used in encryptions and digital signatures.
It split the key to two parts, the public key and the private key. User need to keep the private key secretly and share the public key to others. This makes key distribution easy and meanwhile introduces authentication feature to the cipher text.

In Ontology, as well as other blockchain systems, digital signatures are used to authenticate the constructor of transactions, check his right of the operation, e.g. transfer some funds to others.

ontology-crypto currently support following algorithms:

 ID  | Algorithm
-----|-----------
0x12 | [ECDSA](./ECDSA)
0x13 | [SM2](./SM2)
0x14 | EdDSA

For exchanging keys between deferent process, an unified serialization format is needed.

# Serialization

The serialized public/private key has the following format:

    algorithm_id || algorithm_parameters || key_data

The `algorithm_id` is defined as the above, while `algorithm_parameters` and `key_data` are defined by each algorithm. Check pages of algorithms for details.

# Protection

The private key is a sensitive data and should be stored securely. ontology-crypto uses a password based encryption scheme to protect private keys.

The encryption steps are as follows:

1. Derive a key from the password.

   In this step, the [scrypt function](https://tools.ietf.org/html/rfc7914) is used for derivation. Besides the password, the function also needs a salt, which is generated from the address. The 'address' here could be any string, while used in ontology, it is actually the account address. Run SHA-256 twice on the address and take the first 4 bytes as the salt.
   Default parameters for the function are p = 16384, n = 8, r = 8, and the derived key length is fixed to 64.

2. Split the derived key to an encryption key and an initial vector.

   Take the first 32 bytes of the derived key as the encryption key, and the last 16 bytes as the IV. These will be used in AES encryption.

3. Use AES-CTR to encrypt the private key with the encryption key and initial vector. Padding is not needed since the CTR mode can process encryption as stream cipher.

# Sort

It is needed to sort public keys in Ontology. The rules is as follows:

* if keys have different algorithm types, then sorted by the algorithm ID.                                                
* else,                                                                                                          
  + ECDSA or SM2:                                                                                             
    - if on different curves, then sorted by the curve ID.                                             
    - else if x values are different, then sorted by x.                                                   
    - else sorted by y.                                                                                   
  + EdDSA: sorted by the byte sequence directly. 