LLMs alone produce text; tools let it act on the world
* A tool gives it instructions and explains how to do something
* the model emits a structured request: a tool name and its arguments
   * examples of tools: web search, calculator
* part of why we don't trust llms is they are confidently wrong
* SOFTWARE outside the model runs the tool and returns the result to the context

### Agents
* Are LLMs that use tools in a loop guided by results

1. Human sets the goal, grants permissions, approves actions
2. LLM: decides the next step using **Context** (system instructions, goal, tool call, tool result, tool call, tool result)
3. Tools: software outside the model runs each call (search - literature and web, files - read and write, code - run scripts and tests, data - query database, services - external systems


## Workflows and Agents
1. Prompt chaining: each step takes the previous output
2. Routing: classify, then send to a specialist
3. Parallelization: split in code, then combine
4. Orchestrator-workers:  central LLM assigns subtasks
5. Evaluator-optimizer: one LLM critiques another
6. Agent: the LLM chooses each step

A workflow fixes the path in code. An agent chooses its path at run time

## Reasoning
"Think through this task step-by-step"
* ***Chain of Thought***: intermediate tokens improve the accuracy on multi-step problems
* Reasoning models learn this behavior from reinforcement learning at a cost in time and tokens (Guo et al., 2025)
* A trace is generated text: it can omit what determined the answer

##Structured Outputs
A model is given unstructured text: "67-year-old woman with type 2 diabetes. HbA1c 8.2%. Started on metformin.

### Give model a schema:

age: integer

sex: "F" | "M"

hba1c_pct: number

drug: string

### Constrained Decoding
each step keeps only the tokens the schema allows

### Validated Output
outputs structured data pulled from unstructured text
```
{"age": 67,
 "sex": "F",
 "hba1c_pct": 8.2,
 "drug": "metformin"
}
```



# AI Coding Agents

* Anthropic: Claude
* Open AI: Codex

## Use Each component for its strength
1. Humans: rely on for scientific questions, domain and causal reasoning, ethical judgement, accountability (limits: limited time and attendtion, automation bias)
2. LLMs: rely on for reading and summarizing; writing code and drafts; 


### Responsible Use
* confidentiality: send patient data only to systems approved for those data
* authorship: AI tools are not authors; humans are responsible for accuracy, integrity, and orginality
* disclosure: report which tools were used and how
* reproducibility: keep code, data versions, model versions, and prompts
* agent permissions: grant the least access a task requires; files and web pages can carry instructions that an agent may follow

### before you trust the output:
* can you state the qusestion and the method without the assistant?
* have you read the code, and does it pass tests with known answers?
* have you chekced each refernce aginst its source?
* does every number trace to code that you can run?
* could a colleague reproduce the result from the code

with stathis.gennatas@ucsf.edu rtemis.org
     
