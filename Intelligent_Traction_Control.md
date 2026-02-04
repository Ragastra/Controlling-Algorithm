# Intelligent Traction Control Method Based on Model Predictive Fuzzy PID Control and Online Optimization for Permanent Magnetic Maglev Trains
**Authors**: Yahui Liu, Kuangang Fan, Qinghua Ouyang (Jiangxi University of Science and Technology, China)

## Abstract
Considering that the speed control system of the suspended permanent magnetic maglev train is more complicated and the parameters are more unstable than those of other trains, the traditional speed-tracking algorithm has large tracking errors, frequent controller output changes, high energy consumption, and decreasing the passengers' riding comfort. To improve the shortcomings of the traditional automatic train operation (ATO) control algorithm, this paper proposes a predictive fuzzy proportional-integral-derivative control algorithm with weights (WM-F-PID).

## Key Contributions
1. **WM-F-PID Architecture**: A cascaded structure.
   - **Outer Layer**: Predictive control algorithm to include future speed information.
   - **Inner Layer**: Fuzzy PID feedback control to suppress uncertain interference.
2. **Online Optimization**: An improved steepest descent method is used to calculate the weight of the F-PID controller input occupied by the predictive controller output online.

## Results
Compared to PID, F-PID, MPC, and simple cascade M-F-PID:
- **Energy Consumption**: Reduced by ~18.6%.
- **Passenger Comfort**: Improved by ~69%.
- **Parking Error**: Reduced to less than 5cm (compared to 30cm+ for others).
- **Controller Output Changes**: Reduced by 7-fold (less wear and tear).

## Conclusion
The WM-F-PID control algorithm effectively improves train tracking accuracy and comfort reliability while reducing energy consumption. It is robust against speed limits, slopes, and parameter variations.
