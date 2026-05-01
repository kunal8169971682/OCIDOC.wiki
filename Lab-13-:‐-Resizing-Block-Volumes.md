
# Steps to Resize Block Volumes
-----------------------------
Initially, we will resize the block volume in OCI


## Step 1 : Increase size in console

a. Select the Edit option on the Block Volume page.


<img width="1368" height="598" alt="1" src="https://github.com/user-attachments/assets/dbfc5f11-3d07-4bef-b79b-3b81d6916d36" />

<img width="1365" height="601" alt="2" src="https://github.com/user-attachments/assets/0eea5f76-3e93-424b-a59b-e72807f4128b" />


b. Enter the new size you want for the volume  and click on save changes.

<img width="1365" height="603" alt="3" src="https://github.com/user-attachments/assets/602fabe5-005c-421d-9c4c-51f9f91a8557" />


<img width="1375" height="599" alt="3 1" src="https://github.com/user-attachments/assets/0f1585f4-424f-4ec3-91f8-5e00e127de54" />


<img width="1365" height="604" alt="3 2" src="https://github.com/user-attachments/assets/f18d9f86-c677-4d9e-baaf-f0088f78ef0f" />

-------------------------
## Step 2 : Increase Disk Size

a. "Next, we will receive a rescan commands that needs to be run in PuTTY to increase the size of the block volume.

<img width="860" height="421" alt="image" src="https://github.com/user-attachments/assets/54969d82-1004-4044-9e9a-088b4cccdb34" />

b. But before running this command, we will check the size of block volume

         lsblk

<img width="722" height="723" alt="4 puuty" src="https://github.com/user-attachments/assets/8aee681b-41f4-45b9-b84d-881a0e337a83" />


c. and we also check the current size of the specific disk we want to increase

           lsblk -ap /dev/sdb | head -2

<img width="671" height="110" alt="5" src="https://github.com/user-attachments/assets/be214be2-059e-4e18-b023-ab4f6cffb5bb" />


d. Now, Edit the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)

         sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
  

       echo "1" | sudo tee /sys/class/block/sdb/device/rescan

 and then run lsblk command to check disk size is increased or not


         lsblk

         lsblk -ap /dev/sdb | head -2

here we can see disk size is increased

<img width="1020" height="512" alt="6" src="https://github.com/user-attachments/assets/3861707d-716d-456e-8dae-2a239ed247c2" />


But logical volume is still not increased


<img width="793" height="268" alt="7" src="https://github.com/user-attachments/assets/f3fba234-55a5-4bd3-b579-b2a98a148146" />


***


# Step 3 : Verify whether the partition exists

              sudo parted /dev/sdb print

a. In the screen below, we can see that the size of the partition remains the same as before.

<img width="797" height="212" alt="8" src="https://github.com/user-attachments/assets/279f068d-925b-48b3-9497-4885a557b7c6" />


***
 
## Step 4 : Increase the partition to new size

a. Now grow the partition

         sudo growpart /dev/sdb 1

below we can see old and new size of partition

<img width="923" height="112" alt="9" src="https://github.com/user-attachments/assets/bfa3b032-26fb-4a89-9d10-350e9ca1f311" />


b. Again run the partition command and check the size of part

           sudo parted /dev/sdb print

Now size of the partition is increased

<img width="785" height="207" alt="10" src="https://github.com/user-attachments/assets/f478287b-dd07-4ae3-88bd-24b34d75e82a" />


c. Run lsblk command and check size of disk and partition


        lsblk


As we can see, the size has increased

<img width="663" height="218" alt="11" src="https://github.com/user-attachments/assets/0274cefa-b907-4f03-8127-299f351c5c90" />


 d. Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)

                lvdisplay -am /dev/mapper/vg_u01-lv_u01

The logical volume is still the same as before; it has not increased yet

<img width="812" height="409" alt="12" src="https://github.com/user-attachments/assets/2a37186b-5b8b-41d2-9194-890a1f5d3d83" />


e. next, we Resize the Physical Volume

                   pvresize /dev/sdb1

                   pvdisplay /dev/sdb1


Physical volume still display the old volume in allocated PE

<img width="784" height="284" alt="13" src="https://github.com/user-attachments/assets/8baf5a3c-79fc-4778-a8af-5acd008548ab" />


f. we can check volume group allocated PE also

                vgdisplay vg_u01

in below screen, we can see total PE,allocated PE and free PE

<img width="908" height="353" alt="14" src="https://github.com/user-attachments/assets/107774f9-325c-44bf-96ab-7bd86aa11dd6" />


g. As we can see below, Logical volume is still not increased

                df -h

<img width="688" height="251" alt="15" src="https://github.com/user-attachments/assets/1892e98d-097e-4174-b5ca-d41b1965b802" />


<img width="696" height="208" alt="16" src="https://github.com/user-attachments/assets/ecffe5ac-2cfd-4fd6-aaaf-a6ddbe714ecc" />


h. Now, we Extend the Logical volume

                         lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

<img width="1023" height="105" alt="17" src="https://github.com/user-attachments/assets/0a7f8f28-a72a-4d19-9261-06a212795c79" />


i. Logical volume is increased now


<img width="822" height="213" alt="18" src="https://github.com/user-attachments/assets/0cd1e512-21ef-4bc4-a1a9-31943e44531f" />


j. But df –h still shows the old value


<img width="893" height="233" alt="19" src="https://github.com/user-attachments/assets/76e053ab-c526-47e6-a3f7-53551027529c" />


k. The last step is to resize the file system to extended 10 gb with right file format


                 resize2fs /dev/mapper/vg_u01-lv_u01

<img width="1001" height="118" alt="20" src="https://github.com/user-attachments/assets/88c660c5-8e6b-4620-99f6-69d9fd85efe1" />


* Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size

<img width="908" height="252" alt="21" src="https://github.com/user-attachments/assets/f4ce5756-aacd-4500-8f3c-6c53ce067c5c" />
