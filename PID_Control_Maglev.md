# PID Control to Maglev Train System
**Author**: Hengkun Liu, Xiao Zhang, Wensen Chang (National University of Defense Technology, China)

## Abstract
The advantage of linear PID control is easy tuning, but its obvious disadvantage is the conflict between the stiffness and the performance when this approach is applied to magnetic suspension system. In order to enhance the stiffness of the system, the usual way of linear PID control is to increase the proportion feedback, but this approach is likely to degrade the performance of the system and even make the system unstable. In order to tackle the problem between the stiffness and the system performance, an approach named nonlinear PID control method is introduced in the paper. This method combines the advantages of robust control and easy tuning. It can provide high stiffness and dose not influence the dynamic performance of the system around the operating point, which reinforces the system ability of resisting outside force impact. The implementation of the nonlinear PID control approach is introduced. The resisting impact capability of the two approaches is compared through experiments and the superiority of nonlinear PID control over linear PID control is demonstrated via experiments also.

## 1. Introduction
Magnetic suspension systems are widely used in various fields, such as frictionless bearings, high-speed maglev trains, levitation of wind tunnel models, magnetic isolation vibration etc., and it is an important task to control the position of the levitated object since a magnetic levitation system is usually open-loop unstable. The linear PID control method is a easy-tuning way to stabilize magnetic suspension system. As the linear PID algorithm is concerned, the only way to enhance the system stiffness is to increase the proportional feedback coefficient. Usually, this coefficient is designed beforehand to ensure the system dynamic performance. It is proved by experiments that the change of proportional coefficient will degrade the system performance even make the system unstable. In order to get high stiffness the nonlinear PID control is adopted in this paper.

## 2. Methodology
The paper proposes a Nonlinear PID (NLPID) controller where the gains are functions of the error states.
Formula: `u = k_p1 * |x|^a + k_d * |x|^b` (simplified representation)
Through experiments, exponents chosen: `a = 1.25`, `b = 1.45`.

## 3. Conclusion
The nonlinear PID control ensures better stiffness compared to linear PID. Under 1.5T impact force:
- **Linear PID**: Air gap variation ~8mm.
- **Nonlinear PID**: Air gap variation ~1mm.
This ensures suspension security at high speeds.
