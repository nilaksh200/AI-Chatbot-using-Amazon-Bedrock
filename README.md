<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build an AI Chatbot with Amazon Bedrock

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-genai-bedrock-chatbot)

**Author:** Nilaksh Pathak  
**Email:** nilaksh2004@gmail.com

---

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_t4w8n1x5)

---

## Introducing Today's Project

In this project, we build an AI chatbot with Amazon Bedrock in Python, run it in AWS CloudShell, use the Converse API to talk to a foundation model, add multi-turn memory so it remembers the conversation, and set up safety guardrails to keep responses responsible.

### Key tools and concepts

In that project, I learned to use Amazon Bedrock with Python in AWS CloudShell to build the chatbot. I also used the Converse API to call foundation models, added multi-turn conversation memory, and set up safety guardrails for safer responses.

### Challenges and wins

This project took me approximately 1 hour

---

## Discovering Amazon Bedrock

In this step, I'm going to explore Amazon Bedrock

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_j5k8m3n6)

### Understanding Foundation Models

I learned that a foundation model is already pretrained model. Amazon Bedrock provides the API to connect to it easily

---

## Chatting with an AI Model

I sent a prompt about explaining cloud computing in 3 sentences. The model responded by sharing the brief of cloud computing in exact 3 sentences

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_b3c6d8f1)

---

## Writing My First AI API Call

In this step, I'm going to use CloudShell to write and run a Python script that calls the  Bedrock converse API

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_m4r9w2t6)

### Understanding the Converse API

The messages list contains all the prompts which are sent to the model, 

---

## Running the Bedrock Script

I ran my script and the AI responded with the output from the foundation model Nova 2 lite

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_b6d1g5k9)

---

## Building a Multi-Turn Chatbot

 In this step, I will turn it into an interactive chatbot with conversation memory, a custom personality and tunable response controls

### System Prompt and Inference Parameters

I adjusted the inferenceConfig to the following three:

Temperature (0.0–1.0): I use temperature to control creativity. Lower values make my responses more predictable, while higher values make them more creative. This script uses 0.7.
TopP (0.0–1.0): I use TopP to control how many word choices I consider, affecting the diversity of my responses.
MaxTokens: I use maxTokens to limit the length of my response. This script allows up to 51 tokens.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_h5f2c8y7)

---

## Adding Guardrails for Responsible AI

In this project extension, I'm adding Guardrails to prevent attackers or other people from getting harmful knowledge

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_s6n3p9w1)

### Testing Content Safety

In this project extension, I tested the guardrail by prompting harmful sentences, It denied by saying "Sorry,the model cannot answer this question"

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-genai-bedrock-chatbot_t2j7q5x8)

---

## Project Wrap-Up

I did this project today to learn how to build a generative AI chatbot with Amazon Bedrock. Another skill I want to learn is how to connect it to a database and make it more interactive.

---

---
