# WhereⒶt - Developer Guide

**Version:** 1.0.0
**Last Updated:** 2025-11-17

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Development Environment](#development-environment)
3. [Building the Project](#building-the-project)
4. [Running Tests](#running-tests)
5. [Code Structure](#code-structure)
6. [Common Development Tasks](#common-development-tasks)
7. [Debugging](#debugging)
8. [Contributing](#contributing)
9. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Prerequisites

- **Java Development Kit (JDK)** 7 or 8
- **Android SDK** API Level 14-21
- **SBT** (Scala Build Tool) 0.13.8+
- **Android Studio** (optional, recommended for debugging)
- **Scala** 2.11.6 (managed by SBT)

### Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd whereat-macroid

# Install dependencies and compile
sbt compile

# Run tests
sbt test

# Build APK
sbt android:package

# Install to connected device
sbt android:install

# Run on connected device
sbt android:run
```

---

## Development Environment

### Installing SBT

**macOS:**
```bash
brew install sbt
```

**Linux:**
```bash
echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
sudo apt-get update
sudo apt-get install sbt
```

**Windows:**
Download from https://www.scala-sbt.org/download.html

### Setting up Android SDK

```bash
# Set ANDROID_HOME environment variable
export ANDROID_HOME=/path/to/android-sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools

# Install required SDK components
sdkmanager "platforms;android-21"
sdkmanager "build-tools;21.1.2"
sdkmanager "extras;android;m2repository"
sdkmanager "extras;google;m2repository"
```

### IDE Setup

#### IntelliJ IDEA (Recommended)

1. Install **Scala plugin**
2. Install **SBT plugin**
3. Open project: `File → Open → whereat-macroid/build.sbt`
4. Import SBT project
5. Set Project SDK to Android API 21
6. Configure Android Facet:
   - Right-click module → Add Framework Support → Android
   - Set manifest path: `src/main/AndroidManifest.xml`

#### Android Studio

1. Install **Scala plugin**
2. Install **SBT plugin**
3. Import project as Gradle project (requires gradle wrapper)
4. Configure build to use SBT instead

**Note:** Android Studio has limited Scala support. IntelliJ IDEA recommended.

---

## Building the Project

### SBT Commands

```bash
# Compile Scala sources
sbt compile

# Compile test sources
sbt test:compile

# Run all tests
sbt test

# Run specific test
sbt "testOnly org.tlc.whereat.model.ApiIntersectionTest"

# Package APK (debug)
sbt android:package

# Package release APK (requires signing)
sbt android:package-release

# Install to device
sbt android:install

# Run on device
sbt android:run

# Clean build artifacts
sbt clean

# Interactive mode (faster for repeated commands)
sbt
> compile
> test
> android:run
```

### Build Configuration

**build.sbt** - Main configuration

Key settings:
```scala
platformTarget in Android := "android-21"
scalaVersion := "2.11.6"
version := "1.0.0"

// Enable Proguard
proguardScala in Android := true
useProguard in Android := true
```

**project/plugins.sbt** - SBT plugins

```scala
addSbtPlugin("org.scala-android" % "sbt-android" % "1.3.22")
```

### Build Variants

**Debug Build:**
```bash
sbt android:package
# Output: target/android/output/whereat-debug.apk
```

**Release Build:**
```bash
# Requires signing configuration
sbt android:package-release
# Output: target/android/output/whereat-release-unsigned.apk
```

### Signing Configuration

Create `local.properties`:
```properties
key.alias=mykey
key.store.password=mystorepass
key.alias.password=mykeypass
```

Or sign manually:
```bash
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 \
  -keystore my-release-key.keystore \
  whereat-release-unsigned.apk alias_name

zipalign -v 4 whereat-release-unsigned.apk whereat-release.apk
```

---

## Running Tests

### Test Structure

```
src/test/scala/org/tlc/whereat/
├── model/
│   └── ApiIntersectionTest.scala          (JSON parsing tests)
├── services/
│   └── IntersectionServiceSpec.scala      (geocoding tests)
└── support/
    ├── AppContextTestSupport.scala        (mock Android context)
    ├── AsyncUtils.scala                   (Future testing utils)
    ├── BaseTestSupport.scala              (test lifecycle)
    └── TestConfig.scala                   (test configuration)
```

### Running Tests

```bash
# All tests
sbt test

# Specific test file
sbt "testOnly org.tlc.whereat.model.ApiIntersectionTest"

# Specific test case
sbt "testOnly *ApiIntersectionTest* -- -ex parse"

# Tests matching pattern
sbt "testOnly *.model.*"

# Continuous testing (rerun on file change)
sbt ~test
```

### Writing Tests

**Specs2 BDD Style:**

```scala
import org.specs2.mutable.Specification

class MySpec extends Specification {
  "MyClass" should {
    "do something" in {
      val result = MyClass.doSomething()
      result must_== "expected"
    }
  }
}
```

**Testing Futures:**

```scala
import support.AsyncUtils._

"async method" should {
  "return correct result" in {
    myFutureMethod() *=== expectedResult
  }
}
```

**Mocking Services:**

```scala
trait MockIntersectionService extends IntersectionService {
  override def geocodeLocation(l: Loc): Future[IntersectionResponse] =
    Future.successful(IntersectionResponse(Some(testIntersection)))
}

class TestActivity extends MainActivity with MockIntersectionService
```

### Test Coverage

```bash
# Install scoverage plugin
echo 'addSbtPlugin("org.scoverage" % "sbt-scoverage" % "1.6.1")' \
  >> project/plugins.sbt

# Run tests with coverage
sbt clean coverage test coverageReport

# View report
open target/scala-2.11/scoverage-report/index.html
```

---

## Code Structure

### Package Organization

```
org.tlc.whereat/
├── activities/        UI controllers
│   └── MainActivity
├── services/          Business logic
│   ├── GoogleApiService
│   ├── IntersectionService
│   └── ContactsService
├── model/             Domain models
│   ├── Loc
│   ├── Intersection
│   ├── ApiIntersection
│   └── Conversions
├── msg/               Messages and logging
│   ├── IntersectionRequest
│   ├── IntersectionResponse
│   └── Logger
├── net/               Network utilities
│   └── NetUtil
└── ui/                UI components
    ├── tweaks/        UI styling
    └── layouts/       UI layouts
```

### Coding Conventions

**Naming:**
- Classes: `PascalCase`
- Methods: `camelCase`
- Constants: `camelCase` (Scala convention, not UPPER_CASE)
- Type parameters: Single uppercase letter (`T`, `A`, `B`)

**Formatting:**
- 2-space indentation
- 100-character line limit
- Space before opening brace: `def foo = {`
- No space before colon in types: `val x: Int`

**Style:**
- Prefer immutable values (`val`) over variables (`var`)
- Use pattern matching over if/else chains
- Use Option instead of null
- Use Future for async operations
- Avoid return statements (implicit returns)

**Example:**
```scala
// Good
def processLocation(loc: Option[Loc]): Future[String] = loc match {
  case Some(l) ⇒ geocodeLocation(l) map (_.toString)
  case None ⇒ Future.successful("No location")
}

// Avoid
def processLocation(loc: Loc): Future[String] = {
  if (loc != null) {
    val result = geocodeLocation(loc)
    return result.map(r ⇒ r.toString)
  } else {
    return Future.successful("No location")
  }
}
```

---

## Common Development Tasks

### Adding a New Activity

1. **Create Activity class:**

```scala
package org.tlc.whereat.activities

import android.app.Activity
import macroid.FullDsl._
import macroid._

class NewActivity extends Activity with Contexts[Activity] {
  override def onCreate(savedInstanceState: Bundle): Unit = {
    super.onCreate(savedInstanceState)
    setContentView {
      getUi {
        // Define UI here
      }
    }
  }
}
```

2. **Add to AndroidManifest.xml:**

```xml
<activity
  android:label="New Activity"
  android:name="org.tlc.whereat.activities.NewActivity">
</activity>
```

3. **Launch from another activity:**

```scala
val intent = new Intent(this, classOf[NewActivity])
startActivity(intent)
```

### Adding a New Service

1. **Create service trait:**

```scala
package org.tlc.whereat.services

import scala.concurrent.Future

trait MyService {
  def doSomething(param: String): Future[Result] = {
    // Implementation
  }
}

object MyService extends MyService
```

2. **Mix into activity:**

```scala
class MainActivity extends Activity
  with MyService
  with OtherServices
```

3. **Write tests:**

```scala
class MyServiceSpec extends Specification {
  "MyService" should {
    "do something" in {
      val service = MyService
      service.doSomething("test") *=== expectedResult
    }
  }
}
```

### Adding Dependencies

Edit `build.sbt`:

```scala
libraryDependencies ++= Seq(
  // AAR dependencies (Android libraries)
  aar("com.example" %% "library" % "1.0.0"),

  // JAR dependencies
  "com.example" %% "library" % "1.0.0",

  // Test dependencies
  "org.scalatest" %% "scalatest" % "3.0.5" % "test"
)
```

Reload SBT:
```bash
sbt reload
sbt update  # Download dependencies
```

### Creating UI Layouts

**Define layout in Activity:**

```scala
import macroid.FullDsl._

setContentView {
  getUi {
    l[LinearLayout](
      w[TextView] <~ text("Hello") <~ MainTweaks.greeting,
      w[Button] <~ text("Click") <~ On.click {
        toast("Clicked!") <~ fry
      }
    ) <~ vertical
  }
}
```

**Extract to layout trait:**

```scala
package org.tlc.whereat.ui.layouts

import macroid.FullDsl._
import android.widget._

object MyLayouts {
  def mainLayout(implicit appContext: AppContext) = layout(
    l[LinearLayout](
      w[TextView] <~ text("Title"),
      w[Button] <~ text("Action")
    ) <~ vertical
  )
}
```

**Use in Activity:**

```scala
import org.tlc.whereat.ui.layouts.MyLayouts._

setContentView {
  getUi(mainLayout)
}
```

### Making HTTP Requests

```scala
import org.tlc.whereat.net.NetUtil
import scala.concurrent.Future
import play.api.libs.json._

trait MyService extends NetUtil {
  case class MyResponse(data: String)

  implicit val myResponseFormat = Json.format[MyResponse]

  implicit val myParser = new Parser[MyResponse] {
    override def parse(res: Plain, stream: InputStream): MyResponse = {
      Json.parse(stream).as[MyResponse]
    }
  }

  def fetchData(): Future[MyResponse] = {
    reqJson[MyResponse]("https://api.example.com/data")
  }
}
```

---

## Debugging

### Logcat

```bash
# View all logs
adb logcat

# Filter by app
adb logcat | grep whereat

# Filter by log level
adb logcat *:E  # Errors only

# Clear logs
adb logcat -c

# Save to file
adb logcat > logs.txt
```

### Adding Logs

```scala
import org.tlc.whereat.msg.Logger

class MyActivity extends Activity with Logger {
  log(android.util.Log.INFO, "whereat", "My log message")
  log(android.util.Log.ERROR, "whereat", s"Error: $errorMessage")
}
```

Or use Android Log directly:
```scala
import android.util.Log

Log.d("whereat", "Debug message")
Log.i("whereat", "Info message")
Log.e("whereat", "Error message")
```

### Debugging in IntelliJ

1. Set breakpoints in Scala code
2. Run → Debug 'MainActivity'
3. Use step through, variable inspection, etc.

**Note:** May require configuring Android debugger in Run Configurations

### ADB Commands

```bash
# List connected devices
adb devices

# Install APK
adb install -r target/android/output/whereat-debug.apk

# Uninstall app
adb uninstall org.tlc.whereat

# View app data
adb shell
cd /data/data/org.tlc.whereat
ls -la

# Pull database
adb pull /data/data/org.tlc.whereat/databases/mydb.db

# View permissions
adb shell dumpsys package org.tlc.whereat | grep permission

# Clear app data
adb shell pm clear org.tlc.whereat
```

---

## Contributing

### Workflow

1. **Fork repository**
2. **Create feature branch:** `git checkout -b feature/my-feature`
3. **Make changes**
4. **Run tests:** `sbt test`
5. **Run linter:** (WartRemover enabled by default)
6. **Commit:** `git commit -m "Add my feature"`
7. **Push:** `git push origin feature/my-feature`
8. **Create Pull Request**

### Code Review Checklist

- [ ] Tests pass (`sbt test`)
- [ ] Code compiles without warnings
- [ ] New code has tests
- [ ] Documentation updated
- [ ] No hardcoded credentials
- [ ] Resources closed properly (cursors, streams)
- [ ] Promises created per-invocation (not reused)
- [ ] HTTPS used for external APIs
- [ ] Proper error handling

### Commit Messages

Format:
```
<type>: <subject>

<body>

<footer>
```

Types:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Formatting
- `refactor:` Code restructuring
- `test:` Test changes
- `chore:` Build/tooling

Example:
```
feat: Add SMS delivery confirmation

Implement BroadcastReceiver to track SMS delivery status.
Updates UI with success/failure message.

Closes #42
```

---

## Troubleshooting

### Build Errors

**"Cannot resolve symbol"**
```bash
sbt clean
sbt update
sbt compile
# Reload IDE project
```

**"OutOfMemoryError during compilation"**

Edit `project/build.properties`:
```properties
sbt.jvm.args=-Xmx2G -XX:MaxMetaspaceSize=512M
```

**"Proguard failed"**

Check `build.sbt` proguard options:
```scala
proguardOptions in Android ++= Seq(
  "-ignorewarnings",
  "-dontwarn scala.**",
  "-keep class scala.Dynamic"
)
```

### Runtime Errors

**"ClassNotFoundException"**

Ensure activity is registered in `AndroidManifest.xml`

**"SecurityException: Permission denied"**

Add permission to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.PERMISSION_NAME"/>
```

Request runtime permission (Android 6.0+):
```scala
ActivityCompat.requestPermissions(
  this,
  Array(Manifest.permission.SEND_SMS),
  REQUEST_CODE
)
```

**"Future never completes"**

Check ExecutionContext is imported:
```scala
import scala.concurrent.ExecutionContext.Implicits.global
```

Check Promise is completed:
```scala
promise.success(value)
// or
promise.failure(exception)
```

### Test Errors

**"AppContext not found"**

Mix in `AppContextTestSupport`:
```scala
class MySpec extends Specification with AppContextTestSupport {
  // tests
}
```

**"Timeout waiting for Future"**

Increase timeout in AsyncUtils or check Future actually completes

---

## Resources

### Documentation

- [Scala Documentation](https://docs.scala-lang.org/)
- [Macroid Guide](http://macroid.github.io/guide/)
- [Specs2 Documentation](https://etorreborre.github.io/specs2/)
- [Android SDK Reference](https://developer.android.com/reference)
- [SBT Documentation](https://www.scala-sbt.org/documentation.html)

### Community

- **Issues:** GitHub Issues
- **Discussions:** GitHub Discussions
- **Chat:** (TBD)

### Related Projects

- [Macroid](https://github.com/47deg/macroid) - Android UI DSL
- [scala-android](https://github.com/scala-android/sbt-android) - SBT Android plugin
- [pfn Android](https://github.com/pfn/android-sdk-plugin) - Alternative SBT plugin

---

## License

This project is licensed under GPLv3. See LICENSE.md for details.

When contributing, you agree to license your contributions under the same license.
