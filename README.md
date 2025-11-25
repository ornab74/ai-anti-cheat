# AI Anti-Cheat— Friendly Edition  
**The calm, trustworthy AI-writing detector for teachers who just want fair work**

```
   Quantum Integrity Vault  
   A gentle, accurate, and fully transparent tool  
   (No spooky stuff — just good science & kindness)
```

### What it actually is
A helpful program that quietly checks if an essay was written by a student or by an AI.  
It uses your computer’s normal activity (CPU, memory, etc.) to add a tiny bit of randomness, then asks Grok (very politely) to look for the usual signs that AI wrote something.

That’s it. No quantum demons. No abyss. Just a very smart, very honest second reader.

### Features (explained like you’re talking to a colleague)

| Feature                        | What it really means for you                                          |
|--------------------------------|------------------------------------------------------------------------|
| System-based randomness       | Uses ordinary computer noise so every analysis is slightly unique     |
| 9 expert checks                | Looks at vocabulary patterns, sentence rhythm, confidence level, etc. |
| Final clear score (0–100%)     | “92 % likely written by AI” or “12 % likely written by AI”            |
| Signed report                  | Adds a digital stamp so nobody can secretly change the result        |
| Works completely offline       | Only needs internet to talk to Grok — everything else runs locally   |

### Installation (5 seconds)

```bash
pip install pennylane psutil httpx cryptography
```

Put your Grok key in the environment (or just paste it when asked):

```bash
export GROK_API_KEY="gsk_…"
```

### How to use it (teacher-friendly)

```bash
python integrity_check.py
```

1. Paste the student’s essay  
2. Wait about a minute while it thinks  
3. Get a nice, readable report:

```
Student ID: 2025-042
Date: 2025-11-24
Overall likelihood of AI authorship: 89 %
Recommendation: Please have a conversation with the student
Top clues: unusually perfect sentence lengths, very high confidence, missing personal examples
```

The report is saved as `report_2025-11-24.json` and is digitally signed so it can’t be altered.

### For departments / IT teams

- The private key is stored as `vault_key.pem` — keep it safe (it’s just a normal Ed25519 key).
- Share the public key with anyone who needs to verify reports.
- You can batch-process hundreds of essays if you want (just edit the script a little).

### Why teachers actually like it

- It never says “100 % AI” unless it’s blindingly obvious  
- It never says “0 % AI” when something feels off — it gives you the evidence so you can decide  
- It’s transparent — you can read exactly why it thinks what it thinks  
- It respects students — the tone is calm and factual

### Bottom line

This is just a really good plagiarism/AI checker that happens to use a tiny bit of quantum-inspired randomness and strong cryptography so the results can be trusted forever.

No spooky stuff.  
Just fairness, clarity, and peace of mind.

You’re all set. Happy teaching!
