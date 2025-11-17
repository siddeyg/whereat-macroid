# WhereⒶt Documentation Index

**Version:** 1.0.0
**Last Updated:** 2025-11-17

Welcome to the comprehensive documentation for the WhereⒶt project. This index will guide you to the right documentation based on your needs.

---

## Quick Navigation

| I want to... | Read this document |
|--------------|-------------------|
| Understand what WhereⒶt is | [README.md](../README.md) |
| Set up development environment | [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) |
| Understand the architecture | [ARCHITECTURE.md](ARCHITECTURE.md) |
| See known bugs and issues | [BUGS_FOUND.md](BUGS_FOUND.md) |
| Apply bug fixes | [BUGFIX_PATCHES.md](BUGFIX_PATCHES.md) |
| Get AI assistant context | [.claude/claude.md](../.claude/claude.md) |
| Read about the project (German) | [ARTIKEL_DE.md](ARTIKEL_DE.md) |

---

## Documentation Overview

### 1. Getting Started

#### README.md
**Location:** `/README.md`
**Audience:** Everyone
**Contents:**
- Project mission and vision
- High-level overview
- Why WhereⒶt exists (protest coordination)
- License information
- Quick start guide

**Start here if:** You're new to the project and want to understand its purpose.

---

### 2. Development Documentation

#### DEVELOPER_GUIDE.md
**Location:** `/docs/DEVELOPER_GUIDE.md`
**Audience:** Developers, Contributors
**Length:** ~400 lines
**Contents:**
- Setting up development environment
- Installing prerequisites (JDK, Android SDK, SBT)
- Building the project
- Running tests
- Common development tasks
- Debugging techniques
- Contributing guidelines
- Troubleshooting common issues

**Start here if:** You want to contribute code or build the app yourself.

**Key Sections:**
1. **Getting Started** - Prerequisites and quick start
2. **Development Environment** - Tool installation
3. **Building the Project** - SBT commands and build configuration
4. **Running Tests** - Test framework and writing tests
5. **Code Structure** - Package organization and conventions
6. **Common Development Tasks** - Adding activities, services, dependencies
7. **Debugging** - Logcat, ADB, IntelliJ debugging
8. **Contributing** - Workflow and code review checklist
9. **Troubleshooting** - Common errors and solutions

---

### 3. Technical Documentation

#### ARCHITECTURE.md
**Location:** `/docs/ARCHITECTURE.md`
**Audience:** Developers, Technical Architects
**Length:** ~650 lines
**Contents:**
- Technology stack deep-dive
- Architectural patterns (trait composition, Futures, etc.)
- Component architecture and interactions
- Data flow diagrams
- Service layer design
- Model layer structure
- UI layer (Macroid DSL)
- Network layer
- External dependencies
- Testing architecture
- Performance considerations
- Security analysis
- Future evolution roadmap

**Start here if:** You need to understand how the system works internally or make architectural decisions.

**Key Sections:**
1. **Overview** - Architectural goals
2. **Technology Stack** - Languages, frameworks, libraries
3. **Architectural Patterns** - Trait composition, Futures, Options, Macroid
4. **Component Architecture** - Visual diagrams and responsibilities
5. **Data Flow** - Complete flow from user action to result
6. **Service Layer** - GoogleApiService, IntersectionService details
7. **Model Layer** - Domain models and DTOs
8. **UI Layer** - Macroid DSL and reactive updates
9. **Network Layer** - HTTP abstraction and JSON parsing
10. **External Dependencies** - GeoNames API, Google Play Services
11. **Design Decisions** - Why Scala? Why Macroid? Why Futures?
12. **Testing Architecture** - Test structure and patterns
13. **Performance** - Proguard caching, async execution
14. **Security** - Current status and planned improvements
15. **Future Evolution** - Roadmap for planned features

---

### 4. Quality Assurance Documentation

#### BUGS_FOUND.md
**Location:** `/docs/BUGS_FOUND.md`
**Audience:** Developers, QA Engineers, Project Managers
**Length:** ~300 lines
**Contents:**
- Comprehensive analysis of 8 discovered bugs
- Severity ratings (Critical, High, Moderate, Low)
- Detailed descriptions with code snippets
- Impact analysis for each bug
- Root cause analysis
- Priority recommendations
- Testing recommendations

**Start here if:** You want to understand current issues or prioritize bug fixes.

**Bugs Documented:**
1. **Bug #1 (CRITICAL):** Package name mismatch in AndroidManifest
2. **Bug #2 (HIGH):** Cursor resource leak in contact selection
3. **Bug #3 (HIGH):** Promise reuse in contact selection
4. **Bug #4 (HIGH):** Promise reuse in intersection service
5. **Bug #5 (MODERATE):** Insecure HTTP communication
6. **Bug #6 (MODERATE):** Hardcoded API username
7. **Bug #7 (LOW):** Invalid icon drawable reference
8. **Bug #8 (MODERATE):** Missing SMS error handling

