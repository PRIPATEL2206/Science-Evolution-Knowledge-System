# 🌍🌌 Earth, Space & Interdisciplinary — Visual Explainers

> SVG diagrams for Earth's structure, plate tectonics, stellar lifecycle, and the scale of nature.

---

## 1. Earth's Internal Structure

<svg width="500" height="500" xmlns="http://www.w3.org/2000/svg">
  <rect width="500" height="500" fill="#1a1a2e" rx="10"/>
  <text x="250" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="white">EARTH'S LAYERED STRUCTURE</text>
  
  <!-- Inner core -->
  <circle cx="250" cy="260" r="30" fill="#ffcc00" stroke="#ff8f00" stroke-width="2"/>
  <text x="250" y="265" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">Inner Core</text>
  
  <!-- Outer core -->
  <circle cx="250" cy="260" r="70" fill="#ff8f00" stroke="#e65100" stroke-width="2"/>
  <!-- Re-draw inner core on top -->
  <circle cx="250" cy="260" r="30" fill="#ffcc00" stroke="#ff8f00" stroke-width="2"/>
  <text x="250" y="265" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">Inner Core</text>
  <text x="250" y="275" text-anchor="middle" font-size="6" fill="#333">solid Fe-Ni</text>
  <text x="250" y="285" text-anchor="middle" font-size="6" fill="#333">~5700 K</text>
  
  <!-- Outer core label -->
  <text x="250" y="210" text-anchor="middle" font-size="8" fill="#fff3e0" font-weight="bold">Outer Core</text>
  <text x="250" y="222" text-anchor="middle" font-size="6" fill="#ffe0b2">liquid Fe-Ni</text>
  <text x="250" y="234" text-anchor="middle" font-size="6" fill="#ffe0b2">→ geodynamo</text>
  
  <!-- Mantle -->
  <circle cx="250" cy="260" r="150" fill="#c62828" stroke="#b71c1c" stroke-width="2"/>
  <!-- Re-draw outer core -->
  <circle cx="250" cy="260" r="70" fill="#ff8f00" stroke="#e65100" stroke-width="2"/>
  <circle cx="250" cy="260" r="30" fill="#ffcc00" stroke="#ff8f00" stroke-width="2"/>
  <text x="250" y="265" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">Inner Core</text>
  <text x="250" y="210" text-anchor="middle" font-size="8" fill="#fff3e0" font-weight="bold">Outer Core</text>
  
  <!-- Mantle label -->
  <text x="250" y="135" text-anchor="middle" font-size="9" fill="#ffcdd2" font-weight="bold">MANTLE</text>
  <text x="250" y="148" text-anchor="middle" font-size="7" fill="#ffcdd2">silicate rock</text>
  <text x="250" y="160" text-anchor="middle" font-size="7" fill="#ffcdd2">slowly convects</text>
  <text x="250" y="172" text-anchor="middle" font-size="7" fill="#ffcdd2">(drives plate tectonics)</text>
  
  <!-- Crust -->
  <circle cx="250" cy="260" r="175" fill="none" stroke="#4caf50" stroke-width="6"/>
  <text x="250" y="78" text-anchor="middle" font-size="9" fill="#a5d6a7" font-weight="bold">CRUST (5–70 km)</text>
  
  <!-- Atmosphere hint -->
  <circle cx="250" cy="260" r="195" fill="none" stroke="#64b5f6" stroke-width="2" stroke-dasharray="5,5"/>
  <text x="250" y="58" text-anchor="middle" font-size="8" fill="#90caf9">Atmosphere</text>
  
  <!-- Scale annotations (right side) -->
  <line x1="430" y1="260" x2="430" y2="230" stroke="#aaa" stroke-width="1"/>
  <text x="455" y="245" font-size="7" fill="#aaa">1200 km</text>
  <line x1="430" y1="260" x2="430" y2="190" stroke="#aaa" stroke-width="1"/>
  <text x="460" y="200" font-size="7" fill="#aaa">2300 km</text>
  <line x1="430" y1="260" x2="430" y2="110" stroke="#aaa" stroke-width="1"/>
  <text x="460" y="140" font-size="7" fill="#aaa">2900 km</text>
  
  <!-- Factoids -->
  <text x="250" y="470" text-anchor="middle" font-size="9" fill="#ccc">Earth radius: 6,371 km | We've drilled only ~12 km deep (0.2%)</text>
  <text x="250" y="485" text-anchor="middle" font-size="9" fill="#888">Everything below is inferred from seismic waves</text>
