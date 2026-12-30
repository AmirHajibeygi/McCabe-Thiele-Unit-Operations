# McCabe–Thiele Binary Distillation Exercises

**SEPARATION PROCESSES · DISTILLATION**  
[Research portfolio](https://github.com/AmirHajibeygi) · [All projects](https://github.com/AmirHajibeygi?tab=repositories)

---

<div align="center">

<img src="images1/Res3.PNG" alt="Example McCabe–Thiele stage construction." width="680">

<sub>Example McCabe–Thiele stage construction.</sub>

</div>

## Project at a glance

| | |
| --- | --- |
| **Problem** | How many ideal stages are indicated for a specified binary distillation case? |
| **Method** | Combine equilibrium and operating lines in MATLAB and step between them using the McCabe–Thiele method. |
| **Result and scope** | The supplied examples show graphical constructions; feasibility and equilibrium data must be checked for each case. |

**Contents:** [Method](#method) · [Files and usage](#files-and-usage) · [Interpretation](#interpretation)

**Related projects:** [Ponchon–Savarit distillation design](https://github.com/AmirHajibeygi/Ponchon-Savarit-Unit-Operations)

---

MATLAB scripts for constructing equilibrium and operating lines and stepping off theoretical stages for binary distillation examples.

## Method

The McCabe–Thiele method uses a vapor–liquid equilibrium curve together with operating lines to visualize a binary separation. Given feed and product compositions, a feed condition, and a reflux setting, the graphical construction alternates between equilibrium and operating lines to estimate ideal stages.

The scripts prompt for distillate, bottoms, and feed compositions (`XD`, `XB`, `ZF`), feed flow `F`, feed condition `q`, and the ratio `R/Rmin`. The fitted equilibrium data and the code's operating-line construction determine the output. The meaning and feasibility of these inputs must be checked for each case.

![Example McCabe–Thiele construction](images1/Res3.PNG)

![Additional construction](images1/Res6.PNG)

## Files and usage

`Methanol.m`, `Ethyle.m`, and `Xylene.m` contain example calculations. Open a script in MATLAB and enter the requested values. The scripts use symbolic operations and numerical root-finding functions; the corresponding MATLAB toolboxes may be required.

## Interpretation

These are illustrative equilibrium-stage calculations. The code uses fitted curves and simplifying assumptions; assess phase-equilibrium data, feed-line intersection, operating-line construction, reflux feasibility, and stage counts before using results. It has not been independently validated for arbitrary mixtures or operating conditions in this update.
