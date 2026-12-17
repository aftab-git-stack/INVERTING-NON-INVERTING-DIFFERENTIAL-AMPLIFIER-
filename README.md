
# DESIGN OF INVERTING, NON INVERTING AND DIFFERENTIAL AMPLIFIERS 
# AIM:
To design and construct a inverting, non- inverting and differential amplifiers.

# APPARATUS REQUIRED:

| S.No | Name of the Apparatus        | Range     | Quantity     |
|------|------------------------------|-----------|--------------|
| 1    | Function Generator           | 3 MHz     | 1            |
| 2    | DSO                          | 30 MHz    | 1            |
| 3    | Dual RPS                     | (0–30) V  | 1            |
| 4    | Op-Amp                       | µA741     | 1            |
| 5    | Bread Board                  | —         | 1            |
| 6    | Resistors                    | 1K, 10K   | 2            |
| 7    | Connecting wires and probes  | —         | As required  |

# THEORY:
Op-amp in open-loop configuration has a very few application because of its enormous open- loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.
### INVERTING AMPLIFIER:
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1
### NON - INVERTING AMPLIFIER:
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)
### DIFFERENTIAL AMPLIFIER :
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as

## INVERTING

<img width="852" height="1280" alt="image" src="https://github.com/user-attachments/assets/37eae615-d4ae-4a7c-8e74-fd15f13dfc6f" />


### TABULATION
| S.No | Vin (volts) | Time (ms) | Vo (Theoretical) [V] | Vo (Practical) [V] |
|------|-------------|-----------|-----------------------|---------------------|
| 1    |    540mV    |  0.30ms   |         5.5V          |        4.1V         |
| 2    |    940mV    |  0.30ms   |           9.4V        |        9.1V        |



## NON-INVERING AMPLIFIER
<img width="762" height="1280" alt="image" src="https://github.com/user-attachments/assets/2c6dc607-3412-425a-afa8-7a3f80bcbe94" />


### TABULATION
| S.No | Vin (volts) | Time (ms) | Vo (Theoretical) [V] | Vo (Practical) [V] |
|------|-------------|-----------|-----------------------|---------------------|
| 1    |     960mV   |  0.303ms  |      10.56mV          |       12.96V        |

<img width="926" height="1280" alt="image" src="https://github.com/user-attachments/assets/c788b9d1-12b0-45a6-8ced-2a7806e78d27" />


## DIFFERENTIAL  AMPLIFIER

<img width="715" height="1280" alt="image" src="https://github.com/user-attachments/assets/0d65bb17-be30-4494-bca6-e026ed19af26" />


### TABULATION
| S.No | V1 (volts) | V2 (volts) | Vo (Theoretical) [V] | Vo (Practical) [V] |
|------|-------------|-----------|-----------------------|---------------------|
| 1    |    3.8      |    6.6    |        2.8            |      2.52           |
| 2    |    4.5      |    8.2    |        3.7            |      3.71           |


<img width="852" height="1280" alt="image" src="https://github.com/user-attachments/assets/23e39925-d689-445c-b7aa-513ab89cb472" />


### PROCEDURE:
### Inverting and Non-inverting amplifier:

1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.

### PROCEDURE:
### Differential amplifier

1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.

### RESULT:
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and their performance was successfully tested using op-amp IC 741.
BY VAGEESH 
