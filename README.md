🧠 KnowLink: A C++ Object-Oriented Knowledge Reasoning Engine


KnowLink is a console application written in C++17 that stores facts in a small knowledge graph and derives new facts from them using inference rules. For every derived fact it prints a proof tree that explains exactly how the conclusion was reached.

💡 Example: given Penguin is-a Bird and Bird is-a Animal, KnowLink concludes Penguin is-a Animal on its own and shows the reasoning steps.

👤 Author: Yaser, College of Information Technology, University of Fallujah (Artificial Intelligence)

📑 Table of Contents
🎯 Project Objectives
🧩 OOP Concepts Applied
🏗️ Class Overview
📏 Built-in Rules
📁 Project Structure
⚙️ How to Compile and Run
🖥️ How to Use
✅ Testing
🚀 Possible Extensions
🎯 Project Objectives
📚 Apply the core Object-Oriented Programming concepts in a project with a real purpose (symbolic AI and knowledge representation).
🔌 Show how polymorphism makes a system extensible: a new rule is a new class, and the engine does not change.
🔍 Provide an explainable reasoning engine: every conclusion can be traced back to the facts entered by the user.
✂️ Keep the code short, organized, and easy to explain.
🧩 OOP Concepts Applied
#	Concept	📍 Where it appears
1	📦 Classes and Objects	Fact, KnowledgeGraph, InferenceEngine, Concept, Individual, and the rule classes
2	🔒 Encapsulation	KnowledgeGraph keeps its nodes and facts private and exposes only public methods (addFact, holds, getFacts, show, explain). KnowledgeItem hides its live-object counter as private
3	🏭 Constructors and Destructors	Fact has two constructors (asserted and derived). KnowledgeItem increments a counter in its constructor and decrements it in its virtual destructor; the program prints Live KnowledgeItem objects after cleanup: 0 to prove there are no leaks
4	🌳 Inheritance	Concept and Individual inherit from KnowledgeItem. ChainRule and InverseRule inherit from Rule. SymmetricRule inherits from InverseRule (multi-level)
5	🎭 Polymorphism and virtual functions	KnowledgeItem::describe() and Rule::apply() are pure virtual. InferenceEngine::run() loops over unique_ptr<Rule> and calls apply() without knowing the concrete rule type
6	🔁 Function Overloading	KnowledgeGraph::addFact(const Fact&) and KnowledgeGraph::addFact(const std::string&); also the two Fact constructors
7	🔑 Access Modifiers	private (graph storage, counter), protected (name in KnowledgeItem and Rule), public (interfaces)
🏗️ Class Overview
KnowledgeItem (abstract)            Rule (abstract)
 ├── Concept                         ├── ChainRule      a r1 b  +  b r2 c  =>  a res c
 └── Individual                      └── InverseRule    a rel b  =>  b inv a
                                          └── SymmetricRule   a rel b => b rel a

Fact              one statement: subject relation object (+ rule and premises if derived)
KnowledgeGraph    stores nodes and facts, prints knowledge, explains a fact
InferenceEngine   owns the rules and applies them until no new fact appears
📏 Built-in Rules
🔢	Rule	💬 Meaning
1	is-a . is-a => is-a	Transitivity of categories
2	instance-of . is-a => instance-of	An individual belongs to all parent categories
3	is-a . has => has	Property inheritance for categories
4	instance-of . has => has	Property inheritance for individuals
5	parent-of <-> child-of	Inverse relations
6	sibling-of <-> itself	Symmetric relation

➕ Adding a new rule needs only one line in buildEngine() in main.cpp, for example: e.addRule(make_unique<InverseRule>("teaches", "taught-by"));

📁 Project Structure
KnowLink/
├── 📄 README.md
└── 📂 src/
    ├── KnowledgeItem.h      Abstract base class, Concept, Individual
    ├── KnowledgeGraph.h     Fact and KnowledgeGraph
    ├── Rule.h               Rule, ChainRule, InverseRule, SymmetricRule
    ├── InferenceEngine.h    The inference loop
    └── main.cpp             Console menu and rule setup
⚙️ How to Compile and Run

📋 Requirements: a C++17 compiler (g++ 9 or newer, clang, or MSVC).

bash
g++ -std=c++17 -Wall -Wextra src/main.cpp -o knowlink
./knowlink            # on Windows: knowlink.exe
🖥️ How to Use
=== KnowLink: Knowledge Reasoning Engine ===
 1) Add fact        2) Show knowledge   3) Run inference
 4) Ask & explain   5) Load demo        6) Show rules   0) Exit
Option	🛠️ Action
1	➕ Add a fact
2	👀 Show all nodes and facts
3	⚡ Run inference and derive new facts
4	❓ Ask about a fact and see the proof
5	🎬 Load demo data
6	📏 Show the active rules
0	🚪 Exit

✍️ Facts are written as exactly three words: <subject> <relation> <object>.

🎬 Quick demo

Choose 5 (load demo), then 3 (run inference), then 4 and type Tweety has Cells:

YES, because:
Tweety has Cells  <- by [instance-of . has => has] from:
    Tweety instance-of Animal  <- by [instance-of . is-a => instance-of] from:
        Tweety instance-of Penguin  <- given by user
        Penguin is-a Animal  <- by [is-a . is-a => is-a] from:
            Penguin is-a Bird  <- given by user
            Bird is-a Animal  <- given by user
    Animal has Cells  <- given by user

ℹ️ If a fact has not been derived yet, option 4 answers NOT known (try running inference).

✅ Testing
🔧 Compiled with -Wall -Wextra -pedantic: no warnings.
🧪 Tested with AddressSanitizer and UndefinedBehaviorSanitizer: no errors, no leaks.
📋 Cases covered:
🎬 the demo scenario
🔂 duplicate facts
🚫 invalid input
🔄 cycles (A is-a B, B is-a A)
♻️ self-loops (C is-a C)
❔ unknown facts
📈 a chain of 100 facts (4,950 derived facts)
🚀 Possible Extensions
💾 Save and load the knowledge base from a file.
🧱 Add more rule types (negation, rules with three premises).
⏪ Backward chaining: answer a question without deriving every fact first.
