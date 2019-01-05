## To set up the numbers you have to follow these steps:

1. Where you apply damage to an actor add a spawn actor node and select DamageText as class.<br/>
![Node](https://github.com/AndrisBorbas/DamageText/blob/master/Resources/node.PNG)<br/>
2. Connect the dealt damage to Damage, if the hit was a crit to IsCrit and the color you want the numbers to be to Color. <br/>Example from the TwinStick shooter project template, this was added into TwinStickProjectile:
![Example](https://github.com/AndrisBorbas/DamageText/blob/master/Resources/example.PNG)
#### This is enough to make it work with the default setup.
***
3. Inside the DamageText actor blueprint customize the format of the text and the target location of the numbers.<br/>
![Variables](https://github.com/AndrisBorbas/DamageText/blob/master/Resources/variables1.PNG)<br/>
4. Inside HW_3DDamageNumbers widget blueprint change TB_DamageText's style and animations to your liking.