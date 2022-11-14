__# ## ### **This is the word code **__



// words that are guessed
let phrases = ["abstract", "hardware", "flying"];
let hints = ["starts with an 'A'", "tech related", "what birds do"];
let curPhrase;
let guess, wrongGuesses;

//screens area and details
function setup() {
	// canvas as big as screen
	createCanvas(windowWidth, windowHeight);
	
	// Set the RGB background colour
	background(250,250,230);
	
	// making frame rate
	frameRate(1);
	
	// initiate game
	selectRandomPhrase();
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
	textSize(50);
	//text(curPhrase, 100, 60);
	text(guess.join(" "), 750, 400);	
	fill(255,0,0); // red
	text(wrongGuesses.join(" "), 750, 300);
}

function keyPressed() {
	// print("key pressed is", key);
  if (key >= 'a' && key <= 'z') { 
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
      if (wrongGuesses.length > 1) {
        
      }
		}
  }
}



UPDATED VERSION



// words that are guessed
let phrases = ["abstract", "hardware", "flying", "lunch", "phone", "coffee", "money", "game"];
//hints to help you
let hints = ["Starts with an 'A'", "Tech related", "What birds do", "When you eat at a time", "Something teenagers use a lot", "A liquid that keeps you awake", "Buying", "Playing something"];
let curPhrase;
let guess, wrongGuesses;

//screens area and details
function setup() {
	// canvas as big as screen
	createCanvas(windowWidth, windowHeight);
	
	// Set the RGB background colour
	background(250,250,230);
	
	// making frame rate
	frameRate(1);
	
	// initiate game
	selectRandomPhrase();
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
	textSize(50);
	//text(curPhrase, 100, 60);
	text(guess.join(" "), 750, 400);	
	fill(255,0,0); // red
	text(wrongGuesses.join(" "), 750, 300);
}

function keyPressed() {
	// print("key pressed is", key);
  if (key >= 'a' && key <= 'z') { 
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
      if (wrongGuesses.length > 1) {
        
      }
		}
  }
}
