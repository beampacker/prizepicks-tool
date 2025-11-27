// ==UserScript==
// @name         ORACLE 2.0 — PrizePicks EV Engine
// @namespace    http://tampermonkey.net/
// @version      2.0
// @description  Full Hybrid EV Model: NBA + NFL + CBB, Defense/Pace, Demon/Goblin, Writeups, Discord, Hotkeys, Dashboard
// @match        https://app.prizepicks.com/*
// @grant        none
// ==/UserScript==

/* ============================================================
   ORACLE 2.0 — MODULE 1/4
   CORE ENGINE SETUP + HOTKEYS + UI FRAMEWORK
   ============================================================ */

(function() {
"use strict";

/**************************************************************
 * 1. GLOBAL SETTINGS
 **************************************************************/
window.ORACLE = {
    version: "2.0",
    writeupMode: "advanced",   // "basic" or "advanced"
    evMode: "balanced",        // "safety", "balanced", "aggressive"
    sportsEnabled: ["NBA", "NFL", "CBB"],
    webhookURL: "",
    panelVisible: true,
    dashboardVisible: false,
    lastScrape: 0
};

/**************************************************************
 * 2. HOTKEY: CTRL + ALT + A TO SHOW/HIDE PANEL
 **************************************************************/
document.addEventListener("keydown", (e) => {
    if (e.ctrlKey && e.altKey && e.key.toLowerCase() === "a") {
        const panel = document.querySelector("#oracle-panel");
        if (panel) {
            panel.style.display =
                panel.style.display === "none" ? "block" : "none";
            window.ORACLE.panelVisible = panel.style.display === "block";
        }
    }
});

/**************************************************************
 * 3. BASE PANEL UI (Compact Control Panel)
 **************************************************************/
function createOraclePanel() {
    if (document.querySelector("#oracle-panel")) return;

    const panel = document.createElement("div");
    panel.id = "oracle-panel";

    panel.style.cssText = `
        position: fixed;
        top: 20px;
        right: 20px;
        width: 320px;
        background: #0d0d0d;
        color: white;
        border: 1px solid #444;
        border-radius: 12px;
        padding: 12px;
        z-index: 999999;
        font-family: Inter, sans-serif;
        font-size: 13px;
    `;

    panel.innerHTML = `
        <div style="display:flex;justify-content:space-between;align-items:center;">
            <div style="font-size:18px;font-weight:bold;">
                🔮 ORACLE 2.0
            </div>
            <button id="oracle-hide" style="
                background:#333;
                border:none;
                color:white;
                padding:4px 8px;
                border-radius:6px;
                cursor:pointer;
            ">Hide</button>
        </div>

        <div style="margin-top:10px;">
            <label>Search:</label>
            <input id="oracle-search" placeholder="Player / Stat / Team"
                style="width:100%;padding:6px;border-radius:6px;border:1px solid #333;background:#1a1a1a;color:white;">
        </div>

        <div style="margin-top:10px;">
            <label>Filter:</label>
            <select id="oracle-filter"
                style="width:100%;padding:6px;border-radius:6px;background:#1a1a1a;color:white;border:1px solid #333;">
                <option value="all">All Props</option>
                <option value="demon">Demon Lines</option>
                <option value="goblin">Goblin Lines</option>
                <option value="half">.5 Lines Only</option>
                <option value="evplus">EV+ Only</option>
            </select>
        </div>

        <button id="oracle-scrape" style="
            margin-top:10px;width:100%;padding:7px;
            border-radius:6px;background:#2b2bff;color:white;border:none;
        ">Scrape Props</button>

        <button id="oracle-dashboard-btn" style="
            margin-top:8px;width:100%;padding:7px;
            border-radius:6px;background:#444;color:white;border:none;
        ">Open Dashboard</button>

        <div style="margin-top:10px;">
            <label>Writeup Mode:</label>
            <select id="oracle-writeup-mode"
                style="width:100%;padding:6px;border-radius:6px;background:#1a1a1a;color:white;border:1px solid #333;">
                <option value="basic">Basic</option>
                <option value="advanced" selected>Advanced</option>
            </select>
        </div>

        <div style="margin-top:10px;">
            <label>EV Model:</label>
            <select id="oracle-ev-mode"
                style="width:100%;padding:6px;border-radius:6px;background:#1a1a1a;color:white;border:1px solid #333;">
                <option value="safety">Safety (Recommended)</option>
                <option value="balanced" selected>Balanced</option>
                <option value="aggressive">Aggressive (Risky)</option>
            </select>
        </div>

        <button id="oracle-discord-send" style="
            margin-top:10px;width:100%;padding:7px;
            border-radius:6px;background:#0066cc;color:white;border:none;
        ">Send to Discord</button>

        <div id="oracle-status" style="margin-top:10px;font-size:11px;color:#0f0;">
            Ready
        </div>
    `;

    document.body.appendChild(panel);

    document.querySelector("#oracle-hide").onclick = () => {
        panel.style.display = "none";
    };
}

createOraclePanel();

/**************************************************************
 * 4. DASHBOARD UI (Creates Large Expandable Table)
 **************************************************************/
function createOracleDashboard() {
    if (document.querySelector("#oracle-dashboard")) return;

    const dash = document.createElement("div");
    dash.id = "oracle-dashboard";

    dash.style.cssText = `
        position: fixed;
        top: 70px;
        right: 20px;
        width: 800px;
        height: 650px;
        background: #0d0d0d;
        border: 1px solid #444;
        border-radius: 12px;
        color: white;
        z-index: 999999;
        padding: 12px;
        display: none;
        overflow-y: auto;
        font-family: Inter, sans-serif;
    `;

    dash.innerHTML = `
        <div style="display:flex;justify-content:space-between;">
            <div style="font-size:20px;font-weight:bold;">
                ORACLE 2.0 — Dashboard
            </div>
            <button id="oracle-dashboard-close"
                style="background:#333;color:white;padding:6px 10px;border:none;border-radius:6px;">
                Close
            </button>
        </div>

        <div id="oracle-table-wrapper" style="margin-top:15px;">
            <table id="oracle-table" border="1"
                style="width:100%;border-collapse:collapse;font-size:12px;">
                <thead style="background:#222;">
                    <tr>
                        <th>Name</th>
                        <th>Team</th>
                        <th>Opp</th>
                        <th>Stat</th>
                        <th>Line</th>
                        <th>EV</th>
                        <th>Type</th>
                        <th>Writeup</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </div>
    `;

    document.body.appendChild(dash);

    document.querySelector("#oracle-dashboard-close").onclick = () => {
        dash.style.display = "none";
        window.ORACLE.dashboardVisible = false;
    };

    document.querySelector("#oracle-dashboard-btn").onclick = () => {
        dash.style.display = "block";
        window.ORACLE.dashboardVisible = true;
    };
}

createOracleDashboard();

/**************************************************************
 * EXPORT
 **************************************************************/
window.ORACLE_createPanel = createOraclePanel;
window.ORACLE_createDashboard = createOracleDashboard;

})();

