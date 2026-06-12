# 🧪 Chemistry & Biology — Visual Explainers

> SVG diagrams for molecular structures, cell anatomy, DNA, and evolution.

---

## 1. Chemical Bonding — Ionic vs. Covalent

<svg width="650" height="260" xmlns="http://www.w3.org/2000/svg">
  <rect width="650" height="260" fill="#f5f5f5" rx="10"/>
  <text x="325" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#333">IONIC vs COVALENT BONDING</text>
  
  <!-- Ionic Bond -->
  <rect x="20" y="40" width="290" height="200" fill="#e3f2fd" rx="8" stroke="#1565c0" stroke-width="1.5"/>
  <text x="165" y="62" text-anchor="middle" font-weight="bold" font-size="12" fill="#1565c0">IONIC BOND (NaCl)</text>
  
  <!-- Na losing electron -->
  <circle cx="80" cy="130" r="28" fill="none" stroke="#ff6f00" stroke-width="2"/>
  <text x="80" y="135" text-anchor="middle" font-size="12" fill="#ff6f00" font-weight="bold">Na</text>
  <circle cx="108" cy="110" r="6" fill="#ff6f00"/>
  <text x="108" y="113" text-anchor="middle" font-size="7" fill="white">e⁻</text>
  
  <!-- Arrow -->
  <path d="M115,110 C130,90 160,90 180,110" stroke="#c62828" stroke-width="1.5" fill="none" marker-end="url(#redarrow)"/>
  <text x="150" y="85" text-anchor="middle" font-size="8" fill="#c62828">transfer</text>
  
  <!-- Cl gaining electron -->
  <circle cx="220" cy="130" r="30" fill="none" stroke="#2e7d32" stroke-width="2"/>
  <text x="220" y="135" text-anchor="middle" font-size="12" fill="#2e7d32" font-weight="bold">Cl</text>
  <circle cx="192" cy="110" r="6" fill="#ff6f00"/>
  <text x="192" y="113" text-anchor="middle" font-size="7" fill="white">e⁻</text>
  
  <!-- Result -->
  <text x="80" y="185" text-anchor="middle" font-size="10" fill="#ff6f00">Na⁺</text>
  <text x="220" y="185" text-anchor="middle" font-size="10" fill="#2e7d32">Cl⁻</text>
  <text x="150" y="185" text-anchor="middle" font-size="14" fill="#c62828">⟷</text>
  <text x="150" y="175" text-anchor="middle" font-size="8" fill="#666">electrostatic</text>
  
  <text x="165" y="215" text-anchor="middle" font-size="9" fill="#555">Electron TRANSFERRED →</text>
  <text x="165" y="230" text-anchor="middle" font-size="9" fill="#555">opposites attract (Coulomb)</text>
  
  <!-- Covalent Bond -->
  <rect x="330" y="40" width="300" height="200" fill="#e8f5e9" rx="8" stroke="#2e7d32" stroke-width="1.5"/>
  <text x="480" y="62" text-anchor="middle" font-weight="bold" font-size="12" fill="#2e7d32">COVALENT BOND (H₂O)</text>
  
  <!-- O atom -->
  <circle cx="480" cy="125" r="25" fill="none" stroke="#c62828" stroke-width="2"/>
  <text x="480" y="130" text-anchor="middle" font-size="12" fill="#c62828" font-weight="bold">O</text>
  
  <!-- H atoms -->
  <circle cx="420" cy="165" r="16" fill="none" stroke="#1565c0" stroke-width="2"/>
  <text x="420" y="170" text-anchor="middle" font-size="11" fill="#1565c0" font-weight="bold">H</text>
  
  <circle cx="540" cy="165" r="16" fill="none" stroke="#1565c0" stroke-width="2"/>
  <text x="540" y="170" text-anchor="middle" font-size="11" fill="#1565c0" font-weight="bold">H</text>
  
  <!-- Shared electron pairs -->
  <ellipse cx="448" cy="147" rx="12" ry="6" fill="#ffcc80" opacity="0.6" stroke="#ff8f00" stroke-width="1"/>
  <circle cx="444" cy="147" r="3" fill="#c62828"/>
  <circle cx="452" cy="147" r="3" fill="#1565c0"/>
  
  <ellipse cx="512" cy="147" rx="12" ry="6" fill="#ffcc80" opacity="0.6" stroke="#ff8f00" stroke-width="1"/>
  <circle cx="508" cy="147" r="3" fill="#c62828"/>
  <circle cx="516" cy="147" r="3" fill="#1565c0"/>
  
  <!-- Angle label -->
  <text x="480" y="200" text-anchor="middle" font-size="9" fill="#555">104.5° bond angle</text>
  
  <text x="480" y="220" text-anchor="middle" font-size="9" fill="#555">Electrons SHARED →</text>
  <text x="480" y="233" text-anchor="middle" font-size="9" fill="#555">overlap = lower energy</text>
  
  <defs>
    <marker id="redarrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#c62828"/>
    </marker>
  </defs>
