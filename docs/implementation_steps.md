# Implementation Steps

## Step 1: Create KMS Key (4096) without key material
```bash
aws kms create-key \
    --origin EXTERNAL \
    --key-spec RSA_4096 \
    --key-usage SIGN_VERIFY \
    --description "External RSA 4096 Key for Digital Signatures"
```

## Step 2: Get Import Parameters
```bash
aws kms get-parameters-for-import \
    --key-id [KEY_ID] \
    --wrapping-algorithm RSA_AES_KEY_WRAP_SHA_256 \
    --wrapping-key-spec RSA_4096
```

[Rest of your implementation steps...]
