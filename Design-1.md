## Vision

`Social wallets are Harmony’s key strategy to mainstream adoption. To enjoy financial freedom, the billions of users must stop worrying about seed phrases, device loss, email phishing, phone hijacking... How to secure everyone’s financial future against password breaches, software bugs, platform malwares and exchange hacks?` - [Link](https://docs.google.com/document/d/1Ojyjm1MDT3CPHCOw36pCUQTSyRVdTI8XnEOb0m1VZkk/edit#)

## Design 

1. Transaction signing (under limit)  - Owner key assigned to the wallet.
2. When user loses owner key to the wallet - User can initiate recovery by providing 5 consecutive HTOP codes. Entropy of 10^30 or 2^100;

   2a. OTP is considered as first guardian.

   2b. Additional guardians can be added for N of M multisig. 

   2c. 24hr waiting period. If owner still has the key, he can cancel the recovery.

3. Privileged signing, such as Over limit spending, setting limit, etc
   3a. Signed by owner key & 5 consecutive HTOP codes.

