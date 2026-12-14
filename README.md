# secplus-encryption-hashing

Sixth set of Security+ (SY0-701) notes. Cryptography basics: the two kinds of encryption, hashing, and how they get combined in things you use every day without thinking about it.

Three parts in `crypto.md`: symmetric, asymmetric, hashing. Then a short list of which one you use for which job, because that's what the exam actually asks.

Two of my earlier repos already touch hashing from the code side - the password-strength-checker and the file-integrity-checker. This one is the theory behind them, written from studying, not from anything clever I did.

## files

- `crypto.md` - symmetric, asymmetric, hashing, then the "which one for which job" list

## the sentence that unlocked it for me

Encryption is meant to be reversed. Hashing is not. If you can turn it back into the original, it was encryption. If you can't, it was a hash. Everything else is detail.
