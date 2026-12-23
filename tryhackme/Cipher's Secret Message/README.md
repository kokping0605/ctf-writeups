# Cipher's Secret Message

**Scenario:** One of the Ciphers' secret messages was recovered from an old system alongside the encryption algorithm, but we are unable to decode it.

**Order:** Can you help void to decode the message?

**Message:** a_up4qr_kaiaf0_bujktaz_qm_su4ux_cpbq_ETZ_rhrudm

```python
from secret import FLAG

# Given Encryption Algorithm
def enc(plaintext):
    return "".join(
        chr((ord(c) - (base := ord('A') if c.isupper() else ord('a')) + i) % 26 + base) 
        if c.isalpha() else c
        for i, c in enumerate(plaintext)
    )

with open("message.txt", "w") as f:
    f.write(enc(FLAG))
```

**Room:** https://tryhackme.com/room/hfb1cipherssecretmessage 

---

From the encryption algorithm, we know that there is an enumerate for plaintext, where `i` is the index and `c` is each character of the `plaintext`. The `chr((ord(c)...)` only execute if the current plaintext character is an alphabet. Otherwise, the character remains as the plaintext character. When the encryption algprithm dealing with an alphabet, it will check if it is uppercase or lowercase.

For uppercase, `base` is assign with the value of `ord('A')`, that is **65** in ASCII. For lowercase, `base` will be **97**, as it is assign with `ord('a')`. During the encryption, the algorithm will first compute the follows:
```text
ord(c) - base + i
```
That is convert the character into ASCII, minus with the `base` and add with the current index `i`. It will then take it as **dividend**, to divide with the divisor of **26** and take the **remainder**, add with the base. The final value will convert to ASCII character with the `chr` function.

Actually, the entire ecryption process is just encrypt the plaintext with **shifting** the character by the current index, that is a Caesar cipher. For instance, suppose we have plaintext `AAaa`. Substituting to the algorithm, we would get the ciphertext of `ABcd`. Thus, to recover the plaintext, we just need to shift back by minusing the current index by changing `+i` to `-i`, that is:
```python
def dec(ciphertext):
    return "".join(
        chr((ord(c) - (base := ord('A') if c.isupper() else ord('a')) - i) % 26 + base) 
        if c.isalpha() else c
        for i, c in enumerate(ciphertext)
    )
```

With this operation, we can reveal the original plaintext.

<details>
<summary><b>Answer</b></summary>

`THM{a_sm4ll_crypt0_message_to_st4rt_with_THM_cracks}`

</details>
