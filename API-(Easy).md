// EVE Online Killer Analyzer
// Dette script analyserer spillere fra zkillboard.com og finder de mest aktive player killers

// Liste over spillernavne til analyse
const playerNames = [
  "Aaron Roos", "Acteyon", "AerodynamicMcRaven", "Aeros Ranger", "Agusar Liburnius Calacicus",
  "Akiriy Azuriko", "Akuma Tysanee Pheonix", "Alex Antaya", "Antaresia Zhizhu", "APERION2025",
  "Arkardie", "Arnolles Pollard", "Ash Ambrye", "Askaneezie", "awsome301 awsome301's",
  "B Hardboiled", "BaneOfUtric", "biggiy", "Bitfrombehind", "Blast Phlegmy",
  "Blue Steel Overlord", "Bukko Maulerant", "buyfigs", "Cab Man", "Cai'se Todako",
  "Caldari Citizen 506093118", "Calgrune", "CAPITANSALAMI 69", "Captain BulVeye", "Captain Jack Hardon",
  "CaptJaak Sparrow", "CaptJackk", "carbondnb", "CharlieFox Daring", "chixonator Legends",
  "Cide Hel'nurath", "Cinarka", "Clanac Mileghere", "Clean Shave", "Cloud Glidewell",
  "Cryptic Sharvas", "Cubus", "daisyduke young", "Dan Juan", "Daniel Meza",
  "Darius Pope", "Darkazarisasia", "Darth Farmer", "Daverosh Saissore", "DeBu9",
  "Deltora Veltar", "Devils Plaything", "Doodskist", "Draco Draconem", "Draco Shade",
  "Dranak'yek", "Dri Solette", "earnst oblast", "Eiko Sarraki", "Ella Gron",
  "Elysian Ember", "Ensign Rin", "Eronia Tsasa", "Espi Airuta", "Ethiniel",
  "Ferrim", "Fine Time", "Fire is Stunning", "fire stunner", "Fl ice",
  "Flakron", "flegdeling hufflepiff", "Florian Boirelle", "fourton", "Fox 2A",
  "Fulde Fillip", "Fummunda", "Gecko Tank", "Gen Szillard", "Gi Nattak",
  "Glitch Lampshade", "golf head", "Gonzales Moonshine", "Grettir Orlenard", "Greyworm Revan",
  "Grom Idet", "Gtan", "Guru", "Hahna Eto", "Hakon Yeva",
  "hauler41", "HC Androidson", "Hecarrin Gotet Audier", "Hibernia Steel", "HighlySuspect Individual",
  "HippaCroaMooPig", "Horon Ekanon", "Illuminati Darkstar", "Inap Alexander", "Incel Space",
  "Ingel", "Irysh Myst", "Izarka", "Jack Peatec", "jaspell",
  "JediMind Tricks", "Jenshae Chiroptera", "Joey Wyles", "John MidWolfie", "Jonas Christensen",
  "Jordan Padecain", "Josh HDV5", "juanmeza", "Julius Kane", "Just4u",
  "Kagero Hareka", "Kakala Asanari", "Kasi Torp", "Kayra Moon", "kelly StarBlood",
  "Khan Dor", "Kirk theeGreat", "KitNoka", "Kolbeinn Ungi", "Konosja",
  "Kotojo Lee", "LaSteven Yung", "Leftenant Darter", "LegitReapZ", "Leto Quixote",
  "Lily Blackwell", "Logistic Panala 1", "Logistic Panala 2", "Logistic Panala 3", "Lord Acturus",
  "LuckyDude", "Lucy SkyDiamonds", "Machette Bass", "Madzia1981", "Magehez Bini Dethahal",
  "Mantinio", "MasterMavvy", "Mavrick Jeffery", "Mezican", "Miles Cutter",
  "minerbert", "Mirungi", "Miss Shaile", "Mohanjo Roady", "MomTheDoge",
  "mr creepers", "MrNoLuck", "Muhamad Ali", "nazerothxx", "Nellos Eldar",
  "Nethaniah", "Neutronen McGregor", "Nianah", "No'vac", "Noob4Eternity",
  "Nuke322 Eto", "Nusa Steiner", "Oban Ro'Tar", "Oleko Olgidar", "Outerring Visitor",
  "Ovitalo Isu", "pancho childs", "Panda Ostus", "Pearleus", "phalanx warriorll",
  "Phantom Silver", "Phoebe Prime", "Playboy Luna", "Prospektor Schipplock", "PsaiWi Nenothu",
  "Psycros", "Pu15ar", "pyrina1", "pyrostasis1", "Qu4ke",
  "Ra1n Forest", "Rabit Style", "Raezhina", "Rainbow Rat", "Rasean Gainey",
  "Rask McDougal", "Regii Equites", "rEk MaRaTh0N", "Reynne Arnen", "Richard Howe",
  "Rodhi Grarling", "Rogziel", "Roizz", "Rounon Dax", "Rozo Druprime",
  "Rukia Hamazu", "Ryan Elich", "S0NAR", "Sabouts", "SAD0KO",
  "Sam Chadelanne", "Sampo Kiuru", "Sanders Cyprus", "Schnoinka Piglet Tzugari", "Screamer",
  "Selusa Secundus", "Semor", "Sere O'Asis", "Shabran Oskold", "Shana Na",
  "Shanliang Kion", "Sharal Momaki", "Shasokias Tour", "Shutat Sholokov", "Sigas Itovuo",
  "Silnorn Palnorin", "Silver Adara", "Silver Shawnanigan", "Sir GranD Only", "SirJaimyLot",
  "Skrej Kirov", "sleepersentinel", "Smoke Cigarillo", "Sol XI", "Sorin Orii",
  "SubZero305", "Svozlo Cro", "Sweet Lu", "Tari'elle sheridan", "Tarken Thorn",
  "Teccmo", "Teroc Seloc", "Tetra Kabom", "ThatsHowWeRoll", "The DreadPirate MaddMatt",
  "The Mad Hammer", "TheAmazing AsianBroGuy", "TheHarbinger OfDeath", "Theodius Jax", "Thomas Iridium",
  "Thor Godson", "Tilsta Eto", "TMKG Hans", "ToeKnee HandCock", "tomoosijek",
  "Trane Conductor", "Trendkillr Redrum", "Trev Mc'doo", "TripLikeIDo", "Turakama",
  "Twiggy", "Uchero64", "UpNAway", "Usurper Estemaire", "Utric101",
  "Vai Kasenumi", "Vanir Tsero", "Varag", "Vargon Meourlic", "Vermibal",
  "Vigil Inkura", "Vildhussen", "Viola Alexandria", "Viraj Desai", "Vito Russo",
  "Void Clairvoyants", "Vorgx", "VyseArcadia", "Wayne Tsuru", "WinterDragon",
  "Wulf Ulfric", "Xanadu Caves", "Xao Chin", "Xenoot", "YankeePilot",
  "zackiow89", "Zaendol", "Zebedeo Aram", "Zinode"
];