</svg>

→ Deep dive: [Geology](../04_Earth_Space/03_Geology.md)

---

## 2. Stellar Lifecycle

<svg width="750" height="350" xmlns="http://www.w3.org/2000/svg">
  <rect width="750" height="350" fill="#0a0a1a" rx="10"/>
  <text x="375" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="white">STELLAR LIFECYCLE</text>
  
  <!-- Nebula -->
  <ellipse cx="80" cy="160" rx="40" ry="30" fill="#4a148c" opacity="0.7"/>
  <ellipse cx="80" cy="160" rx="25" ry="20" fill="#7b1fa2" opacity="0.5"/>
  <circle cx="70" cy="155" r="2" fill="#ffcc00"/>
  <circle cx="90" cy="165" r="1.5" fill="#ffcc00"/>
  <text x="80" y="205" text-anchor="middle" font-size="9" fill="#ce93d8">Nebula</text>
  <text x="80" y="218" text-anchor="middle" font-size="7" fill="#888">(gas + dust)</text>
  
  <!-- Arrow -->
  <line x1="125" y1="160" x2="155" y2="160" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Protostar -->
  <circle cx="185" cy="160" r="18" fill="#ff8f00" opacity="0.7"/>
  <circle cx="185" cy="160" r="10" fill="#ffcc00" opacity="0.8"/>
  <text x="185" y="195" text-anchor="middle" font-size="9" fill="#ffcc80">Protostar</text>
  
  <!-- Arrow -->
  <line x1="208" y1="160" x2="238" y2="160" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Main sequence -->
  <circle cx="275" cy="160" r="25" fill="#ffee58" stroke="#fdd835" stroke-width="2"/>
  <text x="275" y="165" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">Main</text>
  <text x="275" y="176" text-anchor="middle" font-size="7" fill="#333">Sequence</text>
  <text x="275" y="200" text-anchor="middle" font-size="8" fill="#fff176">H → He fusion</text>
  <text x="275" y="213" text-anchor="middle" font-size="7" fill="#888">(Myr – Gyr)</text>
  
  <!-- BRANCH: Low mass path (top) -->
  <path d="M300,148 Q330,100 380,100" stroke="#ffcc00" stroke-width="1.5" fill="none" marker-end="url(#stararrow)"/>
  <text x="340" y="90" font-size="7" fill="#ffcc80">low mass</text>
  
  <!-- Red giant -->
  <circle cx="410" cy="100" r="30" fill="#e53935" opacity="0.7"/>
  <circle cx="410" cy="100" r="15" fill="#ffab00" opacity="0.6"/>
  <text x="410" y="105" text-anchor="middle" font-size="8" fill="white">Red</text>
  <text x="410" y="116" text-anchor="middle" font-size="7" fill="white">Giant</text>
  
  <line x1="445" y1="100" x2="485" y2="100" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Planetary nebula + white dwarf -->
  <circle cx="520" cy="100" r="22" fill="#7e57c2" opacity="0.4"/>
  <circle cx="520" cy="100" r="8" fill="white" stroke="#bbb" stroke-width="1"/>
  <text x="520" y="135" text-anchor="middle" font-size="8" fill="#b39ddb">Planetary Neb.</text>
  <text x="520" y="148" text-anchor="middle" font-size="8" fill="#b39ddb">+ White Dwarf</text>
  
  <line x1="548" y1="100" x2="578" y2="100" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Black dwarf -->
  <circle cx="610" cy="100" r="10" fill="#333" stroke="#555" stroke-width="1"/>
  <text x="610" y="125" text-anchor="middle" font-size="8" fill="#777">Black Dwarf</text>
  <text x="610" y="138" text-anchor="middle" font-size="7" fill="#555">(cooling...)</text>
  
  <!-- BRANCH: High mass path (bottom) -->
  <path d="M300,172 Q330,240 380,240" stroke="#ff6f00" stroke-width="1.5" fill="none" marker-end="url(#stararrow)"/>
  <text x="335" y="225" font-size="7" fill="#ffcc80">high mass</text>
  
  <!-- Red supergiant -->
  <circle cx="410" cy="240" r="35" fill="#b71c1c" opacity="0.7"/>
  <circle cx="410" cy="240" r="18" fill="#ff6f00" opacity="0.5"/>
  <text x="410" y="237" text-anchor="middle" font-size="7" fill="white">Red</text>
  <text x="410" y="248" text-anchor="middle" font-size="7" fill="white">Supergiant</text>
  
  <line x1="450" y1="240" x2="485" y2="240" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Supernova -->
  <circle cx="520" cy="240" r="25" fill="#ffeb3b" opacity="0.5"/>
  <circle cx="520" cy="240" r="15" fill="white" opacity="0.7"/>
  <text x="520" y="238" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">SUPER-</text>
  <text x="520" y="250" text-anchor="middle" font-size="8" fill="#333" font-weight="bold">NOVA</text>
  <text x="520" y="278" text-anchor="middle" font-size="7" fill="#ffcc00">💥 heaviest elements</text>
  <text x="520" y="290" text-anchor="middle" font-size="7" fill="#ffcc00">forged here</text>
  
  <!-- Branch to neutron star or BH -->
  <line x1="548" y1="230" x2="610" y2="210" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  <line x1="548" y1="250" x2="610" y2="270" stroke="#888" stroke-width="1.5" marker-end="url(#stararrow)"/>
  
  <!-- Neutron star -->
  <circle cx="630" cy="210" r="8" fill="#64b5f6" stroke="#1e88e5" stroke-width="1.5"/>
  <text x="670" y="210" font-size="8" fill="#90caf9">Neutron Star</text>
  <text x="670" y="222" font-size="7" fill="#666">(or pulsar)</text>
  
  <!-- Black hole -->
  <circle cx="630" cy="270" r="10" fill="#000" stroke="#555" stroke-width="2"/>
  <circle cx="630" cy="270" r="15" fill="none" stroke="#888" stroke-width="0.5"/>
  <text x="670" y="270" font-size="8" fill="#bbb">Black Hole</text>
  <text x="670" y="282" font-size="7" fill="#666">(nothing escapes)</text>
  
  <!-- Footer -->
  <text x="375" y="330" text-anchor="middle" font-size="9" fill="#aaa">Every atom heavier than H/He was fused in a star or born in a supernova.</text>
  <text x="375" y="345" text-anchor="middle" font-size="9" fill="#ffcc00" font-style="italic">"We are star-stuff." — Carl Sagan</text>
  
  <defs>
    <marker id="stararrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#888"/>
    </marker>
  </defs>
