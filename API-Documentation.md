Hi there!

The fact that you're here implies that you're looking for the search API documentation used within the ReserchKernel project.

Let's begin!

So, we basically have two APIs right now.

#### 1. Search papers by category:

This API provides the support to list papers by `start_date`, `end_date`, `category` and `primary_category`.

```
GET /papers/search
```
Examples:

1. Get papers based on primary category. 
***
```
GET http://localhost:8000/papers/search?start_date=01/01/2016
{
	"primary_category": "math"
}
```
Response:

>                     "_source": {
>                     "arxiv_id": "1201.5621",
>                     "abstract": "We study a model of congestible resources, where pricing and scheduling are\nintertwined. Motivated by the problem of pricing cloud instances, we model a\ncloud computing service as linked $GI/GI/\\cdot$ queuing systems where the\nprovider chooses to offer a fixed pricing service, a dynamic market based\nservice, or a hybrid of both, where jobs can be preempted in the market-based\nservice. Users (jobs), who are heterogeneous in both the value they place on\nservice and their cost for waiting, then choose between the services offered.\nCombining insights from auction theory with queuing theory we are able to\ncharacterize user equilibrium behavior, and show its insensitivity to the\nprecise market design mechanism used. We then provide theoretical and\nsimulation based evidence suggesting that a fixed price typically, though not\nalways, generates a higher expected revenue than the hybrid system for the\nprovider.",
>                     "authors": [
>                         "Abhishek Vineet",
>                         "Kash Ian A.",
>                         "Key Peter"
>                     ],
>                     "categories": [
>                         "cs.GT"
>                     ],
>                     "created": "2012-01-25",
>                     "doi": null,
>                     "primary_category": "cs",
>                     "title": "Fixed and Market Pricing for Cloud Services",
>                     "updated": 1483660800000
>                 }, 
>                 "_source": {
>                     "arxiv_id": "1304.4150",
>                     "abstract": "We investigate some basic questions about the interaction of regular and\nrational relations on words. The primary motivation comes from the study of\nlogics for querying graph topology, which have recently found numerous\napplications. Such logics use conditions on paths expressed by regular\nlanguages and relations, but they often need to be extended by rational\nrelations such as subword or subsequence. Evaluating formulae in such extended\ngraph logics boils down to checking nonemptiness of the intersection of\nrational relations with regular or recognizable relations (or, more generally,\nto the generalized intersection problem, asking whether some projections of a\nregular relation have a nonempty intersection with a given rational relation).\n  We prove that for several basic and commonly used rational relations, the\nintersection problem with regular relations is either undecidable (e.g., for\nsubword or suffix, and some generalizations), or decidable with\nnon-primitive-recursive complexity (e.g., for subsequence and its\ngeneralizations). These results are used to rule out many classes of graph\nlogics that freely combine regular and rational relations, as well as to\nprovide the simplest problem related to verifying lossy channel systems that\nhas non-primitive-recursive complexity. We then prove a dichotomy result for\nlogics combining regular conditions on individual paths and rational relations\non paths, by showing that the syntactic form of formulae classifies them into\neither efficiently checkable or undecidable cases. We also give examples of\nrational relations for which such logics are decidable even without syntactic\nrestrictions.",
>                     "authors": [
>                         "Barcelo Pablo",
>                         "Figueira Diego",
>                         "Libkin Leonid"
>                     ],
>                     "categories": [
>                         "cs.FL"
>                     ],
>                     "created": "2013-04-14",
>                     "doi": "10.2168/LMCS-9(3:01)2013",
>                     "primary_category": "cs",
>                     "title": "Graph Logics with Rational Relations",
>                     "updated": 1372723200000
>                 }

```
4. GET http://localhost:8000/papers/search?start_date=01/01/2016
{
	"category": "math",
        "primary_category": "xyz"
}
```

#### 2. Fetch recent papers

This API returns the most recently published papers.

```
GET /papers/recent
```