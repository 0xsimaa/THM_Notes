

**Presentation:** [FAT32_Case_Study_Presentation.pptx](FAT32_Case_Study_Presentation.pptx)  
**Full assignment and references:** [FAT32_Case_Study_Assignment.md](FAT32_Case_Study_Assignment.md)  
**Prepared:** 26 October 2026

## How to use this guide

Each member presents **five consecutive slides**. Read the explanations first so you understand the ideas, then practise the speaking scripts in your own voice. The quoted paragraphs are what you can say aloud. The explanations, stage directions, and question answers are preparation material; you do not need to read them to the class.

Use the **slide number in the bottom-right corner**. The small section number at the top is different: for example, slide 10 has section label “09”.

| Member | Slides | Responsibility | Suggested time |
|---|---|---|---|
| Member 1: __________ | 1–5 | Introduce the investigation and explain FAT32 layout and cluster chains | 4–5 minutes |
| Member 2: __________ | 6–10 | Explain deletion, recovery validation, timestamps, and the research case | 4–5 minutes |
| Member 3: __________ | 11–15 | Evaluate competing explanations, examination methods, and lecture corrections | 5–6 minutes |
| Member 4: __________ | 16–20 | Present findings, discussion, sources, technical recap, and closing | 4–5 minutes |

Allow approximately **17–21 minutes**, including pointing at diagrams and a brief audience response. Equal slide counts do not require identical speaking times.

**All 20 slides are included in this four-member plan.** Slides 19–20 now show actual byte output and the implementation package; present both as Member 4’s final technical and reproducibility section. Do not skip them. Slide 17 is a short discussion checkpoint, not the end of the presentation. Save the final closing for slide 20.

### The shared story everyone must understand

FAT32 helps us locate file bytes and interpret metadata. Recovering a photograph, however, does not automatically establish when it was taken or who took it. Our selected published case is **hypothetical** and examines conflicting dates on a FAT32 camera card. A clock-reset explanation is plausible, but it must be evaluated against alternatives.

Our work now includes an executed synthetic FAT32 experiment as well as the lecture and paper analysis. The code and initial execution were produced with coding-assistant support; review and replay the included script before claiming that you personally ran the experiment. We did **not** acquire the research card or recover files from the missing lecture disk images. The lecture’s simulated manipulations are separate from the paper’s camera-card case.

### Quick vocabulary for the whole group

| Term | Plain-language meaning |
|---|---|
| FAT32 | A file system whose File Allocation Table records cluster links and allocation status |
| Sector | An addressable storage unit; the lecture uses 512 bytes per sector |
| Cluster | One or more sectors allocated together to store file or directory data |
| Offset | A position measured from a stated starting point, usually in bytes here |
| Metadata | Information about data, such as a filename, size, or timestamp |
| Directory entry | A record describing a file or directory; a FAT short-name entry occupies 32 bytes |
| Fragmentation | A file’s clusters are separated rather than all physically consecutive |
| Slack | Space after a file’s logical end within its final allocated cluster |
| Hash | A calculated value used to check whether a particular sequence of bytes has changed |
| Corroboration | Supporting a claim using additional evidence, preferably with an independent origin |
| Timestomping | Deliberately changing timestamps to mislead an examiner |
| EXIF | Metadata stored within image files; it may contain a capture time and camera information |

Read “FAT32” as “fat thirty-two,” “EXIF” as “ex-if,” and `E5` as “hex E-five.” The prefix `0x` means hexadecimal, or base sixteen. You can say “this hexadecimal offset” while pointing instead of reading every long address aloud.

## Member 1 — Slides 1–5: Foundations and file location

**Your role:** Give the class enough background to understand how FAT32 leads an examiner from a disk image to a file’s contents.

**Understand before presenting:** A file system is a set of records describing where data is stored. A useful analogy is a book: a directory entry identifies a chapter and its first page, while the FAT supplies the next-page links when the pages are scattered. The analogy explains navigation; it does not mean the file system records a complete history of events.

### Slide 1 — FAT32 FORENSICS

