# 5.VERIFICATION-OF-NORTON-S-THEOREM

**AIM:**

To verify Norton’s theorem practically and theoretically for the given DC circuit.

**APPARATUS REQUIRED:**

1.	Regulated Power supply ( RPS)	(0-30 V)	1
2.	Voltmeter	(0-30 V) MC	1
3.	Ammeter	( 0 - 10 mA) MC	1
4.	Resistors	470 Ω 560 Ω 1 K Ω	2 1 1
5.	Bread board	---	1
6.	Multimeter	---	1

**THEORY:**

**NORTON’S THEOREM:**

Norton’s theorem states that, ‘a linear two-terminal circuit can be replaced by an equivalent circuit consisting of a current source, IN (=Isc) in parallel with a resistor RN (= RTh), where IN (=Isc) is the short-circuit current through the load terminals and RN is the equivalent resistance at the load terminals when the independent sources are turned off.Norton’s Current, IN or Isc:
It is the short-circuit current through the load terminals. i.e., IN = Isc

Norton’s Resistance, RN:It is the look-back resistance across the load terminals when all the sources are replaced by their internal resistances. An ideal voltage source is replaced by short- circuiting as its internal resistance is zero. An ideal current source is replaced by open- circuiting as its internal resistance is infinity.
 
**CIRCUIT DIAGRAM: VERIFICATION OF NORTON’S THEOREM**

**To measure IL**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/29817445-09ba-4f17-b564-d27c8b434ee2" />


**To measure RTh or RN**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/1e8e5e67-0efd-406e-96e6-970d35b1fc20" />



**To measure IN or Isc**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/c591600c-b929-4a2f-b62d-2da4791f0054" />

 
**Thevenin’s equivalent circuit**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/27258d4f-abdf-49a7-85d2-2a7a441fb32e" />


**Norton’s equivalent circuit**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/ae23c098-6d7f-4fdb-8209-2e9a826eb4c9" />


**PROCEDURE:**

1.	Make the connections as per the Circuit Diagram:1

2.	Vary the RPS and set an input voltage of 10V.

3.	Note down the voltmeter reading (Vi) and ammeter reading (IL) in Tabular Column 1.

4.	Switch off the supply and make connections for Circuit Diagram 2.

5.	Measure the Thevenin’s resistance RTh= Norton’s resistance RN .

6.	Switch off the supply and make connections for Circuit Diagram:3.

7.	Set an input voltage of 10V in the RPS and note down the voltmeter readings Vi and VTh(=Voc) in Tabular Column:3

8.	Switch off the supply and make connections for Circuit Diagram 4.

9.	Set an input voltage of 10V in the RPS and note down the voltmeter reading Vi and Ammeter reading IN (= Isc) in Tabular Column 4.

10.	Draw the Thevenin’s equivalent circuit and Nortons’s equivalent circuit as shown in circuit diagrams 5 & 6 respectively.

11.	Calculate the IL value using the formula

   	Thevenin’s Theorem IL = VTh/ ( RTh+ R L)

   	Norton’s Theorem IL = IN * RN / ( RN + RL )

12.	Theoretically verify the Norton’s theorem.

**TABULAR COLUMN: 1**
To measure I L
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/11b7dafb-8ff2-4083-8e97-5fd77623fa7f" />

Vi (volts)	IL (amps)

**TABULAR COLUMN:2**

To measure RTh or RN
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/970d5762-9925-47cd-95b6-8d7e7d77f9f0" />

Vi (volts)	RTh (Ω)


**TABULAR COLUMN:3**

To measure IN or Isc
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/a5776cf0-1ea5-4491-8393-3d7c8303738f" />

Vi (volts)	IN (amps)
	
**MODEL CALCULATION:**
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/a7286c22-13ec-4076-9315-cbdd4e57fc1e" />
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/6e8ff89a-a81a-4153-8a7b-1621fd47e8e6" />

Practical value of IL (from tabulation 1) =2.3mA

**Verification of Norton’s theorem**

IL = IN * RN / ( RN+ RL ) = 2.43mA

Theoretical calculation of IL ,IN and RTh(RN) for the given circuit:
 


**RESULT:**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/45b6980f-778b-4893-aac6-3721b7ff2920" />

Thus Thevenin’s and Norton’s theorem is verified practically and theoretically.
