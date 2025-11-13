# 🔍 PicoCTF Write-ups

Personal log of PicoCTF challenges I’ve completed. Each entry follows the same structure so I can quickly capture the goal, approach, tooling, and final flag.

---

## 📚 Contents
- [Riddle Registry](#-riddle-registry)
- [Log Hunt](#-log-hunt)
- [Hidden in Plainsight](#-hidden-in-plainsight)
- [Write-up Template](#-write-up-template)

---

## 🧩 Riddle Registry

**Category**: Forensics  
**Goal**: Inspect a PDF’s metadata for hidden data.

**Approach**
- Pulled metadata from the provided PDF.
- Located a base64 string inside the metadata fields.
- Decoded the string to reveal the flag.

**Commands**
```bash
echo "cGljb0NURntwdXp6bDNkX20zdGFkYXRhX2YwdW5kIV9jYTc2YmJiMn0=" | base64 -d
```

**Flag**: `picoCTF{puzzl3d_m3tadata_f0und!_ca76bbb2}`

---

## 🧩 Log Hunt

**Category**: Forensics  
**Goal**: Reconstruct a flag hidden across log entries.

**Approach**
- Searched the provided `server.log` for lines containing `FLAGPART`.
- Collected the fragments and concatenated them to rebuild the full flag.

**Commands**
```bash
grep "FLAGPART" server.log
```

**Flag**: `picoCTF{us3_y0urlinux_sk1lls_cedfa5fb}`

---

## 🧩 Hidden in Plainsight

**Category**: Forensics  
**Goal**: Extract hidden data from an image file.

**Approach**
- Examined the JPEG metadata with `exiftool` and found a base64-encoded hint.
- Decoded the hint to obtain the steghide password.
- Used `steghide` with the password to extract the hidden `flag.txt`.

**Commands**
```bash
exiftool img.jpg
echo "c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9" | base64 -d
echo "cEF6endvcmQ=" | base64 -d
steghide extract -sf img.jpg -p pAzzword
```

**Flag**: `picoCTF{h1dd3n_1n_1m4g3_e7f5b969}`

---

## 🧩 Flag In Flame

**Category**: Forensics
**Goal**: Found a flag from given logs.txt and encoded it to image and found the flag
The hint confirmed my suspicion:“Use Base64 to decode the data and generate the image file.”

**Approach**
- First Encode to base65 and generate image file
- Decoding the hidden message, the string is inside the image

**Commands**
```bash
 cat logs.txt | base64 --decode > decoded.jpg
```
**Commands**
```bash
echo '7069636F4354467B666F72656E736963735F616E616C797369735F69735F616D617A696E675F62653836303237397D' | xxd -r -p
```

**Flag**: `picoCTF{forensics_analysis_is_amazing_be860279}`

> Optional: add sections like **Notes** or **Next Steps** if you want to capture lessons learned or follow-up ideas.


---

## 📝 Write-up Template

Copy this block when starting a new challenge write-up:

```
## 🧩 Challenge Name

**Category**:  
**Goal**: 

**Approach**
- 
- 
- 

**Commands**
```bash
# add relevant commands here
```

**Flag**: 
```

> Optional: add sections like **Notes** or **Next Steps** if you want to capture lessons learned or follow-up ideas.