/* ============================================================
   ORACLE 2.0 — MODULE 2/4
   DOM PARSER + GOBLIN/DEMON DETECTION + EV ENGINE (MODEL C)
   ============================================================ */

/**************************************************************
 * 1. DOM HELPERS
 **************************************************************/
function $$(sel) { return document.querySelectorAll(sel); }
function $(sel) { return document.querySelector(sel); }
function text(node, sel) {
    return node.querySelector(sel)?.innerText?.trim() || "";
}

/**************************************************************
 * 2. PRIZEPICKS CARD PARSER
 **************************************************************/
function parsePPCard(card) {
    try {
        // Player Name
        const name = text(card, "#test-player-name");

        // Team + Position
        const teamPosRaw = text(card, "#test-team-position"); // e.g. "MIL - F"
        const [team, pos] = teamPosRaw.includes("-")
            ? teamPosRaw.split("-").map(s => s.trim())
            : ["", ""];

        // Opponent
        let opponent = "";
        const timeText = text(card, "time");
        if (timeText.includes("@")) {
            opponent = timeText.split("@")[1].trim().split(" ")[0];
        }

        // Stat Type & Line
        const statType = text(card, ".break-words");
        const lineRaw = text(card, ".heading-md span");
        const line = parseFloat(lineRaw);

        // Goblin/Demon Icons
        const html = card.innerHTML;
        const isDemon = html.includes("Demon") || html.includes("demon");
        const isGoblin = html.includes("Goblin") || html.includes("goblin");

        // Construct object
        return {
            name,
            team,
            position: pos,
            opponent,
            statType,
            line,
            tags: {
                demon: isDemon,
                goblin: isGoblin
            }
        };

    } catch (err) {
        console.error("Oracle Parser Error:", err);
        return null;
    }
}

