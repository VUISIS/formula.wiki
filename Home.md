Welcome to the Formula wiki!

FORMULA 2.0 is a novel formal specification language based on open-world logic programs and behavioral types. Its goals are:

(1) succinct specifications of domain-specific abstractions and compilers, 
(2) efficient reasoning and compilation of input programs, 
(3) diverse synthesis and fast verification. 

We take a unique approach towards achieving these goals: Specifications are written as strongly-typed open-world logic programs. They are highly declarative and easily express rich synthesis verification problems. Automated reasoning is enabled by efficient symbolic execution of logic programs into constraints. We will give a gentle introduction about FORMULA 2.0 language and concepts through four examples. The first two examples of increasing complexity provide demonstrations of basic elements in domains and models, and the command of querying models. The other two examples focus on the `transform` operation of models. For more detailed syntax and semantics, please refer to the [manual](https://github.com/balasub/formula-dotnet/blob/master/Doc/Manual.pdf).

* [Example 1. StateMachine](https://github.com/VUISIS/formula/wiki/Example-1.-StateMachine)
* [Example 2. SignalFlow](https://github.com/VUISIS/formula/wiki/Example-2.-SignalFlow)
* [Example 3. SampleTransform](https://github.com/VUISIS/formula/wiki/Example-3.-SampleTransform)
* [Example 4. DataGraphs](https://github.com/VUISIS/formula/wiki/Example-4.-DataGraphs)