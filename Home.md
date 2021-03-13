Welcome to the PFM_G2_Project wiki!

## Troubleshooting eclipse and github desktop (13 Mar)
1. Save a copy of your code somewhere, either locally **not** in the Github folder, or online in the OOP_Main branch.
2. Locate your github files (`~/.../Github/PFM_G2_Project`). Delete the folder `PFM_G2_Project` from your computer.
3. Go to Github Desktop, clone the repository again, make sure to get the default branch `OOP_Main`.
4. Relaunch Eclipse, set the working directory to `~/.../Github/PFM_G2_Project`.
5. Within Eclipse UI, close the welcome tab, open the **_Package Explorer_** (prolly minimized at this point, click on the symbol on the left most column to expand it). If nothing shows up, click on _**File -> Import**_ and import the folder `~/.../Github/PFM_G2_Project/PFM Project`.

***

## Good to know (13 Mar)
* The main method is located in the `testDrive` class. This should be the only main method.
* When you paste your code to a class, make sure the first line is `package WorkPackage`, instead of your own package. (Also for class names)
* When you wanna run anything, make sure to go to the `testDrive` class (to find the main method).
* About committing changes:
     
     For simplicity, I recommend committing directly to `OOP_Main`, whether through pushing at your github desktop or pasting code into github website.
     
     If you'd like, please create your own branch while editing, and then merge it to `OOP_Main` with a pull request (the proper github way).