**Understand it:** The presentation now combines implemented laboratory tests and a literature case. The generated volume is a controlled test, not an acquired suspect device. Code, files, logs and hashes can be inspected.

**Say:**

> Good morning everyone. Our presentation combines FAT32 file-system theory with an implemented laboratory demonstration. A small test volume was created, populated with known files, and examined before and after deletion.
>
> The practical work includes file recovery, hash comparison, a controlled timestamp edit, and comparison of two FAT copies. We will also relate the findings to a published hypothetical camera-card case. The local experiment is separate from that case.
>
> I will explain the foundations, and our other members will present recovery results, metadata tests, and the evidence and code supporting the findings.

**On screen:** Introduce the group and identify the practical experiment as synthetic test media.

### Slide 2 — Recover the bytes. Then test the story.

**Understand it:** There are three separate investigative questions. **Content** concerns what the recovered bytes contain and whether they form a valid file. **Chronology** concerns when events happened. **Attribution** concerns who or what performed an action. Answering one does not automatically answer the others.

**Say:**

> A forensic examination must answer three different questions. First is content: is the recovered file complete, and what does it show? Second is chronology: when was it captured, modified, copied, or accessed? Third is attribution: what connects those actions to a person or device?
>
> These questions need different evidence. For example, recovering a readable photograph does not prove that its stored date is correct. Finding it on a card also does not, by itself, identify who took it.
>
> Our main principle is that successful recovery begins the interpretation process. It does not finish it.

**On screen:** Move across the three columns in order. Emphasize the difference between “a file exists” and “we know its history.”

### Slide 3 — Start with the volume map

**Understand it:** The **MBR**, or Master Boot Record, describes partitions in the lecture’s disk layout. Inside the FAT32 partition, the reserved region contains the boot sector and supporting structures. The boot sector’s **BPB**, or BIOS Parameter Block, supplies layout values. **FSInfo** contains cached allocation information. FAT copies contain cluster links; the data region contains file and directory contents. Other disks can have different partition arrangements.

**Say:**

> Before interpreting files, we must understand the storage layout. In this lecture example, the MBR identifies where the partition begins. Inside that partition, the reserved region contains the boot-sector information needed to calculate the remaining layout.
>
> Next are the two FAT copies, which describe cluster allocation and file chains. Finally, the data region stores file and directory contents.
>
> The addresses shown belong to the lecture’s example. An examiner must read the actual image’s geometry instead of assuming every FAT32 device has these same offsets. An incorrect starting address would make all later calculations misleading.

**On screen:** Trace the diagram from left to right. Do not call FAT2 a backup of every file; it is another allocation table.

### Slide 4 — Four values locate the data area

**Understand it:** This is the actual lab geometry. Unlike the lecture disk, the new volume has no MBR and starts at byte zero. Compute DataStart = (32 + 2 × 1009) × 512 = 1,049,600 = 0x100400. FAT1 is 0x4000; FAT2 is 0x82200. The source screenshot is a capture of a report populated from measured BPB values and fsck output.

**Say:**

> This capture shows values measured from the volume created for our practical experiment. It has 512-byte sectors, one sector per cluster, 32 reserved sectors, and two FATs of 1,009 sectors each.
>
> The data region begins after the reserved area and both FATs, at hexadecimal one-zero-zero-four-zero-zero. Our Python parser calculated this layout, and fsck.fat independently accepted the baseline volume.
>
> Notice that these addresses differ from the lecture example. Our file is a volume image beginning at byte zero, so it has no preceding MBR partition gap. Correct interpretation starts with the geometry of the image actually examined.

**On screen:** Point to sector size, FAT size, data start and the independent check. Do not use the old lecture values for this image.

### Slide 5 — File order comes from the chain

**Understand it:** The FAT entry for a cluster indicates its next cluster or a special status. Here, the file jumps from cluster 21 to 30. File size and allocation size differ: `ceil(1900 ÷ 512) = 4` clusters, so allocated space is 2,048 bytes and final-cluster slack is 148 bytes.

