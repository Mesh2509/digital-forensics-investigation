# Digital Forensic Investigation: Expert Witness Report

Coursework for **WM9C1-15 Digital Forensic Investigation**, MSc Cyber Security Engineering, WMG, University of Warwick (2026).

I examined a forensic disk image of a laptop in a fictional criminal case (*R v Alex Morton*, West Midshires Police) and wrote the findings up as a court-style expert witness report under Part 19 of the Criminal Procedure Rules. The case, people and exhibit are fictional, set by the module.

![Pathway a swim lane](assets/pathway-a-swim-lane.png)

## What I did

- Examined the disk image in **Autopsy 4.22.1** without altering it, following ACPO principles, the FSR Code of Practice and ISO/IEC 27037.
- Categorised and hash-matched every candidate image against the section 160 threshold, then traced each one from first appearance to final state.
- Built **four provenance pathways** as swim-lane diagrams. Each event is graded evidenced, strongly supported or inferred.
- Used NTFS `$MFT` timestamps ($SI and $FN), Chrome History, Zone.Identifier streams, LNK files and Jump Lists, Prefetch, ShellBags, the Recycle Bin and Thunderbird mailboxes.
- Confirmed Autopsy results with separate Python (`sqlite3`, `mailbox`, `hashlib`) queries of the Chrome and mail databases.
- Told file moves from copies using the NTFS rule that a move keeps the creation time and updates the change time.
- Answered the defendant's three interview claims and four defence challenges, and set out limits, including an unexamined encrypted container.

## Contents of the report

1. Introduction, scope and methodology
2. Investigation of findings: four pathways (search and download, received archive left unopened, archive extracted and forwarded, email attachment exchange)
3. Opinion: possession, distribution, creation, defendant's claims, defence challenges, statutory defences and threshold
4. Appendices: methods and limitations, threshold table, pathway evidence tables, chronology, glossary, expert's declaration, AI collaboration statement

## Files

- [`report/Digital_Forensic_Expert_Witness_Report.pdf`](report/Digital_Forensic_Expert_Witness_Report.pdf): the report (30 pages)

## Notes on this public copy

- Student ID is redacted.
- The sample-image appendix (third-party film artwork) and the AI prompt screenshots (module brief material) are removed. The text of the AI collaboration statement is kept.
- Autopsy case files, logs and the disk image are not included.

## Tools

Autopsy, Python 3 (`sqlite3`, `mailbox`, `hashlib`), NTFS forensics, 7-Zip and Prefetch analysis.

## Author

Prathamesh Apsingekar · [LinkedIn](https://www.linkedin.com/in/prathameshapsingekar) · [TryHackMe](https://tryhackme.com/p/Phoenixx25)
