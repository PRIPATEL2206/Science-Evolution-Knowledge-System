# ⚛️ Physics — Visual Explainers

> Diagrams illustrating core physics concepts. Each SVG is self-contained and labeled.

---

## 1. Newton's Three Laws of Motion

<svg width="700" height="280" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="700" height="280" fill="#f8f9fa" rx="10"/>
  
  <!-- Law 1: Inertia -->
  <rect x="20" y="20" width="200" height="240" fill="#e3f2fd" rx="8" stroke="#1565c0" stroke-width="2"/>
  <text x="120" y="50" text-anchor="middle" font-weight="bold" font-size="14" fill="#1565c0">1st Law: INERTIA</text>
  <rect x="50" y="80" width="40" height="40" fill="#42a5f5" rx="4"/>
  <text x="70" y="105" text-anchor="middle" font-size="10" fill="white">AT REST</text>
  <line x1="130" y1="100" x2="190" y2="100" stroke="#1565c0" stroke-width="2" stroke-dasharray="5,5"/>
  <text x="160" y="90" text-anchor="middle" font-size="9" fill="#1565c0">stays at rest</text>
  
  <rect x="50" y="150" width="40" height="40" fill="#42a5f5" rx="4"/>
  <line x1="90" y1="170" x2="140" y2="170" stroke="#e65100" stroke-width="3" marker-end="url(#arrow1)"/>
  <text x="70" y="210" text-anchor="middle" font-size="9" fill="#1565c0">moving →</text>
  <text x="70" y="225" text-anchor="middle" font-size="9" fill="#1565c0">stays moving</text>
  <text x="120" y="250" text-anchor="middle" font-size="9" fill="#555">(unless force acts)</text>
  
  <!-- Law 2: F=ma -->
  <rect x="240" y="20" width="200" height="240" fill="#e8f5e9" rx="8" stroke="#2e7d32" stroke-width="2"/>
  <text x="340" y="50" text-anchor="middle" font-weight="bold" font-size="14" fill="#2e7d32">2nd Law: F = ma</text>
  
  <!-- Small mass, big acceleration -->
  <rect x="270" y="80" width="30" height="30" fill="#66bb6a" rx="3"/>
  <text x="285" y="100" text-anchor="middle" font-size="8" fill="white">m</text>
  <line x1="300" y1="95" x2="400" y2="95" stroke="#e65100" stroke-width="3" marker-end="url(#arrow1)"/>
  <text x="350" y="85" text-anchor="middle" font-size="9" fill="#e65100">large a</text>
  
  <!-- Big mass, small acceleration -->
  <rect x="260" y="140" width="60" height="60" fill="#2e7d32" rx="3"/>
  <text x="290" y="175" text-anchor="middle" font-size="10" fill="white">3m</text>
  <line x1="320" y1="170" x2="370" y2="170" stroke="#e65100" stroke-width="3" marker-end="url(#arrow1)"/>
  <text x="350" y="160" text-anchor="middle" font-size="9" fill="#e65100">small a</text>
  
  <text x="340" y="230" text-anchor="middle" font-size="11" fill="#2e7d32">Same force →</text>
  <text x="340" y="248" text-anchor="middle" font-size="11" fill="#2e7d32">bigger mass = less accel.</text>
  
  <!-- Law 3: Action-Reaction -->
  <rect x="460" y="20" width="220" height="240" fill="#fce4ec" rx="8" stroke="#c62828" stroke-width="2"/>
  <text x="570" y="50" text-anchor="middle" font-weight="bold" font-size="14" fill="#c62828">3rd Law: ACTION–REACTION</text>
  
  <!-- Two objects pushing -->
  <rect x="500" y="110" width="50" height="50" fill="#ef5350" rx="5"/>
  <text x="525" y="140" text-anchor="middle" font-size="9" fill="white">A</text>
  <rect x="590" y="110" width="50" height="50" fill="#1565c0" rx="5"/>
  <text x="615" y="140" text-anchor="middle" font-size="9" fill="white">B</text>
  
  <!-- Force arrows -->
  <line x1="550" y1="125" x2="585" y2="125" stroke="#c62828" stroke-width="3" marker-end="url(#arrow1)"/>
  <text x="567" y="118" text-anchor="middle" font-size="8" fill="#c62828">F(A→B)</text>
  <line x1="590" y1="145" x2="555" y2="145" stroke="#1565c0" stroke-width="3" marker-end="url(#arrow1)"/>
  <text x="572" y="162" text-anchor="middle" font-size="8" fill="#1565c0">F(B→A)</text>
  
  <text x="570" y="200" text-anchor="middle" font-size="10" fill="#c62828">Equal magnitude</text>
  <text x="570" y="215" text-anchor="middle" font-size="10" fill="#c62828">Opposite direction</text>
  <text x="570" y="248" text-anchor="middle" font-size="9" fill="#555">Always in pairs!</text>
  
  <!-- Arrow marker -->
  <defs>
    <marker id="arrow1" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#e65100"/>
    </marker>
  </defs>