**Say:**

> A file’s physical storage is not always consecutive. In the lecture example, holiday.jpg uses clusters twenty, twenty-one, thirty, and thirty-one. The FAT provides that order.
>
> If a recovery method simply reads four adjacent clusters starting at twenty, it will include twenty-two and twenty-three instead of the correct final two clusters. The reconstructed image may therefore be damaged even if its beginning looks valid.
>
> This file contains 1,900 bytes but occupies 2,048 allocated bytes. The remaining 148 bytes are slack after its logical end. Correct file order and correct file length both matter during recovery.

**On screen:** Trace the arrows, emphasizing the jump from 21 to 30.

**Handoff to Member 2:**

> We have seen how FAT32 locates a file while its links are available. [Member 2’s name] will now explain what deletion changes and why recovered metadata must be interpreted carefully.

### Member 1: questions to prepare for

| Possible question | Answer to understand |
|---|---|
| Why subtract two in the cluster formula? | FAT entries 0 and 1 are reserved; the first data cluster is numbered 2. |
| Are sector size and cluster size the same? | Only in this lecture example. A cluster can contain multiple sectors. |
| Does FAT2 contain another complete copy of each file? | No. It contains allocation information, not a duplicate of the data region. |
| Does fragmentation mean corruption? | No. A separated cluster chain can be completely valid. Recovery must follow its actual order. |

## Member 2 — Slides 6–10: Recovery, timestamps, and the case

**Your role:** Move from the storage structures to the central forensic problem: useful data can survive while its history remains uncertain.

**Understand before presenting:** File deletion, file recovery, and timeline interpretation are different processes. Deletion can make storage reusable without immediately erasing every byte. Recovery produces a candidate file. Validation and corroboration determine how much confidence to place in that candidate and its metadata.

### Slide 6 — Deletion can leave useful metadata

**Understand it:** Real mdel commands deleted REPORT.TXT and PHOTO.JPG from deleted.img. REPORT starts at cluster 3, PHOTO at 5. E5 replaces the first name byte; the size/start fields remain. All required clusters became free. KEEP.TXT was retained as an active control.

**Say:**

> This is an actual result from the local experiment. The mdel tool deleted a text file and a JPEG from a copy of the baseline volume. Ordinary directory listing then showed only the control file.
>
> Raw directory examination still found the deleted entries. Their first bytes had changed to E-five, while their starting clusters and sizes survived. The text file was 648 bytes at cluster three; the JPEG was 22,258 bytes at cluster five.
>
> These surviving fields supplied the starting points for recovery. The original input files were kept outside the volume so the recovered bytes could later be checked against known ground truth.

**On screen:** Point to both measured rows and the first-byte changes.

### Slide 7 — A recovered file still needs validation

**Understand it:** The parser recovered consecutive clusters using the surviving entry fields. The baseline chains independently established that both files had been contiguous. Source and recovered hashes match exactly, and the JPEG decoder passed. This is stronger than merely calculating a hash of an unknown output.

**Say:**

> The recovery produced both files successfully. REPORT.TXT needed two clusters and PHOTO.JPG needed forty-four. Consecutive-cluster recovery was appropriate because their pre-deletion chains were checked and found to be contiguous.
>
> The screenshot shows independently calculated SHA-256 values for each original and recovered file. Both pairs match exactly. The JPEG also decoded successfully as a 640 by 360 image.
>
> This verifies byte-for-byte recovery for these two controlled examples. It does not show that the same simple method can recover a fragmented or overwritten file. The deleted image itself remained unchanged during recovery.

**On screen:** Show both PASS results, then the JPEG decoder and unchanged-image checks.

### Slide 8 — A timestamp is a device claim

**Understand it:** **Resolution** means how finely a time can be represented. **Accuracy** means how close it is to real time. A clock can show fractions of a second while being set to the wrong year. FAT stores local time without a timezone field, and its last-access field contains only a date.

**Say:**

