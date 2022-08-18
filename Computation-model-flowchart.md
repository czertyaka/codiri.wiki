```mermaid
flowchart TD
    E_max10 --> E_total10
    E_total10 --> cloud
    E_total10 -->|not IRG| inhalation
    E_total10 -->|not IRG| surface
    subgraph cloud
        E_cloud --> R_cloud{{R_cloud}}
    end
    cloud --> concentration_integrals
    subgraph inhalation
        E_inh --> R_inh{{R_inh}}
        E_inh --> U_inh{{U_inh}}
    end
    inhalation --> concentration_integrals
    subgraph surface
        E_surf --> R_surf{{R_surf}}
    end
    surface --> deposition
    surface --> residence
    subgraph residence
        K --> λ_r{{λ_r}}
        K --> λ_l{{λ_l}}
        K --> t_l{{t_l}}
    end
    subgraph deposition
        Cl --> V_g{{V_g}}
    end
    deposition --> concentration_integrals
    deposition --> sediment_detachment
    subgraph sediment_detachment
        Λ --> K_0{{K_0}}
        Λ --> K_r{{K_r}}
        Λ --> I[/I/]
    end
    subgraph concentration_integrals
        C --> Q[/Q/]
        C_z --> Q
    end
    concentration_integrals --> dilution
    subgraph dilution
        G --> z{{z}}
        G --> u[/u/]
        G --> a[/a/]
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
        GZ["G(z)"] --> H_mix{{H_mix}}
        GZ --> H_j{{H_j}}
    end
    subgraph dispersion_coeffs
        σ_z --> p_z{{p_z}}
        σ_z --> q_z{{q_z}}
        σ_y --> p_y{{p_y}}
        σ_y --> q_y{{q_y}}
    end
    user_input_vals[/*/] --> user_input[[User input]]
    reference_vals{{*}} --> db[(Database)]
```