# ColdShelf recovery

This guide is for the person using ColdShelf. CS-10 extends it with the full independent recovery procedure. Keep these sections and their anchors.

## Changed volume

ColdShelf reports a changed volume when the disk hardware still matches but Windows now identifies its data volume differently. Moving the disk to another PC and back, reinstalling Windows or reformatting can cause this. ColdShelf blocks parking, activation and scans for that disk until you decide.

1. **If the disk is offline,** ColdShelf cannot read the new identity and will not bring a blocked disk online itself. Open **Disk Management** (right-click Start, then Disk Management). Find the disk by model and size, right-click its label on the left (it shows **Offline**) and choose **Online**. Do not choose Initialize, Format, Convert or Delete. If Windows asks to initialize the disk, cancel and go to [Supervised recovery](#supervised-recovery).
2. Open ColdShelf, go to **Disks** and select the disk. If **Re-verify volume** is offered, open it and compare the model, capacity, serial suffix and both volume identities. Approve only if you recognize the change.
3. After approval, rescan the disk before opening or retrieving files.
4. If the warning says the NTFS serial changed, archived files may be gone. Run an integrity check on the new volume before archiving more files.

If Re-verify volume is not offered, ColdShelf shows the reason. Follow [Supervised recovery](#supervised-recovery).

## Supervised recovery

Use this when ColdShelf cannot safely identify a disk: the reason is ambiguous, hardware changed, suspected clone or incomplete evidence.

1. **Suspected clone.** Two disks share the same volume serial. Disconnect the copy you do not want ColdShelf to manage, then reopen ColdShelf and check the disk again.
2. **Get to your files without ColdShelf.** Bring the disk online in Disk Management as in [Changed volume](#changed-volume) step 1. If the volume has no drive letter, right-click it and choose **Change Drive Letter and Paths** to add a free letter. Copy anything important to another disk first.
3. **Start over cleanly.** In ColdShelf, remove the disk from management and keep its catalogue history if you want it for reference. Then add the disk again as a new enrollment. Old catalogue entries and hash baselines stay as history and are never merged into the new enrollment.
4. Never initialize, format or convert the disk to restore access. If Disk Management shows the disk as unknown or not initialized, stop and get help. Initializing erases the partition table.