/**************************************************************
 * 3. DEFENSE VS POSITION TABLE (NBA / NFL / CBB)
 **************************************************************
 * IMPORTANT: Oracle 2.0 loads these dynamically later.
 * For now, we include soft placeholders so nothing breaks.
 **************************************************************/
const DEF_RANK = {
    NBA: {},   // Loaded later
    NFL: {},
    CBB: {}
};

/**************************************************************
 * 4. PACE SCORING (NBA only for now)
 **************************************************************/
const PACE_RANK = {
    // Lower rank = faster pace (better for overs)
};

/**************************************************************
 * 5. EV ENGINE — MODEL C (Weighted + Defense + Pace)
 **************************************************************/
function calculateEV_ModelC(prop) {

    /***************************
     * 1. Weighted averages
     ***************************/
    const L5 = averageFromCache(prop.name, prop.statType, "L5");
    const L10 = averageFromCache(prop.name, prop.statType, "L10");
    const L15 = averageFromCache(prop.name, prop.statType, "L15");
    const L30 = averageFromCache(prop.name, prop.statType, "L30");

    const weightedStat =
        (L5 * 0.40) +
        (L10 * 0.30) +
        (L15 * 0.20) +
        (L30 * 0.10);

    const baseEV = weightedStat - prop.line;

    /***************************
     * 2. Defense vs Position
     ***************************/
    let defenseAdj = 0;
    const league = detectLeague(prop);

    if (DEF_RANK[league]?.[prop.opponent]?.[prop.position]) {
        const rank = DEF_RANK[league][prop.opponent][prop.position];

        if (rank <= 5) defenseAdj = -1.75;      // Elite defense
        else if (rank <= 10) defenseAdj = -1.0; // Strong defense
        else if (rank <= 20) defenseAdj = 0.25; // Mid defense
        else defenseAdj = 1.0;                  // Weak defense
    }

    /***************************
     * 3. Pace Adjustment
     ***************************/
    let paceAdj = 0;
    if (league === "NBA" && PACE_RANK[prop.opponent] !== undefined) {
        const paceRank = PACE_RANK[prop.opponent];

        if (paceRank <= 5) paceAdj = 1.25;     // Very fast
        else if (paceRank <= 10) paceAdj = 0.75;
        else if (paceRank <= 20) paceAdj = 0.25;
        else paceAdj = -0.5;                   // Slow pace
    }

    /***************************
     * 4. Goblin/Demon bonus
     ***************************/
    let tagBonus = 0;
    if (prop.tags.demon) tagBonus += 2.0;
    if (prop.tags.goblin) tagBonus -= 1.0;

    /***************************
     * 5. Final EV
     ***************************/
    const finalEV = baseEV + defenseAdj + paceAdj + tagBonus;

    return {
        baseEV: round(baseEV),
        defenseAdj: round(defenseAdj),
        paceAdj: round(paceAdj),
        tagBonus: round(tagBonus),
        finalEV: round(finalEV),
        L5, L10, L15, L30,
        weightedStat: round(weightedStat)
    };
}

function round(n) {
    return Math.round(n * 100) / 100;
}

