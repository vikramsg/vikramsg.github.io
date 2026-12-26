1. Evals wouldn;t have worked withouth Neon
2. Keeping implementation notes history was somewhat helpful but probably more helpful was the easy apis that harnesses have to see past history. So keeping them around was more helpful
3. Neon was especially helpful because evals require llm as judge and too narrow or too broad judgments could make evals do the wrong thing
4. Often the actual edits I ended up doing was a hybrid of what the optimizer said and what Neon suggested
5. Without test and trial edits would often be too narrow in scope and not generalizable
6. Recall vs Precision is interesting. I would rather have high precision than high recall
7. There were some back and forth with Neon on judge as llm leading to Neon benchmarking the judge using merged PRs 
8. Neon ended up often rewriting prompt so that the task was more focused rather than trying to do too much
9. Initial Review task was a good starting point since it allowed having a very narrow scope. So a good starting point to get used to evals
10. Initial experiments were without trial and test cases which lead to too narrow fixes that would not generalize
