## Memory mapping

P1, P2, P3, P4 are the four players in turn order.

Player data starts at offset 7E0420 (base offset for P1).

All addresses are hexadecimal.

7E03B6 = Current moves
7E03B7 = Current moves for path finding

Data | add<br/>from<br/>base | byte<br/>count | P1 | P2 | P3 | P4 | Values
--- |--- |--- |--- |--- |--- |--- |--- | 
Base offset |  |  | 420 | 50A | 5F4 | 6DE |
|  |  |  |  |  |  |
X Coordinates | 2 | 2 | 422 | 50C | 5F6 | 6E0 | 1st byte = Shift in the page (always end with 8), 2nd byte = page (See grid map)
? | 3 | 1 | 423 | 50D | 5F7 | 6E1 | 0
Y Coordinates | 5 | 2 | 425 | 50F | 5F9 | 6E3 | 2nd byte = Shift in the page (always end with 8), 2nd byte = page (See grid map)
Sprite Address | 7 | 3 | 427 | 511 | 5FB | 6E5 |
Sprite Address | A | 3 | 42A | 514 | 5FE | 6E8 |
Sprite Address | D | 3 | 42D | 517 | 601 | 6EB |
Transparent Effect | 10 | 1 | 430 | 51A | 604 | 6EE | 00 = Normal, FF = Transparent
Orientation | 11 | 1 | 431 | 51B | 605 | 6EF | 00/01/02/03 = Right/Left/Down/Up
? | 12 | 1 | 432 | 51C | 606 | 6F0 |
? | 13 | 12 | 433 | 51D | 607 | 6F1 |
? | 1F | 2 | 43F | 529 | 613 | 6FD |
Current Attack | 21 | 2 | 441 | 52B | 615 | 6FF |
Current Defense | 23 | 2 | 443 | 52D | 617 | 701 |
Current Speed | 25 | 2 | 445 | 52F | 619 | 703 |
Max HP | 27 | 2 | 447 | 531 | 61B | 705 |
Current Magic | 29 | 2 | 449 | 533 | 61D | 707 |
Base Attack | 2B | 2 | 44B | 535 | 61F | 709 |
Base Defense | 2D | 2 | 44D | 537 | 621 | 70B |
Base Speed | 2F | 2 | 44F | 539 | 623 | 70D |
Level | 31 | 1 | 451 | 53B | 625 | 70F |
Magic Attack | 32 | 2 | 452 | 53C | 626 | 710 | 00 05 = None<br/>29 05 = Sing
Magic Defense | 34 | 2 | 454 | 53E | 628 | 712 | 00 06 = None<br/>10 06 = Bounce+
EXP | 36 | 3 | 456 | 540 | 62A | 714 |
? | 39 | 1 | 459 | 543 | 62D | 717 |
Magic use | 3A | 1 | 45A | 544 | 62E | 718 | 00 = 0 use | 63 = 99 uses
Gold | 3B | 4 | 45B | 545 | 62F | 719 | 00 00 00 00 = 0G<br/>05F5E0FF = 99 999 999G<br/>last byte > 80 : two's complement negative number FFFFFF9C = -100G
Current HP | 3F | 2 | 45F | 549 | 633 | 71D |
? | 41 |  | 461 | 54B | 635 | 71F |
AT changed | 43 |  | 463 | 54D | 637 | 721 | F0/78/3C/1E/0F/07/03/01 = 7/6/5/4/3/2/1 turns left
DF changed | 44 |  | 464 | 54E | 638 | 722 | F0/78/3C/1E/0F/07/03/01 = 7/6/5/4/3/2/1 turns left
SP changed | 45 |  | 465 | 54F | 639 | 723 | F0/78/3C/1E/0F/07/03/01 = 7/6/5/4/3/2/1 turns left
AT & DF & SP changed | 46 |  | 466 | 550 | 63A | 724 | F0/78/3C/1E/0F/07/03/01 = 7/6/5/4/3/2/1 turns left
AT/DF/SP colors | 47 |  | 467 | 551 | 63B | 725 | 01/02 | 04/08 | 10/20 | 40/80 = AT up/AT down | DF up/DF down | SP up/SP down | All up/All down
Status Sleep | 48 | 1 | 468 | 552 | 63C | 726 | 0C/06/03 = 3/2/1 turns left
Status Poison/Curse/Constrict | 49 | 1 | 469 | 553 | 63D | 727 | 01 = Poisoned 02 = Cursed 08 = Constricted
Status Charmed | 4A |  | 46A | 554 | 63E | 728 | 04 = Charmed for 1 turn
|  |  | 420 | 50A | 5F4 | 6DE |
|  |  | 420 | 50A | 5F4 | 6DE |
Player kills | 4E | 1 | 46E | 558 | 642 | 72C | 0
Player name | 4F | 16 | 46F | 559 | 643 | 72D | 2 bytes/character
Health | 5F | 2 | 47F | 569 | 653 | 73D |
|  |  | 420 | 50A | 5F4 | 6DE |
Items | 95 | 16 | 4B5 | 59F | 689 | 773 | 2 bytes/item (00 00 = None 01 00 = Potion). First byte is item ID
Item 9 | A5 | 2 | 4C5 | 5AF | 699 | 783 | Used when you already carry 8 and get a new one
Field Magic | A7 | 16 | 4C7 | 5B1 | 69B | 785 | 2 bytes/magic First byte is magic ID, Second byte 01 (00 01 = None 01 01 = Thunder)
Field Magic 9 | B7 | 2 | 4D7 | 5C1 | 6AB | 795 | Used when you already carry 8 and get a new one
? | B9 | 1 | 4D9 | 5C3 | 6AD | 797 |
Worth/Score | BA | 4 | 4DA | 5C4 | 6AE | 798 | Works like Gold value but any negative value = -1G
Field Magic Slots | BF | 1 | 4DF | 5C9 | 6B3 | 79D | 02 = 2 slots 08 = 8 slots
EXP till next level | C0 | 2 | 4E0 | 5CA | 6B4 | 79E |
? |  | 2 | 420 | 50A | 5F4 | 6DE |
? |  | 2 | 420 | 50A | 5F4 | 6DE |
Controller | C6 | 2 | 4E6 | 5D0 | 6BA | 7A4 | 47 00/4D 00/53 00/59 00 = Joypad1/2/3/4 (Use multitap to enable Joypad 3 and 4)
AI | C8 | 1 | 4E8 | 5D2 | 6BC | 7A6 | 00/01/02/03 = Human/Easy AI/Normal AI/Hard AI
Weapon | C9 | 2 | 4E9 | 5D3 | 6BD | 7A7 | 00 02 = None 01 02 = Knife 2C 02 = Draco Blade
Shield | CB | 2 | 4EB | 5D5 | 6BF | 7A9 | 00 03 = None 01 03 = Wood Shield 16 03 = Cursed Shield
Armor | CD | 2 | 4ED | 5D7 | 6C1 | 7AB | 00 04 = None 01 04 = Basic Clothes 1B 04 = Chaos Mail
|  |  |  |  |  |  |
|  |  |  |  |  |  |
Wanted Bounty | D0 | 4 | 4F0 | 5DA | 6C4 | 7AE |
Status Scanner | D5 | 1 | 4F5 | 5DF | 6C9 | 7B3 | from 08 to 01 turns left
? |  |  |  |  |  |  |
Status Puppet | DB | 1 | 4FB | 5E5 | 6CF | 7B9 | 00 = No effect (4x/3x/2x = 3/2/1 turn x0/x1/x2/x3 = Controlled by P1/P2/P3/P4)
Status Rock Skin | DC | 1 | 4FC | 5E6 | 6D0 | 7BA | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Status *Spinner | DD | 1 | 4FD | 5E7 | 6D1 | 7BB | F0/78/3C/1E/0F/07/03/01 = 7/6/5/4/3/2/1 turns left
Status Silence | DE | 1 | 4FE | 5E8 | 6D2 | 7BC | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Status Weak | DF | 1 | 4FF | 5E9 | 6D3 | 7BD | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Status Frozen | E0 | 1 | 500 | 5EA | 6D4 | 7BE | 1C/0E/07/03/01 = 5/4/3/2/1 turn left
Status Fear | E1 | 1 | 501 | 5EB | 6D5 | 7BF | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Status Vanish | E2 | 1 | 502 | 5EC | 6D6 | 7C0 | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Status Escaped | E3 | 1 | 503 | 5ED | 6D7 | 7C1 | 02 = 2 days left
Wanted Days | E4 | 1 | 504 | 5EE | 6D8 | 7C2 | FC/7E/3F/1F/0F/07/03 = 7/6/5/4/3/2/1 turns left
Wanted Sign | E5 | 4 | 505 | 5EF | 6D9 | 7C3 | BF 00 BF 00 = No sign (BB 00 BC 00 = Wanted)
? | E7 | 2 | 507 | 5F1 | 6DB | 7C5 | 00 00

## Soft Lock

If an AI uses Puppet on a player in the middle of fight, the game soft locks.
Solution: Change the Status Puppet value in RAM right after resuming the game. 