## Evaluation
- ### HumanEval Dataset
HumanEval dataset is used as the evaluation set in the work [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374). It comprises of 164 Human written Programming Problems.  Each problem includes a function signature, docstring, body, and several unit tests, with an average of 7.7 tests per problem. It aims to evaluate, Functional Correctness unlike the standard [CodeBLEU](https://arxiv.org/abs/2009.10297), which does comparison via Syntactical and Semantic Nature of the Generated Code to that of the generated code.    
- Apps Eval description
- Our evaluation script and how to run it
- Issues we had with getting APPs eval to work