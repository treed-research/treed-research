# Thomas Reed

I study how training changes the safety of AI models.

I test language models before and after fine-tuning, to find out which training data makes them easier to misuse. My interests are AI security, security operations and threat detection.

MSc Computer Science (Cyber Security), University of Kent, 2025 to 2026. Member of CRANE, a UK cyber security research network funded by EPSRC.

[thomasreed.me](https://thomasreed.me) · [LinkedIn](https://www.linkedin.com/in/tr-cybersec/)

## Main project

### [Quantifying the Safety Tax](https://github.com/treed-research/safety-tax-dissertation)

MSc dissertation, 2026. Can harmless training data make a language model less safe? Yes, but it depends on the data.

- Fine-tuned 8 open-weight models on 4 datasets, giving 32 new versions to compare with the originals
- Tested their safety across 12,800 responses using HarmBench
- Safety got clearly worse in 4 of 32 cases, and the two biggest drops came from general instruction data
- Defensive cyber security data mostly reduced attack success

**Built with:** Python, PyTorch, Hugging Face, Slurm

## Certifications

Blue Team Level 1 (BTL1), CompTIA CySA+, Security+, Linux+ and A+, Microsoft SC-900 and AZ-900