</svg>

**Key Insight:** Newton's laws form a complete framework for classical motion. The 1st law defines *when* motion changes, the 2nd *how much*, and the 3rd ensures forces always exist in pairs.

→ Deep dive: [Mechanics](../01_Physics/01_Mechanics.md)

---

## 2. The Electromagnetic Spectrum

<svg width="750" height="300" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="750" height="300" fill="#1a1a2e" rx="10"/>
  
  <!-- Title -->
  <text x="375" y="30" text-anchor="middle" font-weight="bold" font-size="16" fill="white">THE ELECTROMAGNETIC SPECTRUM</text>
  
  <!-- Spectrum bar -->
  <rect x="50" y="60" width="90" height="40" fill="#8b0000" rx="3"/>
  <rect x="140" y="60" width="90" height="40" fill="#ff4500" rx="3"/>
  <rect x="230" y="60" width="80" height="40" fill="#ff8c00" rx="3"/>
  
  <!-- Visible light rainbow -->
  <rect x="310" y="60" width="15" height="40" fill="#ff0000"/>
  <rect x="325" y="60" width="15" height="40" fill="#ff7f00"/>
  <rect x="340" y="60" width="15" height="40" fill="#ffff00"/>
  <rect x="355" y="60" width="15" height="40" fill="#00ff00"/>
  <rect x="370" y="60" width="15" height="40" fill="#0000ff"/>
  <rect x="385" y="60" width="15" height="40" fill="#4b0082"/>
  <rect x="400" y="60" width="15" height="40" fill="#8b00ff"/>
  
  <rect x="415" y="60" width="90" height="40" fill="#4a0080" rx="3"/>
  <rect x="505" y="60" width="90" height="40" fill="#1a0040" rx="3"/>
  <rect x="595" y="60" width="100" height="40" fill="#0a0020" rx="3"/>
  
  <!-- Labels -->
  <text x="95" y="85" text-anchor="middle" font-size="10" fill="white">Radio</text>
  <text x="185" y="85" text-anchor="middle" font-size="10" fill="white">Microwave</text>
  <text x="270" y="85" text-anchor="middle" font-size="10" fill="white">Infrared</text>
  <text x="360" y="55" text-anchor="middle" font-size="9" fill="#aaffaa">Visible</text>
  <text x="460" y="85" text-anchor="middle" font-size="10" fill="white">UV</text>
  <text x="550" y="85" text-anchor="middle" font-size="10" fill="white">X-ray</text>
  <text x="645" y="85" text-anchor="middle" font-size="10" fill="white">Gamma</text>
  
  <!-- Wavelength arrow -->
  <line x1="50" y1="120" x2="695" y2="120" stroke="white" stroke-width="1.5" marker-end="url(#whitearrow)"/>
  <text x="50" y="140" font-size="10" fill="#aaa">λ = km</text>
  <text x="620" y="140" font-size="10" fill="#aaa">λ = pm</text>
  <text x="375" y="140" text-anchor="middle" font-size="10" fill="#ccc">← Wavelength decreases →</text>
  
  <!-- Frequency arrow -->
  <line x1="695" y1="155" x2="50" y2="155" stroke="white" stroke-width="1.5" marker-end="url(#whitearrow)"/>
  <text x="375" y="175" text-anchor="middle" font-size="10" fill="#ccc">← Frequency increases →</text>
  
  <!-- Energy arrow -->
  <line x1="695" y1="190" x2="50" y2="190" stroke="#ffcc00" stroke-width="1.5" marker-end="url(#yellowarrow)"/>
  <text x="375" y="210" text-anchor="middle" font-size="10" fill="#ffcc00">← Energy per photon increases (E = hν) →</text>
  
  <!-- Applications -->
  <text x="375" y="240" text-anchor="middle" font-size="12" fill="#88ccff">Applications:</text>
  <text x="95" y="260" text-anchor="middle" font-size="9" fill="#aaa">WiFi, TV</text>
  <text x="185" y="260" text-anchor="middle" font-size="9" fill="#aaa">Ovens, 5G</text>
  <text x="270" y="260" text-anchor="middle" font-size="9" fill="#aaa">Heat, remotes</text>
  <text x="360" y="260" text-anchor="middle" font-size="9" fill="#aaa">Vision!</text>
  <text x="460" y="260" text-anchor="middle" font-size="9" fill="#aaa">Sunburn</text>
  <text x="550" y="260" text-anchor="middle" font-size="9" fill="#aaa">Medical</text>
  <text x="645" y="260" text-anchor="middle" font-size="9" fill="#aaa">Nuclear</text>
  
  <text x="375" y="290" text-anchor="middle" font-size="10" fill="#888">All are the SAME phenomenon — electromagnetic waves — just different frequencies.</text>
  
  <defs>
    <marker id="whitearrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="white"/>
    </marker>
    <marker id="yellowarrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#ffcc00"/>
    </marker>
  </defs>
