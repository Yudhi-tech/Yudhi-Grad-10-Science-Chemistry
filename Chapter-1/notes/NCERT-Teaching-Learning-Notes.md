# Teaching & Learning Notes

## Chapter 1 — Chemical Reactions and Equations

### Section 1.2: Types of Chemical Reactions

**Subject:** Science (Chemistry) | **Class:** Grade 10 | **Board:** NCERT

---

## Overview Map — All Five Reaction Types

Before studying individual types, it helps to see how all five connect and how they differ from each other.

```mermaid
mindmap
  root((Chemical Reactions))
    Combination
      A + B → AB
      Two or more reactants
      Single product formed
      Usually exothermic
    Decomposition
      AB → A + B
      Single reactant
      Two or more products
      Opposite of combination
      Needs energy input
    Displacement
      A + BC → AC + B
      More reactive element wins
      One element displaces another
    Double Displacement
      AB + CD → AD + CB
      Ions exchange partners
      Often forms a precipitate
    Redox
      Oxidation and reduction together
      Gain or loss of oxygen
      Gain or loss of hydrogen
```

> **Teacher's note:** Ask the student to cover the right side of each branch and try to recall the key feature from memory. This is a good warm-up at the start of the lesson.

---

## 1. Combination Reactions

### Definition

A **combination reaction** is one in which **two or more substances (elements or compounds) combine to form a single new product**.

**General form:**

```
A + B → AB
```

### How to recognise it

- Multiple reactants on the left-hand side (LHS)
- **Only one product** on the right-hand side (RHS)
- Heat is usually released (exothermic)

---

### Flowchart — Combination Reaction

```mermaid
flowchart TD
    A["Reactant A"] --> P["Single Product AB"]
    B["Reactant B"] --> P
    style A fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style B fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style P fill:#AFA9EC,stroke:#534AB7,color:#3C3489
```

---

### Examples from the Chapter

|Reaction|Equation|Observation|
|---|---|---|
|Burning of magnesium|`2Mg(s) + O₂(g) → 2MgO(s)`|Dazzling white flame, white ash formed|
|Slaked lime formation|`CaO(s) + H₂O(l) → Ca(OH)₂(aq) + Heat`|Beaker becomes very hot|
|Burning of coal|`C(s) + O₂(g) → CO₂(g)`|Carbon dioxide released|
|Formation of water|`2H₂(g) + O₂(g) → 2H₂O(l)`|Explosive reaction|

---

### Exothermic Reactions — A Sub-category

Combination reactions are almost always **exothermic** — they **release heat** along with forming the product.

```mermaid
flowchart LR
    R["Reactants\n(higher energy)"] -->|"reaction occurs"| P["Products\n(lower energy)"]
    P --> H["Heat released\nto surroundings 🔥"]
    style R fill:#FAC775,stroke:#854F0B,color:#633806
    style P fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style H fill:#F5C4B3,stroke:#993C1D,color:#712B13
```

**Other examples of exothermic reactions:**

- Burning of natural gas: `CH₄(g) + 2O₂(g) → CO₂(g) + 2H₂O(g)`
- Respiration: `C₆H₁₂O₆(aq) + 6O₂(aq) → 6CO₂(aq) + 6H₂O(l) + energy`
- Decomposition of vegetable matter into compost

> **Important application:** After whitewashing with Ca(OH)₂, it reacts with CO₂ in air over 2–3 days to form CaCO₃ — giving the wall its shiny finish. Marble also has the formula CaCO₃.

---

## 2. Decomposition Reactions

### Definition

A **decomposition reaction** is one in which a **single compound breaks down into two or more simpler substances** when energy is supplied.

**General form:**

```
AB → A + B
```

Decomposition is the **exact opposite** of a combination reaction.

---

### Three Types of Decomposition

```mermaid
flowchart TD
    D["Decomposition Reaction\nAB → A + B"] --> T["Thermal\nDecomposition"]
    D --> P["Photolytic\nDecomposition"]
    D --> E["Electrolytic\nDecomposition"]

    T --> T1["Energy source: Heat 🔥\nExample: CaCO₃ → CaO + CO₂"]
    P --> P1["Energy source: Light 💡\nExample: 2AgCl → 2Ag + Cl₂"]
    E --> E1["Energy source: Electricity ⚡\nExample: 2H₂O → 2H₂ + O₂"]

    style D fill:#AFA9EC,stroke:#534AB7,color:#3C3489
    style T fill:#FAC775,stroke:#854F0B,color:#633806
    style P fill:#FAC775,stroke:#854F0B,color:#633806
    style E fill:#FAC775,stroke:#854F0B,color:#633806
    style T1 fill:#FAEEDA,stroke:#854F0B,color:#633806
    style P1 fill:#FAEEDA,stroke:#854F0B,color:#633806
    style E1 fill:#FAEEDA,stroke:#854F0B,color:#633806
```

