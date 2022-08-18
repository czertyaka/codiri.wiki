```mermaid
flowchart TD
    E_max10 -->|"(1)"| E_total10
    E_max1year["E_max>10"] -->|"(2)"| E_total1year["E_total>10"]
    E_total10 -->|"(3)"| cloud
    E_total10 -->|"(3)"| inhalation
    E_total10 -->|"(3)"| surface
    E_total1year -->|"(4)"| cloud
    E_total1year -->|"(4)"| inhalation
    E_total1year -->|"(4)"| surface
    E_total1year -->|"(4)"| food
    E_total1year -->|"(4)"| inner_irradiation
    E_total1year -->|"(4)"| x_max
    inner_irradiation --> not_implemented((Not implemented))
    subgraph cloud
        E_cloud -->|"(5)"| R_cloud{{R_cloud}}
    end
    cloud -->|"(5)"| concentration_integrals
    subgraph inhalation
        E_inh -->|"(8)"| R_inh{{R_inh}}
        E_inh -->|"(8)"| U_inh{{U_inh}}
    end
    inhalation -->|"(8)"| concentration_integrals
    subgraph surface
        E_surf -->|"(6)"| R_surf{{R_surf}}
    end
    surface -->|"(6)"| deposition
    surface -->|"(6)"| residence
    subgraph food
        E_food -->|"(9)"| R_food{{R_food}}
    end
    food -->|"(9)"| food_intake
    food -->|"(9)"| nuclide_intake
    subgraph food_intake
        U_food -->|"(10)"| E_r{{E_r}}
        U_food -->|"(10)"| E_6{{E_6}}
        U_food -->|"(10)"| U_food6{{U_food6}}
    end
    subgraph nuclide_intake
        C_n -->|"A1(6)"| K_1n{{K_1n}}
        C_n -->|"A1(6)"| K_2n{{K_2n}}
    end
    nuclide_intake -->|"A1(6)"| concentration_integrals
    nuclide_intake -->|"A1(6)"| deposition
    nuclide_intake -->|"A1(6)"| sediment_detachment
    subgraph residence
        K -->|"(7)"| λ_r{{λ_r}}
        K -->|"(7)"| λ_l{{λ_l}}
        K -->|"(7)"| t_l{{t_l}}
    end
    subgraph deposition
        Cl -->|"A1(5)"| V_g{{V_g}}
    end
    deposition -->|"A1(5)"| concentration_integrals
    deposition -->|"A1(5)"| sediment_detachment
    subgraph sediment_detachment
        Λ -->|"A2(17)"| K_0{{K_0}}
        Λ -->|"A2(17)"| K_r{{K_r}}
        Λ -->|"A2(17)"| I[/I/]
    end
    subgraph concentration_integrals
        C -->|"A1(1)"| Q[/Q/]
        C_z -->|"A1(2)"| Q
    end
    concentration_integrals -->|"A1(1), A1(2)"| dilution
    subgraph dilution
        G -->|"A2(11)"| z{{z}}
        G -->|"A2(11)"| u[/u/]
        G -->|"A2(11)"| a[/a/]
        G_z -->|"A2(13)"| a
    end
    dilution -->|"A2(11), A2(13)"| depletion
    dilution -->|"A2(11)"| vert_dispersion_factor
    dilution -->|"A2(11), A2(13)"| dispersion_coeffs
    subgraph depletion
        F -->|"A2(18)"| F_rad
        F -->|"A2(18)"| F_dry
        F -->|"A2(18)"| F_wet
    end
    depletion -->|"A2(14), A2(15), A2(16)"| dilution
    depletion -->|"A2(15)"| dispersion_coeffs
    depletion -->|"A2(15)"| vert_dispersion_factor
    depletion -->|"A2(15)"| deposition
    depletion -->|"A2(16)"| sediment_detachment
    depletion -->|"A2(14)"| residence
    subgraph vert_dispersion_factor
        GZ["G(z)"] -->|"A2(12)"| H_mix{{H_mix}}
        GZ -->|"A2(12)"| H_j{{H_j}}
    end
    subgraph dispersion_coeffs
        σ_z -->|"A2(19)"| p_z{{p_z}}
        σ_z -->|"A2(19)"| q_z{{q_z}}
        σ_y -->|"A2(20)"| p_y{{p_y}}
        σ_y -->|"A2(20)"| q_y{{q_y}}
    end
    subgraph Legend
        direction LR
        start1[*] -->|"(#N), where #N stands for formula number"| end1[ ]
        style end1 height:0px;
        start2[*] -->|"A#M(#N), where #N stands for formula number from Appendix #M"| end2[ ]
        style end2 height:0px;
        user_input_vals[/*/] --> user_input[/User input/]
        reference_vals{{*}} --> db[(Database)]
    end
```