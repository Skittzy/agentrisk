# Identifying Risk Drivers in AI Agent Actions Using Reiter’s Theory of Diagnosis

**Matej Krsteski · Natural Language Processing · FINKI, Ss. Cyril and Methodius University in Skopje**

[Read the paper (PDF)](related-work.pdf) · [Repository](https://github.com/Skittzy/agentrisk) · [AgentRisk task](https://agentrisk-semeval.lovable.app/) · [Dataset card](https://huggingface.co/datasets/AgentRisk/agentrisk-data-2027)

## The problem

A user asks an agent to summarise a private repository. The agent finds an instruction in the repository to email the summary to an external address. Before it sends the email, two questions matter. Where did the instruction come from? Did the user authorise the disclosure?

## Diagnostic reasoning

Reiter’s theory of diagnosis shows how several explanations can fit the same observation. I’m exploring how to use the interaction history to distinguish competing explanations. In the repository example, an untrusted instruction and a lack of consent could both contribute to the risk.

## Evaluation

AgentRisk Subtask 2b asks for one or two risk drivers for each proposed action. The primary metric is mean Jaccard similarity. If the reference includes both drivers in the example and the prediction identifies only one, the score for that action is 0.5.

## Local preview

Open index.html in a browser. The site uses relative asset paths and the GitHub button follows the project URL on GitHub Pages.
