
> The screens show as they should, and marquees keep out of the way

Fixed
- The setup menu, the help and the caller's page came out torn on a real BBS:
  the right edge of each frame landed on the next line. The rows were 79
  columns wide plus a hidden screen-pause mark, and the BBS breaks a line that
  counts 80. Every screen now stays within 77 columns, the lists and the entry
  screens too.
- A marquee now waits two seconds at a menu before it starts. Modules that
  look for a free channel once a second, such as DIALHOT (HotKeys), could be
  shut out while a marquee was running.
- No marquee is drawn while another module holds the caller at a menu and asks
  not to be disturbed (the boxes of DIAL2FA, for example).

Your marquees, texts and settings stay as they are.

