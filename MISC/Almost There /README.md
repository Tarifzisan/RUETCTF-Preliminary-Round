# Almost There — RUETCTF Writeup

## Challenge Information

| Field | Details |
|---|---|
| Challenge | Almost There |
| CTF | RUETCTF |
| Category | MISC |
| Files | PDF, ZIP, PNG, 7z |
| Status | Solved |

**Final Flag:**

```text
RUETCTF{4lW4Y5_7w0_573p5_4w4y_fr0M_D154573r}
```

---

## 1. Initial Reconnaissance

The challenge provided an archive containing four files and a password list named `passwords.txt`.

Each file contained one part of the final flag.

| File | Password | Technique |
|---|---|---|
| `secret.pdf` | `shut_up_pdf` | Hidden image layer |
| `secret.zip` | `shut_up_zip` | Duplicate ZIP entries |
| `secret.png` | None | Oversized image analysis |
| `secret.7z` | `shut_up_7zip` | LZMA2 chunk analysis |

The provided passwords were:

```text
shut_up_pdf
shut_up_zip
shut_up_7zip
```

The challenge required analyzing four different file formats and combining the recovered flag fragments.

---

## 2. Part 1 — PDF Forensics

**File:** `secret.pdf`

**Password:** `shut_up_pdf`

### Step 1: Inspect the PDF

The PDF contained 186 pages.

Opening it normally revealed the same message on every page:

```text
Nothing here dude, just go away!
```

At first glance, there appeared to be nothing interesting.

However, identical-looking pages do not necessarily contain identical underlying PDF objects.

### Step 2: Decrypt the PDF

I used `mutool` to decrypt the password-protected document:

```bash
mutool clean -D -p shut_up_pdf secret.pdf decrypted.pdf
```

The decrypted document was then ready for object-level inspection.

### Step 3: Inspect Page Objects

Using PyPDF, I examined the XObjects associated with each page.

Normal pages contained 64 image tiles.

However, page 62 contained 128 image tiles.

This was the important discovery.

The additional 64 images indicated that page 62 contained another hidden image layer underneath the visible content.

### Step 4: Extract the Hidden Images

The first 64 images, named `fzImg0` through `fzImg63`, were extracted from page 62.

I assembled them into an 8 × 8 grid to reconstruct the hidden page.

The resulting image revealed yellow text:

```text
Flag_part[1]=RUETCTF{4lW4Y5_
```

### Step 5: Verify the Ambiguous Character

One character required special attention.

The character after `4` was lowercase `l`, not uppercase `I`.

By comparing the glyph heights:

- The character had the same ascender height as the lowercase `l` in `Flag`.
- An uppercase `I` would have reached the cap height.

Therefore, the correct fragment was:

**Part 1:**

```text
RUETCTF{4lW4Y5_
```

---

## 3. Part 2 — ZIP Forensics

**File:** `secret.zip`

**Password:** `shut_up_zip`

### Step 1: Inspect the ZIP Archive

The archive contained 1,797 entries.

Interestingly, every entry had the same filename:

```text
flag.zip
```

Most of the entries were duplicates.

Comparing their CRC values revealed:

- 1,796 entries had identical CRC values and contents.
- One entry had a different CRC.

The unique entry was located at index 1172.

Its CRC was:

```text
0xd145b0db
```

This suggested that the unique entry contained something different from the other duplicated files.

### Step 2: Extract the Unique Entry

Instead of extracting all 1,797 entries, I focused on the entry at index 1172.

Using the supplied password:

```text
shut_up_zip
```

I extracted the unique nested ZIP archive.

Inside it was a file named:

```text
f.txt
```

Its contents were:

```text
Flag_part[2]=7w0_573p5_
```

**Part 2:**

```text
7w0_573p5_
```

---

## 4. Part 3 — PNG Forensics

**File:** `secret.png`

**Password:** None

This was the most interesting image-analysis section of the challenge.

### Step 1: Inspect Image Properties

The PNG had unusual dimensions:

```text
Width  : 50000 pixels
Height : 28125 pixels
```

It also contained a single large IDAT chunk of approximately 266 MB.

The image width exceeded ImageMagick's default 32K dimension limit.

As a result, conventional image viewers and tools either rejected the image or struggled to process it.

### Step 2: Avoid Loading the Entire Image

Instead of loading the entire image into memory, I used a custom streaming PNG decoder implemented with Python and `zlib`.

The decoder processed the image one row at a time.

Two operations were performed simultaneously:

1. Generate a small thumbnail by averaging pixel values.
2. Search for unusual colors that could indicate hidden content.

