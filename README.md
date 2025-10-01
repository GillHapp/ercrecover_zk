# ZK Noir Ecrecover

This project is a **Noir demo** showing how to verify an Ethereum ECDSA signature inside a zero-knowledge proof using the [`ecrecover-noir`](https://github.com/colinnielsen/ecrecover-noir) dependency.

The circuit recovers the signing Ethereum address from a signature, public key, and message hash, and asserts that it matches an expected address — without revealing the private key.

---

## 🚀 Features

* **Zero-knowledge signature verification** with Noir
* Uses **Ethereum ECDSA (secp256k1)** inside the circuit
* **Helper script** (`gen_inputs.sh`) to convert Ethereum-style inputs into Noir’s `Prover.toml` format
* Ready-to-use flow for **proving** and **verifying** signatures

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/GillHapp/ercrecover_zk.git
cd ercrecover_zk/circuits
```

Ensure you have the following installed:

* [Noir](https://noir-lang.org/docs/getting_started/installation) (`nargo` command available)
* Bash shell

---

## 📝 Usage

### 1. Define Inputs

Create an `inputs.txt` file with Ethereum-style inputs:

```toml
expected_address = "0x52d64ED1fd0877797e2030fc914259e052F2bD67"
hashed_message = "0x1c8aff950685c2ed4bc3174f3472287b56d9517b9c948127319a09a7a36deac8"
pub_key_x = "0x533367042c3e9456fec155940165c28c01fe6e28601337df50562ddc4f36bfb9"
pub_key_y = "0x7dcafe27cadbe10861bb67e0599382f79dc29c1d39d93b10f716c8ceff1743ed"
signature = "0xdd935f778351217ec02e6f857e47f0cea837380f30eccf63742b9a97cf1872b4316700b028504591f6b31203b86ccb3363353eedd8f9cf4f344a769c689525b31b"
```

> ⚠️ Note: The script automatically strips the last byte (`v`) from the signature, since the circuit only requires `(r, s)`.

---

### 2. Generate `Prover.toml`

Convert the inputs into Noir-friendly format:

```bash
chmod +x gen_inputs.sh
./gen_inputs.sh
```

This produces a `Prover.toml` file with decimal arrays formatted for Noir.

---

### 3. Compile the Circuit

```bash
nargo compile
```

---

### 4. Prove

```bash
nargo prove
```

---

### 5. Verify

```bash
nargo verify
```

The verifier confirms that the provided signature corresponds to the expected Ethereum address inside a zero-knowledge proof.

---

## ⚡ Example Workflow

1. Hash your message with Ethereum’s `keccak256`:

   ```bash
   cast keccak "hello"
   ```
2. Sign the hash with your wallet:

   ```bash
   cast wallet sign --no-hash --account <your-keystore> <hash>
   ```
3. Extract your public key:

   ```bash
   cast wallet public-key --account <your-keystore>
   ```

   * First 32 bytes → `pub_key_x`
   * Second 32 bytes → `pub_key_y`
4. Add all values into `inputs.txt`
5. Run the script to generate `Prover.toml`
6. Prove and verify with Noir

---

## 📚 References

* [Noir Documentation](https://noir-lang.org/docs)
* [ecrecover-noir](https://github.com/colinnielsen/ecrecover-noir)
* [Ethereum Signatures](https://ethereum.org/en/developers/docs/accounts/#signatures)

---

## 👤 Author

Maintained by **Gill Happ**
