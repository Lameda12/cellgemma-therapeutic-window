# CellGemma Therapeutic-Window Counter-Screening

On-target, off-tumor safety screening for CAR T sensitizers using Google DeepMind's [`google/cellgemma-e4b`](https://huggingface.co/google/cellgemma-e4b).

## DMSO-Calibrated Results (`GPNMB`)

| drug          |   tumor_delta_vs_DMSO |   max_healthy_delta_vs_DMSO | worst_healthy_organ            |   cd8_tcell_delta |   TWI_calibrated |
|:--------------|----------------------:|----------------------------:|:-------------------------------|------------------:|-----------------:|
| DMH-1         |                 7.098 |                       2.084 | Healthy_Lung_Alveolar_AT2      |            -6.78  |            5.014 |
| Tesaglitazar  |                 0.319 |                      -2.156 | Healthy_Kidney_Proximal_Tubule |           -11.255 |            2.475 |
| NVP-BHG712    |                -9.401 |                      -7.631 | Healthy_Kidney_Proximal_Tubule |           -14.161 |           -1.769 |
| Marimastat    |                -1.531 |                       1.036 | Healthy_Cardiomyocyte          |           -15.581 |           -2.566 |
| Imatinib      |                 2.028 |                       5.66  | Healthy_Cortical_Neuron        |            -8.085 |           -3.633 |
| TGX-221       |                -4.461 |                      -0.023 | Healthy_Cortical_Neuron        |            -5.397 |           -4.438 |
| Dexamethasone |                -4.528 |                       0.218 | Healthy_CD8_T_Cell             |             0.218 |           -4.746 |
| Vorinostat    |                -9.31  |                       1.952 | Healthy_Cardiomyocyte          |           -10.769 |          -11.262 |

[results/cellgemma_v2_therapeutic_window.png]

## Notes
- Executed on Colab GPU (`Tesla T4`) in 4-bit NF4 mode.
- Research hypothesis generator only; mRNA shifts require wet-lab flow-cytometry validation on surface protein.