This approach avoided the memory overhead of processing the entire 50,000 × 28,125 image as one large bitmap.

### Step 3: Analyze the Thumbnail

The generated thumbnail revealed several lines of text:

```text
The flag is here:

Just look below

I promise
```

Below the text was a blue rectangular bar containing extremely small yellow text.

This suggested that the actual flag fragment was hidden inside the blue region.

### Step 4: Identify the Hidden Region

The approximate coordinates of the blue bar were:

```text
x = 21993..28006
y = 20664..21249
```

The yellow text occupied a smaller region:

```text
x = 23775..25681
y = 20900..21051
```

I cropped this region and enlarged it to make the text readable.

The recovered content was:

```text
flag_part_3=4w4y_fr0M
```

An important detail was the character formatting:

- The `0` was a dotted zero.
- The final `M` was uppercase.

**Part 3:**

```text
4w4y_fr0M
```

---

## 5. Part 4 — 7z Forensics

**File:** `secret.7z`

**Password:** `shut_up_7zip`

This was the most computationally challenging part of the challenge.

### Step 1: Inspect the 7z Archive

Listing the archive revealed one encrypted file:

```text
flag_is_here_find_it.txt
```

Its properties were:

| Property | Value |
|---|---|
| Uncompressed Size | 858,993,459,200 bytes |
| Packed Size | 125,292,832 bytes |
| Compression | LZMA2:26 |
| Encryption | 7zAES |

The uncompressed size was:

```text
800 GiB
```

The file was almost entirely composed of the character `a`.

Extracting the file normally would require handling an enormous amount of data.

Therefore, normal extraction was not a practical approach.

### Step 2: Understand the Compression Structure

Instead of extracting the entire file, I analyzed the 7z archive structure directly.

The approach involved:

1. Parsing the 7zAES properties.
2. Deriving the AES key using the password `shut_up_7zip`.
3. Decrypting only the approximately 120 MB packed stream.
4. Walking through the LZMA2 chunk headers without fully decompressing the stream.
5. Grouping chunks according to dictionary-reset boundaries.

The important observation was that the archive contained multiple independent compression groups.

### Step 3: Identify the Unique Compression Group

There were 3,200 groups in total.

Each group decompressed to 256 MiB.

I compared the hashes of the packed groups.

The results were:

```text
Total groups       : 3200
Identical groups   : 3199
Unique groups      : 1
```

The unique group was:

```text
Group index: 2144
```

It was also 30 bytes larger than the other groups.

This strongly suggested that the flag fragment was located inside this particular group.

### Step 4: Decompress Only the Unique Group

Rather than decompressing the entire 800 GiB file, I decompressed only group 2144.

Its beginning contained:

```text
\n  flag_part_4=_D154573r}  \n
```

The remainder consisted of the character `a`.

Therefore, the fourth fragment was:

**Part 4:**

```text
_D154573r}
```

---

## 6. Final Flag Assembly

After recovering all four fragments, the remaining task was to concatenate them in the correct order.

The recovered fragments were:

| Part | Recovered Content |
|---|---|
| Part 1 | `4lW4Y5_` |
| Part 2 | `7w0_573p5_` |
| Part 3 | `4w4y_fr0M` |
| Part 4 | `_D154573r}` |

Combining them inside the `RUETCTF{}` format:

```text
RUETCTF{
    4lW4Y5_
    7w0_573p5_
    4w4y_fr0M
    _D154573r
}
```

### Final Flag

```text
RUETCTF{4lW4Y5_7w0_573p5_4w4y_fr0M_D154573r}
```

In normal text, the message reads approximately:

```text
always_two_steps_away_from_Disaster
```

---

## 7. Key Takeaways

This challenge demonstrated how different file formats can hide information in completely different ways.

Some important lessons:

- **PDF Forensics:** Identical-looking pages can contain additional hidden image objects and layers.
- **ZIP Forensics:** Duplicate filenames do not guarantee identical archive contents. CRC comparison can help identify unusual entries.
- **PNG Forensics:** Streaming image decoding is useful when images exceed the memory or dimension limits of conventional tools.
- **7z Forensics:** Understanding LZMA2 chunk boundaries can help isolate interesting data without extracting an enormous archive.
- **Efficiency:** Analyzing only the relevant objects, image regions, or compression groups can save substantial time and resources.

The most important lesson was that sometimes the flag is not hidden in a single file or location.

You have to investigate every layer, identify the unusual data, and put the pieces together.

**Almost there — just two steps away from disaster!**
