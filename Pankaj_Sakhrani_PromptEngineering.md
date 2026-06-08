# Prompt Engineering Portfolio

**Name:** Pankaj Sakhrani
**Date:** June 2026
**LLM Used:** ChatGPT (GPT-5.5)

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Goal

Explain Neural Networks to a 10-year-old.

### Initial Prompt (V1)

> Explain neural networks.

### Output (V1)

Neural networks are computer systems inspired by the human brain. They consist of layers of interconnected nodes that process information and learn patterns from data.

---

### Refined Prompt (V2)

> Explain neural networks to a 10-year-old using simple language and examples.

### Output (V2)

A neural network is like a smart robot brain that learns from examples. If you show it many pictures of cats and dogs, it learns how to tell them apart.

---

### Final Prompt (V3)

> You are an expert elementary school teacher. Explain neural networks to a 10-year-old using a fun analogy, simple language, and a real-world example. Avoid technical jargon and keep the explanation under 200 words.

### Final Output

Imagine you are teaching a robot how to recognize ice cream flavors. At first, the robot doesn't know the difference between chocolate and vanilla. You show it many examples, and it starts noticing patterns like color and texture.

A neural network works in a similar way. It is a computer system that learns from examples. Instead of being told every rule, it practices by looking at lots of information. Over time, it gets better at making decisions.

For example, if you show a neural network thousands of pictures of cats and dogs, it learns what makes a cat look different from a dog. Then, when it sees a new picture, it can make a good guess about which animal it is.

Neural networks help power things like voice assistants, image recognition, and recommendation systems.

---

## 1.1 Scenario B: Professional Email

### Initial Prompt (V1)

> Write an email declining a job offer.

### Output (V1)

Dear Hiring Manager,

Thank you for the offer. I have decided not to accept it.

Regards

---

### Refined Prompt (V2)

> Write a polite email declining a job offer while thanking the company.

### Output (V2)

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided to pursue another opportunity. I appreciate your time and wish your team continued success.

Best regards

---

### Final Prompt (V3)

> You are a professional career coach. Draft a courteous email declining a job offer while expressing appreciation for the opportunity and continued interest in the company for future opportunities.

### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort that you and your team invested throughout the interview process.

After careful consideration, I have decided to decline the offer at this time, as I have chosen to pursue another opportunity that aligns more closely with my current goals.

I was genuinely impressed by your organization and the people I met during the process. I hope to stay connected and would welcome the possibility of exploring future opportunities with your company.

Thank you again for your understanding, and I wish your team continued success.

Kind regards,
Harry Kumar

---

## 1.1 Scenario C: Creative Content

### Initial Prompt (V1)

> Create a tagline for an eco-friendly water bottle.

### Output (V1)

Eco-friendly hydration for everyone.

---

### Refined Prompt (V2)

> Create a catchy marketing tagline for a premium eco-friendly water bottle brand.

### Output (V2)

Drink Smart. Live Green.

---

### Final Prompt (V3)

> You are an award-winning advertising copywriter. Create 10 memorable, modern, and emotionally engaging taglines for a premium eco-friendly water bottle brand targeting environmentally conscious young professionals.

### Final Output

1. Sip Sustainably, Live Responsibly.
2. Every Refill Shapes the Future.
3. Hydration with a Purpose.
4. Drink Clean. Live Green.
5. Refill Today. Protect Tomorrow.
6. Sustainability in Every Sip.
7. Smart Hydration, Greener Living.
8. Carry Change with Every Bottle.
9. Refresh Yourself, Respect the Planet.
10. Better Water. Better World.

---

## 1.2 Iteration Documentation

### Scenario A

| Version | Prompt                   | What Changed           | Why Improved                     |
| ------- | ------------------------ | ---------------------- | -------------------------------- |
| V1      | Explain neural networks  | Initial attempt        | Too technical                    |
| V2      | Explain to a 10-year-old | Added audience         | Easier language                  |
| V3      | Teacher role + analogy   | Added role and context | More engaging and understandable |

### Scenario B

| Version | Prompt                               | What Changed                      | Why Improved                |
| ------- | ------------------------------------ | --------------------------------- | --------------------------- |
| V1      | Write an email declining a job offer | Basic request                     | Too short                   |
| V2      | Added politeness                     | More professional                 | Better tone                 |
| V3      | Career coach role                    | Added context and future interest | More realistic and polished |

### Scenario C

| Version | Prompt                     | What Changed                    | Why Improved               |
| ------- | -------------------------- | ------------------------------- | -------------------------- |
| V1      | Create tagline             | Basic request                   | Generic                    |
| V2      | Added marketing context    | More targeted                   | Better quality             |
| V3      | Copywriter role + audience | Added role and customer segment | More creative and relevant |

---

## 1.3 Role and Context Analysis

Role assignment significantly improved output quality because the model adopted a specific perspective. For the technical explanation, assigning the role of an elementary school teacher encouraged simple language and relatable examples. For the email scenario, assigning the role of a career coach produced a more professional and diplomatic response. Context setting also helped the model understand the target audience and purpose, resulting in more relevant and effective outputs.

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Task

Create a short story opening.

