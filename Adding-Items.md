### First: Create a model

Technically you don't have to use blockbench, but in order for it to function the best it is recommended that you use blockbench for this step.

Simply create a blockbench model of what you want rendered, and proceed to step two.


### Second: Create item class

This step is very similar to the normal process of creating an item. Simply create a class which extends `Item`, and have it implement the interface `PlayerStats`, fill out the fields the interface adds then register the item. It should work from there.


### Third: Add model

Now you should add the blockbench model and texture. This is achieved by following the same steps as outlined on the fabric wiki about creating an item, but replacing the section where they define the model with the json you exported and the texture with your own texture.


**Now you're done!**