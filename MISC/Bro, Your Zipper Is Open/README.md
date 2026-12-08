# Bro, Your Zipper Is Open — Writeup

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Bro, Your Zipper Is Open |
| CTF | RUETCTF |
| Category | Forensics / Cryptography |
| Difficulty | — |
| Status | Solved |

**Flag:**

```text
RUETCTF{8ro_yOur_zippEr_is_0p3N_Pl34sE_z1p_17_8ACk_uP_8ef0r3_V1va}
```

---

## 1. Initial Reconnaissance

The challenge provided an archive named `zippers_hook.zip`.

First, I inspected its contents:

```bash
zipinfo -v zippers_hook.zip
unzip -l zippers_hook.zip
```

The archive contained three AES-256 encrypted entries:

```text
layer_002.zip
piece_001.txt
stuck_in_zipper.jpg
```

All entries used WinZip AES encryption (`0x9901`, AE), with stored compression.

After decrypting the first layer, I discovered:

- Another encrypted ZIP archive.
- A one-byte text file named `piece_001.txt`.
- A meme image containing the message:

```text
ITS STUCK IN THE ZIPPER AGAIN!!!!!!
```

The same structure repeated throughout the archive chain:

```text
layer_NNN.zip
├── layer_(NNN+1).zip
└── piece_NNN.txt
```

Each `piece_NNN.txt` contained exactly one byte.

### Understanding the Hint

The challenge description mentioned:

> Every latch along the chain feels strangely familiar — the kind of habit people never really grow out of, though the deeper you pull, the fewer people admit to it.

This hinted at commonly used and leaked passwords, which become increasingly rare as we move deeper into the archive chain.

Another important clue was:

**"Don't drop what falls out along the way."**

This meant that every `piece_*.txt` file had to be collected. Losing even one byte would corrupt the final reconstruction.

---

## 2. Cracking Technique

Instead of cracking the entire archive blindly, I targeted the hash belonging to the tiny `piece_*.txt` entry.

This reduced unnecessary work.

### Extracting the ZIP Hash

```bash
zip2john current.zip > full.hash
```

Extract the hash associated with the current piece:

```bash
grep 'piece_001.txt' full.hash > piece.hash
```

Crack it using John the Ripper:

```bash
john --wordlist=rockyou.txt --format=zip piece.hash
```

The first password was:

```text
tommy.
```

After successfully decrypting the archive, `piece_001.txt` revealed:

```text
I
```

The decrypted archive also contained `layer_002.zip`.

### Automating the Process

The extraction and cracking workflow was automated using Python and command-line tools.

The process was:

1. Extract the ZIP hash using `zip2john`.
2. Filter the hash corresponding to `piece_NNN.txt`.
3. Crack the password using John the Ripper.
4. Retrieve the recovered password from John's pot file.
5. Decrypt the complete archive using `pyzipper`.
6. Save the extracted piece.
7. Continue with the next nested archive.

This approach allowed the entire chain to be processed without manually cracking every archive.

---

## 3. Rockyou Password Pool — Layers 1–101

The first 101 layers were cracked using passwords from Kali's `rockyou.txt`.

The recovered passwords appeared at specific line numbers.

Some initial examples:

| Line Number | Password |
|---:|---|
| 330852 | `tommy.` |
| 416482 | `hellokitty.` |
| 865102 | `markonero` |
| 1260702 | `stabby1.` |
| 1277202 | `slipknot9.0` |
| ... | ... |
| 14324702 | `$nok%08` |

An interesting pattern emerged:

**Every recovered password had a line number congruent to 2 modulo 10.**

Mathematically:

```text
Line Number % 10 = 2
```

This revealed that the challenge was using a decimated password list.

### Generating the Reduced Wordlist

Instead of testing the entire Rockyou list, I extracted every tenth entry:

```bash
awk 'NR % 10 == 2' rockyou.txt > rockyou_f10.txt
```

This significantly reduced the number of candidates.

### An Additional Discovery: Increasing Password Order

The passwords also appeared in strictly increasing Rockyou line-number order.

That meant the next password could be searched for starting immediately after the previous password.

For example:

```bash
tail -n +<previous_line+1> rockyou.txt | \
john --stdin --format=zip piece.hash
```

This optimization helped crack layers 1–101 efficiently.

The final password recovered from this pool was:

```text
$nok%08
```

Layer 102, however, could not be cracked using Rockyou.

---

## 4. Xato Password Pool — Layers 102–126

For layer 102, I moved on to other password collections.

After testing several major password lists, I discovered the next password in the Xato password compilation.

The password was:

```text
vd7opu
```

Its position was line 985101.

Further recovered passwords revealed another pattern:

| Line Number | Password |
|---:|---|
| 985101 | `vd7opu` |
| 838101 | `ya4187` |
| 454601 | `oniks5832` |
| 939301 | `vtufkjvfyb@*` |
| 1636901 | `petree27` |
| ... | ... |

