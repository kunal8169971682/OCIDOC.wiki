# Step 1:- Create Block volumes in OCI

a. Click on the Burger Menu in left side, select storage than go to the Block volumes

<img width="1370" height="609" alt="step 1" src="https://github.com/user-attachments/assets/6518ee73-b8ea-4160-89f8-95d6c8da6c85" />


<img width="1368" height="573" alt="step 2 go to humburger then storage then block volumne" src="https://github.com/user-attachments/assets/a36d6c2d-e339-4f71-be93-262980de9190" />


<img width="1365" height="599" alt="step 3 this is how it look " src="https://github.com/user-attachments/assets/b25a5b39-e3dc-4095-8899-d8a3f1cda4cb" />


b. Click on create Block Volume

<img width="1365" height="599" alt="step 3 1 we have change the compartment as according n then click on create block" src="https://github.com/user-attachments/assets/c4fd5bf7-8f81-43cb-aef8-1a3c1145fe9c" />


c. Fill all the required fields to create Block volume

 * Enter Block Volume name

*  Select compartment

*  select Availability domain (AD must be same as instance)

*  enter volume size 

<img width="1365" height="597" alt="step 4 once we get inside it we have fill d details " src="https://github.com/user-attachments/assets/57814d1f-f4b4-420f-a3aa-913f811d263e" />

<img width="1365" height="599" alt="step 5 we have select custom and change the volumne sixe " src="https://github.com/user-attachments/assets/b8c34eff-13a6-43eb-8cd9-193f67bbd711" />


d. choose backup policy

<img width="1365" height="600" alt="step 6 we have to select backup ploicy which is gold " src="https://github.com/user-attachments/assets/ab250d75-5262-4d03-9c04-d8dcc67ffc06" />


<img width="1365" height="598" alt="step 6 1 we have select gold as backup ploicy" src="https://github.com/user-attachments/assets/5f61f980-9b90-4584-a465-a977b4641773" />



e. select cross region replication and hit create block volumne.

<img width="1365" height="597" alt="Step 7 1" src="https://github.com/user-attachments/assets/e0cfac41-6947-4a2f-950a-2a50653d5801" />
  
<img width="1365" height="601" alt="Step 8 once u done then step 7 then this how it lokk" src="https://github.com/user-attachments/assets/1c241f90-d0d8-45bd-b2be-885bc5b1dc29" />

<img width="1365" height="597" alt="Step 8 1" src="https://github.com/user-attachments/assets/d48a2162-31c1-44b9-a731-c05c0b92506f" />

    
Now, Block volume is created

<img width="1365" height="602" alt="step 10" src="https://github.com/user-attachments/assets/4d1ac6ea-2892-49c2-a746-78b456d8e8cd" />


***

# Step 2 : Attach Block volumes in OCI

a. Scroll down on the created block volume page. On the right side, you'll see an option for attached instances. Click on that, then click on Attach to Instance


<img width="1365" height="598" alt="step 11" src="https://github.com/user-attachments/assets/249d98ed-2ad3-4b32-a741-f49968060327" />


b. Select Attachment type &  access type

<img width="1365" height="599" alt="step 12" src="https://github.com/user-attachments/assets/407b4a2d-a24d-4620-bb8d-5af0575358c6" />


c. Select the instance within the specific compartment where you want to attach the block volume Than, click on the attach

<img width="1365" height="598" alt="Step 13" src="https://github.com/user-attachments/assets/7a54274e-167c-4fe9-9b3d-f5d6764a8bf5" />


<img width="1365" height="600" alt="Step 13 1" src="https://github.com/user-attachments/assets/445d83b4-cbda-4a13-aa05-d9925b9dc0f0" />


***

# Step 3 : Attach Block Volume via Putty

a.  Run lsblk command to check the existing volumes in the server

                    lsblk

<img width="662" height="421" alt="1" src="https://github.com/user-attachments/assets/56e83081-deec-4bc8-944a-4a9d9fa34b11" />


b. To attach new volume, open that particular attached BV in OCI Go to three dots , Select iSCSI commands & information

<img width="1378" height="599" alt="2" src="https://github.com/user-attachments/assets/854829ba-7c90-44e9-8822-b3d7aaae06b7" />


c. Copy the connect command

<img width="1365" height="602" alt="3" src="https://github.com/user-attachments/assets/58bc95e5-c49c-4677-bfc7-7c73a3d63a6b" />


d. Run these commands in the server

<img width="1365" height="535" alt="4" src="https://github.com/user-attachments/assets/a1badddb-957b-40d4-9f0a-6c09044a6677" />


e. After this again Run "lsblk" command to check whether new volume is created or not

we can check , one new volume is created


<img width="755" height="404" alt="5 1" src="https://github.com/user-attachments/assets/ac396718-31dd-426e-8baa-c8d272efa472" />


f. We can run "df –h" command to check if this volume is showing or not

<img width="797" height="612" alt="6 timpeass" src="https://github.com/user-attachments/assets/499256fc-1812-4cbb-8016-c9bf402ccc62" />