// Funktion til at konvertere et spillernavn til et character ID
async function getCharacterID(playerName) {
  try {
    const encodedName = encodeURIComponent(playerName);
    const response = await fetch(`https://zkillboard.com/api/characterID/${encodedName}/`);
    
    if (!response.ok) {
      throw new Error(`HTTP error for ${playerName}: ${response.status}`);
    }
    
    const data = await response.json();
    return data[0]; // Returnerer det første character ID
  } catch (error) {
    console.error(`Fejl ved konvertering af navn til ID for ${playerName}:`, error);
    return null;
  }
}

// Funktion til at hente data fra zkillboard.com API for en bestemt character ID
async function getPlayerData(characterID, playerName) {
  try {
    // Vi bruger en timeout for at overholde rate-limiting
    await new Promise(resolve => setTimeout(resolve, 1000));
    
    const response = await fetch(`https://zkillboard.com/api/stats/characterID/${characterID}/`);
    
    if (!response.ok) {
      throw new Error(`HTTP error for ${playerName} (ID: ${characterID}): ${response.status}`);
    }
    
    const data = await response.json();
    
    // Håndter mulig mangel på data med default værdier
    return {
      name: playerName,
      id: characterID,
      kills: data.kills ? data.kills.count || 0 : 0,
      killsLastMonth: data.kills && data.kills.months ? 
        Object.values(data.kills.months)[Object.values(data.kills.months).length - 1] || 0 : 0,
      iskKilled: data.iskDestroyed || 0,
      shipsDestroyed: data.shipsDestroyed || 0
    };
  } catch (error) {
    console.error(`Fejl ved hentning af data for ${playerName} (ID: ${characterID}):`, error);
    return {
      name: playerName,
      id: characterID,
      kills: 0,
      killsLastMonth: 0,
      iskKilled: 0,
      shipsDestroyed: 0,
      error: error.message
    };
  }
}

