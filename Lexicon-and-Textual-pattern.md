## SYSTEM OVERVIEW & DESIGN of PATTY

PATTY takes a text corpus as input and produces a taxonomy of textual patterns as output. PATTY works in four stages:

• Pattern extraction. A pattern is a surface string that occurs between a pair of entities in a sentence, thus the first step is to obtain basic textual patterns from the input corpus. We first apply the Stanford Parser [7] to every sentence of the corpus to obtain dependency paths from which textual patterns are extracted.

• SOL pattern transformation. The second step is to transform plain patterns into syntactic-ontologicallexical patterns (SOL) patterns thereby enhancing them with ontological types. A SOL pattern is an abstraction of a textual pattern that connects two entities of interest. It is a sequence of words, POStags, wildcards, and ontological types. A POS-tag stands for a word of the part-of-speech class such as a noun, verb, possessive pronoun, etc. An ontological type is a semantic class name (such as hsingeri) that stands for an instance of that class. An example of a SOL pattern is: hhpersoni’s [adj] voice in * hsongii.

• Pattern generalization. The third step is to generalize the patterns, both syntactically and semantically. In terms of lexico-syntactic generalization, patterns are generalized into a syntactically more general pattern in several ways: by replacing words by POS-tags, by introducing wildcards, or by generalizing the types in the pattern. For semantic generalization, we compute synonyms and subsumptions, based on the set of entity pairs the patterns occur with — support sets.

• Subsumption and synonym mining. The last step is to arrange the patterns into groups of synonyms and in a hierarchy based on hypernymy/hyponymy relations between patterns. For semantic generalization, the main difficulty in generating semantic subsumptions is that the support sets may contain spurious pairs or be incomplete, thus destroying crisp set inclusions. To overcome this problem, we designed a notion of a soft set inclusion, in which one set S can be a subset of another set B to a certain degree. We thus produce a weighted graph


```bash
function map(i, di)
List S ← all sentences from document (di)
for s ∈ S do
NE ← detect named entities in s
if |NE| > 1
G ← generateDepedencyGraph(s)
P ← dependencyPaths(∀(ei
, ej ) ∈ NE)
for p ∈ P do
emit(ei
, p, ej , pos)
```

## [A lemon lexicon for DBpedia](https://github.com/ag-sc/lemon.dbpedia)

Abstract: As the body of knowledge available as linked data grows, so does the need to provide methods that make this knowledge accessible for humans. Such methods usually require knowledge about how the vocabulary elements used in the available ontologies and datasets are verbalized in natural language. This has lead to much interest in the development of models and frameworks for publishing ontology lexica as linked data. In this paper we describe a process for the manual development of such lexica in lemon format and illustrate some of the key challenges involved. As a proof of concept, we provide a manually created English lexicon for the DBpedia ontology and describe its first release.