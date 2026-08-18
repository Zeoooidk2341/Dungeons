# Dungeons
It's a strictly terminal-based game with no graphics. It's my first C# coding project.


using System.Threading;
 static void TypeText(string text)
 {
 foreach (char c in text)
 {
 Console.Write(c);
 Thread.Sleep(50);
 }
 Console.WriteLine();
 }
 bool Has_Sword = false;
 TypeText("Welcome");
 
 TypeText("Please choose your name");
 
 String name = Console.ReadLine();
 
 TypeText("Goodluck," + name);
 
 TypeText("You enter the dungeon");
 
 TypeText("There are 3 doors");
 
 String Room1 = "";
 
 while (Room1 != "Left" && Room1 != "Right" && Room1 != "Middle")
 {
 TypeText("Which door do you choose?");
 TypeText("Left Right or Middle");
 
 Room1 = Console.ReadLine();
 
 if (Room1 != "Left" && Room1 != "Right" && Room1 != "Middle")
 {
 TypeText("That's not a valid choice. Try again!");
 }
 }
 
 int Gold = 0;
 
 if (Room1 == "Left")
 {
 TypeText("You move left and find treasure, +50 gold");
 
 Gold = Gold + 50;
 
 TypeText("You now have " + Gold + " gold");
 }
 else if (Room1 == "Right")
 {
 TypeText("You encounter goblins and die");
 TypeText("Game Over");
 Environment.Exit(0);
 }
 else if (Room1 == "Middle")
 {
 TypeText("You move slowly towards the door, hearing noises behind it");
 TypeText("You open it and find a harmless rat");
 }
 
 TypeText("You move on through the dungeon and find a man selling a Sword for 50 Gold coins");
 
 String SwordChoice = "";
 
 while (SwordChoice != "Yes" && SwordChoice != "No")
 {
 TypeText("Do you want to purchase the Sword? (Yes/No)");
 
 SwordChoice = Console.ReadLine();
 
 if (SwordChoice != "Yes" && SwordChoice != "No")
 {
 TypeText("Please answer Yes or No.");
 }
 }
 
 if (SwordChoice == "Yes")
 {
 if (Gold >= 50)
 {
 Gold = Gold - 50;
 TypeText("You purchased the Sword!");
 TypeText("You now have " + Gold + " gold.");
 Has_Sword = true;
 }
 else
 {
 TypeText("You don't have enough gold!");
 }
 
 }
 else if (SwordChoice == "No")
 {
 TypeText("You leave the Sword behind.");
 }
 
 
 TypeText("You continue deeper into the dungeon...");
 
 TypeText("You move forward into a giant room with the boss");
 
 if (Has_Sword)
 {
 TypeText("You pull out your sword and strike the boss");
 
 TypeText("You defeat the boss!");
 
 TypeText("YOU WIN!");
 }
 else
 {
 TypeText("You don't have a sword!");
 
 TypeText("The boss charges at you!");
 
 TypeText("Do you dodge left or right");
 
 String dodge = "";
 
 while (dodge != "left" && dodge != "right")
 {
 dodge = Console.ReadLine();
 
 if (dodge != "left" && dodge != "right")
 {
 TypeText("Please choose left or right!");
 }
 }
 
 if (dodge == "left")
 {
 TypeText("You dodge left and grab the sword");
 
 TypeText("You strike the boss");
 
 TypeText("YOU WIN!");
 }
 else if (dodge == "right")
 {
 TypeText("You get hit");
 
 TypeText("Game over");
 }
 }
