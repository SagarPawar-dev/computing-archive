# OverTheWire Bandit: Levels 11 – 15

| Metadata | Details |
| :--- | :--- |
| **Host** | `bandit.labs.overthewire.org` |
| **Port** | `2220` |
| **Username Range** | `bandit11` to `bandit15` |
| **Status** | `[IN PROGRESS 🔄]` |

---

## Level 11 → Level 12 (`[COMPLETED ✅]`)

### 1. Problem
The password for the next level is stored in the file `data.txt`, where all lowercase (`a-z`) and uppercase (`A-Z`) letters have been rotated by 13 positions (ROT13).

### 2. Mental Model
ROT13 is a Caesar cipher that shifts every letter halfway around the 26-letter alphabet. Because 13 + 13 = 26, shifting by 13 a second time returns the original letter, so the same operation both encodes and decodes.

To decode it in bash, `tr` ("translate") swaps each character in `SET1` (`'A-Za-z'`) for the character at the exact same position in `SET2` (`'N-ZA-Mn-za-m'`). Because `tr` only reads from `stdin` and does not accept a filename argument directly, we feed `data.txt` into it through a pipeline (`|`) or input redirection (`<`).

### 3. Dead Ends / Troubleshooting
* Initially confused by the `'A-Za-z'` and `'N-ZA-Mn-za-m'` syntax: `'A-Za-z'` is two back-to-back ranges (`A-Z` + `a-z`, 52 characters total), and `'N-ZA-Mn-za-m'` shifts each 26-letter half by 13 positions (`N` through `Z`, then wrapping `A` through `M`) while keeping digits and punctuation unchanged.
* Hit heavy SSH input lag and packet loss on this level (`ping` timeouts), which turned out to be crowded 2.4 GHz Wi-Fi latency rather than an issue on the Bandit server.

### 4. Commands & What I Learned
```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
* `cat data.txt` prints the file to `stdout`.
* `|` pipes `cat`'s `stdout` into `tr`'s `stdin`.
* `tr 'A-Za-z' 'N-ZA-Mn-za-m'` translates each letter 13 spots forward/backward and prints the decoded line to `stdout`.
* `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` achieves the same thing using input redirection without `cat`.

### 5. Takeaway
`tr` is a fast character-by-character stream filter; knowing `SET1` -> `SET2` range mapping and feeding files over `stdin` (`|` or `<`) solves substitution ciphers cleanly in one line.

---

## Level 12 → Level 13 (`[IN PROGRESS 🔄]`)

### 1. Problem
The password for the next level is stored in the file `data.txt`, which is a hexdump of a file that has been repeatedly compressed. Working inside a temporary directory under `/tmp` is recommended so we can copy, rename, and decompress layers cleanly.

### 2. Mental Model
*(To be completed after solving.)*

### 3. Dead Ends / Troubleshooting
*(To be completed after solving.)*

### 4. Commands & What I Learned
*(To be completed after solving.)*

### 5. Takeaway
*(To be completed after solving.)*