// Funktion til at analysere en liste af spillere og rangere dem efter antal kills
async function analyzePlayerKills(playerNames) {
  console.log(`Analyserer ${playerNames.length} spillere...`);
  
  const playerDataArray = [];
  
  // Behandl spillere i grupper på 10 for at respektere rate limits
  const batchSize = 10;
  for (let i = 0; i < playerNames.length; i += batchSize) {
    const batch = playerNames.slice(i, i + batchSize);
    console.log(`Behandler batch ${i/batchSize + 1} af ${Math.ceil(playerNames.length/batchSize)}`);
    
    // For hver spiller i batchen, konverter først navn til ID, derefter hent data
    const batchPromises = batch.map(async (playerName) => {
      const characterID = await getCharacterID(playerName);
      if (characterID) {
        return await getPlayerData(characterID, playerName);
      } else {
        return {
          name: playerName,
          id: null,
          kills: 0,
          killsLastMonth: 0,
          iskKilled: 0,
          shipsDestroyed: 0,
          error: "Kunne ikke finde character ID"
        };
      }
    });
    
    const batchResults = await Promise.all(batchPromises);
    playerDataArray.push(...batchResults);
    
    // Vent lidt mellem hver batch for at overholde rate limits
    if (i + batchSize < playerNames.length) {
      console.log("Venter 5 sekunder før næste batch...");
      await new Promise(resolve => setTimeout(resolve, 5000));
    }
  }
  
  // Sorter spillere efter antal kills (højest til lavest)
  playerDataArray.sort((a, b) => b.kills - a.kills);
  
  // Returner de top 50 spillere (eller færre hvis vi har mindre end 50)
  return playerDataArray.slice(0, 50);
}

// Funktion til at generere en rapport over de top spillere
function generateReport(topPlayers) {
  console.log("Top 50 EVE Online Player Killers:");
  console.log("=================================");
  
  topPlayers.forEach((player, index) => {
    console.log(`${index + 1}. ${player.name}`);
    console.log(`   Character ID: ${player.id || 'Ikke fundet'}`);
    console.log(`   Total kills: ${player.kills}`);
    console.log(`   Kills i seneste måned: ${player.killsLastMonth}`);
    console.log(`   ISK ødelagt: ${(player.iskKilled / 1000000000).toFixed(2)} milliarder`);
    console.log(`   Skibe ødelagt: ${player.shipsDestroyed}`);
    if (player.error) {
      console.log(`   Fejl: ${player.error}`);
    }
    console.log("-----------------------------------");
  });
  
  // Gem også resultatet til en fil (i en browser ville dette downloade filen)
  const jsonData = JSON.stringify(topPlayers, null, 2);
  // I en browser miljø ville vi bruge: 
  // const blob = new Blob([jsonData], {type: 'application/json'});
  // const url = URL.createObjectURL(blob);
  // const a = document.createElement('a');
  // a.href = url;
  // a.download = 'top_killers.json';
  // a.click();
}

// Hovedfunktion til at køre analysen
async function main() {
  try {
    console.log(`Starter analyse af ${playerNames.length} spillere...`);
    const topKillers = await analyzePlayerKills(playerNames);
    console.log(`Analyse færdig. Genererer rapport...`);
    generateReport(topKillers);
    return topKillers;
  } catch (error) {
    console.error("Der opstod en fejl under analysen:", error);
  }
}

// Kør hovedfunktionen
main().then(result => {
  console.log("Analyse afsluttet!");
});

/* 
BEMÆRK:

For at køre denne kode, skal du:

1. Kopiere koden til en .js fil
2. Køre den med Node.js (du skal installere node-fetch: npm install node-fetch)
3. Eller tilpasse koden til at køre i en browser med proper error handling

Vær opmærksom på at zkillboard.com kan have rate limiting, så hvis du får 
fejl under kørsel, kan du prøve at øge pause-tiderne mellem API-kald.
*/