Every recovered position satisfied:

```text
Line Number % 100 = 1
```

This indicated that the challenge was now using every hundredth password.

### Generating the Reduced Xato Wordlist

```bash
awk 'NR % 100 == 1' \
xato-net-10-million-passwords.txt > xato_f100.txt
```

The resulting wordlist contained approximately:

```text
51,895 candidates
```

Unlike Rockyou, the recovered passwords were not in increasing line-number order.

Therefore, I tested the complete reduced wordlist against each subsequent layer.

This successfully cracked layers **102–126**, a total of 25 layers.

---

## 5. CrackStation Human-Only Pool — Layers 127–141

Layer 127 resisted the previous approaches.

I tested additional password collections, including:

- Rockyou
- Pwdb
- Xato

Eventually, testing the CrackStation Human-Only compilation revealed another decimation pattern.

The progression was:

| Password Collection | Selection Pattern |
|---|---|
| Rockyou | Every 10th password |
| Xato | Every 100th password |
| CrackStation Human-Only | Every 1000th password |

The password for layer 127 was:

```text
APELLIDOS
```

Its original position was line 6,870,001 in `crackstation-human-only.txt`.

### Generating the Reduced Wordlist

```bash
gzip -dc crackstation-human-only.txt.gz | \
awk 'NR % 1000 == 1' > crackstation_human_f1000.txt
```

The resulting wordlist contained approximately:

```text
63,942 candidates
```

Using this reduced password pool, I successfully recovered the remaining passwords through layer 141.

### The Final Layer

Layer 141 was different.

Instead of another nested ZIP archive, it contained:

```text
note.txt
piece_141.txt
zipper_care_tag.jpg
```

This was the end of the zipper chain.

---

## 6. Final Note and Zipper Care Tag

The `note.txt` file contained a message written in Bengali transliteration and English:

```text
Ki vabsila, zipper khullei shob peye jaba? Etoi shohoj?!

Chabi pailei ki hobe — khali chabi diye toh tala khule na,
tala-tao toh khuja lagbe!

Gather every piece you dropped along the chain in order,
figure out what speaks in 92 voices, and check the care tag
before you try to open the vault.
```

The message essentially explained that obtaining the key was not enough. We also needed to locate the vault.

The next clue was hidden in `zipper_care_tag.jpg`.

The care tag contained these instructions:

```text
ZIPPER CARE TAG (114B AFTER DECODING)

KEY   : first 14 bytes -> SHA-256
NONCE : next 12 bytes
SEAL  : AES-256-GCM (empty AAD)
TRIM  : strip trailing 0x00 -> RUETCTF{...}
```

The phrase **"92 voices"** pointed toward Base92 encoding.

This established the final procedure:

1. Collect all 141 pieces in order.
2. Concatenate them.
3. Decode the resulting string using Base92.
4. Extract the encryption key material and nonce.
5. Decrypt the AES-256-GCM ciphertext.
6. Remove trailing null bytes to recover the flag body.

---

## 7. Reassembling the Pieces

After recovering all 141 pieces, I concatenated them in numerical order.

The resulting Base92-encoded string was:

```text
IM<5;g6-K3[4VPdKIX$Jc$[<9xd23]*87!H]7_'XU.jO9,;#EEPOdBz<>|ZxE8(R91d%RRkujoi=L|m*Yp$JF?BS3o%,D!R+dk#QVo9L.S{VSld(I>)PxbEbCt0f+^1Qw8J+I[/3eK_xB
```

The care tag specified that decoding should produce exactly 114 bytes.

After Base92 decoding, the result was exactly 114 bytes.

Re-encoding the decoded data reproduced the original string, confirming that the collected pieces were assembled correctly.

---

## 8. AES-256-GCM Decryption

According to the zipper care tag, the 114 decoded bytes were structured as follows:

| Offset | Length | Purpose |
|---|---:|---|
| 0–13 | 14 bytes | Key material |
| 14–25 | 12 bytes | AES-GCM nonce |
| 26–113 | 88 bytes | Encrypted seal and authentication tag |

The actual AES-256 key was derived by calculating SHA-256 over the first 14 bytes.

The next 12 bytes were used as the nonce.

The remaining 88 bytes contained the AES-GCM ciphertext and authentication tag.

### Python Decryption Script

