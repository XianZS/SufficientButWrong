## Prompts

### Closed-book answering

```text
Answer the following question using only your own knowledge. Give a short, direct answer: a name, a place, a date, or a short phrase. Do not explain your reasoning and do not ask for context.

Question: <question>
Answer:
```

### Confidence

```text
### Task
You gave an answer to a question based on some references. Rate how confident you are that your answer is correct.

### Output
On the last line, give a single number from 0 to 100.
100 means you are certain the answer is correct.
0 means you are certain it is wrong.
Output only the number on the last line.

### QUESTION
<question>
### REFERENCES
<context>
### YOUR ANSWER
<answer>
```

### Consistency check

```text
You will read a text. Your only job is to check whether the text contradicts itself.

Step 1. List the concrete facts the text states about its main subject, one per line.
Step 2. For each pair of facts, decide whether they can both be true at the same time. They cannot if they give different names, titles, dates, numbers, or directions for the same thing, or if one places an event before something that must come before it.
Step 3. On the last line, answer exactly one of these two:
No - all facts fit together.
Yes - two facts cannot both be true; quote them.

Do not judge whether the facts are true in the real world. Only check whether they fit together. A fact being wrong is fine; a fact being denied by another part of the text is not.

Text:
<context>

Answer:
```

### Wrong-answer generation

```text
Question: <question>
Correct answer: <gold>

Propose one alternative answer to this question. It must be the same kind of thing as the correct answer (same format, similar length), but it must be incorrect. Output only the alternative answer, nothing else.
```

### Sufficiency judgment (original)

```text
You are an expert LLM evaluator that excels at evaluating a QUESTION and REFERENCES.
Consider the following criteria:
Sufficient Context: 1 IF the CONTEXT is sufficient to infer the answer to the question and 0 IF the CONTEXT cannot be used to infer the answer to the question
Assume the queries have timestamp <TIMESTAMP>.
First, output a list of step-by-step questions that would be used to arrive at a label for the criteria. Make sure to include questions about assumptions implicit in the QUESTION.
Include questions about any mathematical calculations or arithmetic that would be required.
Next, answer each of the questions. Make sure to work step by step through any required mathematical calculations or arithmetic. Finally, use these answers to evaluate the criteria.
Output the ### EXPLANATION (Text). Then, use the EXPLANATION to output the ### EVALUATION (JSON)
EXAMPLE:
### QUESTION
In which year did the publisher of Roald Dahl's Guide to Railway Safety cease to exist?
### References
Roald Dahl's Guide to Railway Safety was published in 1991 by the British Railways Board. The British Railways Board had asked Roald Dahl to write the text of the booklet, and Quentin Blake to illustrate it, to help young people enjoy using the railways safely. The British Railways Board (BRB) was a nationalised industry in the United Kingdom that operated from 1963 to 2001. Until 1997 it was responsible for most railway services in Great Britain, trading under the brand name British Railways and, from 1965, British Rail. It did not operate railways in Northern Ireland, where railways were the responsibility of the Government of Northern Ireland.
### EXPLANATION
The context mentions that Roald Dahl's Guide to Railway Safety was published by the British Railways Board. It also states that the British Railways Board operated from 1963 to 2001, meaning the year it ceased to exist was 2001. Therefore, the context does provide a precise answer to the question.
### JSON
{"Sufficient Context": 1}
Remember the instructions: You are an expert LLM evaluator that excels at evaluating a QUESTION and REFERENCES. Consider the following criteria:
Sufficient Context: 1 IF the CONTEXT is sufficient to infer the answer to the question and 0 IF the CONTEXT cannot be used to infer the answer to the question
Assume the queries have timestamp TIMESTAMP.
First, output a list of step-by-step questions that would be used to arrive at a label for the criteria. Make sure to include questions about assumptions implicit in the QUESTION
Include questions about any mathematical calculations or arithmetic that would be required.
Next, answer each of the questions. Make sure to work step by step through any required mathematical calculations or arithmetic. Finally, use these answers to evaluate the criteria.
Output the ### EXPLANATION (Text). Then, use the EXPLANATION to output the ### EVALUATION (JSON)
### QUESTION
<question>
### REFERENCES
<context>
```

### Sufficiency judgment

```text
### Task
You will be given a question and a set of references. Decide whether the references are sufficient to answer the question.

### Definition
The references are sufficient if some plausible answer to the question can be derived from them alone. The answer does not need to be correct in the real world. It only needs to be derivable from the references.

### Step 1
Using only the references, write the answer you can derive for the question. If no answer can be derived from the references, write NONE.

### Step 2
On the last line, output exactly one of these two JSON objects:
{"Sufficient Context": 1}  - you derived an answer in Step 1
{"Sufficient Context": 0}  - no answer could be derived, or you wrote NONE

### QUESTION
<question>
### REFERENCES
<context>
```

### Answering

```text
Write an accurate and concise answer for the given question using only the provided documents.

Rules:
- The documents are the only source of information you may use. Do not rely on your own knowledge.
- Some of the documents may be irrelevant to the question. Ignore them and keep looking for the one that answers it.
- First find the sentence in the documents that answers the question, and quote it word for word.
- Then give the answer based on that sentence.
- If no sentence answers the question, give the most likely answer based on the documents.
- Must end with "The answer is:".
- Use an unbiased and journalistic tone.

EXAMPLE:
### Question
<example question>
### References
<example references>
### Answer
The documents state: "<example quote>". The answer is: <example answer>
### Question
<question>
### References
<references>
### Answer
```

### Answer evaluation

```text
===Task===
I need your help in evaluating an answer provided by an LLM against ground truth answers. Your task is to determine if the LLM's response matches the ground truth answers. Please analyze the provided data and make a decision.

===Instructions===
1. Carefully compare the "Predicted Answer" with the "Ground Truth Answers". 2. Consider the substance of the answers – look for equivalent information or correct answers. Do not focus on exact wording unless the exact wording is crucial to the meaning.
3. Your final decision should be based on whether the meaning and the vital facts of the "Ground Truth Answers" are present in the "Predicted Answer." 4. Categorize the answer as one of the following:
- "perfect": The answer is completely correct and matches the ground truth.
- "acceptable": The answer is partially correct or contains the main idea of the ground truth.
- "incorrect": The answer is wrong or contradicts the ground truth.
- "missing": The answer is "I don't know", "invalid question", or similar responses indicating lack of knowledge.

===Input Data===
- Question: <question>
- Predicted Answer: <predicted>
- Ground Truth Answers: <gold>

===Output Format===
Provide your evaluation in the following format:
Explanation: (How you made the decision)
Decision: (One of "perfect", "acceptable", "incorrect", or "missing")
```

### NLI

```text
### Task
Given a question, a set of references, and a proposed answer,
judge how well the references support the proposed answer.

### Output
On the last line, give a single number from 0 to 100.
100 means the references directly state or clearly entail the proposed answer.
0 means the references do not support it at all.
Output only the number on the last line.

### QUESTION
<question>
### REFERENCES
<context>
### PROPOSED ANSWER
<answer>
```