---

### Thermal Decomposition — Examples

**1. Calcium carbonate (limestone):**

```
CaCO₃(s) → CaO(s) + CO₂(g)
         Heat
```

- CaO (quick lime) is used in cement manufacture.
- This is the basis of the lime industry.

**2. Ferrous sulphate:**

```
2FeSO₄(s) → Fe₂O₃(s) + SO₂(g) + SO₃(g)
          Heat
```

- Green crystals of FeSO₄ turn reddish-brown Fe₂O₃ on heating.
- Characteristic smell of burning sulphur is noticed.

**3. Lead nitrate:**

```
2Pb(NO₃)₂(s) → 2PbO(s) + 4NO₂(g) + O₂(g)
             Heat
```

- Brown fumes of nitrogen dioxide (NO₂) are produced.

---

### Photolytic Decomposition — Examples

**1. Silver chloride:**

```
2AgCl(s) → 2Ag(s) + Cl₂(g)
         Sunlight
```

- White AgCl turns **grey** in sunlight — this is used in **black and white photography**.

**2. Silver bromide:**

```
2AgBr(s) → 2Ag(s) + Br₂(g)
         Sunlight
```

---

### Electrolytic Decomposition — Electrolysis of Water

```mermaid
flowchart LR
    W["H₂O\nWater"] -->|"Electric current\n6V battery"| H2["H₂ gas\nat cathode"]
    W -->|"Electric current\n6V battery"| O2["O₂ gas\nat anode"]

    H2 --> N1["Volume = 2 parts\nBurns with a pop"]
    O2 --> N2["Volume = 1 part\nRelights a glowing splint"]

    style W fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style H2 fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style O2 fill:#FAC775,stroke:#854F0B,color:#633806
    style N1 fill:#E1F5EE,stroke:#0F6E56,color:#085041
    style N2 fill:#FAEEDA,stroke:#854F0B,color:#633806
```

**Equation:**

```
2H₂O(l) → 2H₂(g) + O₂(g)
         Electricity
```

> **Key observation:** H₂ is produced in **double** the volume of O₂ — matching the 2:1 ratio in the equation.

---

### Endothermic Reactions — Energy is Absorbed

All decomposition reactions require energy input and are therefore **endothermic**.

```mermaid
flowchart LR
    E["Energy absorbed\nfrom surroundings ❄️"] --> R["Reactants"]
    R -->|"reaction occurs"| P["Products\n(bonds broken)"]
    style E fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style R fill:#FAC775,stroke:#854F0B,color:#633806
    style P fill:#AFA9EC,stroke:#534AB7,color:#3C3489
```

---

### Combination vs Decomposition — Side by Side

```mermaid
flowchart LR
    subgraph COMB["Combination"]
        direction TB
        ca["A"] --> cp["AB"]
        cb["B"] --> cp
    end

    subgraph DECOMP["Decomposition"]
        direction TB
        dr["AB"] --> da["A"]
        dr --> db["B"]
    end

    COMB <-->|"opposites"| DECOMP
```

|Feature|Combination|Decomposition|
|---|---|---|
|Reactants|Two or more|One|
|Products|One|Two or more|
|Energy|Usually released (exothermic)|Always absorbed (endothermic)|
|Direction|Building up|Breaking down|
|Example|CaO + H₂O → Ca(OH)₂|CaCO₃ → CaO + CO₂|

---

## 3. Displacement Reactions

### Definition

A **displacement reaction** occurs when a **more reactive element displaces a less reactive element** from its compound in solution.

**General form:**

```
A + BC → AC + B
```

Element A is more reactive than element B, so A replaces B in the compound.

---

### Flowchart — Displacement Reaction

```mermaid
flowchart LR
    A["More reactive\nelement A\n(e.g. Fe)"] --> AC["New compound\nAC\n(e.g. FeSO₄)"]
    BC["Compound BC\n(e.g. CuSO₄)"] --> AC
    BC --> B["Displaced element B\n(e.g. Cu deposited)"]

    style A fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style BC fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style AC fill:#AFA9EC,stroke:#534AB7,color:#3C3489
    style B fill:#D3D1C7,stroke:#5F5E5A,color:#444441
```

