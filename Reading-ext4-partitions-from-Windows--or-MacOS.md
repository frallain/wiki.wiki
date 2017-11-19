## READING EXT4 FROM WINDOWS
https://www.howtogeek.com/112888/3-ways-to-access-your-linux-partitions-from-windows/
https://superuser.com/questions/37512/how-to-read-ext4-partitions-on-windows

*RECOMMENDED :  DiskInternals Linux Reader*    http://www.diskinternals.com/linux-reader/    freeware application from DiskInternals

Ext2Fsd    http://www.ext2fsd.com/

Ext2explore/Ext2Read    http://sourceforge.net/projects/ext2read/
open-source
just an .exe
only supports internal HDD devices, for external and removable, get Linux Reader by Diskinternals


extfs    http://www.paragon-drivers.com/extfs-windows/    shareware
Unlimited read and write operations (reduced to 5 MB/s after 10 days)
there have been anecdotal reports of file system corruptions when writing files to ext4 partitions using Paragon
https://www.hecticgeek.com/2014/02/extfs-windows-corrupts-ext4-windows-8/

ext4explore     https://sourceforge.net/projects/ext4explore/?source=directory
doesn't support EFI partitions

Partition Guru Free    http://www.eassos.com/partitionguru-free.php    shareware


## READING EXT4 FROM MACOS
http://osxdaily.com/2014/03/20/mount-ext-linux-file-system-mac/
https://apple.stackexchange.com/questions/210198/mount-ext4-on-el-capitan

*RECOMMENDED: OSXFuse*,  opensource    http://osxdaily.com/2014/03/20/mount-ext-linux-file-system-mac/

Paragon extFS    https://www.paragon-software.com/ufsdhome/extfs-mac/
from https://apple.stackexchange.com/questions/210198/mount-ext4-on-el-capitan
Don't use Paragon ExtFS for OSX with El Capitan.The port is very experimental despite the fact that Paragon claims support for El Capitan.
I've damaged two times a 1.5TB ext4 filesystem beyond irreparable limits, using two independent installations of EL Capitan (10.11.3) on a MacBook Pro and MacBook Air. fsck -y /dev/sda(x) on an linux box after file transfer completed is claiming hundreds of thousands multiply-claimed blocks with several files and directories - filesytem gone!
Having experienced some of the same issues described in Schnorch's answer, I can no longer recommend this program.

ext4fuse    opensource    https://github.com/gerard/ext4fuse