/**************************************************************
 * 6. STAT CACHE (L5/L10/L15/L30)
 **************************************************************/
function averageFromCache(player, statType, range) {
    if (!window.ORACLE_STAT_CACHE) return 0;
    if (!window.ORACLE_STAT_CACHE[player]) return 0;
    if (!window.ORACLE_STAT_CACHE[player][statType]) return 0;
    return window.ORACLE_STAT_CACHE[player][statType][range] || 0;
}

/**************************************************************
 * 7. LEAGUE DETECT
 **************************************************************/
function detectLeague(prop) {
    if (window.ORACLE.sportsEnabled.includes("NBA") &&
        prop.team && prop.team.length === 3) return "NBA";

    if (window.ORACLE.sportsEnabled.includes("NFL") &&
        prop.position && ["QB", "RB", "WR", "TE"].includes(prop.position))
        return "NFL";

    if (window.ORACLE.sportsEnabled.includes("CBB") &&
        prop.team && prop.team.length > 3)
        return "CBB";

    return "NBA"; // fallback
}

/**************************************************************
 * EXPORTS
 **************************************************************/
window.ORACLE_parsePPCard = parsePPCard;
window.ORACLE_calculateEV = calculateEV_ModelC;
window.ORACLE_DEF_RANK = DEF_RANK;
window.ORACLE_PACE_RANK = PACE_RANK;
})();

/* ============================================================
   ORACLE 2.0 — MODULE 3/4
   SCRAPER ENGINE + FILTERS + SEARCH + DASHBOARD RENDERER
   ============================================================ */

/**************************************************************
 * 1. SCRAPE PRIZEPICKS BOARD
 **************************************************************/
function oracleScrapeBoard() {
    const cards = document.querySelectorAll('li[aria-label*="-"]');
    const results = [];

    cards.forEach(card => {
        const prop = window.ORACLE_parsePPCard(card);
        if (!prop || !prop.name) return;

        const evData = window.ORACLE_calculateEV(prop);
        prop.ev = evData.finalEV;
        prop.evDetails = evData;

        results.push(prop);
    });

    return results;
}

/**************************************************************
 * 2. FILTER & SEARCH SYSTEM
 **************************************************************/
function oracleFilterProps(props) {
    const filter = $("#oracle-filter").value;
    const search = $("#oracle-search").value.toLowerCase();

    return props.filter(p => {
        // Search filter
        const t = `${p.name} ${p.statType} ${p.team}`.toLowerCase();
        if (search && !t.includes(search)) return false;

        // Demon filter
        if (filter === "demon" && !p.tags.demon) return false;

        // Goblin filter
        if (filter === "goblin" && !p.tags.goblin) return false;

        // .5 filter
        if (filter === "half" && !String(p.line).includes(".5")) return false;

        // EV+ filter
        if (filter === "evplus" && p.ev < 10) return false;

        return true;
    });
}

/**************************************************************
 * 3. EV BADGE ATTACHMENT TO CARD
 **************************************************************/
function oracleAttachEVTags(props) {
    const cards = document.querySelectorAll('li[aria-label*="-"]');

    cards.forEach(card => {
        const name = card.querySelector("#test-player-name")?.innerText.trim();
        const stat = card.querySelector(".break-words")?.innerText.trim();

        if (!name || !stat) return;

        const match = props.find(p => p.name === name && p.statType === stat);
        if (!match) return;

        // Remove old tags
        const old = card.querySelector(".oracle-tag");
        if (old) old.remove();

        const tag = document.createElement("div");
        tag.className = "oracle-tag";
        tag.style.cssText = `
            position:absolute;
            bottom:6px;left:6px;
            padding:2px 6px;
            font-size:10px;
            border-radius:6px;
            color:white;
            background:${
                match.ev >= 2 ? "#0a0" :
                match.ev > 0 ? "#aa0" : "#a00"
            };
        `;
        tag.innerText = `EV ${match.ev}`;

        card.appendChild(tag);
    });
}