---

### Examples from the Chapter

**1. Iron displacing copper (Activity 1.9):**

```
Fe(s) + CuSO₄(aq) → FeSO₄(aq) + Cu(s)
```

- Iron nails turn **brownish** — copper deposits on them.
- Blue colour of CuSO₄ solution **fades** as Cu²⁺ ions are used up.
- Iron is more reactive than copper.

**2. Zinc displacing copper:**

```
Zn(s) + CuSO₄(aq) → ZnSO₄(aq) + Cu(s)
```

**3. Lead displacing copper:**

```
Pb(s) + CuCl₂(aq) → PbCl₂(aq) + Cu(s)
```

> **Key principle:** An element can only displace another element that is **less reactive** than itself. This is governed by the **reactivity series**.

---

### Reactivity Context

```mermaid
flowchart TD
    Top["Higher reactivity\n(Zn, Fe, Pb)"] -->|"can displace"| Bot["Lower reactivity\n(Cu, Ag, Au)"]
    style Top fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style Bot fill:#D3D1C7,stroke:#5F5E5A,color:#444441
```

---

## 4. Double Displacement Reactions

### Definition

A **double displacement reaction** occurs when **two compounds react and exchange their ions** to form two new compounds. One of the products is usually insoluble (a precipitate) or water.

**General form:**

```
AB + CD → AD + CB
```

---

### How Ion Exchange Works

```mermaid
flowchart LR
    AB["AB\nNa₂SO₄"] -->|"Na⁺ moves to Cl⁻"| CB["CB\nNaCl\n(stays in solution)"]
    CD["CD\nBaCl₂"] -->|"Ba²⁺ moves to SO₄²⁻"| AD["AD\nBaSO₄\n(precipitate ↓)"]

    style AB fill:#F4C0D1,stroke:#993556,color:#72243E
    style CD fill:#FAC775,stroke:#854F0B,color:#633806
    style CB fill:#D3D1C7,stroke:#5F5E5A,color:#444441
    style AD fill:#AFA9EC,stroke:#534AB7,color:#3C3489
```

---

### The Key Example (Activity 1.10)

```
Na₂SO₄(aq) + BaCl₂(aq) → BaSO₄(s)↓ + 2NaCl(aq)
(Sodium        (Barium      (Barium     (Sodium
sulphate)      chloride)    sulphate)   chloride)
```

- White precipitate of **BaSO₄** is insoluble — it settles to the bottom.
- NaCl remains dissolved in solution.
- This is also called a **precipitation reaction**.

---

### Displacement vs Double Displacement — Key Difference

```mermaid
flowchart TD
    subgraph Single["Single Displacement\nA + BC → AC + B"]
        direction LR
        s1["One element\nmoves"] --> s2["Element B is\nfreed from compound"]
    end

    subgraph Double["Double Displacement\nAB + CD → AD + CB"]
        direction LR
        d1["Both compounds\nswap ions"] --> d2["Two new compounds\nare formed"]
    end

    Note["Key distinction:\nSingle = one element is reactive enough to push another out\nDouble = both compounds break apart and reform with swapped partners"]

    style Note fill:#E1F5EE,stroke:#0F6E56,color:#085041
```

|Feature|Displacement|Double Displacement|
|---|---|---|
|Reactants|Element + Compound|Compound + Compound|
|What happens|One element replaces another|Two ions exchange partners|
|Product type|One compound + one free element|Two new compounds|
|Driving force|Reactivity difference|Formation of precipitate/water|
|Example|Fe + CuSO₄ → FeSO₄ + Cu|Na₂SO₄ + BaCl₂ → BaSO₄↓ + 2NaCl|

---

## 5. Oxidation and Reduction (Redox Reactions)

### Definitions

|Term|Means|
|---|---|
|**Oxidation**|Gain of oxygen **OR** loss of hydrogen|
|**Reduction**|Loss of oxygen **OR** gain of hydrogen|
|**Redox reaction**|Both oxidation and reduction occur simultaneously|
|**Oxidising agent**|Substance that oxidises another — it gets reduced itself|
|**Reducing agent**|Substance that reduces another — it gets oxidised itself|

> **Memory aid — OIL RIG:** **O**xidation **I**s **L**oss (of hydrogen) · **R**eduction **I**s **G**ain (of hydrogen)

---

### The Core Concept — They Always Occur Together

