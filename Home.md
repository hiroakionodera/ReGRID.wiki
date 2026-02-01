# ReGRID Model Description

## Objective Function

- The unit fixed cost is the annual present value discounted by the capital recovery factor.
- The unit fixed costs of transmission depend on distance, current type (DC and AC), and cable type (submarine or onshore).
- $M$ is a penalty term introduced to ensure numerical stability of the optimal solution multiplied by minuscule weight $\epsilon$ (10⁻² ¥/kWh).

$$
\text{min} 
\left[ 
    \sum_{r,g} {c_g \cdot W_{r,g}}
    + \sum_{r,r'} {c_{r'} \cdot G_{r,r'}}
    + \sum_{r,g,t} {ċ_g \cdot P_{r,g,t}}
    + \sum_{r,f,t} {ċ_f \cdot I_{r,f,t}}
    + \sum_{r,t} {ċ_c \cdot C_{r,t}}
    + \epsilon \cdot M 
\right]
% \quad \text{(1)}
$$

$$
M = \sum_{r,r',t} (T_{r,r',t}^+ + T_{r,r',t}^-) 
    + \sum_{r,s,t} (S_{r,s,t}^+ + S_{r,s,t}^-)
$$

<br>

## Electricity Balance Constraints

- The sum of generation, import, and discharge matches demand, export, charge, and curtailment in all regions every time step.

$$
\sum_{g \in \text{VRE}} {h_{r,g,t} \cdot W_{r,g}} +
\sum_{g \in \text{DG}} P_{r,g,t} +
\sum_{r'} T_{r,r',t}^+ +
\sum_{g \in \text{ST}} S_{r,g,t}^- 
= d_{r,t} +
D_{r,t}^{\text{DAC}} +
D_{r,t}^{\text{P2G}} +
\sum_{r'} T_{r,r',t}^- +
\sum_{g \in \text{ST}} S_{r,g,t}^+ +
U_{r,t}
\quad \forall r,t
$$

<br>

## Hydrogen Balance Constraints
- FC: Hydrogen fuel cell

$$
P_{r,t}^{H_2} + S_{r,H_2,t}^- = d_{r,t}^{H_2} + S_{r,H_2,t}^+ + \frac{P_{r,FC,t}}{\eta_{FC}}
\quad \forall r,t
$$

<br>

## Energy Resource Potential Constraints
Variable renewable energy

$$
W_{r,g} \leq p_{r,g} 
\quad \forall r,g \in VRE
$$

Biomass energy

$$
\sum_r \sum_t \sum_{g \in BE} P_{r,g,t} \leq \sum_r p_{r,biomass} 
$$

Waste energy

$$
\sum_t \sum_{g \in WE} P_{r,g,t} \leq p_{r,g} 
\quad \forall r
$$

<br>

## Dispatchable Generation Capacity Definition

$$
P_{r,g,t} \leq W_{r,g} 
\quad \forall r,t,g \in DG
$$

<br>

## Existing Capacity Constraints

$$
w_{r,g} \leq W_{r,g}
\quad \forall r,g
$$

<br>

## Transmission Consistency Constraints

$$
\eta_{r,r'} \cdot T_{r,r',t}^- = T_{r',r,t}^+
\quad \forall r,r',t
$$

<br>

## Transmission Line Capacity Definition

$$
T_{r,r',t}^- \leq G_{r,r'}
\quad \forall r,r',t
$$

<br>

$$
w_{r,r'} \leq G_{r,r'}
\quad \forall r,r'
$$

<br>

## Storage Consistency Constraints

$$
S_{r,g,t}^{SoC} = S_{r,g,t-1}^{SoC} + \eta_g \cdot S_{r,g,t}^+ - \frac{1}{\eta_g} \cdot S_{r,g,t}^-
\quad \forall r,t,g \in ST
$$

<br>

## Storage Capacity Definition

$$
S_{r,g,t}^+ + S_{r,g,t}^- \leq W_{r,t,g} 
\quad \forall r,g \in ST
$$

$$
S_{r,g,t}^{SoC} \leq W'_{r,g} 
\quad \forall r,t,g \in ST
$$

<br>

## Operating Reserve Constraints
<!-- Capacity reserve

$$
\sum_{r,g \in (GE,ST)} W_{r,g} \geq 1.1 \cdot \max_t \left(\sum_r d_{r,t}\right)
$$ -->

<!-- Flexibility reserve -->

$$
\sum_{g \in DG} (W_{r,g} - P_{r,g,t}) + \sum_{g \in ST} \eta_g \cdot S_{r,g,t}^{SoC} \geq 0.1 \cdot \sum_r d_{r,t}
\quad \forall t
$$

<br>

## CO₂ Emissions Constraints

$$
\sum_{r,t,g \in DG} \left(e_{g} \cdot P_{r,g,t} \right) 
- \sum_{r,t} \left(\pi_{BECCS} \cdot P_{r,BECCS,t} + \pi_{DAC} \cdot D_{r,t}^{DAC} \right)
\leq cb
$$

<br>

## CCS Constraints

$$
\sum_t \pi_{DAC} \cdot D_{r,t}^{DAC} \leq p_{r}^{CCS}
\quad \forall r
$$


<br>
<br>


## Nomenclature

| Variable | Description | Unit |
|:---|:---|:---|
| **Static variables** | | |
| $c_g$ | Unit fixed cost for generation, conversion, and storage<br>(\$/MWh for energy capacity of storage) | \$/MW or \$/MWh |
| $c_{r,r'}$ | Unit fixed cost for transmission line | \$/MW |
| $ċ_g$ | Unit variable cost for generation | \$/MWh |
| $ċ_f$ | Unit variable cost for fuel import | \$/MWh |
| $ċ_c$ | Unit variable cost for carbon sequestration | \$/tCO₂ |
| $\epsilon$ | Minuscule cost | \$/MWh |
| $w$ | Existing capacity | MW |
| $d$ | Final electricity demand | MWh |
| $d^{H_2}$ | Final hydrogen demand | MWh |
| $p$ | Renewable energy potential | MW |
| $p^{CCS}$ | Carbon sequestration potential | tCO₂ |
| $cb$ | Annual CO₂ emissions | tCO₂ |
| $e$ | CO₂ emission factor | tCO₂/MWh |
| $\pi$ | CO₂ removal factor | tCO₂/MWh |
| $h$ | Capacity factor of generation | [0,1] |
| **Decision variables** | | |
| $P$ | Electricity generation | MWh |
| $P^{H_2}$ | Hydrogen production | MWh |
| $U$ | Curtailment | MWh |
| $S^+$ | Charge to storage | MWh |
| $S^-$ | Discharge from storage | MWh |
| $S^{SoC}$ | State of charge | MWh |
| $C$ | Carbon sequestration | tCO₂ |
| $I$ | Fuel import | MWh |
| $D^{DAC}$ | Electricity demand of DAC | MWh |
| $D^{P2G}$ | Electricity demand of P2G | MWh |
| $T^+$ | Electricity import | MWh |
| $T^-$ | Electricity export | MWh |
| $G$ | Transmission line capacity | MW |
| $W$ | Capacity of generation, conversion, and storage technologies | MW |
| $W'$ | Energy capacity of storage technologies | MWh |
| **Subscript** | | |
| $r$ | Node | |
| $r'$ | Adjacent node | |
| $t$ | Time | |
| $g$ | Technology | |
| $f$ | Fuel | |
| **Set** | | |
| $R$ | All nodes | |
| $VRE$ | Variable renewable energy generation technologies | |
| $DG$ | Dispatchable generation technologies | |
| $ST$ | Storage technologies | |
| $BE$ | Biomass energy generation technologies | |
| $WE$ | Waste energy generation technologies | |
