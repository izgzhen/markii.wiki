Welcome to the markii wiki!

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

The current core analyses have two main parts:

- [IFDS-based analysis](https://github.com/izgzhen/ui-checker/blob/master/markii/src/main/scala/com/research/nomad/markii/dataflow/AbstractValueProp.scala)
- [VASCO-based analysis](https://github.com/izgzhen/ui-checker/blob/master/markii/src/main/scala/com/research/nomad/markii/dataflow/AbstractValuePropVasco.scala)

Most GUI API semantics are encoded in the VASCO part. Essentially, it implements a data-flow analysis that
propagate an abstract state [`AFTDomain`](https://github.com/izgzhen/ui-checker/blob/master/markii/src/main/scala/com/research/nomad/markii/dataflow/AFTDomain.scala), which models
the most essential information about GUI.

The information from analyses are processed later inside other methods of `GUIAnalysis` and emitted to
Datalog `.facts` format.