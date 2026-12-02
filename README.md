KnowLink: A C++ Object-Oriented Knowledge Reasoning Engine

KnowLink is a console application written in C++17 that stores facts in a small knowledge graph and derives new facts from them using inference rules. For every derived fact it can print a proof tree that explains exactly how the conclusion was reached.

Example: given Penguin is-a Bird and Bird is-a Animal, KnowLink concludes Penguin is-a Animal on its own and shows the reasoning steps.

Author: Yaser, College of Information Technology, University of Fallujah (Artificial Intelligence).

Project Objectives
Apply the core Object-Oriented Programming concepts in a project with a real purpose (symbolic AI / knowledge representation).
Show how polymorphism makes a system extensible: a new rule is a new class, and the engine does not change.
Provide an explainable reasoning engine: every conclusion can be traced back to the facts the user entered.
Keep the code short, organized, and easy to explain.
OOP Concepts Applied
Concept	Where it appears
Classes and Objects	Fact, KnowledgeGraph, InferenceEngine, Concept, Individual, and the rule classes
Encapsulation	KnowledgeGraph keeps its nodes and facts private; the outside world uses only public methods (addFact, holds, getFacts, show, explain). KnowledgeItem hides its live-object counter as private
Constructors and Destructors	Fact has two constructors (asserted and derived); KnowledgeItem increments a counter in its constructor and decrements it in its virtual destructor. The program prints Live KnowledgeItem objects after cleanup: 0 to prove that no object leaks
Inheritance	Concept and Individual inherit from KnowledgeItem; ChainRule and InverseRule inherit from Rule; SymmetricRule inherits from InverseRule (multi-level)
Polymorphism and virtual functions	KnowledgeItem::describe() and Rule::apply() are pure virtual. InferenceEngine::run() loops over unique_ptr<Rule> and calls apply() without knowing which rule type it holds
Function Overloading	KnowledgeGraph::addFact(const Fact&) and KnowledgeGraph::addFact(const std::string&); also the two Fact constructors
Access Modifiers	private (graph storage, counter), protected (name in KnowledgeItem and Rule, used by derived classes), public (interfaces)
Class Overview
KnowledgeItem (abstract)            Rule (abstract)
 ├── Concept                         ├── ChainRule      a r1 b  +  b r2 c  =>  a res c
 └── Individual                      └── InverseRule    a rel b  =>  b inv a
                                          └── SymmetricRule   a rel b => b rel a

Fact              one statement: subject relation object (+ rule and premises if derived)
KnowledgeGraph    stores nodes and facts, prints knowledge, explains a fact
InferenceEngine   owns the rules and applies them until no new fact appears
Built-in Rules
Rule	Meaning
is-a . is-a => is-a	Transitivity of categories
instance-of . is-a => instance-of	An individual belongs to all parent categories
is-a . has => has	Property inheritance for categories
instance-of . has => has	Property inheritance for individuals
parent-of <-> child-of	Inverse relations
sibling-of <-> itself	Symmetric relation

Adding a new rule requires only one new line in buildEngine() in main.cpp, for example e.addRule(make_unique<InverseRule>("teaches", "taught-by"));.

Project Structure
KnowLink/
├── README.md
└── src/
    ├── KnowledgeItem.h      Abstract base class, Concept, Individual
    ├── KnowledgeGraph.h     Fact and KnowledgeGraph
    ├── Rule.h               Rule, ChainRule, InverseRule, SymmetricRule
    ├── InferenceEngine.h    The inference loop
    └── main.cpp             Console menu and rule setup
How to Compile and Run

Requirements: a C++17 compiler (g++ 9 or newer, clang, or MSVC).

bash
g++ -std=c++17 -Wall -Wextra src/main.cpp -o knowlink
./knowlink            # on Windows: knowlink.exe
How to Use
=== KnowLink: Knowledge Reasoning Engine ===
 1) Add fact        2) Show knowledge   3) Run inference
 4) Ask & explain   5) Load demo        6) Show rules   0) Exit

Facts are written as exactly three words: <subject> <relation> <object>.

Quick demo: choose 5 (load demo), then 3 (run inference), then 4 and type Tweety has Cells:

YES, because:
Tweety has Cells  <- by [instance-of . has => has] from:
    Tweety instance-of Animal  <- by [instance-of . is-a => instance-of] from:
        Tweety instance-of Penguin  <- given by user
        Penguin is-a Animal  <- by [is-a . is-a => is-a] from:
            Penguin is-a Bird  <- given by user
            Bird is-a Animal  <- given by user
    Animal has Cells  <- given by user

If a fact has not been derived yet, option 4 answers NOT known (try running inference).

Testing

The program was compiled with -Wall -Wextra -pedantic (no warnings) and tested with AddressSanitizer and UndefinedBehaviorSanitizer (no errors, no leaks). Tested cases: the demo scenario, duplicate facts, invalid input, cycles (A is-a B, B is-a A), self-loops, unknown facts, and a chain of 100 facts (4,950 derived facts).

Possible Extensions
Save and load the knowledge base from a file.
Add more rule types (for example, negation or rules with three premises).
Backward chaining: answer a question without deriving every fact first.