**Priority Order:**
- Immediate: Bugs #1, #2, #3, #4
- Short-term: Bugs #5, #6, #8
- When convenient: Bug #7

#### BUGFIX_PATCHES.md
**Location:** `/docs/BUGFIX_PATCHES.md`
**Audience:** Developers
**Length:** ~450 lines
**Contents:**
- Detailed patches for all 8 bugs
- Before/after code comparisons
- Multiple approaches for complex fixes
- Application order recommendations
- Testing guidelines after patches
- SBT commands for verification

**Start here if:** You're ready to fix bugs and need implementation details.

**Patch Types:**
- Simple search-replace (package name, HTTPS)
- Resource management (cursor closing)
- Refactoring (Promise architecture)
- Error handling (SMS delivery)
- Configuration (icon reference, API credentials)

**Features:**
- Diff-style patches
- Full replacement code
- Alternative approaches
- Shell commands for automated fixes
- Combined patch application strategy

---

### 5. AI Assistant Documentation

#### .claude/claude.md
**Location:** `/.claude/claude.md`
**Audience:** AI Assistants (Claude, GPT, etc.), Developers using AI tools
**Length:** ~400 lines
**Contents:**
- Quick project context for AI assistants
- Technology stack summary
- Architecture overview
- Known issues summary
- Development commands
- Code conventions
- Common pitfalls
- Feature roadmap
- Privacy/security considerations
- Contributing guidelines
- Quick reference for common operations

**Start here if:** You're an AI assistant helping with this codebase or a developer using AI tools.

**Special Sections:**
- **Useful Context for AI Assistants** - How to add features, fix bugs, refactor
- **Common Pitfalls** - Promise reuse, cursor leaks, missing ExecutionContext
- **Quick Reference** - Import patterns and common operations
- **When Adding Features** - Maintain architectural patterns
- **When Fixing Bugs** - Reference bug docs and add tests
- **When Refactoring** - Preserve async behavior

---

### 6. Internationalization

#### ARTIKEL_DE.md (German Article)
**Location:** `/docs/ARTIKEL_DE.md`
**Audience:** German-speaking readers, journalists, activists
**Length:** ~2000 words (German)
**Contents:**
- Comprehensive project overview in German
- Historical context (Occupy, BLM)
- Technical architecture explained for non-developers
- Privacy and security focus
- Activist use cases
- Future vision
- Open source philosophy

**Start here if:** You read German and want a comprehensive project overview.

---

## Documentation by Audience

### For Project Managers / Non-Technical Users

1. **README.md** - Understand the mission
2. **ARTIKEL_DE.md** - Detailed overview (if German-speaking)
3. **BUGS_FOUND.md** - Understand current issues and priorities

### For New Developers

1. **README.md** - Project overview
2. **DEVELOPER_GUIDE.md** - Setup environment and build
3. **.claude/claude.md** - Quick technical context
4. **ARCHITECTURE.md** - Deep technical understanding

### For Contributors

1. **DEVELOPER_GUIDE.md** - Development workflow
2. **BUGS_FOUND.md** - What needs fixing
3. **BUGFIX_PATCHES.md** - How to fix it
4. **ARCHITECTURE.md** - How to design new features

### For Technical Architects

1. **ARCHITECTURE.md** - System design
2. **README.md** - Project goals
3. **BUGS_FOUND.md** - Technical debt
4. **DEVELOPER_GUIDE.md** - Tooling and conventions

### For QA Engineers

1. **BUGS_FOUND.md** - Known issues to test
2. **BUGFIX_PATCHES.md** - Verification steps
3. **DEVELOPER_GUIDE.md** - How to run tests
4. **ARCHITECTURE.md** - Understanding test scenarios

### For AI Assistants

1. **.claude/claude.md** - Quick context
2. **ARCHITECTURE.md** - Technical details
3. **BUGS_FOUND.md** - Issues to avoid
4. **DEVELOPER_GUIDE.md** - Development practices

---

## Documentation by Task

### I want to build the app

1. Read: **DEVELOPER_GUIDE.md** → "Getting Started" section
2. Follow: Installation steps for JDK, Android SDK, SBT
3. Run: `sbt android:package`
4. Reference: "Building the Project" section for options

### I want to fix a bug

1. Read: **BUGS_FOUND.md** → Find the bug
2. Read: **BUGFIX_PATCHES.md** → Find the patch
3. Read: **DEVELOPER_GUIDE.md** → "Running Tests" section
4. Apply patch, run tests, commit

### I want to add a feature

1. Read: **ARCHITECTURE.md** → Understand current design
2. Read: **DEVELOPER_GUIDE.md** → "Common Development Tasks"
3. Read: **.claude/claude.md** → "When Adding Features"
4. Implement, test, document, submit PR

### I want to understand the architecture

1. Read: **README.md** → High-level overview
2. Read: **ARCHITECTURE.md** → Complete technical architecture
3. Read: **.claude/claude.md** → Quick reference
4. Explore: Source code with architecture in mind

### I want to write tests

