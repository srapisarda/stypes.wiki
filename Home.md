Welcome to the stypes wiki!

# STypeS

Nonrecursive Datalog Rewriter for Linear TGDs and Conjunctive Queries

[STypes](https://github.com/srapisarda/stypes) algorithm is described int the article [STypeS: Nonrecursive Datalog Rewriter for Linear TGDs and Conjunctive Queries](https://www.dcs.bbk.ac.uk/~srapis01/docs/ODBASE18.pdf)

STypeS rewrites ontology-mediated (OMQ) queries to equivalent nonrecursive datalog queries (NDL)

STypeS produces polynomial-size rewritings whenever the treewidth of the input CQs and the size of the chase for the ontology atoms are bounded; moreover, the rewriting can be constructed and executed in [LogCFL](https://en.wikipedia.org/wiki/LOGCFL), which is optimal in order to be evaluated in a high parallelisable environment as Apache Flink.

In order to execute STypeS in the local environment, it is necessary to build the application by including all the dependencies. From the terminal command line execute the following:

git clone https://github.com/srapisarda/stypes.git
cd stypes
sbt 'set test in assembly := {}' clean assembly 

The command above will create a jar file in "./target/scala-2.12/stypes-assembly-1.1.0.jar"

STypeS takes three inputs:
* an ontology O, which is a set of linear tgds of the form: ∀X γ(X) → ∃Y γ′(X′, Y), where γ and γ′ are conjunction of atoms. A tgd is linear if γ(X) is a single atom.
* a conjunctive query (CQ) q of the form ∃y φ(x, y), where φ is a conjunction of atoms P(z) with predicate symbols from Σ and z ⊆ x ∪ y
* the CQ's tree decomposition (T, λ) in a standard GML form. A tree decomposition of a CQ q with variables var(q) is a pair (T, λ) of an (undirected) tree T = (V, E) and λ: V → 2^[var(q)] such that
> * for any atom P(z) ∈ q, there exists v ∈ V with z ⊆ λ(v);
> * for any variable z in q, the set of vertices {v ∈ V | z ∈ λ(v)} is connected in T.

To execute the NDL-rewriting algorithm, we need to use and run the jar created above: java -cp stypes-assembly-1.1.0.jar (CQ) (GML) (O)

## [Flatten](https://github.com/srapisarda/stypes/wiki/Flatten)
Optimisation by Flatten the rewriting structure.

### [q22](https://github.com/srapisarda/stypes/tree/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22) 
* q22  without flatten
  * [NDL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/q22-rew_test.dlp)
  * [SQL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/q22-rew_test.sql) 
  * [evaluation job performances](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/q22-rew_test_eval.csv) 
* q22 flatten by removing p3 
  * [NDL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p3/q22-rew_test.dlp_rew_p3.dlp)
  * [SQL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p3/q22_flatten_p3.sql)
  * [evaluation job performances](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p3/q22_flatten_p3_eval.csv)
* q22 flatten by removing p12
  * [NDL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p12/q22-rew_test.dlp_rew_p12.dlp)
  * [SQL](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p12/q22-rew_test.dlp_rew_p12.sql) 
  * [evaluation job performances](https://github.com/srapisarda/stypes/blob/flatten_NDL_structure_experiments/src/test/resources/rewriting/flatten/q22/p12/q22-rew_test.dlp_rew_p12_eval.csv)