</svg>

→ Deep dive: [Physical Chemistry](../02_Chemistry/01_Physical_Chemistry.md)

---

## 2. The Eukaryotic Cell

<svg width="700" height="500" xmlns="http://www.w3.org/2000/svg">
  <rect width="700" height="500" fill="#f0f8ff" rx="10"/>
  <text x="350" y="25" text-anchor="middle" font-weight="bold" font-size="15" fill="#1a237e">EUKARYOTIC ANIMAL CELL</text>
  
  <!-- Cell membrane -->
  <ellipse cx="350" cy="270" rx="310" ry="210" fill="#e8eaf6" stroke="#3f51b5" stroke-width="3"/>
  <text x="350" y="485" text-anchor="middle" font-size="10" fill="#3f51b5">← Cell Membrane (lipid bilayer + proteins) →</text>
  
  <!-- Nucleus -->
  <ellipse cx="350" cy="240" rx="90" ry="75" fill="#fff9c4" stroke="#f57f17" stroke-width="2.5"/>
  <ellipse cx="350" cy="240" rx="86" ry="71" fill="none" stroke="#f57f17" stroke-width="1" stroke-dasharray="4,3"/>
  <text x="350" y="215" text-anchor="middle" font-weight="bold" font-size="11" fill="#e65100">NUCLEUS</text>
  <text x="350" y="232" text-anchor="middle" font-size="9" fill="#555">DNA + transcription</text>
  <!-- Nucleolus -->
  <circle cx="365" cy="260" r="18" fill="#ffcc80" stroke="#e65100" stroke-width="1.5"/>
  <text x="365" y="264" text-anchor="middle" font-size="7" fill="#333">nucleolus</text>
  <!-- Chromatin squiggles -->
  <path d="M300,235 Q310,220 320,235 Q330,250 340,235" stroke="#5d4037" stroke-width="1" fill="none"/>
  <path d="M370,270 Q380,255 390,270" stroke="#5d4037" stroke-width="1" fill="none"/>
  
  <!-- Mitochondria -->
  <ellipse cx="160" cy="180" rx="35" ry="20" fill="#c8e6c9" stroke="#2e7d32" stroke-width="2"/>
  <path d="M130,180 Q140,170 150,180 Q160,190 170,180 Q180,170 190,180" stroke="#2e7d32" stroke-width="1" fill="none"/>
  <text x="160" y="210" text-anchor="middle" font-size="9" fill="#2e7d32" font-weight="bold">Mitochondria</text>
  <text x="160" y="222" text-anchor="middle" font-size="7" fill="#555">ATP powerhouse</text>
  
  <!-- ER (rough) -->
  <path d="M470,150 Q500,140 520,155 Q540,170 520,185 Q500,200 480,190 Q460,180 470,165 Q480,150 500,155" stroke="#7b1fa2" stroke-width="2" fill="#f3e5f5"/>
  <circle cx="475" cy="155" r="3" fill="#7b1fa2"/>
  <circle cx="495" cy="148" r="3" fill="#7b1fa2"/>
  <circle cx="515" cy="160" r="3" fill="#7b1fa2"/>
  <circle cx="510" cy="178" r="3" fill="#7b1fa2"/>
  <circle cx="488" cy="185" r="3" fill="#7b1fa2"/>
  <text x="500" y="210" text-anchor="middle" font-size="9" fill="#7b1fa2" font-weight="bold">Rough ER</text>
  <text x="500" y="222" text-anchor="middle" font-size="7" fill="#555">protein synthesis</text>
  
  <!-- Golgi -->
  <path d="M530,290 Q560,280 580,290" stroke="#00695c" stroke-width="3" fill="none"/>
  <path d="M530,300 Q560,290 580,300" stroke="#00695c" stroke-width="3" fill="none"/>
  <path d="M530,310 Q560,300 580,310" stroke="#00695c" stroke-width="3" fill="none"/>
  <path d="M530,320 Q560,310 580,320" stroke="#00695c" stroke-width="3" fill="none"/>
  <circle cx="590" cy="295" r="5" fill="#00695c"/>
  <circle cx="595" cy="310" r="4" fill="#00695c"/>
  <text x="555" y="340" text-anchor="middle" font-size="9" fill="#00695c" font-weight="bold">Golgi Apparatus</text>
  <text x="555" y="352" text-anchor="middle" font-size="7" fill="#555">sort & ship</text>
  
  <!-- Lysosomes -->
  <circle cx="200" cy="340" r="15" fill="#ffcdd2" stroke="#c62828" stroke-width="1.5"/>
  <text x="200" y="344" text-anchor="middle" font-size="7" fill="#c62828">enzymes</text>
  <text x="200" cy="365" text-anchor="middle" font-size="9" fill="#c62828" font-weight="bold">Lysosome</text>
  <text x="200" y="377" text-anchor="middle" font-size="7" fill="#555">recycling</text>
  
  <!-- Ribosomes (free) -->
  <circle cx="280" cy="380" r="4" fill="#5d4037"/>
  <circle cx="295" cy="370" r="4" fill="#5d4037"/>
  <circle cx="305" cy="385" r="4" fill="#5d4037"/>
  <circle cx="270" cy="395" r="4" fill="#5d4037"/>
  <text x="290" y="415" text-anchor="middle" font-size="8" fill="#5d4037">Free ribosomes</text>
  
  <!-- Cytoskeleton -->
  <line x1="120" y1="300" x2="200" y2="260" stroke="#90a4ae" stroke-width="1" stroke-dasharray="8,4"/>
  <line x1="400" y1="380" x2="500" y2="350" stroke="#90a4ae" stroke-width="1" stroke-dasharray="8,4"/>
  <line x1="150" y1="400" x2="300" y2="330" stroke="#90a4ae" stroke-width="1" stroke-dasharray="8,4"/>
  <text x="130" y="430" font-size="8" fill="#607d8b">Cytoskeleton (microtubules)</text>
  
  <!-- Centrosome -->
  <circle cx="450" cy="380" r="12" fill="none" stroke="#ff6f00" stroke-width="1.5"/>
  <line x1="445" y1="375" x2="455" y2="385" stroke="#ff6f00" stroke-width="1.5"/>
  <line x1="455" y1="375" x2="445" y2="385" stroke="#ff6f00" stroke-width="1.5"/>
  <text x="450" y="400" text-anchor="middle" font-size="8" fill="#ff6f00">Centrosome</text>
  
  <!-- Scale bar -->
  <line x1="580" y1="460" x2="650" y2="460" stroke="#333" stroke-width="2"/>
  <text x="615" y="475" text-anchor="middle" font-size="8" fill="#666">~10 µm</text>
