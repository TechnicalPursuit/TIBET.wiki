Convention over configuration. It's what set Rails apart and it's a central part
of what it means to be a framework rather than a library. You can call
frameworks with strong conventions "opinionated" if you like. We prefer the term
"organizing".

Large applications and applications with long life-spans (we've worked on
several with a 5-10 year deployment target) will, in the absense of strong
organizing principles, become difficult or impossible to maintain over time.
Good conventions provide those organizing principles, helping you to build
maintainable code naturally.

TIBET defines a number of conventions whose primary goal is to provide a set
of clear organizing principles for how TIBET applications and their components
are contructed and how they interact. Some of the 'meta' conventions include:

- **Separate library and application concerns.** TIBET treats library code and
  application code as having their own identity and requirements. `TP` vs.
  `APP`.
- **Build in layers.** TIBET encourages you to build in layers. Tags build on
  objects; objects build on primitives. This layered approach enhances
  maintainability.
- **Focus on URIs, Tags, and Signals.**  TIBET development is centered on common
  objects like URIs for data access, tags for UI, and Signals for
  notification.
- **Use methods, not keywords.** TIBET has incredible OO support and uses
  methods, not functions and keywords, to maintain high levels of encapsulation
  and control.
- **Standards matter.** TIBET supports a wide range of W3C, IETF, and other
  standards, significantly increasing interoperability, tooling, etc.

These meta-conventions end up expressing themselves in a number of more concrete
ways which directly impact TIBET's various Types and APIs.

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Common patterns mean you can create working code more quickly.
- Common patterns mean you can often intuit new object APIs.
- Common patterns mean new developers can quickly find their way.
- Common patterns mean better development tools can be created.
- Common patterns mean support can be more focused and effective.

<a name="tl" href="#"></a>
## tl;dr

Summary...

---

<a name="toc" href="#"></a>
## In Depth

#### [Conventions Cookbook](#cookbook)



---

<a name="cookbook" href="#"></a>
## Conventions Cookbook




