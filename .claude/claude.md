# WhereⒶt - Project Context for Claude Code

This file provides essential context about the WhereⒶt project for AI assistants working on this codebase.

---

## Project Overview

**Name:** WhereⒶt (whereat-macroid)
**Type:** Android mobile application
**Language:** Scala 2.11.6
**License:** GPLv3
**Status:** Active development (v1.0.0 pre-release)

### Mission

WhereⒶt is a free and open-source mobile application designed to facilitate real-time location sharing and communication between protesters during marches and demonstrations. It aims to help activists maintain situational awareness and coordinate with distributed contingents throughout a city while protecting their privacy from state surveillance.

### Key Goals

1. **Privacy-First:** No central server, automatic 24-hour data deletion, encrypted communications
2. **Decentralized:** SMS-based message diffusion through social networks
3. **Real-Time Coordination:** Live location sharing with reactive map interface
4. **Activist-Focused:** Built for protesters, by activists (The Learning Collective)

---

## Technology Stack

- **Platform:** Android (API 14-21, Android 4.0 - 5.0)
- **Language:** Scala 2.11.6 (functional programming on JVM)
- **Build System:** SBT (Scala Build Tool) 0.13.8
- **UI Framework:** Macroid 2.0.0-M4 (declarative DSL)
- **HTTP Client:** OkHttp via Communicator 2.0.1
- **JSON:** Play Framework JSON 2.3.4
- **Testing:** Specs2 3.6 with Mockito
- **Location Services:** Google Play Services 6.5.87
- **Code Quality:** WartRemover linter

---

## Architecture

### Design Patterns

1. **Trait-Based Composition:** Services are Scala traits mixed into MainActivity
2. **Future-Based Async:** All async operations use `scala.concurrent.Future`
3. **Type-Safe Null Handling:** `Option[T]` instead of nullable references
4. **Reactive UI:** Macroid DSL with automatic Future integration
5. **Implicit DI:** Dependencies passed via implicit parameters

### Core Components

```
MainActivity (Activity + Traits)
├── GoogleApiService (location acquisition)
├── IntersectionService (geocoding via GeoNames API)
├── ContactsService (contact selection - stub)
├── Conversions (type adapters)
└── Logger (Android logging abstraction)
```

### Data Flow

```
User → Get Location → Google Play Services → GPS Coords
  → GeoNames API → Street Intersection → UI Display
User → Select Contact → Android Contacts → Phone Number
User → Share Location → SMS Manager → Send Text Message
```

---

## Project Structure

```
/
├── src/
│   ├── main/
│   │   ├── scala/org/tlc/whereat/
│   │   │   ├── activities/      MainActivity
│   │   │   ├── services/        GoogleApi, Intersection, Contacts
│   │   │   ├── model/           Loc, Intersection, ApiIntersection
│   │   │   ├── msg/             Requests, Responses, Logger
│   │   │   ├── net/             NetUtil (HTTP abstraction)
│   │   │   └── ui/              Tweaks, Layouts
│   │   ├── res/                 Android resources
│   │   └── AndroidManifest.xml  App configuration
│   └── test/
│       └── scala/org/tlc/whereat/
│           ├── model/           Model tests
│           ├── services/        Service specs
│           └── support/         Test utilities
├── docs/                        Comprehensive documentation
│   ├── ARCHITECTURE.md          Architecture deep-dive
│   ├── DEVELOPER_GUIDE.md       Development workflows
│   ├── BUGS_FOUND.md            Bug analysis
│   └── BUGFIX_PATCHES.md        Bug fixes
├── build.sbt                    Build configuration
├── project/                     SBT plugins and config
├── README.md                    Project overview
└── LICENSE.md                   GPLv3 license
```

---

## Key Files

### Entry Points

- **src/main/scala/org/tlc/whereat/activities/MainActivity.scala** (126 lines)
  - Main UI controller
  - Mixes in all service traits
  - Macroid DSL UI definition
  - Activity lifecycle management

### Services

- **src/main/scala/org/tlc/whereat/services/GoogleApiService.scala** (55 lines)
  - Google Play Services integration
  - Promise-based connection management
  - Location acquisition via FusedLocationApi

- **src/main/scala/org/tlc/whereat/services/IntersectionService.scala** (56 lines)
  - GeoNames API integration
  - GPS → street intersection geocoding
  - Custom JSON parser

- **src/main/scala/org/tlc/whereat/services/ContactsService.scala** (13 lines)
  - Placeholder for contact logic
  - TODO: Extract from MainActivity

### Models

- **src/main/scala/org/tlc/whereat/model/Loc.scala**
  - `case class Loc(lat: Double, lng: Double)`
  - Simple GPS coordinate model

- **src/main/scala/org/tlc/whereat/model/Intersection.scala**
  - `case class Intersection(street1: String, street2: String)`
  - Human-readable location

- **src/main/scala/org/tlc/whereat/model/ApiIntersection.scala** (51 lines)
  - DTO for GeoNames API response
  - 15 fields with Play JSON serialization