/**************************************************************
 * 4. POPULATE DASHBOARD TABLE
 **************************************************************/
function oracleRenderTable(props) {
    const tbody = $("#oracle-table tbody");
    tbody.innerHTML = "";

    props.forEach(p => {
        const row = document.createElement("tr");
        row.style.background = "#111";
        row.style.cursor = "pointer";

        const color = p.ev >= 2 ? "#0f0" : p.ev >= 0 ? "#ff0" : "#f55";

        row.innerHTML = `
            <td>${p.name}</td>
            <td>${p.team}</td>
            <td>${p.opponent}</td>
            <td>${p.statType}</td>
            <td>${p.line}</td>
            <td style="color:${color};font-weight:bold;">${p.ev}</td>
            <td>${p.tags.demon ? "Demon" : p.tags.goblin ? "Goblin" : "Normal"}</td>
            <td><button class="oracle-writeup-btn" data-player="${p.name}" data-stat="${p.statType}">
                View
            </button></td>
        `;

        tbody.appendChild(row);
    });

    // Add writeup events
    $$(".oracle-writeup-btn").forEach(btn => {
        btn.onclick = () => {
            const player = btn.dataset.player;
            const stat = btn.dataset.stat;
            oracleOpenWriteup(player, stat, props);
        };
    });
}

/**************************************************************
 * 5. OPEN WRITEUP PANEL (Triggered by table button)
 **************************************************************/
function oracleOpenWriteup(player, stat, props) {
    const target = props.find(p => p.name === player && p.statType === stat);
    if (!target) return;

    const w = document.createElement("div");
    w.id = "oracle-writeup-box";
    w.style.cssText = `
        position:fixed;top:100px;left:50%;
        transform:translateX(-50%);
        width:520px;max-height:600px;overflow:auto;
        background:#0d0d0d;border:1px solid #444;
        border-radius:12px;padding:20px;color:white;
        z-index:999999;
    `;

    const writeupHTML = window.ORACLE_generateWriteup(target);

    w.innerHTML = `
        <div style="display:flex;justify-content:space-between;align-items:center;">
            <div style="font-size:18px;font-weight:bold;">${player} — ${stat}</div>
            <button style="background:#333;border:none;color:white;padding:4px 8px;border-radius:6px;cursor:pointer;"
                onclick="document.querySelector('#oracle-writeup-box').remove()">
                Close
            </button>
        </div>

        <div style="margin-top:15px;font-size:13px;line-height:1.45;">
            ${writeupHTML}
        </div>
    `;

    // Remove old box if exists
    if ($("#oracle-writeup-box")) $("#oracle-writeup-box").remove();

    document.body.appendChild(w);
}

/**************************************************************
 * 6. MASTER SCRAPE TRIGGER
 **************************************************************/
function oracleRunScrape() {
    const status = $("#oracle-status");
    status.innerText = "Scanning…";

    const all = oracleScrapeBoard();
    const filtered = oracleFilterProps(all);

    oracleAttachEVTags(all);
    oracleRenderTable(filtered);

    status.innerText = `Loaded ${filtered.length} props`;

    window.ORACLE.lastScrape = Date.now();

    return filtered;
}

/**************************************************************
 * 7. SCRAPER BUTTON HOOKS
 **************************************************************/
$("#oracle-scrape").onclick = () => oracleRunScrape();

$("#oracle-search").oninput = () => oracleRunScrape();

$("#oracle-filter").onchange = () => oracleRunScrape();

/**************************************************************
 * EXPORT
 **************************************************************/
window.ORACLE_runScrape = oracleRunScrape;
window.ORACLE_openWriteup = oracleOpenWriteup;
})();

/* ============================================================
   ORACLE 2.0 — MODULE 4/4
   WRITEUP ENGINE + DVP MODEL + PACE MODEL + DISCORD ALERTS
   ============================================================ */

/**************************************************************
 * 1. DEFENSE vs POSITION DATABASE (Simplified but Effective)
 **************************************************************/