</svg>

**Key Insight:** A cell is a **factory** — each organelle is a specialized department. The nucleus is the "executive office" (DNA instructions); mitochondria are "power plants" (ATP); ER + Golgi are "manufacturing & shipping."

→ Deep dive: [Cell Biology](../03_Biology/01_Cell_Biology.md)

---

## 3. DNA Double Helix — Structure

<svg width="400" height="450" xmlns="http://www.w3.org/2000/svg">
  <rect width="400" height="450" fill="#f8f9fa" rx="10"/>
  <text x="200" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#1a237e">DNA DOUBLE HELIX</text>
  
  <!-- Backbone strands (simplified helix) -->
  <!-- Left strand -->
  <path d="M120,50 C160,80 160,110 120,140 C80,170 80,200 120,230 C160,260 160,290 120,320 C80,350 80,380 120,410" stroke="#1565c0" stroke-width="5" fill="none"/>
  <!-- Right strand -->
  <path d="M280,50 C240,80 240,110 280,140 C320,170 320,200 280,230 C240,260 240,290 280,320 C320,350 320,380 280,410" stroke="#c62828" stroke-width="5" fill="none"/>
  
  <!-- Base pairs (rungs) -->
  <!-- A-T pair -->
  <line x1="135" y1="80" x2="265" y2="80" stroke="#ff8f00" stroke-width="3"/>
  <circle cx="155" cy="80" r="8" fill="#4caf50"/>
  <text x="155" y="84" text-anchor="middle" font-size="8" fill="white" font-weight="bold">A</text>
  <circle cx="245" cy="80" r="8" fill="#ff5722"/>
  <text x="245" y="84" text-anchor="middle" font-size="8" fill="white" font-weight="bold">T</text>
  <text x="200" y="75" text-anchor="middle" font-size="7" fill="#666">2 H-bonds</text>
  
  <!-- G-C pair -->
  <line x1="105" y1="140" x2="295" y2="140" stroke="#ff8f00" stroke-width="3"/>
  <circle cx="130" cy="140" r="8" fill="#2196f3"/>
  <text x="130" y="144" text-anchor="middle" font-size="8" fill="white" font-weight="bold">G</text>
  <circle cx="270" cy="140" r="8" fill="#9c27b0"/>
  <text x="270" y="144" text-anchor="middle" font-size="8" fill="white" font-weight="bold">C</text>
  <text x="200" y="135" text-anchor="middle" font-size="7" fill="#666">3 H-bonds</text>
  
  <!-- T-A pair -->
  <line x1="135" y1="200" x2="265" y2="200" stroke="#ff8f00" stroke-width="3"/>
  <circle cx="155" cy="200" r="8" fill="#ff5722"/>
  <text x="155" y="204" text-anchor="middle" font-size="8" fill="white" font-weight="bold">T</text>
  <circle cx="245" cy="200" r="8" fill="#4caf50"/>
  <text x="245" y="204" text-anchor="middle" font-size="8" fill="white" font-weight="bold">A</text>
  
  <!-- C-G pair -->
  <line x1="105" y1="260" x2="295" y2="260" stroke="#ff8f00" stroke-width="3"/>
  <circle cx="130" cy="260" r="8" fill="#9c27b0"/>
  <text x="130" y="264" text-anchor="middle" font-size="8" fill="white" font-weight="bold">C</text>
  <circle cx="270" cy="260" r="8" fill="#2196f3"/>
  <text x="270" y="264" text-anchor="middle" font-size="8" fill="white" font-weight="bold">G</text>
  
  <!-- A-T pair -->
  <line x1="135" y1="320" x2="265" y2="320" stroke="#ff8f00" stroke-width="3"/>
  <circle cx="155" cy="320" r="8" fill="#4caf50"/>
  <text x="155" y="324" text-anchor="middle" font-size="8" fill="white" font-weight="bold">A</text>
  <circle cx="245" cy="320" r="8" fill="#ff5722"/>
  <text x="245" y="324" text-anchor="middle" font-size="8" fill="white" font-weight="bold">T</text>
  
  <!-- Labels -->
  <text x="60" y="230" text-anchor="middle" font-size="10" fill="#1565c0" transform="rotate(-90,60,230)">5'→3' strand</text>
  <text x="340" y="230" text-anchor="middle" font-size="10" fill="#c62828" transform="rotate(90,340,230)">3'→5' strand</text>
  
  <!-- Legend -->
  <text x="200" y="430" text-anchor="middle" font-size="9" fill="#333">Sugar-phosphate backbone | Base pairs held by hydrogen bonds</text>
  <text x="200" y="445" text-anchor="middle" font-size="9" fill="#666">A pairs with T (2 bonds) | G pairs with C (3 bonds) — Chargaff's rules</text>
