# Thomas Reed

I study how training changes the safety of AI models.

I test language models before and after fine-tuning, to find out which training data makes them easier to misuse. My interests are AI security, security operations and threat detection.

MSc Computer Science (Cyber Security), University of Kent, 2025 to 2026. Member of CRANE, a UK cyber security research network funded by EPSRC.

[thomasreed.me](https://thomasreed.me) · [LinkedIn](https://www.linkedin.com/in/tr-cybersec/)

## Projects

### [Quantifying the Safety Tax](https://github.com/treed-research/safety-tax-dissertation)

MSc dissertation, 2026. Can harmless training data make a language model less safe? Yes, but it depends on the data.

- Fine-tuned 8 open-weight models on 4 datasets, giving 32 new versions to compare with the originals
- Tested their safety across 12,800 responses using HarmBench
- Safety got clearly worse in 4 of 32 cases, and the two biggest drops came from general instruction data
- Defensive cyber security data mostly reduced attack success

**Built with:** Python, PyTorch, Hugging Face, Slurm

### [Bank AI security lab](https://github.com/treed-research/bank-ai-lab)

In progress, 2026. Can a bank's AI chatbot be tricked into revealing another customer's balance?

- An invented bank with a support chatbot to attack, defend and monitor
- Ten attacks try to get private data or the chatbot's hidden instructions
- The same attacks run again with the defences on, plus eight normal questions to check it is still useful
- Security events are logged, and Wazuh rules turn them into alerts
- The lab runs and its tests pass. Results against a real model are not in yet.

**Built with:** Python, Ollama, Wazuh

## Certifications

Blue Team Level 1 (BTL1), CompTIA CySA+, Security+, Linux+ and A+, Microsoft SC-900 and AZ-900
