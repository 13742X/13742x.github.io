# Steven Garner

Entrepreneur | Researcher | Inventor | Whitepapers & Patents| Author

[Email](mailto:13742x@gmail.com) • [GitHub](https://github.com/13742x) • [LinkedIn](https://www.linkedin.com/in/steven-garner/) • [Google Scholar](https://scholar.google.com/citations?user=JKIrY4IAAAAJ&hl=en)

---

## Filter Publications

<button onclick="show('all')">All</button>
<button onclick="show('granted')">Granted Patents</button>
<button onclick="show('pending')">Pending Patents</button>
<button onclick="show('whitepaper')">White Papers</button>
<button onclick="show('author')">Author</button>

<div id="pub-grid"></div>

<style>
  #pub-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.2rem; margin-top: 1rem; }
  .publication { border-radius: 12px; padding: 1rem; box-shadow: 0 2px 6px rgba(0,0,0,0.1); transition: transform 0.2s; }
  .publication:hover { transform: scale(1.03); }
  .publication.granted { background-color: #cce5ff; }
  .publication.pending { background-color: #e2e3e5; }
  .publication.whitepaper { background-color: #d4edda; }
  .publication.author { background-color: #fff3cd; }
</style>

<script>
const PATENTS = "https://patents.google.com/patent/";
const REPO    = "https://github.com/13742X/publications";
const BLOB    = REPO + "/blob/";
const MAIN    = BLOB + "main/";
const RAW     = "https://raw.githubusercontent.com/13742X/publications/refs/heads/main/";
const GDOCS   = "https://docs.google.com/document/d/";

// category|year|kind|link text|title|url   (one publication per line)
const CSV = `
whitepaper|2026|Essay|PDF|Coding Is a Temporary Phase: The Rise of AI-Native Software.|${BLOB}670e4e58815524b9b66acf72527b06838d5bf882/2026/2026-Coding-Is-Dead-AI-Native-Wins.pdf
whitepaper|2026|White Paper|PDF|AI and the Groundhog Day Problem.|${MAIN}2026/2026-Grounghog-Day-AI.pdf
whitepaper|2026|Essay|MD|How the EU’s Risk Aversion Handed Power to the U.S.|${RAW}2026/2026-How-EUs-Risk-Aversion-Handed-Power-To-The-US
whitepaper|2026|White Paper|PDF|No Server Exchange of Value Credits. A third paradigm addressing the problems with Bitcoin and Fiat Currencies.|${MAIN}2026/2026-No-Server-Exchange-of-Value-Credits-(VCs)-White-Paper.pdf
whitepaper|2026|White Paper|PDF|The Sovereign Ledger: An Autonomous Marketplace for AI-Generated Training Data and Reasoning Traces.|${MAIN}ai-marketplace-whitepaper-aug-2026.pdf
whitepaper|2026|White Paper|PDF|The Dawn of Embodied Intelligence: How Physical AI and Quantum Computing Will Forge the Path to Superintelligence|${MAIN}2026/2026-Physical-AI-and-Quantum-Computing-Will-Forge-the -Path-to-Superintelligence.pdf
whitepaper|2026|White Paper|PDF|The Case for APM AIM: APM: The End of Tickets How One Person + AI Can Build a Unicorn to Replace Jira|${MAIN}2026/2026-APM-AIM.pdf
whitepaper|2026|White Paper|PDF|Vectorized LLMs: An Iterative Prompt-Inversion Framework for Emergent Model Synthesis|${MAIN}steven-garner-recurssive-llm-vectors-aug-2026.pdf
whitepaper|2026|White Paper|PDF|FIDO2 for SMEs|${MAIN}2026/2026-Why-You-Only-Need-FIDO2.pdf
whitepaper|2025|White Paper|PDF|Distributed Sovereign Configuration Protocol (DSCP); A Parity-Based, Rolling-Key Architecture for Ransomware-Resistant Infrastructure|${BLOB}fcb16132adbe3b1844b54ef06b9f2908ffe03b70/2025/2025-DSCP-Protocol.pdf
whitepaper|2025|White Paper|PDF|The Road to Artificial Superintelligence: A Probabilistic Analysis. This paper explores the progression from Artificial Narrow Intelligence (ANI) to Artificial General Intelligence (AGI) and ultimately to Artificial Superintelligence (ASI). Using Murphy’s Law as a heuristic, we propose a probabilistic model to estimate the timeframe for ASI emergence, assuming|${BLOB}19a6c6629166856d0d65daa95ece97f11911309a/2025/2025-asi.pdf
whitepaper|2025|White Paper|PDF|Shamir’s Secret Sharing (SSS) vs. Binarii Labs Circular Replication Model|${BLOB}a0c7c2321ec3f1ae59a373993f1d52247dc8a975/2025/2025-SSS-Circular-Replication.pdf
whitepaper|2025|White Paper|PDF|AI-Driven Optimization of Data Prompting and Extraction from Very Large Databases|${BLOB}cc951bc4efa31cc055c33abf823bd955ffa01c95/2025/2025-White-Paper-DB-AI.pdf
whitepaper|2025|White Paper|PDF|AI Driven Dynamic Indexing for Unstructured Data Storage|${BLOB}75dbd89b521b7e399bfe4ad991f76f968733ea91/2025/White-Paper-AI-DRIVEN-DYNAMIC-INDEXING-FOR-UNSTRUCTURED-DATA-STORAGE.pdf
whitepaper|2025|White Paper|PDF|Use Case for Military and Defence and DSM Fragmentation|${MAIN}2025/2025-White-Paper-Military-Use-Case-For-Fragmentation.pdf
whitepaper|2024|White Paper|WWW|Sharding Files for Redundancy, Security, and Privacy: The Shard Share Protocol|https://drive.google.com/file/d/1ADT3dGgQY-jVuIqJ94dPnKG3uXOUMjk_/view
whitepaper|2023|White Paper|PDF|Collective Investment Scheme Fund Administration and Management using Modular Blockchains and Tokenization|${BLOB}c3c42a2d25cc2f6c6487f356f90dbe4d9e880d19/2023/2023-CIS-Admin-White-Paper.pdf
whitepaper|2022|White Paper|WWW|Unus Protocol - Unique Federated Digital Identification Protocol for the Risk Assessment of Natural and Unnatural Counterparty Actors|${GDOCS}e/2PACX-1vTYEJe181NQG0Fk3GzQWamRbMHfHxLsRNk8PaZFWSQbc1jhcxtx7B4fFflT1PFUgOLADmgp6lXdhdvt/pub
whitepaper|2021|White Paper|WWW|Double Entry Contract (DEC) Accounting on a Distributed Accounting Ledger|https://accdefi.com/accdefiwhitepaper.html
granted|2025|Granted Patent|US12468833B2|Digital storage and data transport system using file fragments assigned to data storage packets|${PATENTS}US12468833B2/en
granted|2023|Granted Patent|US11604888B2|Digital storage and data transport system|${PATENTS}US11604888B2/en
pending|2025|Pending Patent|US18438646|Authenticating videos using AI and blockchain technologies|${PATENTS}US20250259431A1/en
author|2026|Author|Q Day Manifesto|Human To AI Transition Plan For 2027|https://www.amazon.co.uk/dp/B0HX83M1CD
whitepaper|2019|White Paper|WWW|chainKey: A Trading Venue utilizing a Pseudo Deterministic Holistic Decentralized Identification System and Zero Knowledge Cold Storage|${GDOCS}18IngvlgA_noR6FTFOEp0nq4o1roUQwd3J-LJdSns9-I/
`;

function show(filter) {
  let html = "";
  for (const line of CSV.trim().split("\n")) {
    const [category, year, kind, link, title, url] = line.split("|");
    if (filter !== "all" && filter !== category) continue;
    html += `<div class="publication ${category}">
      <strong>${year} | ${kind}</strong>
      <p><em>${title}</em></p>
      <p><a href="${url}" target="_blank">${link}</a></p>
    </div>`;
  }
  document.getElementById("pub-grid").innerHTML = html;
}

show("all");
</script>
