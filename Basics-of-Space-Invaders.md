Planning:  
        
Variables for code
Key ids for left, right and space bar
player: xPos, yPos, width, height and speed
enemies: empty enemies array[], number of enemies, row counting, xPos, yPos, y modifyer for arrangement, size(width & height), speed and max number
Bullets: empty enemy bullets array[], empty player bullets array[], player & enemy x & y pos, speed, width, height
Game:starting pos, endgame and win boolians, score 


 

Js files  

Player(src,x,y,w,h,xSpeed,ySpeed) 
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
        this.xSpeed = xSpeed;
Draw() 
        canvasContext.fillStyle = this.c;
        canvasContext.fillRect(this.x, this.y, this.w, this.h);

Move() 

        if (rightKeyPressed && this.x < canvas.width - this.w) {
            this.x += this.xSpeed;
        }
        if (leftKeyPressed && this.x > 0) {
            this.x -= this.xSpeed;
        }

Starting Position
        this.x = canvas.width / 2 - this.w / 2;
        this.y = canvas.height - 50;

HasHitItem
 hasHitPlayer(playerShip) {
        return this.hasHitItem(ebullets);

    }
    hasCollided() { //collided code
        var self = this;
        var collided = false;

        ebullets.forEach(function (ebullets, i) {
            if (self.hasHitEnemy(ebullets)) {
                collided = true;
            }
        });
        return collided;

Enemy(x,y,w,h,c,xSpeed,ySpeed) 
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
        this.Speed = Speed;
 

Draw() 
        canvasContext.fillStyle = this.c;
        canvasContext.fillRect(this.x, this.y, this.w, this.h);

Move() 
        this.x += this.Speed;
edgeHit()
        return this.x >= canvas.width - this.w || this.x < 0;
    }

    drop() {
        this.Speed *= -1;
        this.y += 10;
        this.x += this.Speed;

    }

    touchPlayer() {
        if (this.y >= player.y - this.h)
            endgame = false;
    }

 


 

Events 

 document.addEventListener('keydown', keyPressed);
 document.addEventListener('keyup', keyReleased);

Functions  

Mainloop  

if endgame == true then run all functions inside it 

 colorRect(0, 0, canvas.width, canvas.height, 'black'); 

                player.move();
                player.draw();
                player.hasCollided();
                makepBullet();
                makeeBullet();

 

 function winOrLose() {
            if (win == true) {
                canvasContext.fillStyle = 'white';
                canvasContext.font = '25pt Calibri';
                canvasContext.fillText('You win!!!', 150, canvas.height / 2 - 40);
                 canvasContext.fillText('You scored ' + score + ' points, ' + username, 50, canvas.height / 2);
            } else {
                canvasContext.fillStyle = 'white';
                canvasContext.font = '25pt Calibri';
                canvasContext.fillText('You lose',  150, canvas.height / 2- 40);
                canvasContext.fillText('You scored ' + score + ' points, ' + username, 50, canvas.height / 2 );

 

KeyPressed (evt) 

function keyPressed(evt) { 
            if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = true;
            }

            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = true;
            }
            if (evt.keyCode == SPACE_KEY) {
                spaceKeyPressed = true;
            }
        }

        function keyReleased(evt) { 
            if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = false;
            }
            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = false;
            }
            if (evt.keyCode == SPACE_KEY) {
                spaceKeyPressed = false;
            } 

        function makepBullet() { 
            if (spaceKeyPressed == true && bCool == true) {
                var pBulletXpos = player.x + P_WIDTH / 2;

                var p = new playerB(pBulletXpos, pBulletYpos, bulletWidth, bulletHeight, 'red', bulletSpeed);

                bullets.push(p);
                bCool = false;
                setTimeout(cooldown, 350); 
            }
       function cooldown() {
            bCool = true;
        }
Bullets
//vars for bullet x,y,w,h,ySpeed 
    this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
        this.ySpeed = ySpeed;
  bullet object = { x,y,w,h,ySpeed } 
bulletsArray.push(bulletObject) 

colorRect 
 function colorRect(x, y, w, h, c) { //main color rect
            canvasContext.fillStyle = c;
            canvasContext.fillRect(x, y, w, h);
        }

Evaluation:  

Describe 2 relevant implications 

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity. 
Usability = ensuring that the program is usable by most people  

Explaining 2 relevant implications 

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.  
Usability = This is to ensure that users can use the program easily and not become confused or lost.

Addressing 2 relevant implications 

Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also tested the game to ensure all bugs were fixed by the time the game was completed. 
Usability = I made the controls intuitive to those that have played other games by using the arrow keys and space ba for movement and shooting. The controls also do not feel awkward to hold with two hands. 

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.  

The version control was helpful as I did lose some of my code somehow but that part was in an older version so I was able to go back and get it and incorporate it back into the current file.   
