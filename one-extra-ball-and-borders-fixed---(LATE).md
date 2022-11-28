// words that are guessed
let phrases = ["abstract", "hardware", "flying", "lunch", "phone", "coffee", "money", "game"];
//hints to help you
let hints = ["Starts with an 'A'", "Tech related", "What birds do", "When you eat at a time", "Something teenagers use a lot", "A liquid that keeps you awake", "Buying", "Playing something"];
let curPhrase;
let guess, wrongGuesses;
var button

var speed;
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
let attacker1X = 5;
let attacker1Y = 5;

const easyDifficultyRate = 5;
const mediumDifficultyRate = 20;
const hardDifficultyRate = 30;

//Image loading
let img;
function preload() {
  img = loadImage('ba433b45-1ae3-4757-a7bb-239cf56d3fd5-getty-1218538177.jpg');
	img.resize(windowWidth, windowHeight);
}



//screens area and details
function setup() {
	speed = 50
	// canvas as big as screen
	createCanvas(windowWidth, windowHeight);
	
	// Set the RGB background colour
	background(250,250,230);
	
	// making frame rate
	frameRate(1);
	
	// initiate game
	selectRandomPhrase();
	
    createCanvas(CanvasX, CanvasY);
    background(250);

    attackerX = random(CanvasX);
    attackerY = random(CanvasY);

    frameRate(0);

	  lifepoint = heart;
	
	//Pause and play menu
	 button = createButton("Play & Pause");
	button.mousePressed(togglePlaying);
	background(250);
	
	
		//EASY MODE
	 button = createButton("Easy");
	button.mousePressed(setEasyMode);
	background(250);
	button.position(0, 0)
			//MEDIUM MODE
	 button = createButton("Medium");
	button.mousePressed(setMediumMode);
	background(250);
	button.position(45, 0)
		//HARD MODE
		 button = createButton("Hard");
	button.mousePressed(setHardMode);
	background(250);
	button.position(105, 0)
}

let curDifficultyRate = easyDifficultyRate;
function setEasyMode() {
	setDifficultyRate(easyDifficultyRate);
}

function setMediumMode() {
	setDifficultyRate(mediumDifficultyRate);
}

function setHardMode() {
	setDifficultyRate(hardDifficultyRate);
}

//Engine of system
function selectRandomPhrase() {
	let index = Math.floor(random(0, phrases.length));
	print("index is ", index);
	curPhrase = phrases[index];
	guess = [];
	wrongGuesses = [];
	for(let i = 0; i < curPhrase.length; i++) {
		guess.push(curPhrase[i] == " " ? " " : "_"); 
		print(i, guess[i]);
	}
}

function draw() {
	clear();
	fill(0,0,0); // black
	//THIS IS THE IMAGE WINDOW WIDTH
			  background(img);
	textSize(50);
	//text(curPhrase, 100, 60);
	text(guess.join(" "), 750, 400);	
	fill(255,0,0); // red
	text(wrongGuesses.join(" "), 450, 300);
			
        lifex += lifeyd;
        lifey += lifexd;
        control();
        border();
        life();
        attacker();
	attacker1();
	
	// game win screen
	if(join(guess,"")==curPhrase){
		frameRate(0)
		//word
		textSize(32);
text('You Win!', 200, 60);
fill(0, 102, 153);
text('You Win!', 200, 120);
fill(0, 102, 153, 51);
text('You Win!', 200, 180);
	}
    
}

function keyPressed() {
	// print("key pressed is", key);
  if (key >= 'a' && key <= 'z' && !paused) { 
		print("You guessed", key);
		
		// Find all instances of key in curPhrase
		let result = [];
		for(var i=0; i < curPhrase.length; i++) {
    	if (curPhrase[i] === key) {
				result.push(i);
				guess[i] = key;
			}
		}
		
		// Check results for matches
		if (result.length > 0) {
			// we found a match
			print("Found matches at indices", result);
		}
		else if (wrongGuesses.includes(key)) {
			print("You already guessed that!");
		}
		else {
			wrongGuesses.push(key);
			print("NO MATCH!");

        
      }
		}
  
}
//_____________________________________________________________


    //circles
    function attacker1() {

        circle(attacker1X, attacker1Y, 25)
        moveAttackerCloserToCenter();

function getAbsDifference(a, b) {
    return Math.abs(a - b);
}

function isXInHitBox() {

    if (getAbsDifference(lifex , attacker1X) < hitBoxSize) {
        return true;

    }

    return false;
}


function isYInHitBox() {
    if (getAbsDifference(lifey , attacker1Y) < hitBoxSize) {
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

            if ((lifex - attacker1X) > 0) {
                attacker1X = attacker1X + distancePerFrame;

            } else {
                attacker1X = attacker1X - distancePerFrame;
            }
        }

        //Calc Y
        if (!yIsHit) {
            if (lifey > attacker1Y) {
                attacker1Y = attacker1Y + distancePerFrame;
            } else {
                attacker1Y = attacker1Y - distancePerFrame;
            }
        }

    }
}

    function lifeGetsHit() {
        console.log(lifepoint - 1);
        attacker1X = random(CanvasX);
        attacker1Y = random(CanvasY);
			lifepoint = lifepoint - 1
			if (lifepoint == 0)
				dead()
    }
		}

    //circles
    function attacker() {

        circle(attackerX, attackerY, 25)
        moveAttackerCloserToCenter();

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

        
    }

    function border() {
        //right border
        if (lifex > 1180) {
            lifex = 1175;
        }
        //left border
        if (lifex < 0) {
            lifex = 5;
        }
        //top border
        if (lifey < 0) {
            lifey = 5;
        }
        //bottom border
        if (lifey > 680) {
            lifey = 675;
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
let paused = false;
let isPaused = false;
function togglePlaying() {
	frameRate(isPaused ? 0 : curDifficultyRate);
	isPaused = !isPaused;
	paused = true;
}

function setDifficultyRate(rate) {
	curDifficultyRate = rate;
	frameRate(curDifficultyRate);
}