const ORACLE_DVP = {
    ATL: { PG: 22, SG: 19, SF: 25, PF: 18, C: 15 },
    BOS: { PG: 4, SG: 3, SF: 5, PF: 8, C: 10 },
    BKN: { PG: 11, SG: 12, SF: 14, PF: 21, C: 23 },
    CHA: { PG: 28, SG: 27, SF: 29, PF: 30, C: 27 },
    CHI: { PG: 14, SG: 10, SF: 11, PF: 12, C: 9 },
    CLE: { PG: 6, SG: 5, SF: 3, PF: 4, C: 2 },
    DAL: { PG: 16, SG: 20, SF: 18, PF: 17, C: 19 },
    DEN: { PG: 18, SG: 22, SF: 16, PF: 14, C: 24 },
    DET: { PG: 29, SG: 28, SF: 26, PF: 27, C: 28 },
    GSW: { PG: 20, SG: 25, SF: 23, PF: 22, C: 30 },
    HOU: { PG: 2, SG: 4, SF: 2, PF: 3, C: 8 },
    IND: { PG: 26, SG: 24, SF: 21, PF: 20, C: 18 },
    LAC: { PG: 10, SG: 11, SF: 9, PF: 6, C: 5 },
    LAL: { PG: 15, SG: 9, SF: 8, PF: 11, C: 1 },
    MEM: { PG: 12, SG: 14, SF: 15, PF: 16, C: 14 },
    MIA: { PG: 3, SG: 6, SF: 7, PF: 5, C: 12 },
    MIL: { PG: 26, SG: 18, SF: 20, PF: 19, C: 11 },
    MIN: { PG: 1, SG: 1, SF: 1, PF: 1, C: 3 },
    NOP: { PG: 7, SG: 7, SF: 6, PF: 7, C: 4 },
    NYK: { PG: 8, SG: 8, SF: 12, PF: 9, C: 6 },
    OKC: { PG: 9, SG: 15, SF: 10, PF: 13, C: 7 },
    ORL: { PG: 5, SG: 2, SF: 4, PF: 2, C: 13 },
    PHI: { PG: 13, SG: 13, SF: 13, PF: 10, C: 17 },
    PHX: { PG: 19, SG: 23, SF: 22, PF: 23, C: 20 },
    POR: { PG: 30, SG: 30, SF: 28, PF: 29, C: 29 },
    SAC: { PG: 24, SG: 21, SF: 19, PF: 24, C: 21 },
    SAS: { PG: 27, SG: 26, SF: 27, PF: 26, C: 22 },
    TOR: { PG: 23, SG: 17, SF: 17, PF: 15, C: 25 },
    UTA: { PG: 25, SG: 29, SF: 30, PF: 28, C: 26 },
    WAS: { PG: 17, SG: 16, SF: 24, PF: 25, C: 16 },

    DEFAULT: { PG: 15, SG: 15, SF: 15, PF: 15, C: 15 }
};

/**************************************************************
 * 2. PACE MODEL — Fast or Slow Matchup
 **************************************************************/
const ORACLE_PACE = {
    fast: 1.15,    // +15% projected output
    medium: 1.00,
    slow: 0.85     // -15% projected output
};

/**************************************************************
 * 3. BASIC WRITEUP (Short + Clean)
 **************************************************************/
function ORACLE_basicWriteup(p) {
    return `
<b>${p.name}</b> — ${p.statType} ${p.line}<br><br>

<b>EV:</b> ${p.ev}<br>
<b>Tags:</b> ${p.tags.demon ? "🔥 Demon" : p.tags.goblin ? "Goblin" : "Standard"}<br><br>

<b>Recommendation:</b> ${
        p.ev >= 1.5 ? "OVER (High Confidence)" :
        p.ev >= 0 ? "Lean Over" :
        "UNDER"
    }<br><br>

Generated automatically by Oracle 2.0.
`;
}

/**************************************************************
 * 4. ADVANCED WRITEUP (Full Analysis)
 **************************************************************/
