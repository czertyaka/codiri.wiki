* yellow stands for user input data
* blue stands for reference data

```mermaid
flowchart TD
    E_max10 --> E_total10
    E_total10 --> cloud
    E_total10 -->|not IRG| inhalation
    E_total10 -->|not IRG| surface
    subgraph cloud
        E_cloud --> R_cloud
    end
    cloud --> concentration_integrals
    subgraph inhalation
        E_inh --> R_inh
        E_inh --> U_inh
    end
    inhalation --> concentration_integrals
    subgraph surface
        E_surf --> R_surf
    end
    surface --> deposition
    surface --> residence
    subgraph residence
        K --> λ_r
        K --> λ_l
        K --> t_l
    end
    subgraph deposition
        Cl --> V_g
    end
    deposition --> concentration_integrals
    deposition --> sediment_detachment
    subgraph sediment_detachment
        Λ --> K_0
        Λ --> K_r
        Λ --> I
    end
    subgraph concentration_integrals
        C --> Q
        C_z --> Q
    end
    concentration_integrals --> dilution
    subgraph dilution
        G --> z
        G --> u
        G --> a
        G_z --> a
    end
    dilution --> depletion
    dilution --> vert_dispersion_factor
    dilution --> dispersion_coeffs
    subgraph depletion
        F --> F_rad
        F --> F_dry
        F --> F_wet
    end
    depletion --> dilution
    depletion --> dispersion_coeffs
    depletion --> vert_dispersion_factor
    depletion --> deposition
    depletion --> sediment_detachment
    depletion --> residence
    subgraph vert_dispersion_factor
        GZ["G(z)"] --> H_mix
        GZ --> H_j
    end
    subgraph dispersion_coeffs
        σ_z --> p_z
        σ_z --> q_z
        σ_y --> p_y
        σ_y --> q_y
    end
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