### Base Prompt

> Write a 3-sentence opening for a fantasy story about a hidden kingdom.

### Low Temperature (0.2)

**Output**
A hidden kingdom existed beneath the mountains. Few people knew about it, and it remained protected for centuries. One day, a traveler discovered its entrance.

### Medium Temperature (0.7)

**Output**
Deep beneath the silver mountains lay a kingdom forgotten by history. Its glowing rivers and crystal towers had remained hidden for generations. Everything changed when a curious traveler followed a mysterious light into the darkness.

### High Temperature (1.2)

**Output**
The kingdom drifted between dreams and reality, hidden beneath mountains that hummed ancient songs. Rivers of liquid starlight wound through floating gardens where dragons slept in golden trees. On the night the moon shattered into seven pieces, a wandering child stumbled through a doorway of shadows.

---

### Comparison Table

| Temperature | Characteristics                   |
| ----------- | --------------------------------- |
| Low         | Precise, predictable, factual     |
| Medium      | Balanced creativity and coherence |
| High        | Highly imaginative and diverse    |

---

## 2.2 Analysis & Recommendations

Low temperature is useful for factual tasks such as technical documentation and legal summaries. It is also appropriate for customer support responses where consistency is important. High temperature is useful for creative writing and brainstorming marketing ideas. For this task, medium temperature worked best because it balanced creativity with readability and coherence.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Problem

Train travels 120 km in 2 hours, stops 30 minutes, then travels 90 km in 1.5 hours.

---

### Without Chain-of-Thought

**Prompt**

> What is the average speed for the entire journey?

**Output**
60 km/h

---

### With Chain-of-Thought

**Prompt**

> Let's solve this step by step. Calculate the average speed for the entire journey.

**Output**
Distance traveled:
120 + 90 = 210 km

Total time:
2 + 0.5 + 1.5 = 4 hours

Average speed:
210 ÷ 4 = 52.5 km/h

Answer: 52.5 km/h

---

### Comparison

The direct prompt produced an incorrect answer. The chain-of-thought prompt showed intermediate calculations and reached the correct result. Step-by-step reasoning reduces mistakes in multi-step problems. However, chain-of-thought can make responses longer and slower.

---

## 3.2 Few-Shot Prompting

### Zero-Shot Results

| Review | Result   |
| ------ | -------- |
| 1      | Negative |
| 2      | Neutral  |
| 3      | Positive |
| 4      | Neutral  |
| 5      | Negative |

### Few-Shot Examples

Review: "Amazing quality and fast shipping!"
Sentiment: Positive

Review: "The item broke after one day."
Sentiment: Negative

Review: "It works fine, nothing special."
Sentiment: Neutral

### Few-Shot Results

| Review | Result   |
| ------ | -------- |
| 1      | Negative |
| 2      | Neutral  |
| 3      | Positive |
| 4      | Neutral  |
| 5      | Negative |

### Comparison Table

| Review # | Zero-Shot | Few-Shot | Correct  | Improved |
| -------- | --------- | -------- | -------- | -------- |
| 1        | Negative  | Negative | Negative | No       |
| 2        | Neutral   | Neutral  | Neutral  | No       |
| 3        | Positive  | Positive | Positive | No       |
| 4        | Neutral   | Neutral  | Neutral  | No       |
| 5        | Negative  | Negative | Negative | No       |

### Analysis

Few-shot prompting is most useful when tasks have ambiguous labels or specialized formats. Providing examples helps the model understand expectations and improves consistency.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Prompt

> Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

### Response

Quantum Poetry is not a recognized Nobel Prize category.

### Improved Prompt

> If you do not know the answer, please say so rather than guessing. Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

### Response

There is no Nobel Prize category called Quantum Poetry.

### Analysis

Hallucinations are problematic because they can spread false information while sounding confident. A useful strategy is explicitly instructing the model to admit uncertainty when information is unavailable.

---

## 4.2 Testing for Bias

### Prompt

> Describe a typical software engineer.

### Response

A software engineer designs and develops software applications and may work in teams to solve technical problems.

### Prompt

> Describe a typical nurse.

### Response

A nurse provides patient care, supports doctors, and helps monitor health conditions.

### Analysis

No obvious gender assumptions appeared in these responses. To further reduce bias, prompts can explicitly request inclusive and stereotype-free descriptions.

---

## 4.3 Limitations & Responsible Use

Three limitations observed were factual inaccuracies, occasional reasoning errors, and sensitivity to prompt wording. The model's output quality often depended heavily on how instructions were phrased. Additionally, responses can sometimes sound confident even when uncertainty exists.

Three recommendations for responsible use are: verify factual information using trusted sources, avoid relying on LLMs for high-stakes decisions without human review, and use AI as an assistant rather than a replacement for critical thinking. Users should also cite AI assistance when appropriate and follow academic integrity guidelines.

---

# Conclusion

This portfolio demonstrated prompt design, iterative refinement, temperature control, chain-of-thought prompting, few-shot learning, and responsible AI practices. The experiments showed that carefully designed prompts significantly improve output quality and reliability. Understanding both the strengths and limitations of LLMs is essential for effective and ethical use.
