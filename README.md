# Digital-Forensics-hard-disk-investigation-project
create delete find and recover files 


Tools used: mtools, scalpel, sluethkit, testdisk



What I did:

Created a 64MB FAT32 volume (CASEDISK01), populated it with realistic case-style files (meeting notes, budget summary, two financial records, a "photo" file).
Hashed it (SHA-256/MD5) to establish a pre-deletion baseline.
Deleted three files (invoice_1042.txt, wire_transfer_log.txt, site_photo_01.txt) to simulate anti-forensic activity.
Write-protected the source and produced a forensic bit-stream image with dd, then verified acquisition integrity with matching SHA-256/MD5 hashes.
Ran an initial evaluation with fsstat/mmls (Sleuth Kit) to confirm file system type and volume layout.
Used fls to enumerate deleted directory entries, then istat/icat to recover the three deleted files completely.
Independently corroborated the recovery by extracting unallocated space with blkls and grepping for content unique to each deleted file — confirming the data outside of directory-entry metadata.
Hash-verified recovered files were byte-for-byte identical to the pre-deletion originals.


various commands used:
To install tools
sudo apt update
sudo apt install -y sleuthkit testdisk scalpel dosfstools mtools file




Step 2 — Format it FAT32

bash
mkfs.vfat -F 32 -n "MYDISK01" disk.dd

Step 3 — Add some files

On native Linux you actually can loopback-mount this cleanly if you want the "real" experience:

bash
mkdir mnt
sudo mount -o loop disk.dd mnt
echo "Just a test note" | sudo tee mnt/note.txt
echo "Something secret" | sudo tee mnt/secret.txt
ls mnt/
sudo umount mnt

(Or use mtools — mcopy -i disk.dd note.txt ::note.txt — same result, no mount/unmount needed, no sudo needed. Either works; mounting is just more "hands-on realistic.")

Step 4 — Hash it (baseline)

bash
sha256sum disk.dd

Save this value somewhere — it's your "before" fingerprint.

Step 5 — Delete a file

bash
sudo mount -o loop disk.dd mnt
sudo rm mnt/secret.txt
sudo umount mnt

The file's gone from the listing, but the data hasn't been erased.

Step 6 — "Acquire" a forensic copy

bash
sudo chmod 444 disk.dd
dd if=disk.dd of=evidence.dd bs=1M
sha256sum disk.dd evidence.dd

Confirm both hashes are identical — that's your proof the copy is exact.

Step 7 — Initial evaluation

bash
fsstat evidence.dd
mmls evidence.dd

fsstat tells you filesystem type/layout; mmls checks for a partition table (there won't be one here — it's a raw volume).

Step 8 — Find the deleted file

bash
fls -r -p evidence.dd

Look for the line with a * next to it — that's the deleted entry, with a metadata address (a number) next to it.

Step 9 — Recover it

bash
icat evidence.dd <the number from step 8> > recovered_secret.txt
cat recovered_secret.txt

Step 10 — Verify the recovery

bash
sha256sum recovered_secret.txt

Compare against your Step 4 baseline mentally, or better — hash the original secret.txt content before you ever put it on the disk, so you have something concrete to diff against.

Step 11 — Independent corroboration

bash
blkls evidence.dd > unallocated.dd
grep -a "Something secret" unallocated.dd



