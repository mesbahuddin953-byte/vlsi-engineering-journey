# Session 03: MOSFET Physics and Operation

## Part 01: NMOS Structure and Channel Formation

### 1. Enhancement-mode NMOS structure

An enhancement-mode NMOS transistor consists of:

- **P-type substrate:** The main silicon body, doped with acceptor impurities. Holes are its majority carriers.
- **N+ Source:** A heavily N-type doped region.
- **N+ Drain:** Another heavily N-type doped region.
- **Gate:** The control terminal.
- **Gate oxide:** An insulating layer, usually silicon dioxide (SiO₂), separating the gate from the semiconductor.

The source and drain are created by selectively introducing donor impurities into two regions of the P-type substrate. The remaining substrate stays P-type.

**Important:** N+ means heavily doped N-type, not positively charged.

### 2. Gate voltage and electric field

An external DC voltage source can establish a positive gate-to-source voltage:

\[
V_{GS}=V_G-V_S
\]

For example, if the gate is at +3 V and the source is at 0 V:

\[
V_{GS}=3V
\]

The positive gate voltage establishes an electric field across the gate oxide.

The gate controls the charge distribution in the semiconductor through this electric field. It does not normally inject electrons through the oxide.

### 3. NMOS channel formation

When a positive gate voltage is applied to the P-type substrate, the following process occurs:

1. **Hole repulsion:** The positive gate repels positively charged holes away from the silicon surface.
2. **Depletion:** The surface region loses mobile holes. Immobile, negatively charged ionized acceptor atoms remain behind, forming a depletion region.
3. **Electron attraction:** As the positive gate voltage increases, electrons are attracted towards the silicon surface.
4. **Inversion:** At a sufficiently high gate voltage, the electron concentration at the surface becomes large enough to create an N-type inversion layer.
5. **Channel formation:** This inversion layer forms the conducting channel between source and drain.

### 4. Three surface conditions

For a P-type substrate:

- **Accumulation:** Holes gather near the silicon surface.
- **Depletion:** Holes are pushed away, leaving behind immobile ionized acceptor atoms.
- **Inversion:** Electrons become sufficiently concentrated at the surface to make it behave like N-type silicon.

### 5. Threshold voltage (V_TH)

Threshold voltage is the gate-to-source voltage at which strong inversion is conventionally established.

A small positive gate voltage can begin to deplete holes, but it does not immediately create a strong conducting N-channel.

The gate voltage must become sufficiently large to establish the required electron concentration at the surface.

### Key understanding

\[
V_G \uparrow
\rightarrow \text{Hole repulsion}
\rightarrow \text{Depletion}
\rightarrow \text{Electron attraction}
\rightarrow \text{Inversion}
\]

**The gate controls channel formation electrostatically. It does not supply channel electrons through the gate oxide.**

---

## Learning Status

- [x] Understand the physical structure of enhancement-mode NMOS.
- [x] Understand P-type substrate and selectively doped N+ source/drain regions.
- [x] Understand how positive gate voltage creates an electric field.
- [x] Understand hole repulsion and depletion.
- [x] Understand electron attraction and inversion.
- [ ] Develop a deeper understanding of threshold voltage.
- [ ] Study MOSFET operating regions and drain current characteristics.

**Status:** Initial conceptual understanding completed. Further physical and mathematical development pending.
