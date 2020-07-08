Welcome to the markii wiki!

## Overview of MarkII analysis

- Event-driven inter-procedural control flow analysis
- GUI-fact data-flow analysis & summarization
- Other pre-analysis: pointer analysis, intent analysis (depending on another standalone tool called IC3) etc.

For example, MarkII knows (1) Given an activity, what events might be handled within it and by what handlers;
(2) What views are constructed and added to the activity's GUI dynamically when it is created?
(3) Which privileged APIs are invoked (and what permissions are used) -- currently, only a few are supported (e.g.
[readAudio](https://blog.zhen-zhang.com/markii/api/com/research/nomad/markii/FactsWriter$$Fact$.html#readAudio:com.research.nomad.markii.FactsWriter.Fact.Value))

## Roadmap

Current focus:

- Consolidate and refactor to support a second client besides [ui-checker](https://github.com/izgzhen/ui-checker).
The general feature is a scalable extraction of a finite-state machine. Need more time to break it down into concrete features.

## Codebase

The current codebase is a mixture of Scala and Java. The Java part is mostly from [GATOR](http://web.cse.ohio-state.edu/presto/software/gator/), which provides [Soot](https://github.com/Sable/soot/) harness and some other
supporting code. The main analysis is written in Scala, inside [this directory](https://github.com/izgzhen/ui-checker/tree/master/markii/src/main/scala/com/research/nomad/markii).

The analysis code's entry is at [`GUIAnalysis.run`](https://github.com/izgzhen/ui-checker/blob/75f015c1d5192a46afc7c82b91a5492fe0731056/markii/src/main/scala/com/research/nomad/markii/GUIAnalysis.scala#L904),
which is hooked into the GATOR provided harness.

The inputs & outputs arguments are specified by client params (see `GUIAnalysis.readConfigs`), and all outputs are written to
files.

The information from analyses are processed later inside other methods of `GUIAnalysis` and emitted to
Datalog `.facts` format.

## Control flow graph (CFG)

The interprocedural-CFG (iCFG) is available to use inside the `def run`:
See [this line](https://github.com/izgzhen/markii/blob/c017ee31ecc8165d297dbf15194f0d836011b2b0/src/main/scala/com/research/nomad/markii/GUIAnalysis.scala#L350) as an example.

## Pointer-related

- [`def isAlias`](https://github.com/izgzhen/markii/blob/c017ee31ecc8165d297dbf15194f0d836011b2b0/src/main/scala/com/research/nomad/markii/GUIAnalysis.scala#L191): Decide whether two points are aliases

## GUI analysis

- [analysis](https://github.com/izgzhen/ui-checker/blob/master/markii/src/main/scala/com/research/nomad/markii/dataflow/AbstractValuePropVasco.scala)

Most GUI API semantics are encoded in the VASCO part. Essentially, it implements a data-flow analysis that
propagate an abstract state [`AFTDomain`](https://github.com/izgzhen/ui-checker/blob/master/markii/src/main/scala/com/research/nomad/markii/dataflow/AFTDomain.scala), which models
the most essential information about GUI.

Based on VASCO.

## Misc analyses

- IC3-based intent analysis: run separately and MarkII will use its output. MarkII also has a fallback implementation.