</svg>

**Key Insight:** The **complementary pairing** (A-T, G-C) immediately suggests how DNA copies itself — separate the strands, and each serves as a template for the other.

→ Deep dive: [Genetics](../03_Biology/02_Genetics.md)

---

## 4. Evolution — Tree of Life (Simplified)

<svg width="700" height="380" xmlns="http://www.w3.org/2000/svg">
  <rect width="700" height="380" fill="#fafafa" rx="10"/>
  <text x="350" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#333">TREE OF LIFE — Three Domains</text>
  
  <!-- LUCA trunk -->
  <line x1="350" y1="350" x2="350" y2="280" stroke="#5d4037" stroke-width="6"/>
  <circle cx="350" cy="360" r="12" fill="#5d4037"/>
  <text x="350" y="364" text-anchor="middle" font-size="7" fill="white">LUCA</text>
  
  <!-- Branch to Bacteria -->
  <path d="M350,280 Q280,260 180,180" stroke="#4caf50" stroke-width="4" fill="none"/>
  <line x1="180" y1="180" x2="100" y2="100" stroke="#4caf50" stroke-width="2.5"/>
  <line x1="180" y1="180" x2="150" y2="80" stroke="#4caf50" stroke-width="2.5"/>
  <line x1="180" y1="180" x2="200" y2="90" stroke="#4caf50" stroke-width="2.5"/>
  <line x1="180" y1="180" x2="250" y2="110" stroke="#4caf50" stroke-width="2.5"/>
  
  <!-- Bacteria labels -->
  <circle cx="100" cy="100" r="6" fill="#4caf50"/>
  <circle cx="150" cy="80" r="6" fill="#4caf50"/>
  <circle cx="200" cy="90" r="6" fill="#4caf50"/>
  <circle cx="250" cy="110" r="6" fill="#4caf50"/>
  <text x="80" y="85" font-size="8" fill="#2e7d32">E. coli</text>
  <text x="140" y="68" font-size="8" fill="#2e7d32">Cyanobacteria</text>
  <text x="208" y="78" font-size="8" fill="#2e7d32">Firmicutes</text>
  
  <rect x="60" y="40" width="100" height="25" fill="#c8e6c9" rx="5" stroke="#4caf50" stroke-width="1.5"/>
  <text x="110" y="57" text-anchor="middle" font-weight="bold" font-size="11" fill="#2e7d32">BACTERIA</text>
  
  <!-- Branch to Archaea -->
  <path d="M350,280 Q380,250 400,200" stroke="#ff8f00" stroke-width="4" fill="none"/>
  <line x1="400" y1="200" x2="370" y2="120" stroke="#ff8f00" stroke-width="2.5"/>
  <line x1="400" y1="200" x2="420" y2="110" stroke="#ff8f00" stroke-width="2.5"/>
  
  <circle cx="370" cy="120" r="6" fill="#ff8f00"/>
  <circle cx="420" cy="110" r="6" fill="#ff8f00"/>
  <text x="355" y="108" font-size="8" fill="#e65100">Methanogens</text>
  <text x="435" y="98" font-size="8" fill="#e65100">Thermophiles</text>
  
  <rect x="340" y="40" width="100" height="25" fill="#fff3e0" rx="5" stroke="#ff8f00" stroke-width="1.5"/>
  <text x="390" y="57" text-anchor="middle" font-weight="bold" font-size="11" fill="#e65100">ARCHAEA</text>
  
  <!-- Branch to Eukarya -->
  <path d="M350,280 Q420,260 500,200" stroke="#1565c0" stroke-width="4" fill="none"/>
  <line x1="500" y1="200" x2="480" y2="100" stroke="#1565c0" stroke-width="2.5"/>
  <line x1="500" y1="200" x2="530" y2="90" stroke="#1565c0" stroke-width="2.5"/>
  <line x1="500" y1="200" x2="580" y2="100" stroke="#1565c0" stroke-width="2.5"/>
  <line x1="500" y1="200" x2="630" y2="120" stroke="#1565c0" stroke-width="2.5"/>
  
  <circle cx="480" cy="100" r="6" fill="#1565c0"/>
  <circle cx="530" cy="90" r="6" fill="#1565c0"/>
  <circle cx="580" cy="100" r="6" fill="#1565c0"/>
  <circle cx="630" cy="120" r="6" fill="#1565c0"/>
  <text x="468" y="88" font-size="8" fill="#0d47a1">Plants</text>
  <text x="535" y="78" font-size="8" fill="#0d47a1">Fungi</text>
  <text x="590" y="88" font-size="8" fill="#0d47a1">Animals</text>
  <text x="640" y="108" font-size="8" fill="#0d47a1">Protists</text>
  
  <rect x="500" y="40" width="110" height="25" fill="#e3f2fd" rx="5" stroke="#1565c0" stroke-width="1.5"/>
  <text x="555" y="57" text-anchor="middle" font-weight="bold" font-size="11" fill="#1565c0">EUKARYA</text>
  
  <!-- Endosymbiosis annotation -->
  <path d="M200,165 Q300,180 400,195" stroke="#9c27b0" stroke-width="1" fill="none" stroke-dasharray="4,3" marker-end="url(#purplearrow)"/>
  <text x="300" y="175" text-anchor="middle" font-size="7" fill="#9c27b0">endosymbiosis →</text>
  <text x="300" y="185" text-anchor="middle" font-size="7" fill="#9c27b0">mitochondria from bacteria</text>
  
  <!-- Time axis -->
  <text x="350" y="375" text-anchor="middle" font-size="9" fill="#666">~3.5–4 billion years ago (single ancestor → all life)</text>
  
  <defs>
    <marker id="purplearrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#9c27b0"/>
    </marker>
  </defs>