### Network

- **src/main/scala/org/tlc/whereat/net/NetUtil.scala** (27 lines)
  - Generic HTTP request abstraction
  - Type-safe JSON parsing via implicits

### Configuration

- **build.sbt**
  - Dependencies, Proguard config, resolvers
- **src/main/AndroidManifest.xml**
  - Permissions, activity declarations
  - **Note:** Package name mismatch bug (org.tlc.template vs org.tlc.whereat)

---

## Known Issues

### Critical Bugs (See docs/BUGS_FOUND.md)

1. **Package Name Mismatch:** Manifest uses `org.tlc.template`, code uses `org.tlc.whereat`
2. **Cursor Resource Leak:** Contact cursor never closed (memory leak)
3. **Promise Reuse (Phone Number):** Second contact selection fails silently
4. **Promise Reuse (Intersection):** Second location request fails
5. **HTTP vs HTTPS:** GeoNames API uses insecure HTTP
6. **Hardcoded API Username:** "aguestuser" shared across all users
7. **Invalid Icon Reference:** Drawable syntax error
8. **Missing SMS Error Handling:** Fire-and-forget, no delivery confirmation

All bugs have detailed patches in `docs/BUGFIX_PATCHES.md`.

---

## Development Commands

```bash
# Compile
sbt compile

# Run tests
sbt test

# Build APK
sbt android:package

# Install to device
sbt android:install

# Run on device
sbt android:run

# Clean
sbt clean

# Continuous testing
sbt ~test
```

---

## Code Conventions

### Scala Style

- **Indentation:** 2 spaces
- **Line length:** 100 characters
- **Naming:** `PascalCase` for classes, `camelCase` for methods
- **Prefer:** `val` over `var`, pattern matching over if/else, `Option` over null
- **Avoid:** `return` statements (use implicit returns)

### Async Patterns

```scala
// Good: Composable Futures
def getIntersection: Future[String] =
  getLocation flatMap {
    case None ⇒ Future.successful("Not available")
    case Some(l) ⇒ geocodeLocation(l) map parseGeocoding
  }

// Bad: Nested callbacks
def getIntersection: Future[String] = {
  val promise = Promise[String]()
  getLocation.onComplete { result ⇒
    result match {
      case Success(Some(l)) ⇒
        geocodeLocation(l).onComplete { ... }
      case _ ⇒ promise.success("Not available")
    }
  }
  promise.future
}
```

### Resource Management

```scala
// Always close cursors
val cursor = getContentResolver.query(...)
try {
  // use cursor
} finally {
  if (cursor != null) cursor.close()
}

// Create new Promises per invocation
def getPhoneNumber: Future[String] = {
  val promise = Promise[String]()  // NEW promise each time
  // ... use promise
  promise.future
}
```

---

## Testing

### Framework: Specs2

```scala
class MySpec extends Specification {
  "MyClass" should {
    "do something" in {
      result must_== expected
    }
  }
}
```

### Testing Futures

```scala
import support.AsyncUtils._

myFutureMethod() *=== expectedResult
```

### Mocking Services

```scala
trait MockIntersectionService extends IntersectionService {
  override def geocodeLocation(l: Loc): Future[IntersectionResponse] =
    Future.successful(IntersectionResponse(Some(testIntersection)))
}
```

---

## Common Pitfalls

### 1. Promise Reuse

**Problem:** Promises can only be completed once

```scala
// BAD
var promise: Promise[String] = Promise()
def action(): Future[String] = {
  doSomething()
  promise.future  // Fails on second call!
}

// GOOD
def action(): Future[String] = {
  val promise = Promise[String]()  // New each time
  doSomething()
  promise.future
}
```

### 2. Cursor Leaks

**Problem:** Cursors hold database locks

```scala
// BAD
val cursor = query(...)
if (cursor.moveToFirst()) {
  val value = cursor.getString(0)
}
// Cursor never closed!

// GOOD
val cursor = query(...)
try {
  if (cursor.moveToFirst()) {
    val value = cursor.getString(0)
  }
} finally {
  if (cursor != null) cursor.close()
}
```

### 3. Missing ExecutionContext

**Problem:** Futures need execution context

```scala
// BAD
def myMethod(): Future[String] = {
  Future { "hello" }  // Compile error: no ExecutionContext
}

// GOOD
def myMethod(): Future[String] = {
  import scala.concurrent.ExecutionContext.Implicits.global
  Future { "hello" }
}
```

### 4. HTTP vs HTTPS

**Problem:** Privacy app using unencrypted HTTP

```scala
// BAD (current code)
val url = "http://api.geonames.org/..."

// GOOD
val url = "https://api.geonames.org/..."
```

---

## Feature Roadmap

### Implemented ✓

- GPS location acquisition via Google Play Services
- Geocoding to street intersections via GeoNames
- Contact selection from Android contacts
- SMS message transmission
- Reactive UI with Macroid DSL
- Proguard obfuscation for releases

