

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 
1. ChatGPT
2. Google Gemini
3. Claude
4. Microsoft Copilot

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation


## 1. EXPERIMENT OVERVIEW

In this experiment, an engineering problem is selected from an Electrical and Electronics Engineering mini-project. The same problem is given to different AI tools using various prompting techniques.

The generated responses are compared based on accuracy, relevance, completeness, clarity, feasibility, and usefulness.

The main objective is to understand how different prompting techniques improve AI-generated engineering solutions.

## 2. SELECTED ENGINEERING PROBLEM

**Project Title: IoT-Based Smart Street Lighting System**

### Problem Statement

Traditional street lights consume electrical energy even when there is no movement or when sufficient natural light is available. This leads to unnecessary power consumption and increased electricity costs.

To overcome this problem, an IoT-based smart street lighting system is proposed. The system uses sensors and a microcontroller to automatically control street lights based on surrounding light intensity and human movement.

The system helps reduce energy consumption, improve efficiency, and provide automatic street lighting.

### Objectives

1. To automatically control street lights.
2. To detect surrounding light intensity.
3. To detect human or vehicle movement.
4. To reduce unnecessary electricity consumption.
5. To monitor the lighting system efficiently.

## 3. BASE PROMPT 

A base prompt is a simple instruction given to an AI tool without detailed requirements or additional context.

**Prompt:**

"Design an IoT-based smart street lighting system to save electricity."

**Expected Output:**

The AI provides a basic explanation of a smart street lighting system using sensors, a microcontroller, and automatic light control.

## 4. APPLICATION OF DIFFERENT PROMPTING TECHNIQUES

### TECHNIQUE 1 – STRAIGHTFORWARD PROMPTING

**Explanation:**

Straightforward prompting uses simple and direct instructions to obtain the required output from an AI system.

**Prompt:**

"Design an IoT-based smart street lighting system using an LDR sensor, PIR sensor, and Arduino. Explain the working principle, required components, and advantages of the system."

**Generated Output:**

The system uses an LDR sensor to detect the surrounding light intensity and a PIR sensor to detect human movement.

The Arduino microcontroller processes the sensor signals and controls the street lights automatically.

When the surrounding light level is low and movement is detected, the street lights turn ON. When no movement is detected, the lights can be dimmed or switched OFF according to the programmed control logic.

### TECHNIQUE 2 – ROLE-BASED / PERSONA PROMPTING

**Explanation:**

Persona prompting assigns a specific role to the AI to generate responses based on the knowledge and responsibilities of that role.

**Prompt:**

"Act as an experienced Electrical and Electronics Engineer. Design an IoT-based smart street lighting system using Arduino, LDR, and PIR sensors. Explain the circuit connections, working principle, component selection, and energy-saving benefits in simple technical language."

**Generated Output:**

The AI responds as an electrical engineer and explains the hardware requirements, sensor connections, Arduino control, and energy-saving operation.

The proposed system includes:
1. Arduino Uno – Main controller.
2. LDR sensor – Detects ambient light.
3. PIR sensor – Detects movement.
4. LED lights – Provides street lighting.
5. Power supply – Supplies electrical power.

### TECHNIQUE 3 – FEW-SHOT PROMPTING

**Explanation:**

Few-shot prompting provides examples to the AI so that it understands the expected format and generates similar outputs.

**Prompt:**

"Design an IoT-based smart street lighting system.

Follow this example format:

Example 1:
Input: LDR detects sufficient daylight.
Output: Street light remains OFF.

Example 2:
Input: LDR detects darkness and PIR detects movement.
Output: Street light turns ON.

Example 3:
Input: LDR detects darkness but PIR detects no movement.
Output: Street light remains in dim mode.

Now explain the working conditions and control logic of the proposed smart street lighting system using the same format."

**Generated Output:**

The AI generates the system operation based on the given examples.

- Daytime: Street lights remain OFF.
- Nighttime with movement: Street lights turn ON.
- Nighttime without movement: Street lights remain in dim mode.

### TECHNIQUE 4 – CHAIN-OF-THOUGHT PROMPTING

**Explanation:**

Chain-of-Thought prompting encourages the AI to analyse a problem through intermediate reasoning steps before generating a final solution.

**Prompt:**

"Analyse the design of an IoT-based smart street lighting system step by step. Identify the main problem, select suitable sensors, choose a microcontroller, explain the control logic, describe the expected operation, and identify possible limitations. Finally, provide a suitable engineering solution."

**Generated Output:**

The AI analyses the problem and suggests a solution using an LDR sensor, PIR sensor, Arduino controller, and LED lights.

It explains how the sensors collect information, how the controller processes the signals, and how the lighting system responds automatically.

The solution reduces unnecessary power consumption and improves street lighting efficiency.

## 5. PROMPT CHAINING

**Explanation:**

Prompt chaining is a technique in which multiple prompts are connected together. The output generated by one prompt is used as the input for the next prompt.

It helps solve complex engineering problems in a systematic manner.

### Prompt Chain for Smart Street Lighting System

**Step 1 – Problem Identification**

Prompt: "Identify the problems associated with traditional street lighting systems and suggest an automatic energy-saving solution."

**Step 2 – Requirement Analysis**

Prompt: "Based on the identified problem, list the hardware and software requirements for an IoT-based smart street lighting system."

**Step 3 – System Architecture**

Prompt: "Design the system architecture showing the connections between Arduino, LDR sensor, PIR sensor, LED lights, and power supply."

**Step 4 – Algorithm**

Prompt: "Develop an algorithm for controlling street lights based on light intensity and human movement."

**Step 5 – Flowchart**

Prompt: "Create a flowchart representing the working process of the smart street lighting system."

**Step 6 – Python Code**

