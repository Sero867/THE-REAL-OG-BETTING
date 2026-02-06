let totalBalance = 400, currentBet = 0, selectedRouletteType = null;
let bjDealerSum = 0, bjPlayerSum = 0, bjDealerAce = 0, bjPlayerAce = 0, bjDeck = [], bjCanHit = false;
let selectedHorse = null, raceInProgress = false;
let selectedClosestPlayer = null, closestGameInProgress = false;

let activeBubbleTimeouts = {};

// EKRAN GECIS FONKSIYONU
function showScreen(screenId) {
    document.querySelectorAll(".menu-screen, .game-view").forEach(s => s.classList.add("hidden"));
    document.getElementById(screenId).classList.remove("hidden");
}

function updateAllUI() {
    ["lobby", "bj", "rl", "horse", "closest"].forEach(id => {
        const el = document.getElementById(id + "-balance");
        if(el) el.innerText = totalBalance;
    });
    
    const addBtn = document.getElementById("add-money-btn");
    if (totalBalance <= 0 && currentBet === 0) addBtn.classList.remove("hidden");
    else addBtn.classList.add("hidden");

    if(document.getElementById("bj-bet")) document.getElementById("bj-bet").innerText = currentBet;
    if(document.getElementById("rl-bet")) document.getElementById("rl-bet").innerText = currentBet;
    if(document.getElementById("horse-bet")) document.getElementById("horse-bet").innerText = currentBet;
    if(document.getElementById("closest-bet")) document.getElementById("closest-bet").innerText = currentBet;
}

function openGame(id) {
    document.querySelectorAll(".game-view, .menu-screen").forEach(v => v.classList.add("hidden"));
    document.getElementById(id + "-game").classList.remove("hidden");
    currentBet = 0; selectedRouletteType = null; selectedHorse = null; selectedClosestPlayer = null;
    document.querySelectorAll(".arcade-btn, .h-btn, .closest-select-btn").forEach(b => b.classList.remove("selected"));
    updateAllUI();
}

function backToLobby() {
    if(!raceInProgress && !closestGameInProgress && !bjCanHit) {
        totalBalance += currentBet;
        currentBet = 0;
    }
    showScreen('lobby-menu');
    resetBJ(); 
    updateAllUI();
}

function addFreeMoney() { totalBalance = 500; updateAllUI(); }

function addBet(amt) { 
    if (totalBalance >= amt) { 
        totalBalance -= amt; 
        currentBet += amt; 
        if(!document.getElementById("horse-game").classList.contains("hidden")) {
            kurpiyerKonus("horse", "Sen benim bacima mi sovdun ?");
        }
        updateAllUI(); 
    } 
}

function kurpiyerKonus(game, txt) {
    const b = document.getElementById(game + "-bubble");
    if(!b) return;
    b.innerText = txt; b.classList.remove("hidden");
    if(activeBubbleTimeouts[game]) clearTimeout(activeBubbleTimeouts[game]);
    activeBubbleTimeouts[game] = setTimeout(() => { b.classList.add("hidden"); }, 2800);
}

function karakterKonus(karakter, txt) {
    const b = document.getElementById("bubble-" + karakter);
    if(!b) return;
    b.innerText = txt; b.classList.remove("hidden");
    if(activeBubbleTimeouts[karakter]) clearTimeout(activeBubbleTimeouts[karakter]);
    activeBubbleTimeouts[karakter] = setTimeout(() => { b.classList.add("hidden"); }, 2800);
}

// BLACKJACK
async function dealCards() {
    if (currentBet === 0 || bjCanHit) return;
    const btn = document.getElementById("deal-btn");
    btn.disabled = true;
    kurpiyerKonus("bj", "Bol sans babasi");
    document.getElementById("bj-controls").classList.add("hidden");
    document.getElementById("bj-actions").classList.remove("hidden");
    bjDeck = []; 
    const suits = ["C", "D", "H", "S"], values = ["A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"];
    for (let s of suits) for (let v of values) bjDeck.push(v + "-" + s);
    bjDeck.sort(() => Math.random() - 0.5);
    bjDealerSum = bjPlayerSum = bjDealerAce = bjPlayerAce = 0;
    document.getElementById("dealer-cards").innerHTML = document.getElementById("player-cards").innerHTML = "";
    await createBJCard("player", false); await new Promise(r => setTimeout(r, 400));
    await createBJCard("dealer", true); await new Promise(r => setTimeout(r, 400));
    await createBJCard("player", false); await new Promise(r => setTimeout(r, 400));
    await createBJCard("dealer", false);
    bjCanHit = true; btn.disabled = false;
    if(reduceAce(bjPlayerSum, bjPlayerAce) === 21) stay();
}