> A timestamp records what a device or program believed the time was. FAT write time has two-second resolution, creation time can have ten-millisecond resolution, and last access has one-day resolution.
>
> Resolution is not the same as accuracy. A clock showing very precise seconds can still be set to the wrong year. FAT also stores local time without recording the timezone in the entry.
>
> This means an access date cannot establish the exact time a file was copied or deleted. An examiner should preserve the raw values and explain any timezone conversion or other interpretation applied to them.

**On screen:** Point to the three resolutions. Use the “wrong year” example to make the distinction memorable.

### Slide 9 — One card. Conflicting dates.

**Understand it:** This is the paper’s hypothetical case, separate from the lecture’s synthetic files. The apparent conflict is between an alleged event date and recorded photo dates. A clock-reset hypothesis attempts to explain that conflict; it is not a finding independently established by this assignment. The full source and case context are in assignment section 3.

**Say:**

> Our selected case comes from the paper Analyzing Storage Media of Digital Camera, published by Tse and colleagues in 2009. The paper explicitly presents a hypothetical case.
>
> It concerns five deleted photographs on a FAT32 SD card. The alleged capture period was the fifth and sixth of January 2009, while relevant photo timestamps indicated January 2008.
>
> The authors proposed a camera-clock reset as an explanation. This makes the case useful for our topic: a conflicting date does not automatically mean that someone deliberately edited it. Our analysis asks what additional evidence would be needed to test the proposed explanation.

**On screen:** Contrast the two date panels. Say “alleged capture,” not “proven capture.”

### Slide 10 — Test three explanations

**Understand it:** A **hypothesis** is an explanation that can be tested against evidence. Here, a reset clock, changed timestamps, and copied files are alternatives developed in the assignment’s analysis. These are not three attacks demonstrated by the research case. Copying can affect timestamps differently depending on the software and operation; do not promise one universal copying pattern.

**Say:**

> Our analysis compares three explanations. First, the camera clock may have reset or been configured incorrectly. We could test whether equivalent hardware reproduces the same behavior.
>
> Second, someone may have deliberately changed timestamps. We would look for editing traces and conflicts with independently established events.
>
> Third, the files may have been copied from another device or period. Host copies, import records, and camera metadata could help evaluate that possibility.
>
> The purpose is not to select the most interesting explanation. It is to identify observations that distinguish the alternatives. More than one mechanism could also have affected the same card.

**On screen:** Link each hypothesis to its test, rather than only reading its label.

**Handoff to Member 3:**

> We now have several possible explanations. [Member 3’s name] will explain how to evaluate the strength and independence of the evidence used to choose between them.

### Member 2: questions to prepare for

| Possible question | Answer to understand |
|---|---|
| Does a free cluster guarantee successful recovery? | No. It may have been overwritten before becoming free again, or its old contents may otherwise be unavailable. |
| Is a hash proof that a recovered file is authentic? | A hash checks consistency with a reference. Without a trusted original reference, it does not prove a correct reconstruction. |
| Why is the access field weak evidence for an exact event time? | It stores a date, and access is not the same event as capture, copying, or deletion. |
| Did our group prove that this camera’s clock reset? | No. We evaluated a published hypothetical case and proposed further tests. |

## Member 3 — Slides 11–15: Evidence evaluation and examination

**Your role:** Explain why apparently supporting clues can be misleading and how an examiner can test them systematically.

**Understand before presenting:** Evidence is stronger when its origin is understood. Two values copied from one mistaken source do not provide two independent confirmations. Likewise, unusual file-system structures identify something to investigate, not automatically malicious intent.

### Slide 11 — Timestamp edit, unchanged image bytes

**Understand it:** On timestamp_changed.img, the code changed three directory-date fields for PHOTO.JPG, changing six bytes. JPEG bytes and its embedded EXIF DateTimeOriginal were preserved. This is an explicit metadata edit, not a hardware clock-reset experiment. Matching FAT and EXIF values could still share a clock; the demonstration here changes FAT only.

**Say:**

