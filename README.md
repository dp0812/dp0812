## TLDR version 
Due to the increase of AI usage everywhere, and by everywhere I mean it is not possible to find a platform without sign of AI usage every ten repos/posts/etc, I believe that it is a good time to do a rewrite to this (hopefully) to make this sounds more human and less of a machine. This is not a resume or a dev portfolio, please understand that. Therefore if you start saying something such as "Oh this is a terrible portfolio, it is so opinionated", it implies that you have not read this line carefully and perhaps you should be reading something else instead. 

**Technical preference:**  
- **Preferred programming tool:** Please give me a good compiler and mechanism that does not attempts to shoot me in my leg.    
  - *Corollary 1:* I can deal with most of the language that has some static type checking (does not have to be strict), and have decent experience with things like Java, Dart (and Flutter), Rust, C. 
  - *Corollary 2:* languages with *only* dynamic typing are **not** for me, even though I can work with them, but the effort to test software created under this form of tool will be exponentially large due to huge number of runtime errors.  
- **Related programming experience:**
  - Some of my Java tools (see: *malware trend analysis tool*).  
  - C# and Unity, with Python (for ML) (will be included once my research paper is reviewed and published).
  - My Flutter application (see: *mp3 music player*).  
  - Rust application (will be published later when it is refined enough). 
- **Preferred design choices:**  
  - Not all things need a real world object (that is, you don't need to model you code to match the real world domain). It is a waste of time to restrict your solution to the real world "shape". Instead, please think how this would be compiled and read by the computer to make your code run faster, or at least try to. 
  - I will not commit TODO/FIXME comments. Once it got into the code base, it will be there forever.   
  - Comments exist iff clarity of variable names are insufficient, please name things better.   
  - The single responsibility principle is OK, but it should not be the case that you are placing too much burden on the call stack while refactoring the code to a flood of mini functions/structs/etc. I do want readable code but I will not take that if it means 180s docker build time instead of 20s. 

**Remarks:**
I am more interested in the system side of things (e.g. Linux Kernel for custom android rom development), despite the related experience listing none of this. I can deal with C due to this interest (and similarly learn Rust due to this interest), however, I will still say that I particular dislike this type of syntax:  

```c 
(&p1).do_something(&p2);
```

---

### Formal version
[Formal Version for those interested.](Formal.md)