async function createBJCard(target, isHidden) {
    if(bjDeck.length === 0) return;
    const data = bjDeck.pop();
    const [valStr, suit] = data.split("-");
    const container = document.getElementById(target + "-cards");
    const card = document.createElement("div");
    card.className = "card-flyer";
    if (isHidden) card.id = "hidden-card-container";
    const apiVal = valStr === "10" ? "0" : valStr;
    card.innerHTML = `<div class="card-inner"><div class="card-face card-back"></div><div class="card-face card-front" style="background-image:url('https://deckofcardsapi.com/static/img/${apiVal}${suit}.png')"></div></div>`;
    container.appendChild(card);
    setTimeout(() => { if (!isHidden) card.querySelector(".card-inner").classList.add("flipped"); }, 100);
    let val = isNaN(valStr) ? (valStr === "A" ? 11 : 10) : parseInt(valStr);
    if (target === "dealer") { bjDealerSum += val; if(valStr === "A") bjDealerAce++; }
    else { bjPlayerSum += val; if(valStr === "A") bjPlayerAce++; }
    document.getElementById("player-sum").innerText = reduceAce(bjPlayerSum, bjPlayerAce);
}

function reduceAce(s, a) { while (s > 21 && a > 0) { s -= 10; a--; } return s; }

async function hit() {
    if (!bjCanHit) return;
    kurpiyerKonus("bj", "Algi yapma");
    await createBJCard("player", false);
    if (reduceAce(bjPlayerSum, bjPlayerAce) > 21) { bjCanHit = false; finishBJ("KAYBETTI"); }
}

async function stay() {
    if (!bjCanHit) return;
    bjCanHit = false;
    document.getElementById("bj-actions").classList.add("hidden");
    document.getElementById("hidden-card-container")?.querySelector(".card-inner").classList.add("flipped");
    let d = reduceAce(bjDealerSum, bjDealerAce);
    document.getElementById("dealer-sum").innerText = d;
    while (d < 17) {
        await new Promise(r => setTimeout(r, 600)); await createBJCard("dealer", false);
        d = reduceAce(bjDealerSum, bjDealerAce); document.getElementById("dealer-sum").innerText = d;
    }
    let p = reduceAce(bjPlayerSum, bjPlayerAce);
    if (d > 21 || p > d) finishBJ("KAZANDIN");
    else if (p < d) finishBJ("KAYBETTI");
    else finishBJ("BERABERE");
}

function finishBJ(m) {
    document.getElementById("bj-message").innerText = m;
    if (m === "KAYBETTI") kurpiyerKonus("bj", "Adami boyle sikerler saskin");
    else if (m === "KAZANDIN") { totalBalance += (currentBet * 2); kurpiyerKonus("bj", "İtibar suikasti"); }
    else if (m === "BERABERE") totalBalance += currentBet;
    currentBet = 0; updateAllUI();
    document.getElementById("bj-restart").classList.remove("hidden");
}

function resetBJ() {
    document.getElementById("bj-restart").classList.add("hidden");
    document.getElementById("bj-actions").classList.add("hidden");
    document.getElementById("bj-controls").classList.remove("hidden");
    document.getElementById("dealer-cards").innerHTML = document.getElementById("player-cards").innerHTML = "";
    document.getElementById("dealer-sum").innerText = "?"; document.getElementById("player-sum").innerText = "0";
    document.getElementById("bj-message").innerText = "";
    bjCanHit = false; currentBet = 0; updateAllUI();
}

// RULET
function selectBet(type) {
    selectedRouletteType = type;
    document.querySelectorAll(".arcade-btn").forEach(b => b.classList.remove("selected"));
    document.getElementById("btn-" + type).classList.add("selected");
}

async function spinWheel() {
    if (currentBet === 0 || !selectedRouletteType) return;
    const spinBtn = document.getElementById("spin-btn");
    spinBtn.disabled = true;
    const wheel = document.getElementById("roulette-wheel-img"), overlay = document.getElementById("wheel-result-overlay");
    overlay.classList.add("hidden"); wheel.classList.add("spinning-fast");
    await new Promise(r => setTimeout(r, 2000));
    wheel.classList.remove("spinning-fast");
    const res = Math.floor(Math.random() * 26);
    let color = (res === 0 || res === 1) ? "zero" : (res % 2 === 0 ? "red" : "black");
    overlay.style.backgroundColor = color === "zero" ? "#2e7d32" : (color === "red" ? "#b71c1c" : "#1a1a1a");
    overlay.innerText = res; overlay.classList.remove("hidden");
    if (selectedRouletteType === color) {
        let winMult = (color === "zero") ? 14 : 2;
        totalBalance += (currentBet * winMult);
        if (color === "zero") kurpiyerKonus("rl", "WAFFLE"); else kurpiyerKonus("rl", "Voleybol");
    } else kurpiyerKonus("rl", "Ben lol giriom");
    currentBet = 0; spinBtn.disabled = false; updateAllUI();
}

// AT YARISI
function selectHorse(num) {
    if (raceInProgress) return;
    selectedHorse = num;
    document.querySelectorAll(".h-btn").forEach(b => b.classList.remove("selected"));
    document.getElementById("hbtn" + num).classList.add("selected");
}

