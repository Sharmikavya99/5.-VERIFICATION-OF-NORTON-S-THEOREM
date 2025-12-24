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
<img width="1080" height="446" alt="image" src="https://github.com/user-attachments/assets/7b6fcb05-4a0d-415c-be80-6e731f73fd8e" />


**To measure RTh or RN**

<img width="1080" height="422" alt="image" src="https://github.com/user-attachments/assets/3bc67cb2-da81-47f0-b9f2-8da53c5c6981" />


**To measure IN or Isc**

<img width="1280" height="639" alt="image" src="https://github.com/user-attachments/assets/46fc5328-9c1d-417f-8018-c9aaf654ed8b" />

 
**Thevenin’s equivalent circuit**

<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/f989235a-3479-4bb5-891f-84268739dc1f" />



**Norton’s equivalent circuit**

<img width="1280" height="652" alt="image" src="https://github.com/user-attachments/assets/5d1c22e7-b9b6-405a-998b-58e91f2e2b9a" />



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

<img width="1280" height="523" alt="image" src="https://github.com/user-attachments/assets/2ffb0901-91fe-4dbb-8d62-e5da568cf1ec" />


**TABULAR COLUMN:2**

To measure RTh or RN

<img width="1280" height="587" alt="image" src="https://github.com/user-attachments/assets/1fb1160c-10e8-43b9-8c32-2c4e085871d6" />


**TABULAR COLUMN:3**

To measure IN or Isc

<img width="1280" height="593" alt="image" src="https://github.com/user-attachments/assets/edd21200-be0f-402e-b9b2-ec8fb4f9e46d" />

	
**MODEL CALCULATION:**

Practical value of IL (from tabulation 1) =2.68mA

<img width="882" height="1280" alt="image" src="https://github.com/user-attachments/assets/0a0f1d5e-9430-421a-bcc3-9b40147808cf" />


**Verification of Norton’s theorem**

IL = IN * RN / ( RN+ RL ) = 2.43mA

Theoretical calculation of IL ,IN and RTh(RN) for the given circuit:
 
<img width="882" height="1280" alt="image" src="https://github.com/user-attachments/assets/3325b49d-cd5f-47bd-9054-1dec2a0c7569" />


**RESULT:**

<img width="1080" height="567" alt="image" src="https://github.com/user-attachments/assets/f7a47257-b56e-4a24-8d35-b7e31be5138b" />


Thus Thevenin’s and Norton’s theorem is verified practically and theoretically.
