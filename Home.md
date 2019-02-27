The Logical Volume Manager for Presentation Manager (LVMPM) is an OS/2
desktop application designed to replace IBM's default Java-based GUI
for LVM.

LVM (Logical Volume Manager) is the disk management system introduced
in OS/2 Warp Server for e-business, and present in all OS/2 Convenience 
Package releases (including all versions of ArcaOS and eComStation). LVM
basically has two aspects:

 * Improved device management for direct attached storage that doesn't
   assign drive letters automatically to partitions based on their MBR
   geometry, but instead allows them to be freely configured using...

 * A new management interface for creating and managing disks, partitions,
   and volumes, which replaces the old FDISK tool.  This itself has
   several components:
    1. A text (console) based interface, LVM.EXE.
    2. A graphical user interface.
    3. An API library, LVM.DLL, which implements the functions used by both
       of the aforementioned interfaces; this is known as the 'LVM Engine'.

LVMPM specifically is designed to replace the graphical user interface 
component.  (The original GUI provided by IBM, LVMGUI, was written in Java 
and had a great many shortcomings and usability problems.)

See the [releases](https://github.com/altsan/os2-lvmpm/releases) page for 
downloads.

---

[[images/lvmpm01.png]]