</svg>

**Key Insight:** All electromagnetic radiation is the same physics (Maxwell's equations) — only the frequency differs. Our eyes happen to detect a tiny sliver.

→ Deep dive: [Electromagnetism](../01_Physics/04_Electromagnetism.md), [Optics](../01_Physics/02_Optics.md)

---

## 3. Wave-Particle Duality — The Double-Slit Experiment

<svg width="650" height="320" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="650" height="320" fill="#f5f5f5" rx="10"/>
  <text x="325" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#333">DOUBLE-SLIT EXPERIMENT</text>
  
  <!-- Source -->
  <circle cx="60" cy="160" r="20" fill="#ff6600" stroke="#cc5500" stroke-width="2"/>
  <text x="60" y="165" text-anchor="middle" font-size="9" fill="white">Source</text>
  
  <!-- Emitted waves/particles -->
  <line x1="80" y1="155" x2="180" y2="130" stroke="#ff6600" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="80" y1="160" x2="180" y2="160" stroke="#ff6600" stroke-width="1.5" stroke-dasharray="4,3"/>
  <line x1="80" y1="165" x2="180" y2="190" stroke="#ff6600" stroke-width="1.5" stroke-dasharray="4,3"/>
  
  <!-- Barrier with two slits -->
  <rect x="195" y="40" width="15" height="100" fill="#333"/>
  <rect x="195" y="170" width="15" height="110" fill="#333"/>
  <!-- Slits -->
  <rect x="195" y="140" width="15" height="30" fill="#f5f5f5"/>
  <text x="202" y="158" text-anchor="middle" font-size="8" fill="#666">slit A</text>
  <rect x="195" y="170" width="15" height="0" fill="#f5f5f5"/>
  
  <!-- Second slit representation -->
  <rect x="195" y="40" width="15" height="90" fill="#333"/>
  <rect x="195" y="130" width="15" height="15" fill="none"/>
  <rect x="195" y="175" width="15" height="15" fill="none"/>
  <rect x="195" y="190" width="15" height="90" fill="#333"/>
  
  <text x="202" y="140" text-anchor="middle" font-size="7" fill="#333">A</text>
  <text x="202" y="186" text-anchor="middle" font-size="7" fill="#333">B</text>
  
  <!-- Waves from slits -->
  <circle cx="210" cy="137" r="30" fill="none" stroke="#2196f3" stroke-width="0.8" opacity="0.5"/>
  <circle cx="210" cy="137" r="50" fill="none" stroke="#2196f3" stroke-width="0.8" opacity="0.4"/>
  <circle cx="210" cy="137" r="70" fill="none" stroke="#2196f3" stroke-width="0.8" opacity="0.3"/>
  <circle cx="210" cy="137" r="90" fill="none" stroke="#2196f3" stroke-width="0.8" opacity="0.2"/>
  
  <circle cx="210" cy="183" r="30" fill="none" stroke="#4caf50" stroke-width="0.8" opacity="0.5"/>
  <circle cx="210" cy="183" r="50" fill="none" stroke="#4caf50" stroke-width="0.8" opacity="0.4"/>
  <circle cx="210" cy="183" r="70" fill="none" stroke="#4caf50" stroke-width="0.8" opacity="0.3"/>
  <circle cx="210" cy="183" r="90" fill="none" stroke="#4caf50" stroke-width="0.8" opacity="0.2"/>
  
  <!-- Detection screen -->
  <rect x="440" y="40" width="15" height="240" fill="#eee" stroke="#999" stroke-width="1"/>
  <text x="447" y="35" text-anchor="middle" font-size="9" fill="#666">Screen</text>
  
  <!-- Interference pattern -->
  <rect x="470" y="40" width="160" height="240" fill="#fff" stroke="#ccc" stroke-width="1" rx="5"/>
  <text x="550" y="57" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Pattern:</text>
  
  <!-- Bright/dark bands -->
  <rect x="480" y="70" width="140" height="12" fill="#ff6600" opacity="0.9"/>
  <rect x="480" y="86" width="140" height="12" fill="#ff6600" opacity="0.2"/>
  <rect x="480" y="102" width="140" height="12" fill="#ff6600" opacity="0.8"/>
  <rect x="480" y="118" width="140" height="12" fill="#ff6600" opacity="0.15"/>
  <rect x="480" y="134" width="140" height="12" fill="#ff6600" opacity="0.95"/>
  <rect x="480" y="150" width="140" height="12" fill="#ff6600" opacity="0.1"/>
  <rect x="480" y="166" width="140" height="12" fill="#ff6600" opacity="0.85"/>
  <rect x="480" y="182" width="140" height="12" fill="#ff6600" opacity="0.2"/>
  <rect x="480" y="198" width="140" height="12" fill="#ff6600" opacity="0.8"/>
  <rect x="480" y="214" width="140" height="12" fill="#ff6600" opacity="0.15"/>
  <rect x="480" y="230" width="140" height="12" fill="#ff6600" opacity="0.7"/>
  <rect x="480" y="246" width="140" height="12" fill="#ff6600" opacity="0.2"/>
  <rect x="480" y="262" width="140" height="12" fill="#ff6600" opacity="0.5"/>
  
  <!-- Labels -->
  <text x="550" y="295" text-anchor="middle" font-size="9" fill="#666">Bright = constructive</text>
  <text x="550" y="308" text-anchor="middle" font-size="9" fill="#666">Dark = destructive interference</text>
  
  <!-- Bottom note -->
  <text x="325" y="315" text-anchor="middle" font-size="10" fill="#c62828" font-weight="bold">Even single particles, fired one at a time, produce this pattern!</text>
</svg>

**Key Insight:** Even individual particles (electrons, photons) produce an interference pattern — as if each passes through **both** slits simultaneously. The "particle" is actually described by a wavefunction. Observation collapses this to a single outcome.

→ Deep dive: [Quantum Physics](../01_Physics/05_Quantum_Physics.md)

---

## 4. Atomic Models Through History

<svg width="700" height="350" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="700" height="350" fill="#fafafa" rx="10"/>
  <text x="350" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#333">EVOLUTION OF ATOMIC MODELS</text>
  
  <!-- Timeline arrow -->
  <line x1="50" y1="310" x2="660" y2="310" stroke="#666" stroke-width="2" marker-end="url(#grayarrow)"/>
  <text x="350" y="340" text-anchor="middle" font-size="10" fill="#888">Time →</text>
  
  <!-- 1. Dalton (1808) -->
  <circle cx="100" cy="160" r="30" fill="#795548"/>
  <text x="100" y="165" text-anchor="middle" font-size="9" fill="white">solid</text>
  <text x="100" y="210" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Dalton</text>
  <text x="100" y="225" text-anchor="middle" font-size="9" fill="#666">1808</text>
  <text x="100" y="245" text-anchor="middle" font-size="8" fill="#888">Solid sphere</text>
  <text x="100" y="258" text-anchor="middle" font-size="8" fill="#888">(billiard ball)</text>
  <circle cx="100" cy="310" r="4" fill="#795548"/>
  
  <!-- 2. Thomson (1897) -->
  <circle cx="230" cy="160" r="35" fill="#fff9c4" stroke="#fbc02d" stroke-width="2"/>
  <text x="230" y="135" text-anchor="middle" font-size="7" fill="#333">+ + + + +</text>
  <circle cx="215" cy="155" r="5" fill="#1565c0"/>
  <circle cx="245" cy="155" r="5" fill="#1565c0"/>
  <circle cx="230" cy="175" r="5" fill="#1565c0"/>
  <circle cx="215" cy="175" r="5" fill="#1565c0"/>
  <circle cx="245" cy="175" r="5" fill="#1565c0"/>
  <text x="230" y="210" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Thomson</text>
  <text x="230" y="225" text-anchor="middle" font-size="9" fill="#666">1897</text>
  <text x="230" y="245" text-anchor="middle" font-size="8" fill="#888">"Plum pudding"</text>
  <text x="230" y="258" text-anchor="middle" font-size="8" fill="#888">e⁻ in + goo</text>
  <circle cx="230" cy="310" r="4" fill="#fbc02d"/>
  
  <!-- 3. Rutherford (1911) -->
  <circle cx="360" cy="160" r="35" fill="none" stroke="#ccc" stroke-width="1" stroke-dasharray="3,3"/>
  <circle cx="360" cy="160" r="8" fill="#c62828"/>
  <text x="360" y="163" text-anchor="middle" font-size="6" fill="white">+</text>
  <circle cx="360" cy="130" r="3" fill="#1565c0"/>
  <circle cx="385" cy="155" r="3" fill="#1565c0"/>
  <circle cx="345" cy="180" r="3" fill="#1565c0"/>
  <text x="360" y="210" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Rutherford</text>
  <text x="360" y="225" text-anchor="middle" font-size="9" fill="#666">1911</text>
  <text x="360" y="245" text-anchor="middle" font-size="8" fill="#888">Dense nucleus +</text>
  <text x="360" y="258" text-anchor="middle" font-size="8" fill="#888">orbiting e⁻</text>
  <circle cx="360" cy="310" r="4" fill="#c62828"/>
  
  <!-- 4. Bohr (1913) -->
  <circle cx="490" cy="160" r="35" fill="none"/>
  <circle cx="490" cy="160" r="8" fill="#c62828"/>
  <circle cx="490" cy="160" r="18" fill="none" stroke="#2196f3" stroke-width="1.5"/>
  <circle cx="490" cy="160" r="28" fill="none" stroke="#4caf50" stroke-width="1.5"/>
  <circle cx="490" cy="160" r="35" fill="none" stroke="#ff9800" stroke-width="1.5"/>
  <circle cx="508" cy="160" r="3" fill="#1565c0"/>
  <circle cx="475" cy="135" r="3" fill="#1565c0"/>
  <text x="490" y="210" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Bohr</text>
  <text x="490" y="225" text-anchor="middle" font-size="9" fill="#666">1913</text>
  <text x="490" y="245" text-anchor="middle" font-size="8" fill="#888">Quantized orbits</text>
  <text x="490" y="258" text-anchor="middle" font-size="8" fill="#888">(energy levels)</text>
  <circle cx="490" cy="310" r="4" fill="#2196f3"/>
  
  <!-- 5. Quantum (1926+) -->
  <ellipse cx="620" cy="160" rx="35" ry="25" fill="#e1bee7" opacity="0.5"/>
  <ellipse cx="620" cy="160" rx="25" ry="35" fill="#bbdefb" opacity="0.4"/>
  <ellipse cx="620" cy="160" rx="30" ry="15" fill="#c8e6c9" opacity="0.3" transform="rotate(45,620,160)"/>
  <circle cx="620" cy="160" r="6" fill="#c62828"/>
  <text x="620" y="210" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">Quantum</text>
  <text x="620" y="225" text-anchor="middle" font-size="9" fill="#666">1926+</text>
  <text x="620" y="245" text-anchor="middle" font-size="8" fill="#888">Probability clouds</text>
  <text x="620" y="258" text-anchor="middle" font-size="8" fill="#888">(orbitals)</text>
  <circle cx="620" cy="310" r="4" fill="#9c27b0"/>
  
  <!-- Arrows between models -->
  <path d="M135,160 L190,160" stroke="#999" stroke-width="1.5" marker-end="url(#grayarrow)" fill="none"/>
  <path d="M268,160 L320,160" stroke="#999" stroke-width="1.5" marker-end="url(#grayarrow)" fill="none"/>
  <path d="M398,160 L450,160" stroke="#999" stroke-width="1.5" marker-end="url(#grayarrow)" fill="none"/>
  <path d="M528,160 L580,160" stroke="#999" stroke-width="1.5" marker-end="url(#grayarrow)" fill="none"/>
  
  <!-- Bottom labels: what drove change -->
  <text x="165" y="288" text-anchor="middle" font-size="7" fill="#c62828">e⁻ discovered</text>
  <text x="295" y="288" text-anchor="middle" font-size="7" fill="#c62828">gold-foil expt</text>
  <text x="425" y="288" text-anchor="middle" font-size="7" fill="#c62828">spectral lines</text>
  <text x="555" y="288" text-anchor="middle" font-size="7" fill="#c62828">uncertainty</text>
  
  <defs>
    <marker id="grayarrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#999"/>
    </marker>
  </defs>
</svg>

**Key Insight:** Each model was **motivated by anomalies** the previous one couldn't explain. Science progresses by breaking old models when they fail — not incrementally adding to them.

→ Deep dive: [Quantum Physics](../01_Physics/05_Quantum_Physics.md), [Paradigm Shifts](../00_Foundations/04_Paradigm_Shifts.md)

---

## 5. Spacetime Curvature — General Relativity

<svg width="600" height="300" xmlns="http://www.w3.org/2000/svg">
  <!-- Background -->
  <rect width="600" height="300" fill="#0d1b2a" rx="10"/>
  <text x="300" y="28" text-anchor="middle" font-weight="bold" font-size="14" fill="white">GENERAL RELATIVITY: Mass Curves Spacetime</text>
  
  <!-- Grid (flat part) -->
  <line x1="50" y1="80" x2="50" y2="260" stroke="#334455" stroke-width="0.5"/>
  <line x1="100" y1="80" x2="100" y2="260" stroke="#334455" stroke-width="0.5"/>
  <line x1="150" y1="80" x2="150" y2="260" stroke="#334455" stroke-width="0.5"/>
  <line x1="450" y1="80" x2="450" y2="260" stroke="#334455" stroke-width="0.5"/>
  <line x1="500" y1="80" x2="500" y2="260" stroke="#334455" stroke-width="0.5"/>
  <line x1="550" y1="80" x2="550" y2="260" stroke="#334455" stroke-width="0.5"/>
  
  <!-- Horizontal grid lines (flat) -->
  <line x1="50" y1="100" x2="200" y2="100" stroke="#334455" stroke-width="0.5"/>
  <line x1="50" y1="140" x2="200" y2="140" stroke="#334455" stroke-width="0.5"/>
  <line x1="50" y1="180" x2="200" y2="180" stroke="#334455" stroke-width="0.5"/>
  <line x1="50" y1="220" x2="200" y2="220" stroke="#334455" stroke-width="0.5"/>
  <line x1="50" y1="260" x2="200" y2="260" stroke="#334455" stroke-width="0.5"/>
  
  <line x1="400" y1="100" x2="560" y2="100" stroke="#334455" stroke-width="0.5"/>
  <line x1="400" y1="140" x2="560" y2="140" stroke="#334455" stroke-width="0.5"/>
  <line x1="400" y1="180" x2="560" y2="180" stroke="#334455" stroke-width="0.5"/>
  <line x1="400" y1="220" x2="560" y2="220" stroke="#334455" stroke-width="0.5"/>
  <line x1="400" y1="260" x2="560" y2="260" stroke="#334455" stroke-width="0.5"/>
  
  <!-- Curved grid (around mass) -->
  <path d="M200,100 C220,100 250,105 270,115 C290,125 300,140 300,155" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M200,140 C220,140 250,148 270,160 C285,170 290,180 295,185" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M200,180 C220,182 250,195 270,210 C280,220 285,230 290,235" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M200,220 C220,225 250,240 270,255 C278,260 280,262 285,264" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  
  <path d="M400,100 C380,100 350,105 330,115 C310,125 305,140 305,155" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M400,140 C380,140 350,148 330,160 C315,170 310,180 308,185" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M400,180 C380,182 350,195 330,210 C320,220 315,230 312,235" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  <path d="M400,220 C380,225 350,240 330,255 C322,260 320,262 318,264" stroke="#4488aa" stroke-width="0.7" fill="none"/>
  
  <!-- Central mass -->
  <circle cx="300" cy="200" r="25" fill="#ffcc00" stroke="#ffaa00" stroke-width="2"/>
  <text x="300" y="205" text-anchor="middle" font-size="10" fill="#333" font-weight="bold">MASS</text>
  
  <!-- Small orbiting body -->
  <circle cx="370" cy="120" r="6" fill="#66bbff"/>
  <path d="M370,120 Q400,160 380,200 Q360,240 300,250" stroke="#66bbff" stroke-width="1.5" fill="none" stroke-dasharray="5,3"/>
  <text x="390" y="115" font-size="9" fill="#66bbff">object follows</text>
  <text x="390" y="128" font-size="9" fill="#66bbff">curved path</text>
  
  <!-- Labels -->
  <text x="100" y="290" text-anchor="middle" font-size="10" fill="#aaa">Flat spacetime</text>
  <text x="300" y="290" text-anchor="middle" font-size="10" fill="#ffcc00">Curved by mass</text>
  <text x="500" y="290" text-anchor="middle" font-size="10" fill="#aaa">Flat spacetime</text>
  
  <!-- Quote -->
  <text x="300" y="50" text-anchor="middle" font-size="9" fill="#88aacc" font-style="italic">"Spacetime tells matter how to move; matter tells spacetime how to curve." — Wheeler</text>
</svg>

**Key Insight:** Gravity isn't a "force" in GR — it's the curvature of spacetime caused by mass-energy. Objects move along the straightest paths (geodesics) in that curved geometry.

→ Deep dive: [Relativity](../01_Physics/06_Relativity.md)

---

## 6. Thermodynamic Laws — Visual Summary

<svg width="650" height="280" xmlns="http://www.w3.org/2000/svg">
  <rect width="650" height="280" fill="#fff8e1" rx="10"/>
  <text x="325" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#e65100">FOUR LAWS OF THERMODYNAMICS</text>
  
  <!-- 0th Law -->
  <rect x="20" y="45" width="145" height="100" fill="#fff3e0" rx="6" stroke="#ff8f00" stroke-width="1.5"/>
  <text x="92" y="65" text-anchor="middle" font-weight="bold" font-size="11" fill="#e65100">0th Law</text>
  <circle cx="55" cy="95" r="12" fill="#ff6f00" opacity="0.7"/>
  <text x="55" y="99" text-anchor="middle" font-size="8" fill="white">A</text>
  <circle cx="92" cy="95" r="12" fill="#ff6f00" opacity="0.7"/>
  <text x="92" y="99" text-anchor="middle" font-size="8" fill="white">B</text>
  <circle cx="130" cy="95" r="12" fill="#ff6f00" opacity="0.7"/>
  <text x="130" y="99" text-anchor="middle" font-size="8" fill="white">C</text>
  <text x="73" y="82" text-anchor="middle" font-size="7" fill="#666">=</text>
  <text x="111" y="82" text-anchor="middle" font-size="7" fill="#666">=</text>
  <text x="92" y="130" text-anchor="middle" font-size="8" fill="#555">If A=B and B=C</text>
  <text x="92" y="142" text-anchor="middle" font-size="8" fill="#555">then A=C (temp)</text>
  
  <!-- 1st Law -->
  <rect x="180" y="45" width="145" height="100" fill="#e8f5e9" rx="6" stroke="#2e7d32" stroke-width="1.5"/>
  <text x="252" y="65" text-anchor="middle" font-weight="bold" font-size="11" fill="#2e7d32">1st Law</text>
  <text x="252" y="90" text-anchor="middle" font-size="14" fill="#1b5e20">ΔU = Q − W</text>
  <text x="252" y="115" text-anchor="middle" font-size="9" fill="#555">Energy is conserved.</text>
  <text x="252" y="130" text-anchor="middle" font-size="9" fill="#c62828" font-weight="bold">You can't win.</text>
  <text x="252" y="142" text-anchor="middle" font-size="8" fill="#666">(No free energy)</text>
  
  <!-- 2nd Law -->
  <rect x="340" y="45" width="145" height="100" fill="#e3f2fd" rx="6" stroke="#1565c0" stroke-width="1.5"/>
  <text x="412" y="65" text-anchor="middle" font-weight="bold" font-size="11" fill="#1565c0">2nd Law</text>
  <text x="412" y="90" text-anchor="middle" font-size="14" fill="#0d47a1">ΔS ≥ 0</text>
  <text x="412" y="115" text-anchor="middle" font-size="9" fill="#555">Entropy never decreases</text>
  <text x="412" y="130" text-anchor="middle" font-size="9" fill="#c62828" font-weight="bold">You can't break even.</text>
  <text x="412" y="142" text-anchor="middle" font-size="8" fill="#666">(Always some waste)</text>
  
  <!-- 3rd Law -->
  <rect x="500" y="45" width="130" height="100" fill="#ede7f6" rx="6" stroke="#4527a0" stroke-width="1.5"/>
  <text x="565" y="65" text-anchor="middle" font-weight="bold" font-size="11" fill="#4527a0">3rd Law</text>
  <text x="565" y="90" text-anchor="middle" font-size="12" fill="#311b92">S → 0</text>
  <text x="565" y="105" text-anchor="middle" font-size="10" fill="#311b92">as T → 0 K</text>
  <text x="565" y="125" text-anchor="middle" font-size="9" fill="#c62828" font-weight="bold">You can't quit.</text>
  <text x="565" y="140" text-anchor="middle" font-size="8" fill="#666">(Can't reach 0 K)</text>
  
  <!-- Entropy arrow -->
  <text x="325" y="175" text-anchor="middle" font-size="11" fill="#333" font-weight="bold">The Arrow of Time:</text>
  
  <!-- Ordered to disordered -->
  <rect x="100" y="195" width="50" height="50" fill="none" stroke="#1565c0" stroke-width="1.5"/>
  <circle cx="115" cy="210" r="3" fill="#1565c0"/>
  <circle cx="130" cy="210" r="3" fill="#1565c0"/>
  <circle cx="115" cy="225" r="3" fill="#1565c0"/>
  <circle cx="130" cy="225" r="3" fill="#1565c0"/>
  <circle cx="115" cy="238" r="3" fill="#1565c0"/>
  <circle cx="130" cy="238" r="3" fill="#1565c0"/>
  <text x="125" y="265" text-anchor="middle" font-size="9" fill="#1565c0">Ordered</text>
  
  <text x="200" y="225" text-anchor="middle" font-size="20" fill="#e65100">→</text>
  
  <rect x="250" y="195" width="50" height="50" fill="none" stroke="#1565c0" stroke-width="1.5"/>
  <circle cx="260" cy="205" r="3" fill="#c62828"/>
  <circle cx="285" cy="212" r="3" fill="#2e7d32"/>
  <circle cx="268" cy="230" r="3" fill="#1565c0"/>
  <circle cx="290" cy="235" r="3" fill="#ff6f00"/>
  <circle cx="272" cy="215" r="3" fill="#9c27b0"/>
  <circle cx="258" cy="240" r="3" fill="#00695c"/>
  <text x="275" y="265" text-anchor="middle" font-size="9" fill="#c62828">Disordered</text>
  
  <text x="200" y="270" text-anchor="middle" font-size="9" fill="#e65100">overwhelmingly likely!</text>
  
  <text x="475" y="210" text-anchor="middle" font-size="9" fill="#555">Entropy = counting:</text>
  <text x="475" y="230" text-anchor="middle" font-size="10" fill="#1565c0" font-weight="bold">S = k ln W</text>
  <text x="475" y="250" text-anchor="middle" font-size="8" fill="#666">W = number of microstates</text>
  <text x="475" y="265" text-anchor="middle" font-size="8" fill="#666">that look the same macroscopically</text>
</svg>

**Key Insight:** The laws can be summarized as a card game: "You can't win, you can't break even, and you can't quit the game." Yet they govern everything from engines to black holes to life.

→ Deep dive: [Thermodynamics](../01_Physics/03_Thermodynamics.md)

---

## 🔗 Cross-Links

- [02_Chemistry_Visuals.md](02_Chemistry_Visuals.md) — molecular/bonding diagrams
- [03_Biology_Visuals.md](03_Biology_Visuals.md) — cells, DNA
- [Physics domain (full text)](../01_Physics/00_README.md)

---

*Part of [`06_Visuals`](.) · [Back to INDEX](../INDEX.md)*
