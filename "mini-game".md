shape = 25
heart = 1
lifexd = 0;
lifeyd = 0;
lifex = 600;
lifey = 300;
const CanvasX = 1200;
const CanvasY = 700;
const hitBoxSize = 10 //min value (speed/2) -1
let attackerX = 0;
let attackery = 0;

function setup() {
    createCanvas(CanvasX, CanvasY);
    background(5);

    attackerX = random(CanvasX);
    attackerY = random(CanvasY);

    frameRate(5);

	  lifepoint = heart;
}

function getAbsDifference(a, b) {
    return Math.abs(a - b);
}

function isXInHitBox() {

    if (getAbsDifference(lifex , attackerX) < hitBoxSize) {
        return true;

    }

    return false;
}


function isYInHitBox() {
    if (getAbsDifference(lifey , attackerY) < hitBoxSize) {
        return true;
    }

    return false;
}

function moveAttackerCloserToCenter() {

    const distancePerFrame = 15;
    let xIsHit = isXInHitBox();
    let yIsHit = isYInHitBox();


    if ( xIsHit && yIsHit) {
        lifeGetsHit();
    } else {

        //Calc X
        if (!xIsHit) {

            if ((lifex - attackerX) > 0) {
                attackerX = attackerX + distancePerFrame;

            } else {
                attackerX = attackerX - distancePerFrame;
            }
        }

        //Calc Y
        if (!yIsHit) {
            if (lifey > attackerY) {
                attackerY = attackerY + distancePerFrame;
            } else {
                attackerY = attackerY - distancePerFrame;
            }
        }

    }
}

    function lifeGetsHit() {
        console.log(lifepoint - 1);
        attackerX = random(CanvasX);
        attackerY = random(CanvasY);
			lifepoint = lifepoint - 1
			if (lifepoint == 0)
				dead()
    }

    function draw() {
        background(10, 0, 0);
        lifex += lifeyd;
        lifey += lifexd;
        control();
        border();
        life();
        attacker();
    }

    //controls
    function control() {
        if (keyIsPressed)
            //up
            if (keyCode === UP_ARROW) {
                lifexd = -25
                lifeyd = 0
            }
        //down
        if (keyCode === DOWN_ARROW) {
            lifexd = 25;
            lifeyd = 0;
        }
        //left
       if (keyCode === LEFT_ARROW) {
            lifeyd = -25;
            lifexd = 0;
        }
        //down
        if (keyCode === RIGHT_ARROW) {
            lifeyd = 25;
            lifexd = 0;
        }
			        //stop
        if (key === " ") {
            lifeyd = 0;
            lifexd = 0;
        }
    }

    function border() {
        //right border
        if (lifex > 1180) {
            lifex = 1140;
        }
        //left border
        if (lifex < 0) {
            lifex = 40;
        }
        //top border
        if (lifey < 0) {
            lifey = 40;
        }
        //bottom border
        if (lifey > 680) {
            lifey = 640;
        }
    }
    //square
    function life() {
        square(lifex, lifey, shape);
    }

function dead(){
background(1000,0,0)
	let myName = "💀💀💀💀💀💀";
	let n = 10000;
	let columns = 10;
		textSize(26)
	for(let i = 0; i < n; i++){
	text(myName, 50 + (i % columns) * 200, 60 + Math.floor(i / columns) * 30);
	}
	frameRate(0);
}
    //circles
    function attacker() {

        circle(attackerX, attackerY, 25)
        moveAttackerCloserToCenter();

    }