> This controlled experiment asks whether a filesystem date can change while the file content stays the same. On a separate image copy, the code changed the photo’s FAT dates from January fifth, 2009, to January first, 2008.
>
> Only six directory bytes changed. The extracted JPEG had exactly the same SHA-256 hash before and after the edit. Its embedded EXIF time also remained unchanged.
>
> The result demonstrates metadata mutability and explains why a readable image does not authenticate its filesystem dates. It does not reproduce a camera resetting its clock or prove that this happened in the published case.

**On screen:** Contrast the two FAT dates, then point to unchanged EXIF and the matching content hash.

### Slide 12 — Location is not a reliable clock

**Understand it:** A new file can reuse space left by an older deleted file. Its low address does not make it old. The first cluster also cannot describe the whole location of a fragmented file. The A/B/C diagram is an illustrative example created for the presentation, not actual case evidence.

**Say:**

> A file’s physical position does not always reveal its age. This illustration begins with files A, B, and C. After A is deleted, its space becomes available. A newer file can then occupy that earlier position.
>
> If we assumed that lower addresses always meant earlier creation, we would place the new file incorrectly in the timeline. Fragmentation creates another difficulty because a file’s starting cluster does not reveal all of its storage locations.
>
> Allocation patterns can provide useful clues, but we need to understand the device’s allocation behavior and reuse history before treating those clues as chronological evidence.

**On screen:** Follow the three rows from top to bottom and highlight the change from A to FREE to NEW.

### Slide 13 — Implementation workflow and visual recovery

**Understand it:** The displayed picture is generated test data. The recovered version is real output from deleted.img. Equality was established by hashes, not just appearance. The implementation used mkfs.fat, mcopy, mdel, a Python parser and the Pillow JPEG decoder.

**Say:**

> The left side shows the known original test image, and the right side shows the JPEG recovered after deletion. The picture was generated for this experiment and is not a photograph from the research case.
>
> The workflow was to format the volume, copy the files, preserve a baseline, delete selected files from a copy, and recover them using the remaining metadata. Finally, the original and recovered hashes were compared and the JPEG was decoded.
>
> The images appear identical, but visual similarity alone would not be enough. Exact hash agreement supplies the stronger byte-level comparison. All commands, images and outputs are included for inspection.

**On screen:** Compare left and right and read the hash/decode validation line.

### Slide 14 — Detecting a changed FAT copy

**Understand it:** PHOTO starts at cluster 5. In the baseline, FAT[5] points to 6. On fat_mismatch.img, only FAT1[5] was changed to 0x0FFFFFFF, an end-of-chain marker. The parser found one mismatch: FAT1 now gives one cluster; FAT2 still gives 44. This is one implemented check from the lecture’s eight examples.

**Say:**

> The next test implements a FAT-copy consistency check. On another test copy, the first FAT1 link of PHOTO.JPG was deliberately changed from the next cluster to an end-of-chain marker. FAT2 was left unchanged.
>
> The comparison detected exactly one differing entry, entry five. Following FAT1 produced a one-cluster chain, while FAT2 retained the original forty-four clusters required for the JPEG.
>
> This demonstrates that checking both copies can expose a broken or changed chain. We introduced this mutation deliberately to test detection. In unknown evidence, the examiner would still need to consider interrupted updates, corruption and mirroring policy before alleging an attack.

**On screen:** Point to the different values, then compare the one-cluster and forty-four-cluster lengths.

### Slide 15 — The lecture itself benefits from cross-checking

**Understand it:** This slide reproduces lecture Figure 20, not local experiment output. The displayed date bytes and their explanatory label disagree. The newly recovered 648-byte REPORT.TXT independently illustrates that two 512-byte clusters suffice for that content length.

**Say:**

> This image is explicitly a source illustration from our lecture. In its byte display, the date is stored as twenty-one, forty-six. The explanatory label instead says twenty-one, four-A. These decode to 2015 and 2017 respectively.
>
> The discrepancy is a reminder to verify bytes rather than trusting a label. Another lecture passage describes three clusters for a 648-byte file, although two clusters are sufficient. Our own 648-byte test file used two clusters and recovered with an exact hash match.
>
> We therefore keep source illustrations and measured implementation results distinct while applying the same verification habits to both.