### In Progress 🚧

- Bug fixes (see BUGS_FOUND.md)
- Contact service extraction
- SMS delivery confirmation

### Planned 📋

- Reactive map display with multiple locations
- Graph-based SMS message diffusion
- End-to-end encryption (Signal Protocol?)
- 24-hour automatic data deletion
- Offline geocoding database
- Bluetooth mesh networking
- Remove dependency on central servers (GeoNames)

---

## External Dependencies

### APIs

- **GeoNames:** Reverse geocoding (coordinates → street names)
  - Endpoint: `http://api.geonames.org/findNearestIntersectionJSON`
  - Auth: Username parameter (currently hardcoded)
  - Rate limits: Free tier (not documented)

### Libraries

- **Macroid:** UI DSL by 47 Degrees
- **Google Play Services:** Location provider
- **OkHttp:** HTTP client by Square
- **Communicator:** HTTP Future wrapper
- **Play JSON:** Type-safe JSON serialization
- **Specs2:** BDD testing framework

---

## Privacy & Security Considerations

### Current Status

**Privacy Features:**
- No user accounts or tracking
- Local-only data (no database yet)
- GPS only when user requests

**Security Gaps:**
- HTTP instead of HTTPS (data exposed in transit)
- No end-to-end encryption
- Hardcoded API credentials
- No certificate pinning
- Plaintext SMS (carrier can read)

### Planned Improvements

1. Switch all external APIs to HTTPS
2. Implement Signal Protocol for E2E encryption
3. Automatic data deletion after 24 hours
4. Local geocoding to eliminate external API calls
5. Bluetooth mesh for direct peer-to-peer communication

---

## Contributing Guidelines

### Before Submitting PR

1. Run tests: `sbt test`
2. Fix all compiler warnings
3. Check for resource leaks (cursors, connections)
4. Verify no hardcoded credentials
5. Use HTTPS for external APIs
6. Add tests for new features
7. Update documentation

### Code Review Focus

- **Functional correctness:** Does it work?
- **Resource safety:** Are resources closed?
- **Async handling:** Are Promises created per-call?
- **Privacy:** Is data encrypted/minimized?
- **Testing:** Are there specs?
- **Documentation:** Are docs updated?

---

## Useful Context for AI Assistants

### When Adding Features

- **Maintain trait-based architecture:** New services as traits
- **Use Futures for async:** No callbacks or blocking
- **Test with Specs2:** BDD style, use AsyncUtils for Futures
- **Macroid for UI:** Declarative DSL, no XML
- **Type safety first:** Use Option, avoid nulls, pattern match

### When Fixing Bugs

- **Check docs/BUGS_FOUND.md** for known issues
- **Apply patches from docs/BUGFIX_PATCHES.md**
- **Add tests** to prevent regression
- **Close resources** in finally blocks
- **Create new Promises** per invocation

### When Refactoring

- **Preserve async behavior:** Don't block Futures
- **Keep trait boundaries** clean
- **Update tests** for new structure
- **Maintain backward compatibility** where possible
- **Document breaking changes**

### When Writing Tests

- **Use Specs2 BDD style:** `"component" should "behavior" in { ... }`
- **Mock services with traits:** Override methods in test traits
- **Test Futures with AsyncUtils:** Use `*===` matcher
- **Mock AppContext:** Mix in `AppContextTestSupport`
- **Test async completion:** Verify Promises complete correctly

---

## Quick Reference

### Import Patterns

```scala
// Activity essentials
import android.app.Activity
import android.os.Bundle
import macroid.FullDsl._
import macroid._

// Async
import scala.concurrent.{Future, Promise}
import scala.concurrent.ExecutionContext.Implicits.global

// JSON
import play.api.libs.json.Json
import play.api.libs.json._

// Testing
import org.specs2.mutable.Specification
import support.AsyncUtils._
```

### Common Operations

```scala
// Create Future
Future { expensiveOperation() }

// Chain Futures
future1 flatMap { result1 ⇒
  future2(result1) map { result2 ⇒
    combine(result1, result2)
  }
}

// Create UI element
w[Button] <~ text("Click") <~ On.click { handleClick() }

// Update UI from Future
textView <~~ myFuture.map { result ⇒
  text(result) ++ fadeIn(100)
}

// Parse JSON
implicit val format = Json.format[MyCaseClass]
val instance = Json.parse(jsonString).as[MyCaseClass]
```

---

## Documentation

All documentation is in `docs/`:

- **ARCHITECTURE.md:** Deep technical architecture
- **DEVELOPER_GUIDE.md:** Development workflows and setup
- **BUGS_FOUND.md:** Complete bug analysis
- **BUGFIX_PATCHES.md:** Detailed patches for all bugs

Read README.md for project overview and mission statement.

---

## License

GPLv3 - Free and Open Source Software

When contributing code, you agree to license it under GPLv3.

---

*This context file helps AI assistants understand the codebase quickly and make contextually appropriate suggestions. Keep it updated as the project evolves.*
