<script type="text/javascript">
        var gk_isXlsx = false;
        var gk_xlsxFileLookup = {};
        var gk_fileData = {};
        function filledCell(cell) {
          return cell !== '' && cell != null;
        }
        function loadFileData(filename) {
        if (gk_isXlsx && gk_xlsxFileLookup[filename]) {
            try {
                var workbook = XLSX.read(gk_fileData[filename], { type: 'base64' });
                var firstSheetName = workbook.SheetNames[0];
                var worksheet = workbook.Sheets[firstSheetName];

                // Convert sheet to JSON to filter blank rows
                var jsonData = XLSX.utils.sheet_to_json(worksheet, { header: 1, blankrows: false, defval: '' });
                // Filter out blank rows (rows where all cells are empty, null, or undefined)
                var filteredData = jsonData.filter(row => row.some(filledCell));

                // Heuristic to find the header row by ignoring rows with fewer filled cells than the next row
                var headerRowIndex = filteredData.findIndex((row, index) =>
                  row.filter(filledCell).length >= filteredData[index + 1]?.filter(filledCell).length
                );
                // Fallback
                if (headerRowIndex === -1 || headerRowIndex > 25) {
                  headerRowIndex = 0;
                }

                // Convert filtered JSON back to CSV
                var csv = XLSX.utils.aoa_to_sheet(filteredData.slice(headerRowIndex)); // Create a new sheet from filtered array of arrays
                csv = XLSX.utils.sheet_to_csv(csv, { header: 1 });
                return csv;
            } catch (e) {
                console.error(e);
                return "";
            }
        }
        return gk_fileData[filename] || "";
        }
        </script><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuldebar's Preferred Addons and Mods for Turtle WoW</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            background-color: #f4f4f4;
        }
        .container {
            max-width: 800px;
            margin: auto;
            background: #fff;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h1, h2, h3 {
            color: #333;
        }
        h1 {
            text-align: center;
            color: #2a5d84; /* Navy blue for main title */
        }
        h2 {
            color: #4a7043; /* Forest green for section headers */
        }
        h3 {
            color: #7b3f00; /* Dark orange for subsection headers */
        }
        a {
            color: #1a73e8;
            text-decoration: none;
            font-weight: bold;
        }
        a:hover {
            text-decoration: underline;
            color: #0d47a1; /* Darker blue on hover */
        }
        ul {
            list-style-type: none;
            padding: 0;
        }
        li {
            margin-bottom: 10px;
        }
        .section {
            margin-bottom: 20px;
        }
        .note {
            background: #e7f3fe;
            border-left: 4px solid #2196F3;
            padding: 10px;
            margin-bottom: 20px;
        }
        hr {
            border: 0;
            border-top: 1px solid #ccc;
            margin: 20px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Kuldebar's Preferred Addons and Mods for Turtle WoW</h1>
        <p style="text-align: center;">A curated list for sharing with fellow Turtles<br>8/26/2025 Turtle WoW</p>
        
        <div class="note">
            <p><strong>Note:</strong> Each mod/addon link will have specific installation guidance, please utilize that information. Everything on this list will work together, if you pick and choose items, do so in a responsible manner because all necessary requirements are included.</p>
        </div>

        <div class="section">
            <h2>General Addons</h2>
            <ul>
                <li><strong><a href="https://github.com/Otari98/Atlas">Atlas</a>:</strong> Allows you to view dungeon maps, battleground maps, dungeon locations, flight paths, and transport routes in game.</li>
                <li><strong><a href="https://github.com/Otari98/AtlasLoot">AtlasLoot</a>:</strong> AtlasLoot Turtle WoW Edition allows you to view loot from bosses, enchants, crafted items, reputation rewards, PvP rewards in game.</li>
                <li><strong><a href="https://github.com/Otari98/AtlasQuest">AtlasQuest</a>:</strong> Allows you to view dungeon quests in game.</li>
                <li><strong><a href="https://github.com/refaim/AutoDB2">AutoDB2</a>:</strong> For pfQuest users that runs any pfQuest commands to automatically execute after logging in, for example: /db query.</li>
                <li><strong><a href="https://github.com/gwetchen/aux-addon">aux-addon</a>:</strong> The best Auction House addon for Turtle WoW.</li>
                <li><strong><a href="https://github.com/veechs/Bagshui">Bagshui</a>:</strong> A Vanilla WoW 1.12 (and Turtle WoW) inventory addon.</li>
                <li><strong><a href="https://github.com/pepopo978/BigWigs">BigWigs</a>:</strong> Predicts certain AI behaviour to improve the players performance, built for use on the Turtle WoW private Server.</li>
                <li><strong><a href="https://github.com/pepopo978/Cursive">Cursive</a>:</strong> Unit scanning with curse tracking similar to DotTimer and the ability to automatically curse targets similar to Decursive.</li>
                <li><strong><a href="https://github.com/goajos/CursivePlates">CursivePlates</a>:</strong> Addon for combining Cursives DoT tracking and pfUI nameplates.</li>
                <li><strong><a href="https://github.com/luskanek/Flyout">Flyout</a>:</strong> Save actionbar slots, addon that mimics the flyout feature implemented in later expansions.</li>
                <li><strong><a href="https://github.com/refaim/Friend-O-Tron">Friend-O-Tron</a>:</strong> Automatic Friend Synchronization: Keeps friends lists synchronized across all characters on the same realm.</li>
                <li><strong><a href="https://github.com/MarcelineVQ/GentleGC">GentleGC</a>:</strong> Gently but Automatically clear garbage without allocating more space, which causes long pauses for some players.</li>
                <li><strong><a href="https://github.com/vakos1/HatTrick">HatTrick</a>:</strong> Simple cloak/helm check box in the Character frame.</li>
                <li><strong><a href="https://github.com/mrrosh/Lern2Spell">Lern2Spell</a>:</strong> Automatically upgrades spells on your actionbars.</li>
                <li><strong><a href="https://github.com/Spartelfant/LevelRange-Turtle">LevelRange-Turtle</a>:</strong> Shows zone level ranges, diplomacy, raids and instances on World Map.</li>
                <li><strong><a href="https://github.com/refaim/LibCraftingProfessions-1.0">LibCraftingProfessions-1.0</a>:</strong> A small library designed to provide a universal interface for crafting professions in Vanilla WoW (version 1.12.1) and Turtle WoW.</li>
                <li><strong><a href="https://github.com/luskanek/Magnify">Magnify</a>:</strong> Add-on which allows the user to zoom the world map in or out.</li>
                <li><strong><a href="https://github.com/refaim/MasterTradeSkills">MasterTradeSkills</a>:</strong> Enhances the tooltip of trade skill ingredients.</li>
                <li><strong><a href="https://github.com/tilare/MessageBox">MessageBox</a>:</strong> Stores and displays whisper conversation history, never miss a whisper.</li>
                <li><strong><a href="https://github.com/pepopo978/Vanilla_MikScrollingBattleText">MikScrollingBattleText</a>:</strong> Does what it says on the tin.</li>
                <li><strong><a href="https://github.com/refaim/MissingCrafts">MissingCrafts</a>:</strong> Helps players track crafting recipes they haven't learned yet across their characters.</li>
                <li><strong><a href="https://github.com/refaim/MobInfo2">MobInfo2</a>:</strong> Provides useful additional information about Mobs.</li>
                <li><strong><a href="https://github.com/refaim/MobStats">MobStats</a>:</strong> Displays mob stats in a human-friendly form in the game tooltip.</li>
                <li><strong><a href="https://github.com/tilare/ModernMapMarkers">ModernMapMarkers</a>:</strong> Places markers on the world map to show the locations of dungeons, raids, world bosses, boats, zeppelins, and trams.</li>
                <li><strong><a href="https://github.com/GryllsAddons/MoveAnything">MoveAnything</a>:</strong> Useful, albeit old addon to move UI related stuff that pfUI can't move.</li>
                <li><strong><a href="https://github.com/shagu/pfQuest">pfQuest</a>:</strong> A Questhelper and Database.</li>
                <li><strong><a href="https://github.com/shagu/pfQuest-turtle">pfQuest-turtle</a>:</strong> A pfQuest extension, which adds support for the TurtleWoW Private Server.</li>
                <li><strong><a href="https://github.com/shagu/pfUI">pfUI</a>:</strong> A full replacement for the original interface, ridiculously flexible core addon for nearly everything.</li>
                <li><strong><a href="https://github.com/doorknob6/pfUI-turtle">pfUI-turtle</a>:</strong> An extension for pfUI which adds a few skins for the Turtle WoW server custom UI elements, implements custom behaviour for a few classes' skills.</li>
                <li><strong><a href="https://github.com/Pizzahawaiii/PizzaSlices">PizzaSlices</a>:</strong> Adds a ringmenu for stuff without reusing any of your existing action buttons.</li>
                <li><strong><a href="https://github.com/wsmaxcy/ProcDoc">ProcDoc</a>:</strong> Lightweight addon that shows pulsing visuals whenever your character gains an instant-cast or free-cast buff.</li>
                <li><strong><a href="https://github.com/pepopo978/Rinse">Rinse</a>:</strong> Similar to Decursive, it helps with removing debuffs from friendly units.</li>
                <li><strong><a href="https://github.com/shirsig/sentry">sentry</a>:</strong> PVP, alerts you of nearby enemies which it detects through the combat log or active scanning.</li>
                <li><strong><a href="https://github.com/shagu/ShaguInventory">ShaguInventory</a>:</strong> Shows the quantity of items in your inventory over all characters on the same account.</li>
                <li><strong><a href="https://github.com/Lexiebean/SmartBuff">SmartBuff</a>:</strong> Automatically buff self/party/raid. Highly customisable.</li>
                <li><strong><a href="https://github.com/Otari98/Tmog">Tmog</a>:</strong> Itembrowser, adds information about your transmog collection on item tooltips.</li>
                <li><strong><a href="https://github.com/refaim/TrainerSkills">TrainerSkills</a>:</strong> Shows the trainer frame from anywhere.</li>
                <li><strong><a href="https://github.com/Otari98/TurtleMail">TurtleMail</a>:</strong> Mailbox enhancement for Turtle WoW.</li>
            </ul>
        </div>

        <hr>

        <div class="section">
            <h2>Special Mods and Any Related Addons</h2>
            <ul>
                <li><strong><a href="https://github.com/allfoxwy/UnitXP_SP3">UnitXP_SP3 Mod</a>:</strong></li>
                <li><strong><a href="https://github.com/allfoxwy/UnitXP_SP3_Addon">UnitXP_SP3_Addon</a>:</strong> WoW Vanilla 1.12 Lua Addon for supporting UnitXP SP3 mod.</li>
                <li><strong><a href="https://github.com/balakethelock/SuperWoW">Superwow Mod</a>:</strong></li>
                <li><strong><a href="https://github.com/balakethelock/SuperAPI">SuperAPI</a>:</strong> The companion compatibility addon to the mod of the same name.</li>
                <li><strong><a href="https://github.com/pepopo978/nampower">Nampower Mod</a>:</strong></li>
                <li><strong><a href="https://github.com/pepopo978/Nampowersettings">NampowerSettings</a>:</strong> Nampower companion addon to make it easy to check/change the settings in game.</li>
                <li><strong><a href="https://github.com/pepopo978/perf_boost">perf_boost mod</a>:</strong></li>
                <li><strong><a href="https://github.com/pepopo978/PerfBoostSettings">PerfBoostSettings</a>:</strong> A configuration addon for the perf_boost.dll mod.</li>
            </ul>
        </div>

        <hr>

        <div class="section">
            <h2>Class/Profession/Role Specific Addons</h2>
            <p>(Not all encompassing, comprehensive!)</p>
            
            <h3>Hunter</h3>
            <ul>
                <li><strong><a href="https://github.com/nosrednaski/GFW_FeedOMatic">GFW_FeedOMatic</a>:</strong> Helps you manage all the pet food in your inventory and auto-magically feed pet at press of a key.</li>
                <li><strong><a href="https://github.com/McPewPew/GFW_HuntersHelper">GFW_HuntersHelper</a>:</strong> When you mouse over a beast in the world, the tooltip will show which abilities a Hunter could learn after taming it.</li>
            </ul>

            <h3>Rogue</h3>
            <ul>
                <li><strong><a href="https://github.com/Road-block/RogueFocus">RogueFocus</a>:</strong> Compact Combo/Energy/Tick display.</li>
                <li><strong><a href="https://github.com/yutsuku/StealthOverlay">StealthOverlay</a>:</strong> Adds fullscreen background texture while in stealth or prowl.</li>
                <li><strong><a href="https://github.com/GryllsAddons/GryllsComboSounds">GryllsComboSounds</a>:</strong> Plays a non-annoying sound when you gain a combo point.</li>
            </ul>

            <h3>Warlock</h3>
            <ul>
                <li><strong><a href="https://github.com/Scoboose/GrimoireKeeper">GrimoireKeeper</a>:</strong> Tracks which grimoires your warlock pets have learned in grimoire vendor's window.</li>
                <li><strong><a href="https://github.com/dogmax/ShardCap">ShardCap</a>:</strong> Automagically deletes Soul Shards above the cap - when you exit combat (default 12).</li>
            </ul>

            <h3>Healer</h3>
            <ul>
                <li><strong><a href="https://github.com/jrc13245/QuickHeal">QuickHeal</a>:</strong> Lets you heal the people who need it, without having to target them manually, or even having to deselect the enemy you're fighting.</li>
            </ul>

            <h3>Fishing</h3>
            <ul>
                <li><strong><a href="https://github.com/Lexiebean/FishingBuddy">FishingBuddy</a>:</strong> Fixed, ported Fishing Addon for Turtle WoW.</li>
            </ul>

            <h3>Enchanting</h3>
            <ul>
                <li><strong><a href="https://github.com/McPewPew/GFW_DisenchantPredictor">GFW_DisenchantPredictor</a>:</strong> Shows which levels of items can be disenchanted to produce the reagent and provides additional info on which types of items are more or less likely to produce the reagent.</li>
            </ul>
        </div>

        <hr>

        <div class="section">
            <h2>Further Information</h2>
            <ul>
                <li><strong><a href="https://github.com/RetroCro/TurtleWoW-Mods">RetroCro's Guide</a>:</strong> The best guide to must-have stuff, basic Turtle WoW information, and mods.</li>
                <li><strong><a href="https://turtle-wow.fandom.com/wiki/Addons">Turtle WoW Wiki Addon's Page</a>:</strong></li>
            </ul>
        </div>
    </div>
</body>
</html>