</svg>

→ Deep dive: [Astronomy](../04_Earth_Space/01_Astronomy.md)

---

## 3. The Scale of the Universe

<svg width="700" height="300" xmlns="http://www.w3.org/2000/svg">
  <rect width="700" height="300" fill="#0d1b2a" rx="10"/>
  <text x="350" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="white">POWERS OF TEN — Scale of Nature</text>
  
  <!-- Scale bar -->
  <line x1="50" y1="150" x2="660" y2="150" stroke="#334" stroke-width="2"/>
  
  <!-- Scale markers -->
  <line x1="80" y1="140" x2="80" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="80" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁻¹⁵ m</text>
  <text x="80" y="100" text-anchor="middle" font-size="9" fill="#ff6666">Proton</text>
  <circle cx="80" cy="125" r="4" fill="#ff6666"/>
  
  <line x1="160" y1="140" x2="160" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="160" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁻¹⁰ m</text>
  <text x="160" y="100" text-anchor="middle" font-size="9" fill="#66bbff">Atom</text>
  <circle cx="160" cy="125" r="6" fill="none" stroke="#66bbff" stroke-width="1.5"/>
  <circle cx="160" cy="125" r="2" fill="#66bbff"/>
  
  <line x1="240" y1="140" x2="240" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="240" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁻⁹ m</text>
  <text x="240" y="100" text-anchor="middle" font-size="9" fill="#66ff66">DNA width</text>
  <text x="240" y="115" text-anchor="middle" font-size="7" fill="#888">(2 nm)</text>
  
  <line x1="320" y1="140" x2="320" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="320" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁻⁵ m</text>
  <text x="320" y="100" text-anchor="middle" font-size="9" fill="#ffaa66">Cell</text>
  <circle cx="320" cy="123" r="8" fill="none" stroke="#ffaa66" stroke-width="1.5"/>
  
  <line x1="400" y1="140" x2="400" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="400" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁰ m</text>
  <text x="400" y="100" text-anchor="middle" font-size="9" fill="#ffffff">Human</text>
  <line x1="400" y1="107" x2="400" y2="135" stroke="white" stroke-width="1.5"/>
  <circle cx="400" cy="107" r="3" fill="white"/>
  
  <line x1="480" y1="140" x2="480" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="480" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10⁷ m</text>
  <text x="480" y="100" text-anchor="middle" font-size="9" fill="#66ccff">Earth</text>
  <circle cx="480" cy="123" r="10" fill="#1565c0" stroke="#42a5f5" stroke-width="1"/>
  
  <line x1="560" y1="140" x2="560" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="560" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10¹¹ m</text>
  <text x="560" y="100" text-anchor="middle" font-size="9" fill="#ffee58">Sun</text>
  <circle cx="560" cy="123" r="12" fill="#ffee58" opacity="0.8"/>
  
  <line x1="640" y1="140" x2="640" y2="160" stroke="#ffcc00" stroke-width="2"/>
  <text x="640" y="175" text-anchor="middle" font-size="8" fill="#ffcc00">10²⁶ m</text>
  <text x="640" y="100" text-anchor="middle" font-size="9" fill="#bb86fc">Observable</text>
  <text x="640" y="115" text-anchor="middle" font-size="9" fill="#bb86fc">Universe</text>
  
  <!-- Domain labels -->
  <rect x="70" y="200" width="180" height="20" fill="#1565c0" opacity="0.3" rx="5"/>
  <text x="160" y="214" text-anchor="middle" font-size="8" fill="#90caf9">PHYSICS (QM, particle)</text>
  
  <rect x="200" y="225" width="180" height="20" fill="#2e7d32" opacity="0.3" rx="5"/>
  <text x="290" y="239" text-anchor="middle" font-size="8" fill="#a5d6a7">CHEMISTRY (atoms, molecules)</text>
  
  <rect x="280" y="250" width="160" height="20" fill="#e65100" opacity="0.3" rx="5"/>
  <text x="360" y="264" text-anchor="middle" font-size="8" fill="#ffcc80">BIOLOGY (cells → organisms)</text>
  
  <rect x="430" y="225" width="220" height="20" fill="#4a148c" opacity="0.3" rx="5"/>
  <text x="540" y="239" text-anchor="middle" font-size="8" fill="#ce93d8">EARTH & SPACE (planets → universe)</text>
  
  <text x="350" y="290" text-anchor="middle" font-size="9" fill="#888">The same fundamental laws (physics) govern ALL these scales.</text>