### It is still not showing so now we have to mount this volume to be ready to be used.


***

# Step 4 : Mounting Block Volumes for Immediate Use

            +---------------------------+
            |     Raw Block Device      |
            |   (/dev/sdb, /dev/nvme1)  |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     PV – Physical Volume  |
            |  (LVM metadata + PEs)     |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     VG – Volume Group     |
            |  (Storage pool of PVs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     LV – Logical Volume   |
            | (Flexible virtual disk)   |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |   Filesystem (ext4/xfs)   |
            | (Organizes files/dirs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |        Mount Point        |
            |   (/data, /mnt/backup)    |
            +---------------------------+



a. Create a new partition Format the Disk , Run "fdisk /dev/sdb" command , and type m for help 

<img width="1355" height="715" alt="8 new start " src="https://github.com/user-attachments/assets/383517c2-9583-4f2d-a974-230e24ad7ed0" />

<img width="792" height="526" alt="9" src="https://github.com/user-attachments/assets/07ec099e-2b61-4a48-8818-8d171d570f75" />


b. Type “n” to create a new partition ,  select default and type "w"

<img width="682" height="181" alt="10" src="https://github.com/user-attachments/assets/7caa7b00-3d45-4be6-8cd9-60e128a3afe5" />


<img width="494" height="87" alt="11" src="https://github.com/user-attachments/assets/7bfdb41d-0a8d-41ba-9e41-96525b580ae4" />


<img width="505" height="333" alt="11 1" src="https://github.com/user-attachments/assets/7efc63be-cce1-4b86-811c-3197312a0f1b" />


c. Create a Physical Volume
           
             pvcreate /dev/sdb1

<img width="772" height="264" alt="12" src="https://github.com/user-attachments/assets/e21852ca-840c-4c88-b995-a1cd0e4a45ca" />


d. To display the physical volume created,

        pvdisplay /dev/sdb1

<img width="772" height="264" alt="12" src="https://github.com/user-attachments/assets/5c1a7132-31e7-4c5b-994a-cf198ae84680" />


e. Create a Volume Group

         vgcreate vg_u01 /dev/sdb1

<img width="614" height="74" alt="13" src="https://github.com/user-attachments/assets/39f91680-1edc-4a12-85cd-d172c06d96f3" />


*   Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent

             vgdisplay vg_u01

<img width="840" height="351" alt="14 1" src="https://github.com/user-attachments/assets/c1afb2c3-72b2-4673-b5c8-5f832cacbbbf" />


f. Create a logical volume and map it to our volume group

       lvcreate -l 12799 -n lv_u01 vg_u01

<img width="594" height="57" alt="15" src="https://github.com/user-attachments/assets/78d17f0a-fddf-4dcc-bb76-8227afe37cfa" />


*  The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).

to check the size of created lv run lsblk

               lsblk


<img width="623" height="196" alt="16" src="https://github.com/user-attachments/assets/cd2b5be7-113e-4470-801a-c4170c4c0dfe" />


      ls -l /dev/mapper/vg_u01-lv_u01

<img width="675" height="49" alt="17" src="https://github.com/user-attachments/assets/05e73b3a-ea3c-407d-b421-d0dab9c11eab" />

### Logical volume is created inside our volume group.


g. Logical volume is created inside our volume group.

      mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="960" height="230" alt="18" src="https://github.com/user-attachments/assets/a36a5211-794b-4732-a4b4-197657ad0d97" />


*  Create a Directory and mount the logical volume “mkdir /u01” , and mount ext4 file system , “mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01

                              mkdir /u01


                          mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01

<img width="865" height="687" alt="19" src="https://github.com/user-attachments/assets/b486342d-42f5-4e1f-800b-d94dfbe3f414" />


<img width="648" height="699" alt="20" src="https://github.com/user-attachments/assets/7c83b22b-4402-4bc2-8294-bc22fe29765d" />

### Now we can see the logical volume is mounted.


h. Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.

                        vi /etc/fstab

<img width="732" height="308" alt="21" src="https://github.com/user-attachments/assets/4084a9dd-9f4d-4fbc-a86c-82822092a145" />


* add in last line of fstab file “/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2”

                      /dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2

And 

            :wq!

run mount –a command

                         mount -a

                        df -h


<img width="732" height="308" alt="21" src="https://github.com/user-attachments/assets/1f008bcd-98b8-489a-9198-d3f2b7282eb6" />


<img width="803" height="240" alt="22" src="https://github.com/user-attachments/assets/2c9143c1-8cf1-4e80-864e-7a86177b2a0f" />


* in last, reboot the server and again run df -h and check


<img width="1365" height="600" alt="reboot from isnatcne part 1" src="https://github.com/user-attachments/assets/ae8ffa42-3034-401b-8161-6364adebd06c" />


<img width="1365" height="590" alt="reboot from isnatcne part 2" src="https://github.com/user-attachments/assets/011167ed-936b-49e9-bbc0-c9662ba0232a" />


<img width="803" height="240" alt="22" src="https://github.com/user-attachments/assets/57287abb-626d-4118-a048-24f34cb8d2c1" />







