1. Which is to plan and bake in refactors into the plan. And of course cleanup has to be continuously done. Which I anyway was doing but this just proves it is required and not just my vibes
2. Evals wouldn;t have worked withouth Neon
3. Sandboxing became soemthing I had to think about. Not because I wanted to limit what agents did, but because if agents could simply see past history then they could just do the correct thing
4. Keeping implementation notes history was somewhat helpful but probably more helpful was the easy apis that harnesses have to see past history. So keeping them around was more helpful
5. Neon was especially helpful because evals require llm as judge and too narrow or too broad judgments could make evals do the wrong thing
6. Often the actual edits I ended up doing was a hybrid of what the optimizer said and what Neon suggested
7. Without test and trial edits would often be too narrow in scope and not generalizable
8. Recall vs Precision is interesting. I would rather have high precision than high recall
9. There were some back and forth with Neon on judge as llm leading to Neon benchmarking the judge using merged PRs 
10. Sandboxing, talk about the mathematical formulation but maybe in another post? The equation defined what needed to be though of
11. Sandboxing needed to close off env so that no access to actual solution 
12. Neon ended up often rewriting prompt so that the task was more focused rather than trying to do too much
13. Initial Review task was a good starting point since it allowed having a very narrow scope. So a good starting point to get used to evals
14. I ended up creating a CLI since in general I have ended up having a feeling that a SKILL + CLI is usually a good combination to get repeated workflows working reliably 
15. My choices were mostly on what the libraries to use were. I ended up selecting TypeScript libs because I wanted to use `opencode` SDK since that was closest to my regular use of `opencode` as my coding harness. So `ax` for DSPY and `srt` as the sandbox runtime from Anthropic. Also the mathematical formulation that lead me to figure out better what was required 
