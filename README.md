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
<img width="1600" height="928" alt="image" src="https://github.com/user-attachments/assets/c224d135-2e40-4ff0-b16c-58f152246b82" />


**To measure RTh or RN**
<img width="1600" height="637" alt="image" src="https://github.com/user-attachments/assets/dc49e4f5-a9e1-4c89-a5e2-1ba8211f1007" />



**To measure IN or Isc**
<img width="1600" height="599" alt="image" src="https://github.com/user-attachments/assets/32d28085-032f-45ab-b864-dee11a073f20" />




**Norton’s equivalent circuit**
<img width="1600" height="778" alt="image" src="https://github.com/user-attachments/assets/e2ede754-76c6-488e-9628-223409d65286" />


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

Vi (volts)	IL (amps)
<img width="1446" height="528" alt="image" src="https://github.com/user-attachments/assets/23296909-4def-4533-89ee-fbd740e9da7a" />

**TABULAR COLUMN:2**

To measure RTh or RN

Vi (volts)	RTh (Ω)
<img width="1536" height="552" alt="image" src="https://github.com/user-attachments/assets/feb29512-e369-4047-958d-9022a88b4c92" />


**TABULAR COLUMN:3**

To measure IN or Isc

Vi (volts)	IN (amps)
<img width="1536" height="710" alt="image" src="https://github.com/user-attachments/assets/98e14aaf-0f6a-43b5-ab14-5cd0c0fb4851" />
	
**MODEL CALCULATION:**

Practical value of IL (from tabulation 1) =2.43mA


**Verification of Norton’s theorem**

IL = IN * RN / ( RN+ RL ) = 2.43mA

Theoretical calculation of IL ,IN and RTh(RN) for the given circuit:
<img width="797" height="1280" alt="image" src="https://github.com/user-attachments/assets/6861f00c-1e39-4bb7-9018-efa66a36f12e" />


**RESULT:**

Thus Thevenin’s and Norton’s theorem is verified practically and theoretically.
<img width="1280" height="330" alt="image" src="https://github.com/user-attachments/assets/d7551ba4-dab2-47a4-a291-b1c507cfc980" />