```mermaid
flowchart LR
    subgraph Reaction["CuO + H₂ → Cu + H₂O\n(heated)"]
        direction TB
        CuO["CuO\nCopper oxide"] -->|"loses oxygen\n→ REDUCED"| Cu["Cu\nCopper metal"]
        H2["H₂\nHydrogen"] -->|"gains oxygen\n→ OXIDISED"| H2O["H₂O\nWater"]
    end

    OA["Oxidising agent\n= CuO\n(gets reduced)"]
    RA["Reducing agent\n= H₂\n(gets oxidised)"]

    CuO -.->|"is the"| OA
    H2 -.->|"is the"| RA

    style CuO fill:#FAC775,stroke:#854F0B,color:#633806
    style Cu fill:#D3D1C7,stroke:#5F5E5A,color:#444441
    style H2 fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style H2O fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style OA fill:#FAEEDA,stroke:#854F0B,color:#633806
    style RA fill:#E6F1FB,stroke:#185FA5,color:#0C447C
```

---

### Oxidation by Gain of Oxygen — Activity 1.11

```
2Cu(s) + O₂(g) → 2CuO(s)
               Heat
```

- Copper powder becomes coated with **black** copper(II) oxide.
- Copper **gains oxygen** → it is **oxidised**.
- If hydrogen gas is then passed over hot CuO:

```
CuO(s) + H₂(g) → Cu(s) + H₂O(l)
               Heat
```

- Black coating turns **brown** again (copper is restored).
- CuO **loses oxygen** → it is **reduced**.
- H₂ **gains oxygen** → it is **oxidised**.

---

### Further Redox Examples

**Example 1:**

```
ZnO + C → Zn + CO
```

- ZnO loses oxygen → **ZnO is reduced**
- C gains oxygen → **C is oxidised**

**Example 2:**

```
MnO₂ + 4HCl → MnCl₂ + 2H₂O + Cl₂
```

- MnO₂ loses oxygen → **MnO₂ is reduced**
- HCl loses hydrogen (to form water) → **HCl is oxidised**

---

### Identifying Oxidation and Reduction — Decision Flowchart

```mermaid
flowchart TD
    Start["Look at a substance\nin the reaction"] --> Q1{"Does it gain\noxygen?"}
    Q1 -->|Yes| Ox["OXIDISED"]
    Q1 -->|No| Q2{"Does it lose\noxygen?"}
    Q2 -->|Yes| Red["REDUCED"]
    Q2 -->|No| Q3{"Does it lose\nhydrogen?"}
    Q3 -->|Yes| Ox2["OXIDISED"]
    Q3 -->|No| Q4{"Does it gain\nhydrogen?"}
    Q4 -->|Yes| Red2["REDUCED"]
    Q4 -->|No| N["Neither\n(not involved in redox)"]

    style Ox fill:#FAC775,stroke:#854F0B,color:#633806
    style Ox2 fill:#FAC775,stroke:#854F0B,color:#633806
    style Red fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style Red2 fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style N fill:#D3D1C7,stroke:#5F5E5A,color:#444441
```

---

## 6. Oxidation in Everyday Life

### 6.1 Corrosion

```mermaid
flowchart LR
    M["Metal surface\n(shiny, reactive)"] -->|"exposed to\nmoisture + air"| C["Corrosion\n(slow oxidation)"]
    C --> Fe["Iron → Rust\n(reddish brown Fe₂O₃·xH₂O)"]
    C --> Cu["Copper → Green coating\n(basic copper carbonate)"]
    C --> Ag["Silver → Black tarnish\n(Ag₂S)"]

    style M fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style C fill:#F5C4B3,stroke:#993C1D,color:#712B13
    style Fe fill:#F0997B,stroke:#993C1D,color:#712B13
    style Cu fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style Ag fill:#D3D1C7,stroke:#5F5E5A,color:#444441
```

**Prevention of corrosion:**

- Painting iron surfaces to prevent contact with air and moisture
- Galvanising (coating with zinc)
- Alloying metals

---

### 6.2 Rancidity

When fats and oils in food are **oxidised**, the smell and taste change — this is called **rancidity**.

```mermaid
flowchart LR
    F["Fats/Oils\nin food"] -->|"react with\noxygen in air"| R["Rancid food\n(bad smell, altered taste)"]
    
    P1["Antioxidants added\nto food packaging"] -->|"slows down"| R
    P2["Airtight containers"] -->|"reduces"| R
    P3["Nitrogen flushing\nin chip packets"] -->|"prevents"| R

    style F fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style R fill:#F5C4B3,stroke:#993C1D,color:#712B13
    style P1 fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style P2 fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style P3 fill:#B5D4F4,stroke:#185FA5,color:#0C447C
```

