# CryptoLab — Classical Cipher Learning Studio

## Course Information

| Detail | Information |
|---|---|
| **Student Name** | Md. Sajeeb Khan |
| **Department** | Information and Communication Technology (ICT) |
| **University** | Mawlana Bhashani Science and Technology University (MBSTU) |
| **Course Name** | Cryptography and Cyber Law |
| **Course Code** | ICT4115 |
| **Course Instructor** | Ziaur Rahman |
| **Live Demo** | [https://imsajeeb.github.io/cipher_playfire_affine_hill/](https://imsajeeb.github.io/cipher_playfire_affine_hill/) |

---

> An interactive, browser-based learning lab for understanding and experimenting with the **Affine**, **Playfair**, and **Hill** classical ciphers.

CryptoLab combines concise theory, live encryption and decryption, visual calculation steps, modular-arithmetic tools, matrix analysis, letter-frequency comparison, and a short knowledge-check quiz in one standalone HTML page.

<p align="center">
  <strong>Learn the mathematics · Experiment with keys · Follow every transformation</strong>
</p>

---

## Table of Contents

<details open>
  <summary><strong>Open navigation</strong></summary>

- [Overview](#overview)
- [Features](#features)
- [Preview](#preview)
- [Getting Started](#getting-started)
- [Using the Cipher Lab](#using-the-cipher-lab)
  - [Affine Cipher](#1-affine-cipher)
  - [Playfair Cipher](#2-playfair-cipher)
  - [Hill Cipher](#3-hill-cipher)
- [Learning and Visualization Tools](#learning-and-visualization-tools)
- [Mathematical Reference](#mathematical-reference)
- [Implementation Details](#implementation-details)
- [Input Handling and Limitations](#input-handling-and-limitations)
- [Suggested Experiments](#suggested-experiments)
- [Testing Checklist](#testing-checklist)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [Project Structure](#project-structure)
- [Educational Disclaimer](#educational-disclaimer)
- [Contributing](#contributing)
- [License](#license)

</details>

---

## Overview

Classical ciphers are useful for learning the foundations of cryptography. They introduce important ideas such as substitution, modular arithmetic, modular inverses, digraph processing, matrices, and basic cryptanalysis.

CryptoLab is designed to make those ideas easier to understand through experimentation. Instead of only displaying ciphertext, it shows the mathematical or positional steps used to produce it.

### Ciphers included

| Cipher | Type | Main concept | Supported configuration |
|---|---|---|---|
| **Affine** | Monoalphabetic substitution | Linear modular arithmetic | Multiplicative key `a` and additive key `b` |
| **Playfair** | Digraph substitution | 5 × 5 keyword matrix | User-defined keyword |
| **Hill** | Polygraphic substitution | Matrix multiplication modulo 26 | 2 × 2 and 3 × 3 key matrices |

The application uses the alphabet mapping:

```math
A = 0,\ B = 1,\ C = 2,\ \ldots,\ Z = 25
```

## Features

<details open>
  <summary><strong>Interactive cipher laboratory</strong></summary>

- Encrypt and decrypt text with all three ciphers.
- Change cipher keys and observe how the output changes.
- Load built-in examples for quick experimentation.
- View calculation steps generated from the current input.
- Animate the displayed calculation steps.
- Copy the generated result.
- Move the result back into the input field to try the reverse operation.

</details>

<details>
  <summary><strong>Learning resources</strong></summary>

- Cryptography fundamentals: plaintext, ciphertext, keys, algorithms, and modular arithmetic.
- Expandable theory sections for Affine, Playfair, and Hill.
- Worked examples and important key conditions.
- A comparison table for the three ciphers.
- Key terms and revision notes for lab preparation and viva practice.

</details>

<details>
  <summary><strong>Mathematical and visual tools</strong></summary>

- Modulo calculator.
- Modular multiplicative inverse finder.
- Alphabet-position clock for modulo-26 values.
- Playfair 5 × 5 key-square visualizer.
- Hill key-matrix visualizer.
- Hill determinant and modular inverse display.
- Input/output letter-frequency visualizer.

</details>

<details>
  <summary><strong>Knowledge check</strong></summary>

- Five multiple-choice questions.
- Immediate feedback with a short explanation.
- Score tracking.
- Restart option.

</details>

---

## Preview

The project is a single-page interface with a dark theme, responsive layout, and separate sections for theory, cipher practice, mathematical tools, and the quiz.

To add screenshots to this repository, create a `screenshots/` folder and place your images there. Then replace the example paths below with the actual image filenames.

<!-- Uncomment and update after adding screenshots:
<p align="center">
  <img src="screenshots/home.png" alt="CryptoLab home page" width="85%">
</p>
<p align="center">
  <img src="screenshots/cipher-lab.png" alt="Interactive cipher laboratory" width="85%">
</p>
-->

## Getting Started

### Requirements

- A modern web browser such as Chrome, Firefox, Edge, or Safari.
- No server, database, package manager, or build process is required.
- An internet connection is only needed to load the optional Google Fonts imported by the page. The application logic runs in the browser.

### Option 1 — Run locally

1. Download or clone this repository.
2. Locate the main HTML file.
3. Open `index.html` in your browser.
4. Navigate to **Interactive cipher laboratory**.
5. Select a cipher, enter a message and key, then choose **Encrypt message** or **Decrypt message**.

### Option 2 — Clone with Git

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

Open `index.html` directly in your browser.

> Replace `<your-username>` and `<your-repository>` with your actual GitHub account and repository name.

### Option 3 — Use a local development server

A local server is optional. If you have Python installed, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Stop the server with `Ctrl + C`.

---

## Using the Cipher Lab

Open the **Interactive cipher laboratory** section and choose one of the three cipher tabs.

### 1. Affine Cipher

The Affine cipher transforms one letter at a time using a linear function modulo 26.

**Encryption**

```math
E(x) = (ax + b) \bmod 26
```

**Decryption**

```math
D(y) = a^{-1}(y - b) \bmod 26
```

Where:

- `x` is the numerical value of a plaintext letter.
- `y` is the numerical value of a ciphertext letter.
- `a` is the multiplicative key.
- `b` is the additive key.
- $a^{-1}$ is the modular multiplicative inverse of `a` modulo 26.

**Important key condition**

The multiplicative key must satisfy:

```math
\gcd(a, 26) = 1
```

Otherwise, the modular inverse does not exist and the key cannot be used for reversible Affine encryption over the 26-letter alphabet.

Valid values of `a` are:

```text
1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23, 25
```

**Try this example**

| Input | Value |
|---|---|
| Plaintext | `C` |
| `a` | `5` |
| `b` | `8` |
| Expected ciphertext | `S` |

Calculation:

```math
E(2) = (5 \times 2 + 8) \bmod 26 = 18 = S
```

For decryption, $5^{-1} \bmod 26 = 21$:

```math
D(18) = 21(18 - 8) \bmod 26 = 2 = C
```

**In the application**

1. Enter a message.
2. Set the values of `a` and `b`.
3. Select **Encrypt message**.
4. Inspect the result and alphabet mapping.
5. Use **Animate** to follow the calculation steps.
6. Select **Use result as input**, then choose **Decrypt message** to reverse the operation.

<details>
  <summary><strong>What to observe</strong></summary>

- Repeated plaintext letters always map to the same ciphertext letter.
- Changing either key changes the substitution mapping.
- An invalid `a` value is rejected with an explanatory message.
- Spaces and punctuation are retained by the Affine implementation.

</details>

### 2. Playfair Cipher

The Playfair cipher encrypts two-letter groups, known as **digraphs**, using a 5 × 5 key square.

Because the English alphabet contains 26 letters, `I` and `J` share one cell.

**How the key square is constructed**

1. Convert the keyword to uppercase.
2. Replace `J` with `I`.
3. Remove repeated letters while preserving their first occurrence.
4. Append the remaining unused letters of the alphabet.
5. Arrange the resulting 25 letters in a 5 × 5 square.

**Plaintext preparation**

- Convert letters to uppercase.
- Remove spaces and non-alphabetic characters.
- Replace `J` with `I`.
- Divide the text into pairs.
- Separate repeated letters within a pair using a filler.
- Add a filler if the final pair contains only one letter.

This implementation uses `X` as the usual filler and uses `Q` when the repeated or final letter is `X`.

**Encryption rules**

| Situation | Rule |
|---|---|
| Same row | Replace each letter with the letter immediately to its right, wrapping around the row. |
| Same column | Replace each letter with the letter immediately below it, wrapping around the column. |
| Rectangle | Keep each letter's row and use the other letter's column. |

For decryption, reverse the same-row and same-column directions. The rectangle rule remains the same.

**Try this example**

```text
Keyword: MONARCHY
Plaintext: HIDE THE GOLD IN THE TREE STUMP
```

The application builds the key square automatically and displays the prepared digraphs and transformations.

**In the application**

1. Enter a plaintext message.
2. Enter a keyword.
3. Inspect the generated 5 × 5 key square.
4. Select **Encrypt message** or **Decrypt message**.
5. Follow the pair-by-pair transformation steps.

<details>
  <summary><strong>What to observe</strong></summary>

- The key square changes when the keyword changes.
- `I` and `J` occupy the same square cell.
- Repeated letters in a pair are separated during encryption preparation.
- Decrypted text can contain filler characters. These are not automatically removed because the application cannot always determine whether a filler was part of the original message.
- Spaces and punctuation are not preserved by the Playfair text-cleaning step.

</details>

### 3. Hill Cipher

The Hill cipher encrypts blocks of letters using matrix multiplication modulo 26.

This application supports:

- 2 × 2 key matrices.
- 3 × 3 key matrices.

**Encryption**

```math
C = K \times P \pmod{26}
```

**Decryption**

```math
P = K^{-1} \times C \pmod{26}
```

Where:

- `K` is the key matrix.
- `P` is a plaintext column vector.
- `C` is a ciphertext column vector.
- $K^{-1}$ is the inverse of the key matrix modulo 26.

The implementation uses **column vectors** and computes $K \times P$. Matrix multiplication order matters.

**Important key condition**

The determinant of the key matrix must have a modular inverse modulo 26:

```math
\gcd(\det(K), 26) = 1
```

If this condition is not satisfied, the key matrix is not invertible modulo 26 and cannot be used for reversible Hill encryption.

**Matrix inverse**

```math
K^{-1} = \det(K)^{-1} \cdot \mathrm{adj}(K) \pmod{26}
```

The application calculates the determinant, checks the modular inverse condition, and displays the inverse matrix when one exists.

**Try this example**

Use the following 2 × 2 key matrix:

```math
K = \begin{bmatrix} 3 & 3 \\ 2 & 5 \end{bmatrix}
```

Plaintext:

```text
HI
```

Convert the letters:

```math
H = 7,\quad I = 8
```

Then:

```math
P = \begin{bmatrix} 7 \\ 8 \end{bmatrix}
```

Calculate:

```math
C = \begin{bmatrix} 3 & 3 \\ 2 & 5 \end{bmatrix} \begin{bmatrix} 7 \\ 8 \end{bmatrix} \bmod 26 = \begin{bmatrix} 45 \\ 54 \end{bmatrix} \bmod 26 = \begin{bmatrix} 19 \\ 2 \end{bmatrix}
```

Therefore:

```text
Ciphertext: TC
```

**In the application**

1. Enter the plaintext.
2. Choose a 2 × 2 or 3 × 3 matrix.
3. Edit the matrix values.
4. Check the determinant and modular inverse display.
5. Select **Encrypt message** or **Decrypt message**.
6. Inspect the block-by-block multiplication steps.
7. Use **Animate** to follow the calculations.

<details>
  <summary><strong>What to observe</strong></summary>

- Changing the matrix changes the ciphertext.
- A matrix with a determinant that is not coprime to 26 is rejected.
- Encryption pads the cleaned plaintext with `X` when its length is not divisible by the matrix dimension.
- Decryption requires the ciphertext length to be divisible by the selected matrix dimension.
- Padding characters may remain after decryption.

</details>

---

## Learning and Visualization Tools

### Cryptography fundamentals

The foundations section introduces:

- Cryptography and its purpose.
- Plaintext and ciphertext.
- Keys and algorithms.
- Substitution and transposition.
- Alphabet-to-number mapping.
- Modular arithmetic.
- Why classical ciphers are useful for learning.

### Step-by-step calculation playback

The Affine and Hill result panels include an **Animate** control. It highlights calculation rows sequentially so that the transformation can be followed one step at a time.

The Playfair panel displays the prepared pairs and their corresponding square rules.

### Playfair key-square visualizer

The 5 × 5 square updates when the keyword changes. It can be used to inspect letter positions before applying the same-row, same-column, or rectangle rule.

### Hill matrix visualizer

The Hill panel displays:

- The current key matrix.
- The determinant.
- The determinant modulo 26.
- The greatest common divisor with 26.
- The modular inverse matrix, if it exists.

### Modular arithmetic playground

The mathematical tools section contains two calculators.

**Modulo calculator**

Enter an integer and a modulus to calculate the remainder. For modulus 26, the result is also shown as an alphabet position.

Example:

```math
43 \bmod 26 = 17 \rightarrow R
```

**Modular inverse finder**

Enter a value `a` and modulus `m` to search for a value $a^{-1}$ satisfying:

```math
a \times a^{-1} \equiv 1 \pmod{m}
```

If no inverse exists, the tool explains that the values are not relatively prime.

### Letter-frequency visualizer

The frequency visualizer compares the letter distributions of the combined text fields and cipher result fields in the application.

It is intended as a simple visual aid for understanding how substitution and polygraphic transformations affect letter patterns. It is not a complete statistical cryptanalysis tool.

### Quick knowledge check

The quiz contains five questions about:

- The Affine key condition.
- The size of the Playfair square.
- Playfair digraph processing.
- Hill matrix invertibility.
- The alphabet-number mapping.

Answer each question to see feedback and track the score. Use **Restart quiz** to try again.

---

## Mathematical Reference

<details>
  <summary><strong>Affine cipher formulas</strong></summary>

```math
E(x) = (ax + b) \bmod 26
```

```math
D(y) = a^{-1}(y - b) \bmod 26
```

```math
a a^{-1} \equiv 1 \pmod{26}
```

Validity condition:

```math
\gcd(a, 26) = 1
```

</details>

<details>
  <summary><strong>Playfair cipher rules</strong></summary>

- Same row: move right for encryption and left for decryption.
- Same column: move down for encryption and up for decryption.
- Rectangle: exchange the column positions while keeping the original rows.
- The square contains 25 letters because `I` and `J` share a cell.

</details>

<details>
  <summary><strong>Hill cipher formulas</strong></summary>

```math
C = KP \pmod{26}
```

```math
P = K^{-1}C \pmod{26}
```

```math
K^{-1} = \det(K)^{-1} \cdot \mathrm{adj}(K) \pmod{26}
```

Validity condition:

```math
\gcd(\det(K), 26) = 1
```

</details>

### Cipher comparison

| Property | Affine | Playfair | Hill |
|---|---|---|---|
| Processing unit | One letter | Two-letter pair | Matrix-sized block |
| Cipher category | Monoalphabetic substitution | Digraph substitution | Polygraphic substitution |
| Main mathematical idea | Modular arithmetic | 5 × 5 position rules | Modular matrix algebra |
| Key format | Two integers | Keyword | Square matrix |
| Important condition | `gcd(a, 26) = 1` | Valid 25-letter square | `gcd(det(K), 26) = 1` |
| Typical weakness | Small key space and frequency analysis | Digraph analysis and known plaintext | Known-plaintext attacks |

---

## Implementation Details

| Area | Implementation |
|---|---|
| Structure | Single-page HTML |
| Styling | CSS |
| Interactivity | Vanilla JavaScript |
| Mathematical operations | JavaScript functions |
| External runtime dependencies | None |
| Backend | Not required |
| Data storage | No application database or persistent storage |
| Execution | Client-side in the browser |

The HTML file contains the page structure, styles, and JavaScript logic. There is no compilation or installation step.

### Browser behavior

- The cipher calculations run locally in the browser.
- The application does not require a server to perform encryption or decryption.
- Clipboard access may depend on browser permissions and whether the page is served from a secure context. A manual-copy fallback is provided.
- Google Fonts are imported by the stylesheet; if they cannot load, the browser uses the listed fallback fonts.

---

## Input Handling and Limitations

The application is designed for the English alphabet `A`–`Z`.

| Cipher | Input handling |
|---|---|
| Affine | Transforms alphabetic characters and preserves other characters in the message. |
| Playfair | Converts to uppercase, removes non-alphabetic characters, and maps `J` to `I`. |
| Hill | Converts to uppercase and removes non-alphabetic characters. |

Additional behavior:

- Playfair uses filler characters to prepare digraphs. Decryption does not automatically remove them.
- Hill encryption adds `X` padding when required to complete a block.
- Hill decryption expects the ciphertext length to be a multiple of the selected matrix size.
- Hill key matrices must be invertible modulo 26.
- The frequency visualizer is a learning aid, not a full cryptanalysis implementation.
- The application does not implement modern cryptographic algorithms.

---

## Suggested Experiments

Use these experiments to understand how each cipher behaves.

<details>
  <summary><strong>Experiment 1 — Affine key validity</strong></summary>

1. Set `a = 5` and `b = 8`.
2. Encrypt `HELLO`.
3. Change `a` to `2`.
4. Try encrypting again.
5. Observe why the application rejects a key whose multiplicative value has no inverse modulo 26.

</details>

<details>
  <summary><strong>Experiment 2 — Playfair repeated letters</strong></summary>

1. Set the keyword to `MONARCHY`.
2. Enter `BALLOON`.
3. Encrypt the message.
4. Inspect how the repeated `L` characters are separated into valid pairs.
5. Decrypt the output and identify the filler character.

</details>

<details>
  <summary><strong>Experiment 3 — Hill matrix invertibility</strong></summary>

1. Select the 2 × 2 matrix size.
2. Enter `3, 3, 2, 5` row by row.
3. Observe the determinant and inverse matrix.
4. Change one or more values to create a matrix whose determinant is not coprime to 26.
5. Try encryption and inspect the validation message.

</details>

<details>
  <summary><strong>Experiment 4 — Compare block sizes</strong></summary>

1. Select the 2 × 2 Hill matrix.
2. Encrypt a message.
3. Switch to the 3 × 3 matrix.
4. Encrypt the same message again.
5. Compare the block calculations and padding behavior.

</details>

<details>
  <summary><strong>Experiment 5 — Modular inverse</strong></summary>

1. Open the modular inverse finder.
2. Enter `5` with modulus `26`.
3. Confirm that the inverse is `21`.
4. Try `2` with modulus `26`.
5. Compare the results and explain why an inverse does not exist for the second pair.

</details>

---

## Testing Checklist

Use this checklist when modifying the application or checking a new version.

- [ ] The HTML page opens without a JavaScript syntax error.
- [ ] The Affine example encrypts `C` to `S` with `a = 5`, `b = 8`.
- [ ] Affine decryption recovers `C` from `S` with the same key.
- [ ] An invalid Affine multiplicative key is rejected.
- [ ] The Playfair square for `MONARCHY` contains 25 unique letters.
- [ ] Playfair encryption and decryption work with an even-length prepared message.
- [ ] Repeated letters are separated during Playfair plaintext preparation.
- [ ] The Hill 2 × 2 example encrypts `HI` to `TC` with `[[3, 3], [2, 5]]`.
- [ ] Hill decryption recovers `HI` from `TC` using the same key.
- [ ] A non-invertible Hill matrix is rejected.
- [ ] Both Hill matrix sizes can be selected.
- [ ] The modulo and inverse calculators update when their inputs change.
- [ ] The quiz can be completed and restarted.
- [ ] Copy and use-result controls work in the target browser.
- [ ] The layout remains usable on a narrow/mobile screen.

> These are suggested manual checks. Run them in the browser after making code changes; the checklist is not an automated test suite.

---

## Deploy with GitHub Pages

Because the project is a static HTML application, it can be hosted using GitHub Pages.

1. Make sure the main HTML file is named `index.html`.
2. Push the file to the root of your GitHub repository.
3. Open the repository on GitHub.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the branch containing your project, usually `main`.
7. Select the `/ (root)` folder.
8. Save the settings.
9. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

After deployment, open the published URL and test the cipher controls, clipboard behavior, and responsive layout.

---

## Project Structure

A simple repository layout is sufficient:

```text
cryptolab/
│
├── index.html
├── README.md
└── screenshots/
    ├── home.png
    ├── affine-lab.png
    ├── playfair-lab.png
    └── hill-lab.png
```

The `screenshots/` folder is optional. Add it when you have captured screenshots of the actual application.

---

## Educational Disclaimer

CryptoLab is intended **only for education, demonstrations, and classical cryptography practice**.

Affine, Playfair, and Hill are historical classical ciphers. They are not suitable for protecting passwords, personal information, financial data, or other sensitive information. Their mathematical structure and small key spaces make them vulnerable to known cryptanalysis techniques.

For real-world applications, use established modern cryptographic libraries and protocols rather than implementing a classical cipher.

---

## Contributing

Suggestions, bug reports, and improvements are welcome.

A useful contribution process:

1. Fork the repository.
2. Create a branch for your change.
3. Make a focused update.
4. Test the affected cipher and related controls in a browser.
5. Submit a pull request describing the change and how it was tested.

When reporting a bug, include:

- Which cipher or tool is affected.
- The input message and key values used.
- The expected result.
- The actual result.
- Your browser and operating system, if relevant.

---

## License

No license is specified in this project yet.

If you intend to make the code reusable by others, add a license file such as `LICENSE` and update this section with the selected license. Do not assume that public availability on GitHub automatically grants permission to reuse the code.