**On screen:** Point to 21 46 in the byte row and 21 4A in the legend.

**Handoff to Member 4:**

> These checks show how careful interpretation improves the reliability of our conclusions. [Member 4’s name] will now present our findings, a discussion question, and the technical and source documentation behind the presentation.

### Member 3: questions to prepare for

| Possible question | Answer to understand |
|---|---|
| Why is matching EXIF and FAT time not enough? | They may share the same inaccurate camera clock. Different storage locations do not guarantee independent origins. |
| Can a newer file have a lower cluster number? | Yes. It can reuse a hole left by a deleted file. |
| Does a difference between FAT copies prove tampering? | No. The active-copy policy, interrupted updates, and corruption must be considered. |
| Does all-zero content prove secure deletion? | No. It describes the observed bytes, not their cause or the actor’s intent. |

## Member 4 — Slides 16–20: Findings, discussion, and conclusion

**Your role:** Give a clear answer to the presentation’s main question, show the basis for that answer, and close after all five of your slides.

**Understand before presenting:** A strong forensic conclusion matches the strength of its evidence. You should be able to explain both what our work established and what would require additional evidence. Your last two slides show measured directory bytes and the implementation replay package.

### Slide 16 — Analysis findings

**Understand it:** The four findings now include measurements. These verify controlled contiguous-file recovery and two intentional metadata mutations. They do not validate the case’s real chronology or prove hardware behavior.

**Say:**

> Our implementation produced four main results. The baseline FAT32 volume passed the independent filesystem check. Both deleted test files were recovered with hashes matching their known originals. A directory-date edit changed the displayed FAT date without changing JPEG content or EXIF. A deliberately altered FAT1 entry was detected by comparison with FAT2.
>
> These results support the technical principles discussed in the lecture. Their scope is a controlled synthetic volume with contiguous files. We did not acquire the paper’s original evidence or test a physical camera-clock reset.
>
> The source code and saved outputs allow each result to be checked rather than relying only on the presentation.

**On screen:** Follow the four measured results and finish with the scope line.

### Slide 17 — What would change your conclusion?

**Understand it:** This is a short opportunity to test whether the audience understands independence. Ask for one piece of additional evidence and how it would distinguish explanations. “More timestamps” is insufficient unless their origins and reliability are explained.

**Say:**

> Let us apply this reasoning to a question. If a photograph’s FAT and EXIF timestamps agree, is its actual capture time now proven?
>
> We would answer no, because those values may come from the same wrong clock. What additional artifact or experiment would you request to test the timeline?

**Pause for about 10 seconds.** Take one short answer. If nobody answers, continue:

> One useful option is a reliably timed host import record linked to the same file. Another is a controlled test of the camera’s clock-reset behavior. Each tests a different part of the explanation. We still need to establish the reliability and relevance of that evidence.

**Transition:**

> Before we close, I will show where our claims come from and briefly recap how to verify the technical details.

### Slide 18 — References and screenshot locations

**Understand it:** LAB identifies locally executed evidence. R1 identifies lecture illustrations; R2–R3 identify the paper. Report screenshots are generated PDF-page captures of real logs/results, not a forensic application window. No new paper screenshot was downloaded successfully.

**Say:**

> Our references distinguish implementation evidence from background sources. The LAB entries point to the executable experiment, raw command logs, and captured report pages. The lecture supplies the teaching examples, while the paper supplies the hypothetical camera-card case.
>
> The screenshots of our results are report-page captures generated from the actual saved run. They are not screenshots of Autopsy or FTK, and we do not claim to have used those programs for this experiment.
>
> Anyone reviewing the work can inspect the original and recovered files, disk-image snapshots, full hashes, and machine-readable results in the implementation folder.

**On screen:** Show the three LAB rows first, then the separately attributed source rows.

### Slide 19 — Technical reference: decode and locate

