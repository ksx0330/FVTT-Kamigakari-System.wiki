# Calculate & Apply Damage
Damage calculation works in a different way than character and energy.

* [Calculate Damage for Character](#Character)
* [Calculate Damage for Enemy](#Enemy)
* [Apply Damage](#Apply-Damage)

## Character
The character's damage calculation is determined through the stats.

> ([Basic Rank] + [Add Rank]) X [Roll High] + PD or MD

At this point, [Basic Rank] is the default 1 and if any of the talents change the Basic Rank, it will be replaced.

[Roll High] is automatically reflected whenever a die is rolled.

PD or MD automatically enters if the roll of an enabled talent is Martial Attack and the PD is Magic Attack.

***

For example:

![image](https://user-images.githubusercontent.com/15700174/132124980-4b7ace40-2a89-445e-add5-498e33d3b162.png)

> Create a talent and replace roll with Martial Attack or Magic Attack.
<br>If you add the Add Rank property, it is added during the damage calculation.
<br>If the Basic Rank is to be replaced, or if the Add Rank is to last only in this damage calculation, you must put "After Damage" in Disable Timing so that there is no conflict when using other talents.

![image](https://user-images.githubusercontent.com/15700174/132128035-814cd906-7fed-4053-8d59-98c9f8063827.png)

> Put it up in the chat room as shown in the picture. Then press the "Use Talent" button.

![image](https://user-images.githubusercontent.com/15700174/132128069-0b752b82-9e83-4e2b-9f6e-a9c89e5f4668.png)

> Use the Spirit to match the cost and press the "Use" button.

![image](https://user-images.githubusercontent.com/15700174/132128108-b3d0a9ba-fa3f-4ebe-aacc-ec556d53d394.png)

> If the target of the talent is checked, target it.

![image](https://user-images.githubusercontent.com/15700174/132128142-e475531f-7f76-4590-9a49-b43b753b92b3.png)

> Accuracy / Invocation rolls automatically.

![image](https://user-images.githubusercontent.com/15700174/132128172-c95643b6-a981-4a82-a424-c221467de37b.png)

> You can see that the talent you used at this time has become active.

![image](https://user-images.githubusercontent.com/15700174/132128206-1dd4dc34-5b58-48e6-bcdc-fee3ca92da87.png)

> You can finish the damage calculation by clicking Damage on the character sheet or "Calculate Damage" in the chat window.

![image](https://user-images.githubusercontent.com/15700174/132128255-c556e0a5-569c-4ae4-81d0-b2e44491d2a6.png)

> If there is anything else to add, you can add it.

![image](https://user-images.githubusercontent.com/15700174/132128295-5b73822a-5ef6-4585-9ebe-952a4cc5e8c9.png)

> After the damage calculation, the final damage will appear in the chat window.

![image](https://user-images.githubusercontent.com/15700174/132128426-91c59c77-02c9-4ab7-acf3-fa630b8dcd66.png)

> After the damage calculating, the active state is over and the damage has returned to its original state.

## Enemy
Enemy's damage calculation follows each AttackOption.

![image](https://user-images.githubusercontent.com/15700174/132128565-16625ec8-c894-4bbc-bbc6-745c2c2c1840.png)

> Change the type of AttackOption to Martial Attack or Magic Attack, and enter the formula for each attack.

![image](https://user-images.githubusercontent.com/15700174/132128605-b2e0cd37-bcae-4129-914f-3dea9fb5e323.png)

> Put it up in the chat room as shown in the picture. Then press the "Calculate Damage" button.

![image](https://user-images.githubusercontent.com/15700174/132128650-a4424373-e37d-4f85-a6c3-dc337603f4af.png)

> If there is anything else to add, you can add it.

![image](https://user-images.githubusercontent.com/15700174/132128671-0f5ad75b-daa9-4f70-86b9-cdcc003d6d08.png)

> After the damage calculation, the final damage will appear in the chat window.

## Apply Damage
Damage Apply applies to targeted characters and enemies.

![image](https://user-images.githubusercontent.com/15700174/132128911-83fe6851-055f-4b8f-a148-1f07651995f4.png)

![image](https://user-images.githubusercontent.com/15700174/132128926-4a168344-5b86-4898-943c-0a78da47e481.png)

> If you press the Apply Damage button, you will get a dialog like the image. Add additional information and press the "Confirm" button.

***

The Damage Apply process is a little different from the character's energy.

![image](https://user-images.githubusercontent.com/15700174/132129095-4538de8f-ae68-438c-9f85-76eda0c81784.png)

> If a damage is applied to Characters, a dialog will be displayed to each character to reduce the damage. <br>
This dialog pops up to the user who is using the actor as a character if it is active, otherwise it pops up to the person who pressed the button.


![image](https://user-images.githubusercontent.com/15700174/132128824-98d15b53-d451-442b-9c47-447e9577eeee.png)

> If the damage goes into Enemy, the damage is changed due to the damage reduction that Enemy has.

![image](https://user-images.githubusercontent.com/15700174/132129223-d7326889-92dc-4760-a61f-ba5f8082a35b.png)

> Afterwards, the final damage will be calculated automatically by considering the guard and the ward according to the damage reduction process.