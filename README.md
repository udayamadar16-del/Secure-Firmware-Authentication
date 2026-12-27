from pqcrypto.sign import ml_dsa_44
import time
import json
import os

# Key generation
print("Generating public and private keys...")

start = time.perf_counter()
if hasattr(ml_dsa_44, "keygen"):
    public_key, secret_key = ml_dsa_44.keygen()
else:
    public_key, secret_key = ml_dsa_44.generate_keypair()

keygen_time = time.perf_counter() - start

# Original firmware
firmware = b"Firmware Version 1.0"

# Digital signature generation
print("Signing firmware...")

start = time.perf_counter()
signature = ml_dsa_44.sign(secret_key, firmware)
sign_time = time.perf_counter() - start

# Signature verification
print("Verifying firmware...")

start = time.perf_counter()
try:
    result = ml_dsa_44.verify(
        public_key, firmware, signature
    )
    valid = True if result is None else bool(result)
except Exception:
    valid = False

verify_time = time.perf_counter() - start

print("\n--- ORIGINAL FIRMWARE ---")
print("Verification:", valid)

if valid:
    print("OTA Status: UPDATE ACCEPTED")
else:
    print("OTA Status: UPDATE REJECTED")

# Tampering test
modified_firmware = b"Firmware Version 2.0"

try:
    result = ml_dsa_44.verify(
        public_key, modified_firmware, signature
    )
    tampered_valid = True if result is None else bool(result)
except Exception:
    tampered_valid = False

print("\n--- MODIFIED FIRMWARE ---")
print("Verification:", tampered_valid)

if tampered_valid:
    print("OTA Status: UPDATE ACCEPTED")
else:
    print("OTA Status: UPDATE REJECTED")

# Performance results
results = {
    "Algorithm": "ML-DSA-44",
    "Key Generation": keygen_time,
    "Signing": sign_time,
    "Verification": verify_time,
    "Public Key Size": len(public_key),
    "Private Key Size": len(secret_key),
    "Signature Size": len(signature),
}

print("\n--- PERFORMANCE RESULTS ---")

for key, value in results.items():
    print(key, ":", value)

with open("results.json", "w") as file:
    json.dump(results, file, indent=4)

# Save generated files locally
os.makedirs("keys", exist_ok=True)

with open("keys/public_key.bin", "wb") as f:
    f.write(public_key)

with open("keys/secret_key.bin", "wb") as f:
    f.write(secret_key)

with open("firmware.sig", "wb") as f:
    f.write(signature)

print("\nProject execution completed!")

