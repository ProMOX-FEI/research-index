# Modelling

ProMOX develops models that connect molecular structure and reaction mechanisms to transport phenomena and process performance. The choice of model depends on the scientific question, the physical mechanisms we can describe and the data available to test predictions.

## Modelling approaches

- **Atomistic and molecular modelling.** Representing individual atoms and molecules allows us to investigate how molecular structure and intermolecular interactions influence properties and reactivity.
- **Chemical kinetics.** Kinetic models describe how reaction rates depend on concentrations, temperature and other operating conditions. They allow us to test proposed mechanisms against experimental observations.
- **Physics-based modelling.** Models of transport phenomena describe how quantities vary in space and time. In a packed bed, for example, absorption and scattering determine how light reaches different regions of the bed.
- **Machine learning.** Models trained on experimental data can relate molecular structure to chemical reactivity. For example, molecular fingerprints can serve as inputs to predict reaction rate constants for new compounds.
- **Process modelling.** Material and energy balances, thermodynamic relations and equipment models describe how individual operations interact. These models provide the basis for [process simulation](../simulation/), optimization and control.

These approaches can be combined. A reactor model can use a predicted rate constant in a kinetic expression and a local light field from a radiation transport model to calculate how the reaction rate varies throughout an illuminated bed.
