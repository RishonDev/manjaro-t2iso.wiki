# Partitioning on the internal drive
Click the `Create` button for each row and match you layout according to your desired layout:

## With Swap
Swap is just a partition where the system uses as extra RAM in case the system runs out of physical available RAM. I strongly do not recommend using more than 8GB, as SSDs are far slower than RAM. So do not think this going to add extra RAM to your device, it only serves as backup so your system so your system doesn't crash

The layout should be like this:
| Disk file                      | Name           | Type         | Mount              | Size                    | Flags |
|--------------------------------|----------------|--------------|--------------------|-------------------------|-------|
| `/dev/nvme0n1p3` or `/dev/hda3`| Boot partition | FAT 32 partition| `/boot`         | 1000 MiB                | boot  |
| `dev/nvme0n1p4` or `/dev/hda4` | Swap           | Swap         | (Automatically set)| 2000 to 8000 MiB        | swap  |
| `dev/nvme0n1p5` or `/dev/hda5` | Root           | Ext4         | `/`                | (Rest of the free space)| root  |



## Without Swap

The layout should be like this:
| Disk file                      | Name           | Type         | Mount              | Size                    | Flags |
|--------------------------------|----------------|--------------|--------------------|-------------------------|-------|
| `/dev/nvme0n1p3` or `/dev/hda3`| Boot partition | FAT 32 partition| `/boot`         | 1000 MiB                | boot  |
| `dev/nvme0n1p5` or `/dev/hda5` | Root           | Ext4         | `/`                | (Rest of the free space)| root  |

<img width="503" height="373" alt="image" src="https://github.com/user-attachments/assets/d6a20a1f-6400-4074-bcfa-ec39c976e2f3" />\
You may get this popup, you can press ok. We already have set the partition table correctly.

# Partitioning on the external drive
Click the plus icon for each row and match you layout according to your desired layout:

## With Swap
Swap is just a partition where the system uses as extra RAM in case the system runs out of physical available RAM. I strongly do not recommend using more than 8GB, as SSDs are far slower than RAM. So do not think this going to add extra RAM to your device, it only serves as backup so your system so your system doesn't crash

The layout should be like this:
| Disk file                      | Name           | Type         | Mount              | Size                    | Flags |
|--------------------------------|----------------|--------------|--------------------|-------------------------|-------|
| `/dev/nvme0n1p1` or `/dev/hda1`| Boot partition | FAT 32 partition| `/boot`         | 1000 MiB                | boot  |
| `dev/nvme0n1p2` or `/dev/hda2` | Swap           | Swap         | (Automatically set)| 2000 to 8000 MiB        | swap  |
| `dev/nvme0n1p3` or `/dev/hda3` | Root           | Ext4         | `/`                | (Rest of the free space)| root  |


## Without Swap

The layout should be like this:
| Disk file                      | Name           | Type          | Mount              | Size                    | Flags |
|--------------------------------|----------------|-------------- |--------------------|-------------------------|-------|
| `/dev/nvme0n1p1` or `/dev/hda1`| Boot partition |FAT 32 partition| `/boot`         | 1000 MiB                | boot  |
| `dev/nvme0n1p2` or `/dev/hda2` | Swap           |Swap          | (Automatically set)| 2000 to 8000 MiB        | swap  |
| `dev/nvme0n1p3` or `/dev/hda3` | Root           |Ext4          | `/`                | (Rest of the free space)| root  |

<img width="503" height="373" alt="image" src="https://github.com/user-attachments/assets/d6a20a1f-6400-4074-bcfa-ec39c976e2f3" />

You may get this popup, you can press ok. We already have set the partition table correctly.


**Continue to "Finalising the installation"**