**Understand it:** The xxd output is real. PHOTO.JPG has its 32-byte directory entry at 0x100440. Its first byte changes from 0x50 (P) to E5. The starting-cluster low word is at entry+0x1A; size is at entry+0x1C. FAT1[5] is at 0x4000 + 4×5 = 0x4014 in this volume.

**Say:**

> These are actual byte dumps from the baseline and deleted images. The photo’s directory entry is at hexadecimal one-zero-zero-four-four-zero. Before deletion, the first name byte is fifty, representing the letter P. After deletion, that byte becomes E-five.
>
> The starting-cluster and size fields remain, which is why recovery could still locate the data. In this particular volume, the photo starts at cluster five and its FAT1 entry is at hexadecimal four-zero-one-four.
>
> These addresses come from our measured volume geometry. We must not substitute the offsets from the lecture’s different disk layout.

**On screen:** Compare the first byte in the two dumps. Explain that the other surviving fields are the recovery inputs.

### Slide 20 — Implementation package and replay

**Understand it:** Use a fresh output folder: the script refuses to overwrite existing image files. Requirements are Python/Pillow, dosfstools and mtools. The current run was performed with coding-assistant support; replaying it lets presenters personally inspect and explain the work.

**Say:**

> The implementation package contains the code, actual command logs, original test files, recovered files, and four image snapshots. The JSON report and SHA-256 manifest record the measured results.
>
> The command on this slide repeats the experiment into a fresh folder without touching a physical device. Existing test images are preserved rather than silently overwritten. This makes the work inspectable and repeatable.
>
> Our conclusion is that recovery must be demonstrated with validated bytes, and timestamps must be interpreted separately from file content. The laboratory results support those principles while the research case illustrates their investigative importance. Thank you. We are ready for questions.

**On screen:** Point to the replay command and close only after this fifth slide in your part.

### Member 4: questions to prepare for

| Possible question | Answer to understand |
|---|---|
| What is our main conclusion about the case? | A clock-related explanation deserves testing, but the available analysis does not independently prove a precise capture time or deliberate timestamp editing. |
| What did the implementation verify? | Two exact deleted-file recoveries, unchanged JPEG content during a controlled date edit, one detected FAT-copy mismatch, and preservation checks on the generated images. |
| Why multiply a FAT index by four? | Each FAT32 allocation entry occupies four bytes, even though interpretation uses only its low 28 bits. |
| Why does `1E 00 00 00` mean 30? | Little-endian storage puts the least significant byte first; hex `1E` is decimal 30. |
| Are the paper’s screenshots our experimental results? | No. They document published source material. Our captions must preserve that distinction. |

## Final group rehearsal checklist

1. Assign names to Members 1–4 and practise the three handoffs using those names.
2. Confirm everyone uses bottom-right slide numbers and presents exactly five slides.
3. Practise with the actual deck open. Point at the relevant diagram, field, or equation as you explain it.
4. Keep all three sources separate: the lecture’s examples, the paper’s hypothetical case, and the newly executed synthetic experiment.
5. Use “the lecture shows,” “the paper reports,” “the experiment measured,” and “our analysis suggests” accurately.
6. Be ready to explain why resolution differs from accuracy, why matching timestamps may share one source, and why a hash alone does not prove a correct recovery.
7. Keep slide 17’s audience response brief. Continue through slides 18, 19, and 20 before closing.
8. Time a full rehearsal. Shorten spoken detail if necessary, but preserve the main reasoning and each member’s five-slide allocation.

For further study, Member 1 should review assignment sections **2.2–2.3**; Member 2, **2.4–2.5 and 3–4.2**; Member 3, **2.6–2.7, 4.3–4.5, and 5**; Member 4, **6–7 and 9–10**. Source identifiers R1–R8 match the references in the assignment and the slide deck.

## Quick implementation rehearsal

Read [implementation/README.md](implementation/README.md), inspect [run_lab.py](implementation/run_lab.py), and replay into a fresh directory. Open the recovered JPEG and compare the two hash pairs in `logs/05_recovery.txt`. Each member should be able to distinguish what the script actually tested from the paper’s untested clock-reset explanation.