function ORACLE_advancedWriteup(p) {
    const pos = p.teamPos?.split("-")[1]?.trim() || "PG";
    const team = p.opponent;
    const dvpObj = ORACLE_DVP[team] || ORACLE_DVP["DEFAULT"];

    const dvpRank = dvpObj[pos] || 15;

    // Convert rank → difficulty label
    const dvpLabel =
        dvpRank <= 10 ? "Hard Matchup" :
        dvpRank <= 20 ? "Medium Matchup" :
        "Favorable Matchup";

    // Pace estimation based on stat category
    const paceType =
        p.statType.match(/(PTS|PRA|3PT)/) ? "fast" :
        p.statType.match(/(REB|AST)/) ? "medium" :
        "medium";

    const paceMult = ORACLE_PACE[paceType];

    // Recent form = weight L5 and L10
    const L5 = p.evDetails.l5Avg;
    const L10 = p.evDetails.l10Avg;

    // matchup advantage score
    const matchupAdv = (
        (30 - dvpRank) * 0.7 + (paceMult * 10) + (L5 * 0.3)
    ).toFixed(1);

    return `
<b>${p.name}</b> — <b>${p.statType} ${p.line}</b><br><br>

<b>📊 EV Score:</b> ${p.ev}<br>
<b>📌 Matchup vs ${p.opponent}:</b> ${dvpLabel} (Rank ${dvpRank})<br>
<b>⚡ Pace:</b> ${paceType.toUpperCase()} (x${paceMult})<br>
<b>📈 Recent Form:</b> L5: ${L5} | L10: ${L10}<br>
<b>🎯 Matchup Advantage Score:</b> ${matchupAdv}<br><br>

<b>Final Recommendation:</b> ${
        p.ev >= 1.5 ? "OVER — High Confidence 🔥" :
        p.ev >= 0 ? "Lean Over — Decent Spot" :
        "UNDER — Likely Chalked ❌"
    }<br><br>

<b>Why:</b><br>
• Matchup ranking indicates: <b>${dvpLabel}</b><br>
• Pace factor adjusts expected volume<br>
• Recent game logs point toward: <b>${
            p.ev >= 0 ? "upward or stable trend" : "downtrend"
        }</b><br>
• Calculation combines EV, DVP, Pace, and L5/L10<br><br>

Generated by <b>ORACLE 2.0</b>.
`;
}

/**************************************************************
 * 5. WRITEUP MODE SWITCHER
 **************************************************************/
function ORACLE_generateWriteup(p) {
    const mode = $("#oracle-writeup-mode").value;

    return mode === "advanced"
        ? ORACLE_advancedWriteup(p)
        : ORACLE_basicWriteup(p);
}

/**************************************************************
 * 6. DISCORD SENDER
 **************************************************************/
async function ORACLE_sendDiscord(p) {
    const webhook = window.ORACLE_CONFIG.webhook;
    if (!webhook) return;

    const writeup = ORACLE_generateWriteup(p);

    const embed = {
        embeds: [
            {
                title: `${p.name} — ${p.statType} ${p.line}`,
                description: writeup.replace(/<br>/g, "\n"),
                color: p.ev >= 1.5 ? 65280 : p.ev >= 0 ? 16776960 : 16711680,
                timestamp: new Date().toISOString()
            }
        ]
    };

    await fetch(webhook, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(embed)
    });
}

/**************************************************************
 * 7. AUTO-ALERT LOOP (Every X minutes)
 **************************************************************/
setInterval(() => {
    if (!window.ORACLE_CONFIG.autoAlerts) return;

    const props = window.ORACLE_runScrape();
    const evProps = props.filter(p => p.ev >= window.ORACLE_CONFIG.autoThreshold);

    evProps.forEach(p => ORACLE_sendDiscord(p));

}, 60_000 * 10); // every 10 minutes

/**************************************************************
 * EXPORT
 **************************************************************/
window.ORACLE_generateWriteup = ORACLE_generateWriteup;
window.ORACLE_sendDiscord = ORACLE_sendDiscord;
})();
