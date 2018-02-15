### Welcome to the TEAM. 😅 

Progamming Project Week 6 GitHub username is jabbaaa
https://github.com/jabbaaa/WinterProgramming/invitations  is invite link
Classes we need: 

**## Book Stuff:**

turtle: movement, pictures 

songnode 

**## Java Stuff:**

jpanel 
gridlayout 
runnable 
thread 

**## Components:**
    Base (x, y, health)
       2nd constructor: Base (x, y, direction, health) // depending on the graphics we work with.

    Wall (x, y, direction, hp) spawn point, may need to modify direction, hp is based on level difficulty.

    Badguys(x, y, type) spawn point, type
            (Set inside based on type: Health, damage, speed)

    Towers(x, y, type) //type can be a string, and we can use a case or if-else to default it if there was bad input.
// towers wont need a direction and the projectiles direction will be determined by the start and end positions.
                     (Set inside: damage,range (both based upon the type input.))
                     (this.type with an update method, will be important for swapping tower types.)

public void projectile(tower, target, type){ //starting location, target object, and type to calculate damage.
             int x= tower.getX();
             int y= tower.getY();
             int Tx= target.getX();
             int Ty= target.getY();
             String type = type;
case type: //not 100% on this syntax, doing this in this text box :)
     "Fire":
this.pic = new Picture ("FireArrow.png");
break;
      ...ect
      default:
this.pic = new Picture ("Arrow.png");
break;
ect...
           -types: 
              Damage + 1.75*dmg //I would do 2x but if you can stack multiple, it would be overpowered.
              Fire Dot(50% initial dmg/10seconds) + 1*dmg
              Ice - Slow + 0.5*dmg 
              Buff - Adds +50% dmg to all towers in an "+" grid

    
    if(badguys.position == too close to the wall)
        Wall.health = wall.health - badguys.damage