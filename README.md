## Definitions & Axioms

### TLDR version 

**Personal preference for programming:**  
- **Favorites programming paradigm:** Object-Oriented and Functional  
  - *Corollary 1:* favorites languages include Dart, Java, Haskell.  
  - *Corollary 2:* languages with *only* dynamic typing are **not** for me, at all.  
- **Related experience:**  
  - Small, cross-platform tools (see: *malware trend analysis tool*).  
  - Flutter applications (see: *mp3 music player*).  
- **Design choices:**  
  - Code units should maximize library-like properties.  
  - Commit must not have any TODO/FIXME comments.  
  - Comments exist iff clarity of variable names are insufficient.  
  - Function, denoted as f, should be shorter and shorter, but not enough such that it place too much burden on the call stack, unless reuse(f) > 1.  

---

### Formal verion

For the mathematically inclined, let **β** denote the set of my personal preferences for software construction.

### Axiom 1: Paradigmatic Preference
β contains a preference for the intersection of Object-Oriented and Functional programming paradigms.  
Formally: `(OOP ∩ FP) ∈ β`.

*   **Corollary 1.1:** The set of preferred languages, **L**, is non-empty and includes elements which facilitate `(OOP ∩ FP)`.  
    In this case: `{Dart, Java, Haskell} ⊂ L`.
*   **Corollary 1.2:** Let **DL** be the set of languages constrained to **only** dynamic type systems. Then:  
    `L ∩ DL = ∅`.

### Axiom 2: Practical Implementation Set
Define **Γ** as the set of practical projects, a subset of all possible implementations. Then:

*   **Lemma 2.1:** ∃ small, cross-platform utilities ∈ Γ (see: *malware trend analysis tool*).
*   **Lemma 2.2:** ∃ graphical applications using the Flutter framework ∈ Γ (see: *mp3 music player*).

### Axiom 3: Design Principles
The following statements are held to be true for any codebase where I have full control over design choices.

*   **Axiom 3.1 (Modularity):** A code unit should maximize library-like properties, including but not limited to: cohesion, clear interfaces, minimal external coupling.  
    *   *Corollary 3.1.1:* A well-formed project permits expansion without inducing cascading modifications to existing structures.  
        Example: The separation UI and Business Logic. Main UI framwork should uses callbacks/listeners, thus must not reside in the same file as business logic.

*   **Axiom 3.2 (Commit Purity):** A commit in version control shall not contain tokens indicating incomplete work.  
    Formally, if `c` is a commit, then `c ∩ {TODO, FIXME, ...} = ∅`.

*   **Axiom 3.3 (Comment Minimization):** Let `C` be a comment and `N` be the set of variable/method names in its scope.  
    `C` is justified iff `clarity(N) < τ`, where `τ` is a threshold of required clarity.  
    Exceptions exist for formal documentation and API descriptions.

*   **Axiom 3.4 (Function Decomposition):** Let `len(f)` be the line count of function `f` | each line is a single statement.   
    Define constants: `k = 250` (large), `ε = 5` (small).
    1.  If `len(f) ≫ k` and `f` demonstrates low cohesion, then `f` must be decomposed into `{f₁, f₂, ..., fₙ}`.
    2.  The decomposition is not minimal for its own sake. For any new function `fᵢ`:  
        `len(fᵢ) = ε` is only justified if `reuse(fᵢ) > 1`.  
        The objective is to balance between: readability and call_stack_efficiency.

---

**Note:** I have fun with this math part. 

**Remarks:** 1000 push ups? 1000 bench press? That's the *incorrect* push and bench. Push the git commit and check your test bench.

<!--
-->
