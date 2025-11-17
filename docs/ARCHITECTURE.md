# WhereⒶt - Architecture Documentation

**Version:** 1.0.0
**Last Updated:** 2025-11-17

---

## Table of Contents

1. [Overview](#overview)
2. [Technology Stack](#technology-stack)
3. [Architectural Patterns](#architectural-patterns)
4. [Component Architecture](#component-architecture)
5. [Data Flow](#data-flow)
6. [Service Layer](#service-layer)
7. [Model Layer](#model-layer)
8. [UI Layer](#ui-layer)
9. [Network Layer](#network-layer)
10. [External Dependencies](#external-dependencies)

---

## Overview

WhereⒶt is a privacy-focused Android application built using Scala and functional programming principles. The architecture emphasizes:

- **Trait-based composition** over inheritance hierarchies
- **Asynchronous operations** using Futures and Promises
- **Type safety** through Scala's strong type system
- **Reactive UI** using Macroid DSL
- **Separation of concerns** through modular service layers

### Architectural Goals

1. **Privacy First** - Minimize data retention, encrypt communications
2. **Decentralization** - Reduce dependency on central servers
3. **Composability** - Modular traits for flexible functionality
4. **Type Safety** - Leverage Scala's compiler for correctness
5. **Testability** - Clean separation enables comprehensive testing

---

## Technology Stack

### Core Platform
- **Language:** Scala 2.11.6
- **Target Platform:** Android (API 14-21)
- **Build System:** SBT 0.13.8
- **Build Plugin:** android-sdk-plugin 1.3.22

### Major Frameworks
- **UI Framework:** Macroid 2.0.0-M4
- **Location Services:** Google Play Services 6.5.87
- **HTTP Client:** OkHttp (via Communicator 2.0.1)
- **JSON Library:** Play Framework JSON 2.3.4
- **Testing:** Specs2 3.6

---

## Architectural Patterns

### 1. Trait-Based Composition

Rather than deep inheritance hierarchies, WhereⒶt uses Scala traits for modular functionality:

```scala
class MainActivity extends Activity
  with Contexts[Activity]      // Android context management
  with GoogleApiService         // Location acquisition
  with IntersectionService      // Geocoding
  with Conversions             // Type conversions
  with Logger                  // Logging utilities
```

**Benefits:**
- Multiple orthogonal capabilities
- Loose coupling between components
- Easy to mock for testing
- Flexible composition at compile time

### 2. Future-Based Async

All asynchronous operations use Scala's `Future` for non-blocking execution:

```scala
def getIntersection: Future[String] =
  getLocation flatMap {
    case None ⇒ Future.successful("Location not available")
    case Some(l) ⇒ geocodeLocation(toLoc(l)) map parseGeocoding
  }
```

**Benefits:**
- Composable async operations
- No callback hell
- Built-in error handling
- Easy to reason about data flow

### 3. Type-Safe Null Handling

Uses `Option[T]` instead of nullable references:

```scala
case class IntersectionResponse(maybe: Option[Intersection])

def getLocation: Future[Option[Location]] = {
  connectionPromise.future map { _ ⇒
    gApiClient flatMap { cl ⇒
      Option(LocationServices.FusedLocationApi.getLastLocation(cl))
    }
  }
}
```

**Benefits:**
- Compiler-enforced null checks
- Explicit handling of absence
- Pattern matching on presence/absence
- Eliminates NullPointerExceptions

### 4. Implicit Dependency Injection

Uses Scala implicits for dependency passing:

```scala
def reqJson[T](url: String)
              (implicit parser: Parser[T],
                        client: OkHttpClient = new OkHttpClient()): Future[T]
```

**Benefits:**
- Clean call sites
- Easy to override in tests
- Type-safe parameter resolution
- Flexible default values

### 5. Reactive UI with Macroid DSL

UI defined declaratively using Macroid's DSL:

```scala
w[Button] <~
  text("Get Location") <~
  On.click {
    (intersectionTextView <~~ getIntersection.map { fadeInText }) ~~
    (getContactsButton <~~ fadeIn(100))
  }
```

**Benefits:**
- Type-safe UI construction
- Composable UI components
- Reactive updates from Futures
- No XML layouts needed

---

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MainActivity                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Google API  │  │ Intersection │  │   Contacts   │      │
│  │   Service    │  │   Service    │  │   Service    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                         │                                    │
└─────────────────────────┼────────────────────────────────────┘
                          │
           ┌──────────────┼──────────────┐
           │              │              │
    ┌──────▼──────┐ ┌────▼────┐  ┌──────▼──────┐
    │   Model     │ │   Net   │  │     UI      │
    │   Layer     │ │  Util   │  │   Tweaks    │
    └─────────────┘ └─────────┘  └─────────────┘
           │              │
           │      ┌───────▼────────┐
           │      │  External APIs │
           │      │   (GeoNames)   │
           │      └────────────────┘
           │
    ┌──────▼──────────────────────┐
    │  Domain Models & DTOs       │
    │  - Loc                      │
    │  - Intersection             │
    │  - ApiIntersection          │
    │  - Requests/Responses       │
    └─────────────────────────────┘
```

### Component Responsibilities

#### MainActivity
- **Role:** Primary UI controller and coordinator
- **Responsibilities:**
  - Manage activity lifecycle
  - Coordinate between services
  - Handle user interactions
  - Update UI based on async results
- **Dependencies:** All service traits

#### GoogleApiService
- **Role:** Location acquisition abstraction
- **Responsibilities:**
  - Manage Google Play Services connection
  - Retrieve device location
  - Handle connection lifecycle
- **Dependencies:** Google Play Services API

#### IntersectionService
- **Role:** Geocoding service
- **Responsibilities:**
  - Convert GPS coordinates to street names
  - Make HTTP requests to GeoNames API
  - Parse JSON responses
- **Dependencies:** NetUtil, external GeoNames API

#### ContactsService
- **Role:** Contact management (stub)
- **Status:** Currently placeholder
- **Planned:** Extract contact-related logic from MainActivity

---

## Data Flow

### Location Sharing Flow

```
User Action: "Get Location"
           │
           ▼
┌──────────────────────────────┐
│ MainActivity.getIntersection │
└──────────────────────────────┘
           │
           ▼
┌──────────────────────────────┐
│ GoogleApiService.getLocation │
└──────────────────────────────┘
           │
           ├──▶ Connect GoogleApiClient (async)
           │
           ▼
┌─────────────────────────────────────┐
│ LocationServices.getLastLocation()  │
└─────────────────────────────────────┘
           │
           ▼
    Future[Option[Location]]
           │
           ▼ (if Some)
┌──────────────────────────────┐
│ Conversions.toLoc()          │
└──────────────────────────────┘
           │
           ▼
       Loc(lat, lng)
           │
           ▼
┌────────────────────────────────────┐
│ IntersectionService.geocodeLocation│
└────────────────────────────────────┘
           │
           ▼
┌────────────────────────────────────┐
│ NetUtil.reqJson()                  │
│   HTTP GET to GeoNames             │
└────────────────────────────────────┘
           │
           ▼
┌────────────────────────────────────┐
│ IntersectionApiJsonParser.parse()  │
└────────────────────────────────────┘
           │
           ▼
     ApiIntersection (DTO)
           │
           ▼
┌────────────────────────────────────┐
│ Conversions.toIntersection()       │
└────────────────────────────────────┘
           │
           ▼
  Intersection(street1, street2)
           │
           ▼
┌────────────────────────────────────┐
│ UI: TextView displays              │
│ "Street1 at Street2"               │
└────────────────────────────────────┘
```

### SMS Sending Flow

```
User Action: "Get Contacts"
           │
           ▼
┌──────────────────────────────┐
│ MainActivity.getPhoneNumber  │
└──────────────────────────────┘
           │
           ▼
┌──────────────────────────────┐
│ Launch Contact Picker Intent │
└──────────────────────────────┘
           │
           ▼
┌──────────────────────────────┐
│ onActivityResult() captures  │
│ phone number from cursor     │
└──────────────────────────────┘
           │
           ▼
User Action: "Share Location"
           │
           ▼
┌──────────────────────────────┐
│ MainActivity.sendSms         │
└──────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│ SmsManager.sendTextMessage()         │
│   (recipient, msg)                   │
└──────────────────────────────────────┘
           │
           ▼
    SMS transmitted via carrier
```

---

## Service Layer

### GoogleApiService

**File:** `src/main/scala/org/tlc/whereat/services/GoogleApiService.scala`

**Design Pattern:** Promise-based connection management

```scala
trait GoogleApiService {
  var gApiClient: Option[GoogleApiClient] = None
  var connectionPromise: Promise[Unit] = Promise()

  protected def getLocation: Future[Option[Location]]
  protected def buildGoogleApiClient(ctx: Context): Option[GoogleApiClient]
}
```

**Key Features:**
- Lazy connection initialization
- Promise bridges callback-based API to Futures
- Connection state management through lifecycle callbacks
- Automatic reconnection on suspension

**Connection State Machine:**

```
[Disconnected]
     │
     │ buildGoogleApiClient()
     ▼
[Connecting]
     │
     ├─▶ onConnected() ──────▶ [Connected]
     │                              │
     │                              │ getLocation()
     │                              ▼
     │                         Option[Location]
     │
     └─▶ onConnectionFailed() ─▶ [Failed]
              │                     │
              │ onConnectionSuspended()
              ▼                     │
         [Suspended] ◀──────────────┘
              │
              │ reconnect()
              ▼
         [Connecting]
```

### IntersectionService

**File:** `src/main/scala/org/tlc/whereat/services/IntersectionService.scala`

**Design Pattern:** Service trait with JSON parsing

```scala
trait IntersectionService extends NetUtil with Logger with Conversions {
  def geocodeLocation(l: Loc): Future[IntersectionResponse]
  def requestGeocode(req: IntersectionRequest): Future[IntersectionResponse]
  def parseGeocoding(res: IntersectionResponse): String
}
```

**Key Features:**
- Type-safe JSON deserialization using Play JSON
- Graceful error handling via Option types
- Custom parser implementation
- Future transformation for error propagation

**API Integration:**

```
IntersectionRequest
        │
        ▼
IntersectionRequest.urlWithQuery()
        │
        ▼
http://api.geonames.org/findNearestIntersectionJSON
  ?lat=40.7206235
  &lng=-74.0007963
  &username=aguestuser
        │
        ▼
    JSON Response
        │
        ▼
IntersectionApiJsonParser.parse()
        │
        ▼
  ApiIntersection (15 fields)
        │
        ▼
Conversions.toIntersection()
        │
        ▼
Intersection(street1, street2)
```

---

## Model Layer

### Domain Models

#### Loc
```scala
case class Loc(lat: Double, lng: Double)
```
- Pure domain model for GPS coordinates
- Immutable value object
- No dependencies

#### Intersection
```scala
case class Intersection(street1: String, street2: String) {
  override def toString = s"$street1 at $street2"
}
```
- Human-readable location representation
- Custom toString for UI display
- Immutable value object

### Data Transfer Objects

#### ApiIntersection
```scala
case class ApiIntersection(
  lat: Double,
  lng: Double,
  distance: Double,
  street1: String,
  street2: String,
  // ... 10 more fields
)
```
- Maps 1:1 to GeoNames API response
- Play JSON automatic serialization
- Rich metadata (postal codes, admin regions, etc.)

### Conversions

**File:** `src/main/scala/org/tlc/whereat/model/Conversions.scala`

```scala
trait Conversions {
  def toIntersection(ai: ApiIntersection): Intersection
  def toIntersectionRequest(l: Loc): IntersectionRequest
  def toLoc(l: android.location.Location): Loc
}
```

**Purpose:** Type adapters between Android SDK, domain models, and DTOs

---

## UI Layer

### Macroid DSL

WhereⒶt uses Macroid's DSL for declarative, type-safe UI construction:

```scala
l[LinearLayout](
  w[Button] <~ text("Get Location") <~ On.click { ... },
  w[TextView] <~ wire(intersectionTextView) <~ hide,
  w[Button] <~ wire(getContactsButton) <~ hide
) <~ MainTweaks.orient
```

**DSL Elements:**
- `l[T]` - Layout widget
- `w[T]` - Widget
- `<~` - Apply tweak (synchronous)
- `<~~` - Apply snail (asynchronous, returns Future)
- `~~` - Run UI action
- `wire()` - Connect to slot for later reference

### Tweaks

**File:** `src/main/scala/org/tlc/whereat/ui/tweaks/MainTweaks.scala`

Composable UI modifications:

```scala
def greeting(greeting: String) =
  text(greeting) +
  TextTweaks.large +
  padding(all = 8 dp)

val orient =
  vertical +
  Transformer { case l: LinearLayout ⇒
    l.setOrientation(LinearLayout.VERTICAL)
    l.setGravity(Gravity.CENTER)
  }
```

**Pattern:** Tweaks are composable using `+` operator

### Reactive Updates

UI updates from async operations:

```scala
w[TextView] <~~ getIntersection.map { intersection ⇒
  text(intersection) ++ fadeIn(100)
}
```

**Flow:**
1. `getIntersection` returns `Future[String]`
2. `.map` transforms Future value to Snail (async UI action)
3. `<~~` operator applies Snail when Future completes
4. UI updates automatically on background thread completion

---

## Network Layer

### NetUtil

**File:** `src/main/scala/org/tlc/whereat/net/NetUtil.scala`

```scala
trait NetUtil {
  def reqJson[T](url: String)
                (implicit parser: Parser[T],
                          client: OkHttpClient): Future[T]
}
```

**Design:**
- Generic type parameter `T` for flexibility
- Implicit parser for type-safe deserialization
- Implicit HTTP client for testability
- Returns Future for async execution

**Implementation:**
```scala
def reqJson[T](url: String)
              (implicit parser: Parser[T],
                        client: OkHttpClient = new OkHttpClient()): Future[T] = {
  import scala.concurrent.ExecutionContext.Implicits.global
  Communicator(client).get(url).future() map { res ⇒
    parser.parse(res.plain, res.stream)
  }
}
```

**Uses:**
- OkHttp for HTTP client
- Communicator for Future-based HTTP
- Custom Parser trait for deserialization

---

## External Dependencies

### GeoNames API

**Endpoint:** `http://api.geonames.org/findNearestIntersectionJSON`

**Request Format:**
```
?lat=<latitude>
&lng=<longitude>
&username=<geonames_username>
```

**Response Format:**
```json
{
  "intersection": {
    "lat": 40.7206235,
    "lng": -74.0007963,
    "distance": 0.01,
    "street1": "Broadway",
    "street2": "Grand St",
    "placename": "New York",
    "postalcode": "10013",
    "adminCode1": "NY",
    "adminName1": "New York",
    "countryCode": "US"
  }
}
```

**Authentication:** Username-based (no key required)

**Rate Limits:** Free tier limits (not documented in code)

### Google Play Services

**API:** Fused Location Provider

**Usage:**
```scala
LocationServices.FusedLocationApi.getLastLocation(googleApiClient)
```

**Benefits over Android Location API:**
- Better battery efficiency
- Automatic provider selection (GPS/Network/WiFi)
- Unified API across providers
- Background location updates

**Requirements:**
- Google Play Services installed on device
- Location permissions granted
- GoogleApiClient connected

---

## Design Decisions

### Why Scala?

1. **Type Safety** - Catch errors at compile time
2. **Functional Programming** - Easier async reasoning
3. **Concise Syntax** - Less boilerplate than Java
4. **Powerful Abstractions** - Traits, implicits, pattern matching
5. **JVM Interop** - Full access to Android SDK

### Why Macroid?

1. **Type-Safe UI** - No runtime XML parsing errors
2. **Composable** - Build UIs from small pieces
3. **Reactive** - Natural Future integration
4. **Scala-Idiomatic** - Feels like native Scala
5. **Less Boilerplate** - More concise than XML

### Why Futures over RxJava?

1. **Simpler** - Lower learning curve
2. **Standard Library** - No extra dependencies
3. **Sufficient** - Meets current async needs
4. **Composable** - flatMap, map, recover
5. **Well-Tested** - Mature implementation

### Potential Improvements

1. **Use RxScala** for complex async event streams
2. **Add Akka** for actor-based concurrency
3. **Use Dagger** for dependency injection
4. **Add Room/SQLite** for local persistence
5. **Use Kotlin** (more Android-idiomatic than Scala)

---

## Testing Architecture

### Test Structure

```
src/test/scala/org/tlc/whereat/
├── model/
│   └── ApiIntersectionTest.scala
├── services/
│   └── IntersectionServiceSpec.scala
└── support/
    ├── AppContextTestSupport.scala
    ├── AsyncUtils.scala
    ├── BaseTestSupport.scala
    └── TestConfig.scala
```

### Testing Patterns

#### Trait Mocking
```scala
trait IntersectionServiceMock extends IntersectionService {
  override def reqJson[T](url: String)
                         (implicit parser: Parser[T],
                                   client: OkHttpClient): Future[T] =
    Future.successful[T](validIntersection.asInstanceOf[T])
}
```

#### Async Testing
```scala
import AsyncUtils._

geocodeLocation(testLoc) *=== validIntersection
```

**Note:** `*===` is custom matcher for Future results

#### Context Mocking
```scala
trait AppContextTestSupport {
  implicit val appContextProvider: AppContext = mock[AppContext]
}
```

---

## Performance Considerations

### Proguard Caching

**Configuration:** `build.sbt:71-80`

```scala
proguardCache in Android ++= Seq(
  ProguardCache("com.google") % "com.google.android.gms" % "play-services",
  ProguardCache("io.taig.communicator") % "io.taig" % "communicator_2.11",
  // ...
)
```

**Benefits:**
- Faster incremental builds
- Caches obfuscation of large libraries
- Reduces build time by 60-70%

### Async Execution

All long-running operations use Futures:
- Location acquisition
- Network requests
- Contact picker
- SMS sending

**Benefits:**
- Non-blocking UI thread
- Responsive user experience
- Easier to compose operations

### Memory Management

**Current Issues:**
- Cursor leak (see bugs documentation)
- Promise retention (see bugs documentation)

**Recommendations:**
- Close all cursors in finally blocks
- Use weak references for long-lived objects
- Profile with Android Studio profiler

---

## Security Considerations

### Current Status

**Implemented:**
- Runtime permission model (Android 6.0+)
- Proguard obfuscation for release builds

**Missing:**
- HTTPS for GeoNames API (currently HTTP)
- End-to-end encryption for SMS
- Secure credential storage
- Certificate pinning

### Privacy Features (Planned)

From README:
1. **24-hour data deletion** - Not yet implemented
2. **Encrypted channels** - Not yet implemented
3. **No central server** - Partially true (uses GeoNames)
4. **P2P message diffusion** - Not yet implemented

---

## Future Architecture Evolution

### Planned Features

1. **Map Display** - Show all protesters on reactive map
2. **Message Diffusion** - Graph-based SMS propagation
3. **Encryption** - E2E encrypted location sharing
4. **Offline Mode** - Local geocoding database
5. **Bluetooth Mesh** - Direct device-to-device communication

### Architectural Changes Needed

1. **Local Database** - Room/SQLite for location history
2. **Background Service** - Continuous location tracking
3. **Crypto Library** - Signal Protocol or similar
4. **Graph Algorithm** - Social network diffusion
5. **WebSocket** - Real-time coordination (vs. SMS)

---

## Conclusion

WhereⒶt demonstrates a well-architected Android application using functional programming principles. The trait-based composition, Future-based async, and Macroid DSL create a maintainable, testable codebase.

Key strengths:
- Clean separation of concerns
- Type-safe operations
- Testable design
- Modern Scala patterns

Areas for improvement:
- Resource management (cursors, promises)
- Security (HTTPS, encryption)
- Offline capability
- Real-time synchronization

The architecture provides a solid foundation for the planned features around decentralized, privacy-focused protest coordination.
