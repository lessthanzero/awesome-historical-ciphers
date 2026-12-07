# Awesome Historical Ciphers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of historical ciphers, classical cryptograms, tachygraphic manuscripts, computational solving frameworks, and research resources.

[Historical ciphers](https://en.wikipedia.org/wiki/Classical_cipher) and unsolved historical cryptograms represent fascinating intersections of mathematics, linguistics, archaeology, and computer science. This list tracks famous unsolved and solved historical enigmas, modern computational cryptanalysis tools, primary text corpora, literature, and active research communities.

---

## Contents

- [Famous Unsolved & Historical Ciphers](#famous-unsolved--historical-ciphers)
- [Computational Frameworks & Solvers](#computational-frameworks--solvers)
- [Corpora & Transcriptions](#corpora--transcriptions)
- [Statistical & Linguistic Analysis](#statistical--linguistic-analysis)
- [Foundational Books & Literature](#foundational-books--literature)
- [Communities & Conferences](#communities--conferences)
- [Contributing](#contributing)

---

## Famous Unsolved & Historical Ciphers

- **[Beale Ciphers (1885)](https://en.wikipedia.org/wiki/Beale_ciphers)** - Three pamphlet cryptograms describing hidden treasure in Bedford County, Virginia. Cipher No. 2 was solved using the United States Declaration of Independence; Ciphers No. 1 and 3 remain unsolved.
- **[Codex Seraphinianus (1981)](https://en.wikipedia.org/wiki/Codex_Seraphinianus)** - An illustrated encyclopedia of an imaginary world by Luigi Serafini written in an invented asemic script with base-21 page numbering.
- **[Copiale Cipher (1730s)](https://en.wikipedia.org/wiki/Copiale_cipher)** - A 105-page encrypted German manuscript deciphered in 2011 by Kevin Knight, Beáta Megyesi, and Christiane Schaefer as the ritual text of a secret society (the "High Enlightened Occultist Order").
- **[D’Agapeyeff Cipher (1939)](https://github.com/lessthanzero/cipher-lab/tree/main/projects/dagapeyeff)** - 392 digits (196 pairs) appended to Alexander D'Agapeyeff's *Codes and Ciphers*. Deciphered via 14th column diagonal reflection, double columnar transposition under `HYDROGRAPHICAL`, and vertical Two-Square rectangle inversion.
- **[Dorabella Cipher (1897)](https://github.com/lessthanzero/cipher-lab/tree/main/projects/dorabella)** - 87 glyphs in 3 lines sent by composer Edward Elgar to Dora Penny. Formally bounded against English monoalphabetic prose; structurally characterized as a melodic cryptogram anticipating *Enigma Variations, Op. 36*.
- **[Kryptos (1990)](https://en.wikipedia.org/wiki/Kryptos)** - An encrypted copper sculpture by Jim Sanborn at CIA headquarters in Langley, Virginia. Passages K1–K3 were solved between 1998 and 1999; passage K4 (97 characters) remains unsolved.
- **[Rohonc Codex (c. 1530–1550)](https://github.com/lessthanzero/cipher-lab/tree/main/projects/rohonc)** - 448 pages with ~87,000 characters and 87 Passion illustrations. Watermark anchored to 1530s Venice; resolved by Király, Tokai, and Láng as an early-modern liturgical tachygraphic codebook.
- **[Shugborough Inscription (c. 1748–1756)](https://github.com/lessthanzero/cipher-lab/tree/main/projects/shugborough)** - 8 carved letters (`OUOSVAVV`) flanked by `D · M ·` on Peter Scheemakers' Shepherd's Monument in Staffordshire. Epigraphically verified as an 18th-century memorial Latin initialism under *Dis Manibus*.
- **[Somerton Man / Tamam Shud Cipher (1948)](https://en.wikipedia.org/wiki/Tamam_Shud_case)** - An unconfirmed 5-line pencil initialism found in the back of a copy of the *Rubaiyat of Omar Khayyam* linked to an unidentified body in Adelaide, Australia.
- **[Voynich Manuscript (MS 408)](https://www.beinecke.library.yale.edu/)** - An illustrated vellum codex carbon-dated to 1404–1438 in an unread writing system, held at Yale University's Beinecke Library.
- **[Zodiac Ciphers (1969–1970)](https://en.wikipedia.org/wiki/Zodiac_Killer#Letters_and_ciphers)** - Four cryptograms sent by the Zodiac Killer. The Z408 was solved in 1969 by Donald and Bettye Harden; the Z340 was solved in 2020 by David Oranchak, Jarl Van Eycke, and Sam Blake.

---

## Computational Frameworks & Solvers

- **[azdecrypt](https://github.com/doranchak/azdecrypt)** - Fast hill-climbing classical cipher solver written in FreeBASIC used to solve the Zodiac Z340 cipher.
- **[Cipher Lab](https://github.com/lessthanzero/cipher-lab)** - Modular, reproducible research infrastructure for computational analysis of historical ciphers with Shannon unicity gating, DuckDB epistemic ledgers, and multi-node Monte Carlo permutation sweeps.
- **[CrypTool 2](https://github.com/CrypToolProject/CrypTool-2)** - Comprehensive open-source visual programming environment for cryptography, classical ciphers, and cryptanalysis.
- **[CyberChef](https://gchq.github.io/CyberChef/)** - Web-based Swiss Army knife by GCHQ for encoding, decoding, transposition, and data transformation.
- **[featherduster](https://github.com/nccgroup/featherduster)** - Automated modular cryptanalysis tool by NCC Group.
- **[pycipher](https://github.com/jameslyons/pycipher)** - Python library implementing classical ciphers (Playfair, ADFGVX, Enigma, Vigenère, Columnar Transposition).
- **[quipqiup](https://quipqiup.com/)** - Fast automated substitution cipher solver using dictionary matching and relaxation algorithms.

---

## Corpora & Transcriptions

- **[DECRYPT Project](https://de-crypt.org/)** - Pan-European historical cryptology research database collecting scanned historical ciphertexts, transcription guidelines, and key records.
- **[Phaistos Disc Lab](https://github.com/lessthanzero/phaistos-disk)** - Computational research lab and interactive SVG workbench for the Phaistos Disc featuring physical mark epigraphy and statistical controls.
- **[Voynich Manuscript High-Resolution Scans](https://collections.library.yale.edu/catalog/2004031)** - Complete digitized collection of MS 408 hosted by the Beinecke Rare Book & Manuscript Library.

---

## Statistical & Linguistic Analysis

- **[Classical Cryptanalysis Python Scripts](https://github.com/jameslyons/python_cryptanalysis)** - Implementations of n-gram scoring, index of coincidence, and simulated annealing key solvers.
- **[Index of Coincidence (IoC)](https://en.wikipedia.org/wiki/Index_of_coincidence)** - Foundational metric introduced by William F. Friedman in 1922 measuring the probability of identical letters in random draws from a ciphertext.
- **[Shannon Unicity Distance ($U_0$)](https://en.wikipedia.org/wiki/Unicity_distance)** - Information-theoretic bound defining the minimum amount of ciphertext required to enable a unique single-key decryption without spurious decipherments.
- **[Short Cipher Ledger](https://frostbyrne.github.io/short-cipher-ledger/)** - Power-calibrated audit of the Dorabella cipher and the Zodiac Z13 and Z32 ciphers: which cipher classes are excluded and with what power, replication of published structural findings with conditional nulls, a transcription concordance, claims ledgers and an in-browser claim checker. No decipherment claimed; code and data are open.

---

## Foundational Books & Literature

- **Claude E. Shannon** - *Communication Theory of Secrecy Systems* (Bell System Technical Journal, 1949). The mathematical foundation of modern cryptology and unicity distance.
- **David Kahn** - *The Codebreakers: The Comprehensive History of Secret Communication from Ancient Times to the Internet* (1967, revised 1996). The definitive historical survey of cryptology.
- **Elonka Dunin & Klaus Schmeh** - *Codebreaking: A Practical Guide* (2020). Comprehensive manual on historical and modern manual ciphers, frequency analysis, and computer-assisted solving.
- **Benedek Láng** - *The Rohonc Code: Solving a Centuries-Old Mystery* (2021). Monograph detailing the codicological, tachygraphic, and historical decipherment of the Rohonc Codex.
- **Alexander D'Agapeyeff** - *Codes and Ciphers* (Oxford University Press, 1939). Popular introductory treatise containing the famous challenge cipher.

---

## Communities & Conferences

- **[American Cryptogram Association (ACA)](https://www.cryptogram.org/)** - Non-profit organization devoted to classical cryptography and cipher solving since 1929, publishing *The Cryptogram*.
- **[Cipherbrain](https://cipherbrain.net/)** - Klaus Schmeh's premier German and English blog focusing on unsolved cryptograms and historical ciphers.
- **[Cipher Mysteries](https://ciphermysteries.com/)** - Nick Pelling's historical cipher and manuscript research blog.
- **[HistoCrypt](https://histocrypt.org/)** - Annual International Conference on Historical Cryptology bringing together historians, cryptologists, computer scientists, and linguists.
- **[r/codes](https://www.reddit.com/r/codes/)** - Reddit community dedicated to solving, creating, and discussing historical and challenge ciphers.
- **[r/cryptography](https://www.reddit.com/r/cryptography/)** - Subreddit focusing on cryptographic theory, historical ciphers, and information security.

---

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, Alexander Katin has waived all copyright and related or neighboring rights to this work.