function startRace() {
    if (currentBet === 0 || !selectedHorse || raceInProgress) return;
    raceInProgress = true;
    document.getElementById("race-btn").disabled = true;
    
    document.querySelectorAll(".pixel-bubble").forEach(b => b.classList.add("hidden"));
    Object.keys(activeBubbleTimeouts).forEach(k => clearTimeout(activeBubbleTimeouts[k]));

    let positions = [0, 0, 0, 0];
    const interval = setInterval(() => {
        for (let i = 0; i < 4; i++) {
            positions[i] += Math.random() * 3.5;
            document.getElementById(`horse${i+1}`).style.left = positions[i] + "%";
            if (positions[i] >= 82) {
                clearInterval(interval);
                finishRace(i + 1);
                break;
            }
        }
    }, 50);
}

function finishRace(winner) {
    raceInProgress = false;
    document.getElementById("race-btn").disabled = false;
    const horseNames = ["", "PURNAZ", "MIZDOL", "KITIRAY", "MCCRISPY"];
    const winDialogs = { 1: "Purnazi yere bastirdim", 2: "Biz Mizdolun evladiyiz", 3: "Kitirayicimemaa", 4: "Gece merter mc" };
    kurpiyerKonus("horse", winDialogs[winner]);
    if (selectedHorse === winner) {
        totalBalance += (currentBet * 4);
        document.getElementById("horse-msg").innerText = "KAZANDIN! " + horseNames[winner];
    } else {
        document.getElementById("horse-msg").innerText = "KAYBETTIN! KAZANAN: " + horseNames[winner];
    }
    currentBet = 0; selectedHorse = null;
    document.querySelectorAll(".h-btn").forEach(b => b.classList.remove("selected"));
    setTimeout(() => {
        for (let i = 1; i <= 4; i++) document.getElementById(`horse${i}`).style.left = "0%";
        updateAllUI();
    }, 3000);
}

// EN YAKIN KIM
async function animateNumberRoll(elId, finalNum) {
    const el = document.getElementById(elId);
    el.classList.add("num-rolling");
    for(let i = 0; i < 15; i++) {
        el.innerText = Math.floor(Math.random() * 10) + 1;
        await new Promise(r => setTimeout(r, 60));
    }
    el.classList.remove("num-rolling");
    el.innerText = finalNum;
}

function selectClosestPlayer(player) {
    if (closestGameInProgress) return;
    selectedClosestPlayer = player;
    document.querySelectorAll(".closest-select-btn").forEach(b => b.classList.remove("selected"));
    document.getElementById("btn-" + player).classList.add("selected");
    if(player === 'bora') karakterKonus("bora", "Bora Mert Tekin Beni Sert Secin");
    else karakterKonus("memedan", "Yalvaririm beni sec");
}

async function startClosestGame() {
    if (currentBet === 0 || !selectedClosestPlayer || closestGameInProgress) return;
    closestGameInProgress = true;
    document.getElementById("closest-start-btn").disabled = true;

    const centerNum = Math.floor(Math.random() * 10) + 1;
    const boraNum = Math.floor(Math.random() * 10) + 1;
    const memetanNum = Math.floor(Math.random() * 10) + 1;

    await animateNumberRoll("center-num-display", centerNum);
    await new Promise(r => setTimeout(r, 300));
    await animateNumberRoll("bora-num-display", boraNum);
    await new Promise(r => setTimeout(r, 300));
    await animateNumberRoll("memetan-num-display", memetanNum);
    await new Promise(r => setTimeout(r, 600));

    const diffBora = Math.abs(centerNum - boraNum);
    const diffMemetan = Math.abs(centerNum - memetanNum);
    
    let winner;
    if (diffBora < diffMemetan) winner = "bora";
    else if (diffMemetan < diffBora) winner = "memetan"; 
    else winner = "draw";

    if (winner === "bora") {
        karakterKonus("bora", "Dans etmem gerekiyo oglum");
        if (selectedClosestPlayer === 'memetan') setTimeout(() => karakterKonus("memedan", "Ama hayir"), 1500);
    } else if (winner === "memetan") {
        karakterKonus("memedan", "trsehidlesi");
        if (selectedClosestPlayer === 'bora') setTimeout(() => karakterKonus("bora", "Miymiymiy"), 1500);
    }

    if (winner === selectedClosestPlayer) {
        totalBalance += (currentBet * 2);
        document.getElementById("closest-message").innerText = "KAZANDIN!";
    } else if (winner === "draw") {
        totalBalance += currentBet;
        document.getElementById("closest-message").innerText = "BERABERE! IADE";
    } else {
        document.getElementById("closest-message").innerText = "KAYBETTIN!";
    }

    currentBet = 0; 
    closestGameInProgress = false;
    document.getElementById("closest-start-btn").disabled = false;
    updateAllUI();
}

updateAllUI();