1. Read: **DEVELOPER_GUIDE.md** → "Running Tests" section
2. Read: **ARCHITECTURE.md** → "Testing Architecture" section
3. Look at: Existing tests in `src/test/scala/`
4. Write tests following Specs2 BDD style

### I want to contribute

1. Read: **README.md** → Understand the mission
2. Read: **DEVELOPER_GUIDE.md** → "Contributing" section
3. Read: **BUGS_FOUND.md** → Find something to fix
4. Read: **BUGFIX_PATCHES.md** → Implementation guidance
5. Follow: Contribution workflow in DEVELOPER_GUIDE

---

## Documentation Maintenance

### Keeping Docs Updated

When you make changes to the codebase:

- **Add new feature?** Update ARCHITECTURE.md and .claude/claude.md
- **Fix bug?** Remove from BUGS_FOUND.md, note in commit
- **Change build process?** Update DEVELOPER_GUIDE.md
- **Add dependency?** Update ARCHITECTURE.md and DEVELOPER_GUIDE.md
- **Change API?** Update ARCHITECTURE.md and .claude/claude.md
- **Update mission/vision?** Update README.md and ARTIKEL_DE.md

### Documentation Standards

- **Markdown format** for all docs
- **Code blocks** with syntax highlighting
- **Clear headers** for navigation
- **Examples** for complex concepts
- **Links** between related docs
- **Keep current** - docs should match code
- **Audience-aware** - write for the reader

---

## External Resources

### Scala Learning

- [Scala Documentation](https://docs.scala-lang.org/)
- [Scala School by Twitter](https://twitter.github.io/scala_school/)
- [Functional Programming in Scala](https://www.manning.com/books/functional-programming-in-scala)

### Android Development

- [Android Developer Guide](https://developer.android.com/guide)
- [Android API Reference](https://developer.android.com/reference)

### Macroid

- [Macroid Guide](http://macroid.github.io/guide/)
- [Macroid GitHub](https://github.com/47deg/macroid)
- [47 Degrees Blog](https://www.47deg.com/blog/)

### Testing

- [Specs2 User Guide](https://etorreborre.github.io/specs2/)
- [Mockito Documentation](https://site.mockito.org/)

### Build Tools

- [SBT Documentation](https://www.scala-sbt.org/documentation.html)
- [sbt-android Plugin](https://scala-android.github.io/sbt-android/)

### Related Projects

- [WhereⒶt Website](https://whereat.io/) (if exists)
- [The Learning Collective](https://github.com/learning-collective) (if exists)

---

## Getting Help

### For Users

- Check **README.md** for basic information
- Read **ARTIKEL_DE.md** for detailed overview (German)

### For Developers

1. Check this **INDEX.md** to find relevant documentation
2. Read the relevant documentation section
3. Search **BUGS_FOUND.md** for known issues
4. Check **DEVELOPER_GUIDE.md** troubleshooting section
5. Look at existing code for patterns
6. Open GitHub issue if problem persists

### For Contributors

1. Read **DEVELOPER_GUIDE.md** → "Contributing" section
2. Check **BUGS_FOUND.md** for open issues
3. Join community chat (if available)
4. Ask questions in GitHub Discussions

---

## Version History

### Documentation v1.0 (2025-11-17)

- Initial comprehensive documentation
- Architecture deep-dive
- Developer guide
- Bug analysis (8 bugs found)
- Bug fix patches
- Claude AI context
- German article
- This index

### Future Plans

- User guide for activists
- Privacy/security audit document
- Deployment guide
- API documentation (when server component added)
- Internationalization guide
- Design mockups and wireframes

---

## Contributing to Documentation

Documentation is as important as code! To contribute:

1. **Keep it accurate** - Match the current codebase
2. **Keep it clear** - Write for your audience
3. **Keep it updated** - Change docs when you change code
4. **Add examples** - Show, don't just tell
5. **Link between docs** - Help readers navigate
6. **Use markdown** - Follow existing formatting
7. **Review before commit** - Check for typos and clarity

---

## Document Status

| Document | Status | Last Updated | Needs Review |
|----------|--------|--------------|--------------|
| README.md | ✓ Stable | 2025-11-17 | No |
| ARCHITECTURE.md | ✓ Complete | 2025-11-17 | No |
| DEVELOPER_GUIDE.md | ✓ Complete | 2025-11-17 | No |
| BUGS_FOUND.md | ✓ Complete | 2025-11-17 | After fixes |
| BUGFIX_PATCHES.md | ✓ Complete | 2025-11-17 | After fixes |
| .claude/claude.md | ✓ Complete | 2025-11-17 | No |
| ARTIKEL_DE.md | ⏳ Pending | 2025-11-17 | After creation |
| INDEX.md | ✓ Complete | 2025-11-17 | No |

Legend:
- ✓ Complete and current
- ⏳ In progress
- ⚠️ Needs update
- ❌ Outdated

---

**Happy Reading!**

If you find errors or have suggestions for improving this documentation, please open an issue or submit a pull request.

*Documentation is the bridge between code and understanding. Keep it maintained, keep it clear, keep it helpful.*