```python
import base92
import hashlib
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

pieces = b"IM<5;g6-K3[4VPdKIX$Jc$[<9xd23]*87!H]7_'XU.jO9,;#EEPOdBz<>|ZxE8(R91d%RRkujoi=L|m*Yp$JF?BS3o%,D!R+dk#QVo9L.S{VSld(I>)PxbEbCt0f+^1Qw8J+I[/3eK_xB"

# Step 1: Base92 decoding
decoded = base92.decode(pieces)

assert len(decoded) == 114

# Step 2: Derive the AES-256 key
key = hashlib.sha256(decoded[:14]).digest()

# Step 3: Extract the nonce
nonce = decoded[14:26]

# Step 4: Extract ciphertext and authentication tag
seal = decoded[26:]

# Step 5: AES-256-GCM decryption
plaintext = AESGCM(key).decrypt(nonce, seal, None)

# Step 6: Remove trailing null-byte padding
flag_body = plaintext.rstrip(b"\x00").decode()

print(f"RUETCTF{{{flag_body}}}")
```

### Decryption Result

The decrypted plaintext contained 72 bytes:

- 57 characters of the actual flag body.
- 15 trailing null bytes (`0x00`) used as padding.

After removing the trailing null bytes, the recovered flag body was:

```text
8ro_yOur_zippEr_is_0p3N_Pl34sE_z1p_17_8ACk_uP_8ef0r3_V1va
```

This was a leetspeak and mixed-case variation of:

```text
Bro_your_zipper_is_open_Please_zip_it_back_up_before_Viva
```

---

## 9. Final Flag

```text
RUETCTF{8ro_yOur_zippEr_is_0p3N_Pl34sE_z1p_17_8ACk_uP_8ef0r3_V1va}
```

<details>
<summary>Appendix A — Recovered Passwords (Layers 1–101)</summary>

```text
tommy.
hellokitty.
markonero
stabby1.
slipknot9.0
iluvseyi
zidan123
zdrullyk
z1x2c3v4b590
yorkin10
yenssy.
year5mrk
yanyueand950817
x.playboybooh.x
urbanpeoplepx
unoochosiete
trg121028
traingoon
totozita
tomuer
tmb@jl19
tedtedted22
teamo@147
tanyakarina1997.
taamino
syanazz22
swifty..
swampy.dude9
sunisa097
sonyplaystation2
soboo@comcast.net
snicky.dic
scareu
sanguer
s540454
riot...
raidensi94
r\\'KNLbib
r2d2c3po.
py\\'\\'ypdHiyd
prieta1086
prangdah@hotmail.com
popi00..
pekeneke
paul1291
pandakung00277
palkuran
ongjs7
nutradio@hotmail.com
nightz103555+
mum1978
micaliu
maxmie
max.prime
mariana=92
mamabear14
mac.1299
looejen
leroux01
kmikro.17
jtkm12
jez619
jef154
ivamati
gweebster
gvl4ever
enrique.7
dude@bellsouth.net
deformes.1
chelito_8118
blin182)
anthonyo2707
annslee.2
amonboaz
agonymonugly95
adicosmin
Julia-19
Eleuterio.55
8iblvkiN
55ZORILLO
4040219
23.06.88
22776642
215354
21364996
1709274623
137399587
120693!
112206180518ayf(
099846945
095546870
09225640212
078058776
071573451
069234678
068572081
064590689.k
0242350
02.10.05
0014713
$nok%08
```

</details>

<details>
<summary>Appendix B — Recovered Passwords (Layers 102–126)</summary>

```text
vd7opu
ya4187
oniks5832
vtufkjvfyb@*
petree27
sunshinepescal
bb22
vfirbxbhb
pykswbjr
GsWV2MCX
20061997ivan
nanino82
zubr83
v2167167
ogn8godt
sergey00418
theblizz
razkal1978
uAQ2mMmPHFJ
sp45anja
raouiraoui
wardenp
s8T9x8WMrx
prototro
ssleadmv
```

</details>

<details>
<summary>Appendix C — Recovered Passwords (Layers 127–141)</summary>

```text
APELLIDOS
3FRY4SHAKLE
regexp-like
WFINDLAYPMELB
travishartwell
LLMAWJJIQ
KUKKURIPAD
VVRDENL34
User_ID
notlisted
ZAPFEI
PEANALOPE7
MANDALAY-LASHIO-MUSE
antjemaus
NOGAROLEROCCA
```

</details>

---

## 10. Key Takeaways

This challenge was a great combination of password cracking, archive forensics, encoding, and cryptography.

Some important lessons:

- **Targeted hash extraction:** Cracking only the relevant ZIP entry can reduce unnecessary work.
- **Wordlist analysis:** Identifying patterns in password positions can dramatically reduce the search space.
- **Automation:** Automating repetitive extraction and cracking operations makes long archive chains manageable.
- **Data preservation:** Every small piece matters when reconstructing encoded data.
- **Encoding identification:** The "92 voices" hint was essential for identifying Base92.
- **Authenticated encryption:** AES-GCM requires the correct key, nonce, ciphertext, and authentication tag to decrypt successfully.

The challenge demonstrated how multiple seemingly unrelated forensic clues can combine into one complete solution.

**The zipper was finally opened!**