</svg>

**Key Insight:** Science is organized by **scale** — each discipline emerged to study phenomena at a particular level. But the same fundamental physics operates everywhere, with **emergent complexity** arising at each level.

→ Deep dive: [How Science Connects](../00_Foundations/05_How_Science_Connects.md)

---

## 4. The Greenhouse Effect

<svg width="600" height="350" xmlns="http://www.w3.org/2000/svg">
  <rect width="600" height="350" fill="#e8f5e9" rx="10"/>
  <text x="300" y="25" text-anchor="middle" font-weight="bold" font-size="14" fill="#1b5e20">THE GREENHOUSE EFFECT</text>
  
  <!-- Sun -->
  <circle cx="100" cy="50" r="30" fill="#ffee58" stroke="#fdd835" stroke-width="2"/>
  <text x="100" y="55" text-anchor="middle" font-size="9" fill="#333" font-weight="bold">SUN</text>
  
  <!-- Incoming solar radiation -->
  <line x1="120" y1="70" x2="200" y2="150" stroke="#ffcc00" stroke-width="3" marker-end="url(#yellowarrow2)"/>
  <line x1="130" y1="80" x2="250" y2="180" stroke="#ffcc00" stroke-width="2" marker-end="url(#yellowarrow2)"/>
  <line x1="140" y1="90" x2="300" y2="200" stroke="#ffcc00" stroke-width="2" marker-end="url(#yellowarrow2)"/>
  <text x="165" y="105" font-size="9" fill="#e65100" transform="rotate(35,165,105)">visible light</text>
  
  <!-- Atmosphere layer -->
  <rect x="50" y="140" width="500" height="80" fill="#bbdefb" opacity="0.3" rx="5"/>
  <text x="490" y="155" font-size="9" fill="#1565c0" font-weight="bold">ATMOSPHERE</text>
  <text x="490" y="170" font-size="7" fill="#1565c0">CO₂, H₂O, CH₄, N₂O</text>
  
  <!-- Earth surface -->
  <rect x="50" y="250" width="500" height="60" fill="#4caf50" rx="5"/>
  <rect x="50" y="250" width="500" height="30" fill="#8d6e63"/>
  <text x="300" y="300" text-anchor="middle" font-size="10" fill="white" font-weight="bold">EARTH SURFACE</text>
  
  <!-- IR emission upward -->
  <line x1="200" y1="250" x2="200" y2="190" stroke="#c62828" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#redarrow2)"/>
  <line x1="300" y1="250" x2="300" y2="190" stroke="#c62828" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#redarrow2)"/>
  <line x1="400" y1="250" x2="400" y2="190" stroke="#c62828" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#redarrow2)"/>
  <text x="350" y="240" text-anchor="middle" font-size="9" fill="#c62828">↑ infrared (heat) radiated up</text>
  
  <!-- Some IR escapes -->
  <line x1="200" y1="165" x2="200" y2="50" stroke="#c62828" stroke-width="1.5" stroke-dasharray="4,4" marker-end="url(#redarrow2)"/>
  <text x="200" y="42" text-anchor="middle" font-size="7" fill="#c62828">some escapes to space</text>
  
  <!-- GHGs absorb and re-emit -->
  <circle cx="300" cy="175" r="10" fill="#1565c0" opacity="0.5"/>
  <text x="300" y="178" text-anchor="middle" font-size="7" fill="white">CO₂</text>
  <circle cx="400" cy="170" r="10" fill="#1565c0" opacity="0.5"/>
  <text x="400" y="173" text-anchor="middle" font-size="7" fill="white">H₂O</text>
  
  <!-- Re-emitted IR back down -->
  <line x1="310" y1="180" x2="330" y2="245" stroke="#ff6f00" stroke-width="2" marker-end="url(#orangearrow)"/>
  <line x1="390" y1="178" x2="370" y2="245" stroke="#ff6f00" stroke-width="2" marker-end="url(#orangearrow)"/>
  <text x="375" y="215" text-anchor="middle" font-size="8" fill="#ff6f00" font-weight="bold">↓ re-emitted back to surface</text>
  <text x="375" y="228" text-anchor="middle" font-size="8" fill="#ff6f00">(traps heat = warming)</text>
  
  <!-- Key message -->
  <text x="300" y="335" text-anchor="middle" font-size="10" fill="#1b5e20" font-weight="bold">More GHGs → more heat trapped → surface warms</text>
  <text x="300" y="348" text-anchor="middle" font-size="8" fill="#555">Without any greenhouse effect: Earth would be −18°C (frozen!)</text>
  
  <defs>
    <marker id="yellowarrow2" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#ffcc00"/>
    </marker>
    <marker id="redarrow2" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#c62828"/>
    </marker>
    <marker id="orangearrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#ff6f00"/>
    </marker>
  </defs>
</svg>

**Key Insight:** The greenhouse effect is **natural and essential** (without it, Earth is frozen). The problem is *intensifying* it by adding ~50% more CO₂ since 1850. The physics was understood in 1859 (Tyndall).

→ Deep dive: [Climate Science](../04_Earth_Space/04_Climate_Science.md)

---

## 🔗 Cross-Links

- [01_Physics_Visuals.md](01_Physics_Visuals.md) — waves, optics, quantum
- [02_Chemistry_Biology_Visuals.md](02_Chemistry_Biology_Visuals.md) — bonds, cells, DNA
- [Earth & Space domain (text)](../04_Earth_Space/00_README.md)
- [Interdisciplinary (text)](../05_Interdisciplinary/00_README.md)

---

*Part of [`06_Visuals`](.) · [Back to INDEX](../INDEX.md)*