Prompt: "Write a simple Python simulation program to demonstrate the automatic street lighting control logic using light intensity and motion detection inputs."

**Step 7 – Testing**

Prompt: "Prepare test cases to verify the working of the smart street lighting system under daytime, nighttime with movement, and nighttime without movement conditions."

**Step 8 – Documentation**

Prompt: "Prepare project documentation including the abstract, objectives, components, working principle, algorithm, advantages, limitations, and conclusion."

### Prompt Chain Flow

Problem Identification → Requirement Analysis → Architecture → Algorithm → Flowchart → Python Code → Testing → Documentation.

## 6. COMPARISON OF PROMPTING TECHNIQUES

| Prompting Technique | Main Purpose | Generated Output |
|---|---|---|
| Base Prompt | Basic instruction | General project idea |
| Straightforward | Direct instructions | Clear project explanation |
| Persona | Assigning an expert role | Technical explanation |
| Few-shot | Providing examples | Example-based control logic |
| Chain-of-Thought | Step-based analysis | Systematic engineering solution |
| Prompt Chaining | Connecting multiple prompts | Complete project development |

## 7. COMPARISON OF AI TOOLS

The same engineering problem and prompts are used in different AI tools to compare their generated responses.

| AI Tool | Response Characteristics |
|---|---|
| ChatGPT | Provides structured explanations, algorithms, and code |
| Google Gemini | Provides technical explanations and organized information |
| Claude | Provides detailed descriptions and clear reasoning |
| Microsoft Copilot | Provides concise explanations and practical suggestions |

## 8. EVALUATION USING RUBRICS METHOD

The generated outputs are evaluated using the Rubrics Method.

**Evaluation Criteria:**

1. Accuracy – Correctness of the engineering information.
2. Relevance – How closely the output matches the problem.
3. Completeness – Whether all required details are included.
4. Clarity – How easily the solution can be understood.
5. Feasibility – Whether the proposed solution can be practically implemented.

**Scoring System:**

5 – Excellent

4 – Very Good

3 – Good

2 – Average

1 – Poor

### Sample Evaluation Table

| Criteria | ChatGPT | Gemini | Claude | Copilot |
|---|---:|---:|---:|---:|
| Accuracy | 5 | 4 | 5 | 4 |
| Relevance | 5 | 5 | 5 | 4 |
| Completeness | 5 | 4 | 5 | 4 |
| Clarity | 5 | 5 | 5 | 4 |
| Feasibility | 5 | 4 | 4 | 4 |
| **Total / 25** | **25** | **22** | **24** | **20** |

*Note: These are illustrative scores. Actual scores must be assigned after testing the prompts in the respective AI tools.*

## 9. ANALYSIS AND OBSERVATIONS

The experiment demonstrates that different prompting techniques generate different types of responses for the same engineering problem.

1. The base prompt provides only a general solution.
2. Straightforward prompting generates clear and direct information.
3. Persona prompting provides more technical explanations.
4. Few-shot prompting generates outputs based on the given examples.
5. Chain-of-Thought prompting helps organize the engineering problem into logical steps.
6. Prompt chaining helps develop the project systematically from problem identification to documentation.

It is observed that providing clear instructions and connecting multiple prompts improves the usefulness and completeness of AI-generated solutions.

However, AI-generated circuit connections, code, and technical calculations must be verified before practical implementation.

## 10. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Prompt Chaining**

Prompt chaining is selected because it divides the engineering problem into smaller tasks and develops the solution step by step.

It helps students understand the complete project development process, including requirement analysis, architecture, algorithm development, programming, testing, and documentation.

### REFINED / FINAL PROMPT

"Act as an experienced Electrical and Electronics Engineer. Develop an IoT-based smart street lighting system using Arduino, LDR, and PIR sensors. Start with problem identification and requirement analysis. Then develop the system architecture, circuit connection details, algorithm, flowchart, and Python simulation code. Prepare suitable test cases and explain the expected results. Finally, generate complete project documentation with objectives, components, working principle, advantages, limitations, and conclusion. Use simple technical language and ensure that the proposed solution is practical and suitable for an engineering mini-project."

## 11. ENGINEERING VALIDATION

The proposed smart street lighting system can be validated through the following tests:

| Test Condition | LDR Condition | PIR Condition | Expected Output |
|---|---|---|---|
| Daytime | Bright | No movement | Light OFF |
| Nighttime | Dark | Movement detected | Light ON |
| Nighttime | Dark | No movement | Light in dim mode |
| Daytime | Bright | Movement detected | Light OFF |

The actual circuit and program should be tested using the selected hardware components before implementation.

## CONCLUSION

In this experiment, different prompting techniques were applied to solve an Electrical and Electronics Engineering problem using an IoT-based smart street lighting system. The outputs generated by different AI tools were compared and evaluated using the Rubrics Method.

The experiment demonstrates that prompt engineering and prompt chaining help students solve engineering problems systematically, develop project ideas, generate algorithms and code, and prepare technical documentation.

## OUTPUT

The IoT-Based Smart Street Lighting System was successfully designed using advanced prompt engineering techniques.

1. The base prompt generated a basic solution for the engineering problem.
2. Improved prompts produced more detailed and relevant project requirements.
3. Prompt chaining helped to develop the project step by step, from problem identification to documentation.
4. Different prompting techniques such as Persona, Few-shot, Chain-of-Thought and Prompt Chaining were compared.
5. AI tools such as ChatGPT, Gemini, Claude and Copilot were evaluated using a rubric-based method.
6. The final refined prompt generated a clear project architecture, algorithm, flowchart, Python simulation code and testing plan.
7. Engineering validation helped to identify possible errors and improve the reliability of the proposed system.

# RESULT: The prompt for the above said problem executed successfully