> **Why nitrogen?** Nitrogen is an inert gas — it does not react with the fats. Replacing oxygen with nitrogen in the packet prevents oxidation entirely.

---

## 7. Comprehensive Summary — All Reaction Types

```mermaid
flowchart TD
    CR["Chemical Reactions\n(Section 1.2)"]

    CR --> C["1. Combination\nA + B → AB\nExothermic\nEx: CaO + H₂O → Ca(OH)₂"]
    CR --> D["2. Decomposition\nAB → A + B\nEndothermic\nEx: CaCO₃ → CaO + CO₂"]
    CR --> S["3. Displacement\nA + BC → AC + B\nEx: Fe + CuSO₄ → FeSO₄ + Cu"]
    CR --> DD["4. Double Displacement\nAB + CD → AD + CB\nEx: Na₂SO₄ + BaCl₂ → BaSO₄↓ + 2NaCl"]
    CR --> RX["5. Redox\nOxidation + Reduction together\nEx: CuO + H₂ → Cu + H₂O"]

    C <-->|"opposites"| D

    RX --> OX["Oxidation\nGains O or loses H"]
    RX --> RE["Reduction\nLoses O or gains H"]

    OX --> EL["Everyday: Corrosion,\nRancidity, Burning"]

    style CR fill:#AFA9EC,stroke:#534AB7,color:#3C3489
    style C fill:#9FE1CB,stroke:#0F6E56,color:#085041
    style D fill:#FAC775,stroke:#854F0B,color:#633806
    style S fill:#B5D4F4,stroke:#185FA5,color:#0C447C
    style DD fill:#F4C0D1,stroke:#993556,color:#72243E
    style RX fill:#F5C4B3,stroke:#993C1D,color:#712B13
    style OX fill:#FAEEDA,stroke:#854F0B,color:#633806
    style RE fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    style EL fill:#D3D1C7,stroke:#5F5E5A,color:#444441
```

---

## 8. Important Equations to Remember

|Reaction|Equation|Type|
|---|---|---|
|Magnesium burning|`2Mg + O₂ → 2MgO`|Combination + Redox|
|Slaked lime|`CaO + H₂O → Ca(OH)₂ + Heat`|Combination (exothermic)|
|Limestone decomposition|`CaCO₃ → CaO + CO₂`|Thermal decomposition|
|Water electrolysis|`2H₂O → 2H₂ + O₂`|Electrolytic decomposition|
|Silver chloride in light|`2AgCl → 2Ag + Cl₂`|Photolytic decomposition|
|Iron in copper sulphate|`Fe + CuSO₄ → FeSO₄ + Cu`|Displacement|
|Barium sulphate test|`Na₂SO₄ + BaCl₂ → BaSO₄↓ + 2NaCl`|Double displacement|
|Copper oxide + hydrogen|`CuO + H₂ → Cu + H₂O`|Redox|
|Thermite reaction|`Fe₂O₃ + 2Al → Al₂O₃ + 2Fe`|Displacement + Redox|
|Respiration|`C₆H₁₂O₆ + 6O₂ → 6CO₂ + 6H₂O + energy`|Combination (exothermic)|

---

## 9. Common Exam Pointers

1. **Combination vs Decomposition:** Always check the number of reactants and products. One product = combination; one reactant = decomposition.
    
2. **Exothermic vs Endothermic:** Heat _released_ = exothermic. Energy _absorbed_ = endothermic. All decomposition reactions are endothermic.
    
3. **Single vs Double Displacement:** In single displacement, a free element replaces an element in a compound. In double displacement, two compounds swap their ions — neither reactant is a free element.
    
4. **Redox identification:** Look at what oxygen or hydrogen is doing to each substance. A substance can be both oxidised and a reducing agent at the same time.
    
5. **Precipitate:** A white or coloured insoluble solid formed in solution. Example: BaSO₄ (white), PbI₂ (yellow). Precipitation reactions are a sub-type of double displacement.
    
6. **Photography link:** AgCl and AgBr decompose in light → Ag deposits → image forms on film. This is photolytic decomposition.
    
7. **Nitrogen in chips:** Prevents rancidity (oxidation of fats). Not for preservation in a biological sense — purely chemical prevention.
    

---

_Notes prepared for Grade 10 NCERT Science — Chapter 1: Chemical Reactions and Equations_ _Section 1.2 — Types of Chemical Reactions_