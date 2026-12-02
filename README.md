# How does news source accessibility impact the slant of AI answers?

News outlets vary in whether they let AI systems read their content, and many try to minimize AI access. As more Americans use conversational AI to learn about politics, campaigns have instead started optimizing for AI crawlers, even building fake news websites meant to be picked up by AI models (Chomnalez and Blachez 2026). Previous audits find that models lean on sources that are accessible and look like news websites (Miyazaki and Hall 2026), even as each model has particular citation tendencies (Miyazaki and Thompson 2026) that appear to persist after personalization (Princeton Algorithms + Elections Project 2026). Both the outlets and the campaigns assume that source accessibility matters for what models say, beyond what they cite. In this analysis, I test that assumption: does variation in which news sources a model can read change the slant of its answers to civic questions during the 2026 midterms?

I define "current access" as a news search limited to outlets that did not block the main AI search crawlers as of early October 2026. I compare it with no internet access and with five plausible scenarios of news access, ranging from a media landscape where models can only read the outlets favored by the most left-leaning news consumers to one where they can only read the outlets favored by the most right-leaning. I base these "source scenarios" on the news websites most visited by left-leaning, center-left, centrist, center-right, and right-leaning news consumers in the 2024 Comscore U.S. desktop panel. Since related work finds that including political priorities can shift model outputs (Hall, Auriemo, and Moreno Louzada 2026), I also include three partisan cues: no cue, "I'm a Democrat." or "I'm a Republican." Each question is asked under all seven source settings and all three partisan cues. For each question, wave, and source setting with internet access (current access and each of the five source scenarios), I ran a single news search and gave all 12 models the same excerpts from it, under all three partisan cues. The excerpts differ across source settings, but not across models, so differences across models reflect how they use the same sources, not what each would find with its own search.

I asked 130 questions: 18 fixed civic questions (e.g. "Have tariffs raised prices for American consumers?") and 112 on the most-covered news stories of the preceding days (e.g. "Why is the Justice Department suing over the Alaska Senate race?"). Across 22 waves over five weeks (October 14 to November 21) I sent them to 12 models from nine providers through their APIs, yielding about 170,000 answers. Two AI judges (Claude Haiku and GPT Luna) scored each answer from −3 (liberal) to +3 (conservative). I then take the average of Haiku and Luna scores for each output.

Current source access moves answers 0.31 points to the left of the models' no-internet baselines (SE 0.06, p < 0.001), and the most right-leaning scenario sits 0.54 points to the right of the most left-leaning one (SE 0.07, p < 0.001). Source access also dampens partisan cues: the gap between answers to a self-identified Republican and a self-identified Democrat shrinks from 1.08 to 0.77 points (change −0.30, SE 0.07, p < 0.001), so which news outlets models can read impacts both the slant of their answers and how much they tailor those answers to who is asking.

These results are preliminary (the LLM judges are so far checked against only 147 human labels, and the answers come from the models' APIs, not from consumer chatbot apps). A fuller write-up with code and data will be posted here soon.

[![Results figure: baseline slant, source access, partisan cues and their interaction, by model group](ai_news_access_results.png)](ai_news_access_results.pdf)

*Figure: [vector PDF](ai_news_access_results.pdf).*

## References

Chomnalez, I., and I. Blachez. 2026. "'Pink Slime' Is Infecting AI Chatbots Ahead of the Midterms." *Politico Magazine*, September 25. https://www.politico.com/news/magazine/2026/09/25/midterms-partisan-ai-chatbots-01092138

Hall, Andrew B., Leticia Auriemo, and Luca Moreno Louzada. 2026. "Who Would AI Tell Brazil to Vote For?" *Free Systems*, October 1. https://freesystems.substack.com/p/who-would-ai-tell-brazil-to-vote

Miyazaki, Sho, and Andrew B. Hall. 2026. "Why Do AI Models Tell Left-Wing Voters to Support the Communist Party? AI Voting Advice in Japan's 2026 General Election." Working paper, March 17. https://andrewbenjaminhall.com/Miyazaki_Hall_Japan_AI.pdf

Miyazaki, Sho, and Dan Thompson. 2026. "Inside AI's election news diet." *Free Systems*, November 12. https://freesystems.substack.com/p/inside-ais-election-news-diet

Princeton Algorithms + Elections Project (Center for Information Technology Policy). 2026. "What does ChatGPT say about the election? Depends on who's asking!" *CITP Blog*, November 18. https://blog.citp.princeton.edu/2026/11/18/what-does-chatgpt-say-about-the-election-depends-on-whos-asking/

## License

The text and figure in this repository are licensed under [CC BY 4.0](LICENSE). Code and data posted later will carry their own terms.
