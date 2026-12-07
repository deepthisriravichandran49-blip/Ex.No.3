# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### Aim: To write the prompts for these following prompt types and evaluate that using any one method 1. Straightforward Prompts, 2. Tabular Format Prompting 3.Preceding Question Prompting and 4. Missing Word Prompting

### Explanation - Any one use case from Unit 5 and generate the report for that with the unit 2 Prompt type
Procedure:
1.	Straightforward Prompts:
    - •	"Define photosynthesis in one sentence."
    - 	"List three advantages of electric vehicles."

 3.	Tabular Format Prompting:
     •	"Compare and contrast AC and DC current in a table."
     •	"Provide a table listing five programming languages, their paradigms, and one use case each."
3. Preceding Question Prompting:
    •	"Why is climate change a global concern? Explain how greenhouse gases contribute to global warming."
    •	"How do vaccines work? Describe the process of immunization in simple terms."
4. Missing Word Prompting:
   •	"The capital of France is ____."
  •	"In photosynthesis, plants absorb sunlight to produce ____."
SCENARIO
Use Case: Electricity Bill Calculation System

An electricity department wants to develop an automated electricity bill calculation system. The system collects customer details, calculates electricity consumption using previous and current meter readings, and determines the bill amount based on applicable slab rates.

The system uses the following information:
- Service Number
- Customer Name
- Previous Meter Reading
- Current Meter Reading
- Units Consumed
- Electricity Bill Amount
For this experiment, the following illustrative slab rates are considered:
Electricity Consumption	Rate per Unit
First 100 units	₹3
Next 100 units	₹4
Above 200 units	₹5

The same use case is explored using four different prompting techniques to understand how prompt structure influences AI-generated responses.
PROCEDURE
1. Straightforward Prompting
Explanation:

Straightforward prompting involves giving a direct and simple instruction to the AI without providing additional examples or complex descriptions.

Prompt:
Explain the working of an Electricity Bill Calculation System. Describe how electricity consumption is calculated using previous and current meter readings and how the total bill amount is determined using slab rates. Provide a simple example with calculations.




Generated Output:

An Electricity Bill Calculation System calculates the electricity charges based on the number of units consumed by a customer.

The units consumed are calculated using:

Units Consumed = Current Reading − Previous Reading

The bill amount is calculated using the applicable slab rates.

Example:
- Previous Reading = 150
- Current Reading = 280
- Units Consumed = 280 − 150 = 130 units
Bill calculation:
Slab	Calculation	Amount
First 100 units	100 × ₹3	₹300
Next 30 units	30 × ₹4	₹120
Total Bill		₹420

Therefore, the total electricity bill is ₹420.

Observation: Straightforward prompting generates a direct and understandable explanation with simple calculations.
2. Tabular Format Prompting
Explanation:

Tabular format prompting instructs the AI to organize information in rows and columns. It is useful for presenting structured data and comparing different values.

Prompt:
Create a tabular report for an Electricity Bill Calculation System. Include customer details, previous reading, current reading, units consumed, applicable slab rates, calculation, and final bill amount. Use a sample consumption of 130 units and present the result in a clear table.




Generated Output:

Customer Details
Particulars	Details
Service Number	1001
Customer Name	Arun
Previous Reading	150
Current Reading	280
Units Consumed	130

Electricity Bill Calculation
Units	Rate	Amount
First 100 units	₹3	₹300
Next 30 units	₹4	₹120
Total		₹420

Observation: Tabular format prompting produces well-organized information, making calculations easier to understand, compare, and verify.
3. Preceding Question Prompting
Explanation:

Preceding question prompting involves asking a relevant question before providing the main instruction. It helps establish the context and guides the AI towards a more meaningful response.

Prompt:
What is an electricity billing system, and why is it important to calculate electricity consumption accurately?

Based on this, explain how an Electricity Bill Calculation System works. Describe the calculation of units using meter readings, explain slab-based billing, and demonstrate the process with a suitable numerical example.




Generated Output:

An electricity billing system is used to calculate the amount a customer must pay for the electrical energy consumed during a particular billing period.

Accurate electricity billing is important because it ensures fair payment, prevents calculation errors, and helps customers understand their electricity usage.

Working Process:
1. Collect the customer's service number and name.
2. Obtain the previous and current meter readings.
3. Calculate the electricity units consumed.
4. Apply the appropriate electricity slab rates.
5. Calculate the total bill amount.
6. Generate the final electricity bill.
Example:

Previous Reading = 200 units

Current Reading = 350 units

Units Consumed = 350 − 200 = 150 units.
Slab	Units	Rate	Amount
First slab	100	₹3	₹300
Second slab	50	₹4	₹200
Total Bill	150		₹500

Therefore, the electricity bill amount is ₹500.

Observation: Preceding question prompting generates a contextual explanation by establishing the importance of the topic before explaining its working process.
4. Missing Word Prompting
Explanation:

Missing word prompting provides incomplete sentences or statements containing blanks. The AI is instructed to fill in the missing information using the given context.

Prompt:
Complete the following statements related to an Electricity Bill Calculation System:
1. Electricity consumption is calculated by subtracting the ______ reading from the current reading.
2. The unit of electricity consumption is ______.
3. If the previous reading is 150 and the current reading is 280, the units consumed are ______.
4. The rate for the first 100 units in this example is ______ per unit.
5. The total bill amount for 130 units is ______.
Fill in all the blanks with the correct answers and briefly explain them.




Generated Output:
No.	Incomplete Statement	Correct Answer
1	Previous reading from current reading	Previous
2	Unit of electricity consumption	kWh
3	Units consumed	130 units
4	First 100 units rate	₹3
5	Total bill for 130 units	₹420

Observation: Missing word prompting is useful for testing knowledge, completing technical statements, and generating quick answers from a given context.
EVALUATION
The four prompting techniques are evaluated using a Qualitative Scoring Method based on five parameters.

Scoring scale: 1 = Poor, 5 = Excellent.
Evaluation Criteria	Straightforward	Tabular	Preceding Question	Missing Word
Accuracy	5	5	5	5
Clarity	5	5	5	4
Relevance	5	5	5	4
Completeness	4	5	5	3
Presentation	4	5	5	4
Total (25)	23	25	25	20

Evaluation Observations
1. Straightforward Prompting: Provides direct and accurate answers with minimum instructions.
2. Tabular Format Prompting: Organizes customer information and calculations systematically.
3. Preceding Question Prompting: Provides background information and generates detailed, contextual explanations.
4. Missing Word Prompting: Helps test basic knowledge and complete technical statements but provides less detailed explanations.
Note: These scores are illustrative evaluation results based on the generated sample outputs. Actual scores may vary depending on the AI platform and prompts used.


### Conclusion 
The experiment demonstrates that different prompt engineering techniques produce different types of AI-generated responses for the same real-world use case.
- Straightforward prompting is suitable for obtaining quick and direct answers.
- Tabular format prompting is useful for organizing structured information and calculations.
- Preceding question prompting helps generate detailed and context-based explanations.
- Missing word prompting is useful for knowledge testing and completing incomplete statements.
Among the four techniques, Tabular Format Prompting and Preceding Question Prompting performed best in this illustrative evaluation because they provided structured, clear, and complete information.

Result: The various types of Prompts are executed successfully with generated the report.




# Result: Thus the Prompts were exected succcessfully.

Thus, the four prompt engineering techniques — Straightforward Prompting, Tabular Format Prompting, Preceding Question Prompting, and Missing Word Prompting — were successfully executed using the Electricity Bill Calculation System use case, and their generated outputs were evaluated based on accuracy, clarity, relevance, completeness, and presentation.