</svg>

**Key Insight:** All known life shares **one** ancestor (LUCA). The three domains diverged early; eukaryotes acquired mitochondria from bacteria via **endosymbiosis** — a merger, not a gradual evolution.

→ Deep dive: [Evolution](../03_Biology/03_Evolution.md), [Cell Biology](../03_Biology/01_Cell_Biology.md)

---

## 5. The Neuron — Signal Transmission

<svg width="700" height="250" xmlns="http://www.w3.org/2000/svg">
  <rect width="700" height="250" fill="#fafafa" rx="10"/>
  <text x="350" y="20" text-anchor="middle" font-weight="bold" font-size="13" fill="#333">THE NEURON — Signal Direction →</text>
  
  <!-- Dendrites -->
  <line x1="30" y1="100" x2="80" y2="120" stroke="#7b1fa2" stroke-width="2"/>
  <line x1="30" y1="130" x2="80" y2="125" stroke="#7b1fa2" stroke-width="2"/>
  <line x1="30" y1="160" x2="80" y2="140" stroke="#7b1fa2" stroke-width="2"/>
  <line x1="50" y1="80" x2="85" y2="115" stroke="#7b1fa2" stroke-width="1.5"/>
  <line x1="50" y1="175" x2="85" y2="145" stroke="#7b1fa2" stroke-width="1.5"/>
  <text x="40" y="200" text-anchor="middle" font-size="9" fill="#7b1fa2" font-weight="bold">Dendrites</text>
  <text x="40" y="215" text-anchor="middle" font-size="8" fill="#555">(receive input)</text>
  
  <!-- Cell body (soma) -->
  <circle cx="120" cy="130" r="35" fill="#e1bee7" stroke="#7b1fa2" stroke-width="2"/>
  <circle cx="120" cy="125" r="12" fill="#4a148c" opacity="0.5"/>
  <text x="120" y="129" text-anchor="middle" font-size="7" fill="white">nucleus</text>
  <text x="120" y="180" text-anchor="middle" font-size="9" fill="#7b1fa2" font-weight="bold">Cell Body</text>
  <text x="120" y="195" text-anchor="middle" font-size="8" fill="#555">(integration)</text>
  
  <!-- Axon hillock -->
  <path d="M155,130 L180,130" stroke="#333" stroke-width="3"/>
  
  <!-- Axon with myelin sheaths -->
  <line x1="180" y1="130" x2="540" y2="130" stroke="#ffcc80" stroke-width="4"/>
  
  <!-- Myelin sheaths -->
  <rect x="195" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  <rect x="255" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  <rect x="315" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  <rect x="375" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  <rect x="435" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  <rect x="495" y="115" width="40" height="30" fill="#ffab40" rx="12" stroke="#e65100" stroke-width="1"/>
  
  <!-- Nodes of Ranvier labels -->
  <text x="247" y="108" text-anchor="middle" font-size="6" fill="#e65100">node</text>
  <text x="307" y="108" text-anchor="middle" font-size="6" fill="#e65100">node</text>
  
  <text x="360" y="165" text-anchor="middle" font-size="9" fill="#e65100" font-weight="bold">Myelin Sheath</text>
  <text x="360" y="180" text-anchor="middle" font-size="8" fill="#555">(insulator — speeds signal)</text>
  
  <text x="360" y="75" text-anchor="middle" font-size="9" fill="#333" font-weight="bold">AXON</text>
  <text x="360" y="90" text-anchor="middle" font-size="8" fill="#555">(signal travels at up to 120 m/s)</text>
  
  <!-- Axon terminals -->
  <line x1="540" y1="130" x2="570" y2="110" stroke="#c62828" stroke-width="2"/>
  <line x1="540" y1="130" x2="570" y2="130" stroke="#c62828" stroke-width="2"/>
  <line x1="540" y1="130" x2="570" y2="150" stroke="#c62828" stroke-width="2"/>
  <circle cx="580" cy="110" r="8" fill="#ef5350"/>
  <circle cx="580" cy="130" r="8" fill="#ef5350"/>
  <circle cx="580" cy="150" r="8" fill="#ef5350"/>
  
  <text x="610" y="130" font-size="9" fill="#c62828" font-weight="bold">Terminals</text>
  <text x="610" y="145" font-size="8" fill="#555">(release</text>
  <text x="610" y="157" font-size="8" fill="#555">neurotrans.)</text>
  
  <!-- Direction arrow -->
  <line x1="100" y1="235" x2="600" y2="235" stroke="#333" stroke-width="1.5" marker-end="url(#blackarrow)"/>
  <text x="350" y="248" text-anchor="middle" font-size="9" fill="#333">Signal direction: dendrites → soma → axon → terminals → synapse → next neuron</text>
  
  <defs>
    <marker id="blackarrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#333"/>
    </marker>
  </defs>
</svg>

**Key Insight:** The neuron is a **one-way information channel** — dendrites collect input, the soma integrates it, the axon transmits, and terminals pass it to the next neuron. Myelin dramatically speeds transmission. 86 billion of these form your brain.

→ Deep dive: [Neuroscience](../03_Biology/05_Neuroscience.md)

---

## 🔗 Cross-Links

- [01_Physics_Visuals.md](01_Physics_Visuals.md) — waves, forces
- [04_Earth_Space_Visuals.md](04_Earth_Space_Visuals.md) — plate tectonics, stellar lifecycle
- [Chemistry domain (text)](../02_Chemistry/00_README.md)
- [Biology domain (text)](../03_Biology/00_README.md)

---

*Part of [`06_Visuals`](.) · [Back to INDEX](../INDEX.md)*
