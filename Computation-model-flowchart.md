* yellow stands for user input data
* blue stands for reference data

```mermaid
graph TD
    E_max10 --> E_total10
    E_total10 --> E_cloud
    E_total10 -->|not IRG| E_inh
    E_total10 -->|not IRG| E_surf
    E_cloud --> R_cloud
    E_cloud --> C
    E_inh --> R_inh
    E_inh --> U_inh
    E_inh --> C
    E_surf --> R_surf
    E_surf --> K
    E_surf --> Cl
    K --> λ_l
    K --> λ_r
    K --> t_l
    Cl --> C
    Cl --> C_z
    Cl --> V_g
    Cl --> Λ
    Λ --> K_0
    Λ --> I
    Λ --> K_r
    C_z --> Q
    C_z --> G_z
    C --> Q
    C --> G
    G --> a
    G --> F
    G --> u
    G --> z
    G --> σ_z
    G --> σ_y
    G --> GZ["G(z)"]
    GZ --> H_mix
    GZ --> H_j
    σ_z --> p_z
    σ_z --> q_z
    σ_y --> p_y
    σ_y --> q_y
    F --> F_rad
    F --> F_dry
    F --> F_wet
    G_z --> a
    G_z --> F
    G_z --> u
    G_z --> σ_y
    F_rad --> u
    F_rad --> λ_r
    F_dry --> V_g
    F_dry --> u
    F_dry --> σ_z
    F_dry --> H_j
    F_wet --> Λ
    F_wet --> u
    style R_surf fill:#00008b
    style U_inh fill:#00008b
    style R_inh fill:#00008b
    style R_cloud fill:#00008b
    style H_j fill:#00008b
    style H_mix fill:#00008b
    style p_y fill:#00008b
    style q_y fill:#00008b
    style p_z fill:#00008b
    style q_z fill:#00008b
    style z fill:#00008b
    style K_0 fill:#00008b
    style V_g fill:#00008b
    style K_r fill:#00008b
    style t_l fill:#00008b
    style λ_l fill:#00008b
    style λ_r fill:#00008b
    style I fill:#8B8000
    style Q fill:#8B8000
    style a fill:#8B8000
    style u fill:#8B8000
```