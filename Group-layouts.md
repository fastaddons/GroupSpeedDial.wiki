## Changing the group layout ##
To edit current group layout, for example to change number of rows / columns / dials size, you need to open **Edit group** window:
1. right click group name
2. select `Edit group`:  
    
    <img width="401" height="312" alt="image" src="https://github.com/user-attachments/assets/a8a15e62-bb93-4c1f-93b3-e1a3f53a2aca" />

This will open `Edit group` window:

<img width="594.75" height="533.65" alt="edit_group" src="https://github.com/user-attachments/assets/915bb475-0d6e-401c-bee0-7c189329dc5d" />


## Two types of layouts
There is total of 8 layouts in Group Speed Dial, but they can be divided into two main categories:
- **fixed layouts** - will keep your dials in their place, even if you add or remove dials (it's like clearing cells in Excel sheet).  

   ![fixed_group_layouts](https://github.com/user-attachments/assets/ef00c8ab-dd2d-4412-b5c8-945d5942ceb9)


- **dynamic layouts** - will automatically create empty dial at the end, and adding or removing a dial will shift all other dials.

   ![dynamic_layouts](https://github.com/user-attachments/assets/b9533fc0-8c92-423c-b1e7-9675f615ef47)


# Dynamic layout #
This layout is most known from other speed-dial like extensions.  

**The main characteristics are:**  
- there is always a single empty dial at the end (for adding new dial)
- removing first dial will shift all other dials (to fill the empty space)
- due to dynamic nature, it works great on all display sizes (including phone/tablet)

![image](https://github.com/user-attachments/assets/8f14ebb1-42e8-47c9-b814-40993024a7a6)


# Dynamic list layout #
Similar to "Dynamic layout" above, but without thumbnails.  
It's ideal for storing a list of links:

![image](https://github.com/user-attachments/assets/f40a1d69-06e1-4552-807c-9d8ccef58946)


# Grid layout ([PRO](https://github.com/fastaddons/GroupSpeedDial/wiki/PRO-version-features)) #
This is the most advanced layout, ideal for creating custom unique interfaces.  
Especially when combined with **Live dials**, it allows creation of powerful live dashboards!  
*(for example: live weather info, server load stats, lunch menu from local restaurants)*

**Main features:**
- individually resize each dial
- place each dial anywhere in the grid
- supports up to 36 x 36 cells
- choose from one of 3 grid positions:
  - **Fill space**: flexible grid that always fills the screen space
  - **Center Dials**: fixed grid, where each grid cell a square, and dials are in the center of the screen
  - **Scroll Dials**: fixed grid, where each grid cell a square, and dials can be scrolled if you add enough rows

Video example:  

https://github.com/user-attachments/assets/1a8b8bba-bdfa-4d6f-ad0a-36a6da0adc01

ℹ️ TIP - right click on empty space in the grid to **Create new dial** or to **Lock dials position**

![image](https://github.com/user-attachments/assets/8bb7b01e-15a4-4c4a-89cc-0999c84837a3)


# Fill space layout #
It's a great choice if you need to store a small amount of links in a fixed positions.  

The main characteristics are:  
- it's a fixed layout - dials stays on their places, empty dials are allowed anywhere
- dials will always stretch/shrink to fit the screen
- if you fill all dials, you'll need to add rows/columns manually in "Edit group" window

![fill_space_16_9](https://github.com/user-attachments/assets/779e7b92-915e-4c87-b0a9-ca6236726a1f)


# Center dials layout #
It's similar to "Fill space layout" (fixed layout), but:
- dials have a fixed width/height ratio (resizing window can make them smaller or bigger)
- dials are always in the center of the screen

![fixed_center](https://github.com/user-attachments/assets/9ffead5e-6044-40ab-abff-c5e2090067c1)


# Scroll dials layout #
It's a great for storing a huge number of dials - but still in their fixed positions.  

**Main characteristics are:**
- you can have "unlimited" number of rows (thanks to scrollbar)
- dials have fixed width/height ratio
- dials are always aligned to the top

![image](https://github.com/user-attachments/assets/45bfb4b9-d8c8-4b11-8276-665ae21fd712)

ℹ️ TIP: make sure increase number of rows once you activate this layout

## See also:
- 🗂️ [Organize Dials into Groups](https://github.com/fastaddons/GroupSpeedDial/wiki/Organize-dials)
- 📂 [Organize Groups into Folders (PRO)](https://github.com/fastaddons/GroupSpeedDial/wiki/Organize-groups)
