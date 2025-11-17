# Bug Fix Patches - WhereⒶt Project

**Date:** 2025-11-17
**Project Version:** 1.0.0

This document contains detailed patches for all bugs identified in BUGS_FOUND.md.

---

## Patch #1: Fix Package Name Mismatch

**File:** `src/main/AndroidManifest.xml`

**Change:**
```diff
 <manifest xmlns:android="http://schemas.android.com/apk/res/android"
-    package="org.tlc.template"
+    package="org.tlc.whereat"
     android:versionCode="0"
     android:versionName="0.1">
```

**Apply with:**
```bash
# Manual edit or use sed:
sed -i 's/package="org.tlc.template"/package="org.tlc.whereat"/' src/main/AndroidManifest.xml
```

---

## Patch #2: Fix Cursor Resource Leak

**File:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala`

**Change:**
```diff
   protected override def onActivityResult(requestCode: Int, resultCode: Int, data: Intent): Unit = {
     if (requestCode == REQUEST_SELECT_PHONE_NUMBER && resultCode == RESULT_OK) {
       val (uri, projection) = (data.getData, Array(CommonDataKinds.Phone.NUMBER))
       val cursor = getContentResolver.query(uri, projection, null, null, null)
-      if (cursor != null && cursor.moveToFirst()) {
-        val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
-        phoneNumberPromise.success { cursor.getString(numberIndex) } } } }
+      try {
+        if (cursor != null && cursor.moveToFirst()) {
+          val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
+          phoneNumberPromise.success { cursor.getString(numberIndex) }
+        }
+      } finally {
+        if (cursor != null) cursor.close()
+      }
+    }
+  }
```

**Full Replacement Method:**
```scala
protected override def onActivityResult(requestCode: Int, resultCode: Int, data: Intent): Unit = {
  if (requestCode == REQUEST_SELECT_PHONE_NUMBER && resultCode == RESULT_OK) {
    val (uri, projection) = (data.getData, Array(CommonDataKinds.Phone.NUMBER))
    val cursor = getContentResolver.query(uri, projection, null, null, null)
    try {
      if (cursor != null && cursor.moveToFirst()) {
        val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
        phoneNumberPromise.success { cursor.getString(numberIndex) }
      }
    } finally {
      if (cursor != null) cursor.close()
    }
  }
}
```

---

## Patch #3: Fix phoneNumberPromise Reuse

**File:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala`

**Change:**
```diff
-  var phoneNumberPromise: Promise[String] = Promise()
   val REQUEST_SELECT_PHONE_NUMBER = 1
   val RESULT_OK = -1

   def getPhoneNumber: Future[String] = {
+    val phoneNumberPromise = Promise[String]()
     val intent = new Intent(Intent.ACTION_PICK).setType(CommonDataKinds.Phone.CONTENT_TYPE)
-    resolve(intent) foreach  { _ ⇒ startActivityForResult(intent, REQUEST_SELECT_PHONE_NUMBER) }
+    resolve(intent) foreach  { _ ⇒
+      currentPhoneNumberPromise = Some(phoneNumberPromise)
+      startActivityForResult(intent, REQUEST_SELECT_PHONE_NUMBER)
+    }
     phoneNumberPromise.future }
+
+  private var currentPhoneNumberPromise: Option[Promise[String]] = None
```

**Also update onActivityResult:**
```diff
   protected override def onActivityResult(requestCode: Int, resultCode: Int, data: Intent): Unit = {
     if (requestCode == REQUEST_SELECT_PHONE_NUMBER && resultCode == RESULT_OK) {
       val (uri, projection) = (data.getData, Array(CommonDataKinds.Phone.NUMBER))
       val cursor = getContentResolver.query(uri, projection, null, null, null)
       try {
         if (cursor != null && cursor.moveToFirst()) {
           val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
-          phoneNumberPromise.success { cursor.getString(numberIndex) }
+          currentPhoneNumberPromise.foreach(_.success(cursor.getString(numberIndex)))
         }
       } finally {
         if (cursor != null) cursor.close()
       }
     }
   }
```

**Full Replacement Sections:**
```scala
// Remove this line (around line 97):
// var phoneNumberPromise: Promise[String] = Promise()

// Add this field:
private var currentPhoneNumberPromise: Option[Promise[String]] = None

// Replace getPhoneNumber method:
def getPhoneNumber: Future[String] = {
  val phoneNumberPromise = Promise[String]()
  val intent = new Intent(Intent.ACTION_PICK).setType(CommonDataKinds.Phone.CONTENT_TYPE)
  resolve(intent) foreach { _ ⇒
    currentPhoneNumberPromise = Some(phoneNumberPromise)
    startActivityForResult(intent, REQUEST_SELECT_PHONE_NUMBER)
  }
  phoneNumberPromise.future
}

// Update onActivityResult to use currentPhoneNumberPromise:
protected override def onActivityResult(requestCode: Int, resultCode: Int, data: Intent): Unit = {
  if (requestCode == REQUEST_SELECT_PHONE_NUMBER && resultCode == RESULT_OK) {
    val (uri, projection) = (data.getData, Array(CommonDataKinds.Phone.NUMBER))
    val cursor = getContentResolver.query(uri, projection, null, null, null)
    try {
      if (cursor != null && cursor.moveToFirst()) {
        val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
        currentPhoneNumberPromise.foreach(_.success(cursor.getString(numberIndex)))
      }
    } finally {
      if (cursor != null) cursor.close()
    }
  }
}
```

**Note:** This also requires updating the sendSms method to use the returned Future directly.

**Alternative simpler approach - store phone number as var:**
```scala
private var selectedPhoneNumber: Option[String] = None

def getPhoneNumber: Future[String] = {
  val promise = Promise[String]()
  val intent = new Intent(Intent.ACTION_PICK).setType(CommonDataKinds.Phone.CONTENT_TYPE)
  resolve(intent) foreach { _ ⇒
    currentPhoneNumberPromise = Some(promise)
    startActivityForResult(intent, REQUEST_SELECT_PHONE_NUMBER)
  }
  promise.future
}

protected override def onActivityResult(requestCode: Int, resultCode: Int, data: Intent): Unit = {
  if (requestCode == REQUEST_SELECT_PHONE_NUMBER && resultCode == RESULT_OK) {
    val (uri, projection) = (data.getData, Array(CommonDataKinds.Phone.NUMBER))
    val cursor = getContentResolver.query(uri, projection, null, null, null)
    try {
      if (cursor != null && cursor.moveToFirst()) {
        val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
        val phoneNumber = cursor.getString(numberIndex)
        selectedPhoneNumber = Some(phoneNumber)
        currentPhoneNumberPromise.foreach(_.success(phoneNumber))
      }
    } finally {
      if (cursor != null) cursor.close()
    }
  }
}
```

---

## Patch #4: Fix intersectionPromise Reuse

**File:** `src/main/scala/org/tlc/whereat/services/IntersectionService.scala`

**Approach 1: Remove Promise entirely (recommended)**

Since the intersection is already returned via Future from `requestGeocode`, the Promise is redundant:

```diff
 trait IntersectionService
   extends NetUtil
   with Logger
   with Conversions {

-  var intersectionPromise = Promise[String]()
-
   def geocodeLocation(l: Loc)(implicit appContextProvider: AppContext): Future[IntersectionResponse] =
     requestGeocode(toIntersectionRequest(l))

   def parseGeocoding(res: IntersectionResponse): String = res.maybe match {
     case None ⇒ "Location not available"
-    case Some(i) ⇒
-      val res = i.toString()
-      intersectionPromise.success { res }
-      res }
+    case Some(i) ⇒ i.toString()
+  }
```

**Then update MainActivity.scala to use the Future directly:**
```diff
-  def getIntersection: Future[String] =
-    getLocation flatMap {
-      case None ⇒ Future.successful("Location not available")
-      case Some(l) ⇒ geocodeLocation(toLoc(l)) map parseGeocoding }
+  def getIntersection: Future[String] =
+    getLocation flatMap {
+      case None ⇒ Future.successful("Location not available")
+      case Some(l) ⇒ geocodeLocation(toLoc(l)) map parseGeocoding
+    }
```

**Approach 2: Store intersection as field (if needed elsewhere)**

```diff
 trait IntersectionService
   extends NetUtil
   with Logger
   with Conversions {

-  var intersectionPromise = Promise[String]()
+  private var lastIntersection: Option[String] = None

   def geocodeLocation(l: Loc)(implicit appContextProvider: AppContext): Future[IntersectionResponse] =
     requestGeocode(toIntersectionRequest(l))

   def parseGeocoding(res: IntersectionResponse): String = res.maybe match {
     case None ⇒ "Location not available"
     case Some(i) ⇒
       val res = i.toString()
-      intersectionPromise.success { res }
+      lastIntersection = Some(res)
       res }
```

**Update sendSms in MainActivity to capture intersection:**
```scala
private var currentIntersection: Option[String] = None

def getIntersection: Future[String] =
  getLocation flatMap {
    case None ⇒ Future.successful("Location not available")
    case Some(l) ⇒
      geocodeLocation(toLoc(l)) map { response ⇒
        val result = parseGeocoding(response)
        currentIntersection = Some(result)
        result
      }
  }

def sendSms: Future[Unit] = {
  (currentPhoneNumberPromise, currentIntersection) match {
    case (Some(phonePromise), Some(msg)) ⇒
      phonePromise.future map { recipient ⇒
        SmsManager.getDefault.sendTextMessage(recipient, null, msg, null, null)
      }
    case _ ⇒ Future.failed(new IllegalStateException("Missing phone number or intersection"))
  }
}
```

---

## Patch #5: Switch to HTTPS

**File:** `src/main/scala/org/tlc/whereat/services/IntersectionService.scala`

**Change:**
```diff
   def requestGeocode(req: IntersectionRequest)(implicit appContextProvider: AppContext): Future[IntersectionResponse] = {

     import scala.concurrent.ExecutionContext.Implicits.global
     implicit val parser = IntersectionApiJsonParser
-    val url = "http://api.geonames.org/findNearestIntersectionJSON"
+    val url = "https://api.geonames.org/findNearestIntersectionJSON"

     reqJson[ApiIntersection](IntersectionRequest.urlWithQuery(url,req)).transform(
       res ⇒ IntersectionResponse(Some(toIntersection(res))),
       throwable ⇒ throwable ) }
```

**Apply with:**
```bash
sed -i 's|http://api.geonames.org|https://api.geonames.org|' \
  src/main/scala/org/tlc/whereat/services/IntersectionService.scala
```

---

## Patch #6: Externalize API Username

**File:** `src/main/scala/org/tlc/whereat/msg/IntersectionRequest.scala`

**Approach 1: Use BuildConfig (recommended)**

Add to `build.sbt`:
```scala
buildConfigOptions in Android ++= Seq(
  "GEONAMES_USERNAME" -> "\"aguestuser\""  // Default, can be overridden
)
```

Then update IntersectionRequest:
```diff
+import org.tlc.whereat.BuildConfig
+
 object IntersectionRequest {
   def urlWithQuery(url: String, req: IntersectionRequest): String =
-    s"$url?lat=${req.lat}&lng=${req.lng}&username=aguestuser"
+    s"$url?lat=${req.lat}&lng=${req.lng}&username=${BuildConfig.GEONAMES_USERNAME}"
 }
```

**Approach 2: Shared Preferences**

```scala
object IntersectionRequest {
  def urlWithQuery(url: String, req: IntersectionRequest, username: String = "aguestuser"): String =
    s"$url?lat=${req.lat}&lng=${req.lng}&username=$username"
}
```

Then pass username from SharedPreferences when calling.

---

## Patch #7: Fix Icon Drawable Reference

**File:** `src/main/AndroidManifest.xml`

**Option 1: Use Android system icon**
```diff
     <application
         android:label="WhereⒶt"
-        android:icon="@drawable/android:star_big_on">
+        android:icon="@android:drawable/star_big_on">
```

**Option 2: Use standard launcher icon (recommended)**
```diff
     <application
         android:label="WhereⒶt"
-        android:icon="@drawable/android:star_big_on">
+        android:icon="@drawable/ic_launcher">
```

**Note:** For Option 2, you'll need to add proper launcher icons in the res/drawable-* directories.

---

## Patch #8: Add SMS Error Handling

**File:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala`

**Change:**
```diff
   def sendSms: Future[Unit] = {
-    phoneNumberPromise.future flatMap { recipient ⇒
-      intersectionPromise.future flatMap { msg ⇒
-        SmsManager.getDefault.sendTextMessage(recipient, null, msg, null, null)
-        Future.successful(()) } } }
+    import scala.util.{Try, Success, Failure}
+
+    (currentPhoneNumber, currentIntersection) match {
+      case (Some(recipient), Some(msg)) ⇒
+        Future {
+          Try {
+            SmsManager.getDefault.sendTextMessage(recipient, null, msg, null, null)
+          } match {
+            case Success(_) ⇒ ()
+            case Failure(ex) ⇒
+              log(android.util.Log.ERROR, "whereat", s"SMS send failed: ${ex.getMessage}")
+              throw ex
+          }
+        }
+      case _ ⇒
+        Future.failed(new IllegalStateException("Cannot send SMS: missing recipient or message"))
+    }
+  }
```

**Better approach with delivery confirmation:**
```scala
import android.app.PendingIntent
import android.content.{BroadcastReceiver, Context, IntentFilter}
import android.telephony.SmsManager

private var smsStatusReceiver: Option[BroadcastReceiver] = None

def sendSms: Future[Unit] = {
  (currentPhoneNumber, currentIntersection) match {
    case (Some(recipient), Some(msg)) ⇒
      val promise = Promise[Unit]()

      val SENT = "SMS_SENT"
      val receiver = new BroadcastReceiver {
        override def onReceive(context: Context, intent: Intent): Unit = {
          getResultCode match {
            case android.app.Activity.RESULT_OK ⇒
              promise.success(())
            case SmsManager.RESULT_ERROR_GENERIC_FAILURE ⇒
              promise.failure(new Exception("SMS generic failure"))
            case SmsManager.RESULT_ERROR_NO_SERVICE ⇒
              promise.failure(new Exception("SMS no service"))
            case SmsManager.RESULT_ERROR_NULL_PDU ⇒
              promise.failure(new Exception("SMS null PDU"))
            case SmsManager.RESULT_ERROR_RADIO_OFF ⇒
              promise.failure(new Exception("SMS radio off"))
            case _ ⇒
              promise.failure(new Exception("SMS unknown error"))
          }
          unregisterReceiver(this)
        }
      }

      registerReceiver(receiver, new IntentFilter(SENT))
      smsStatusReceiver = Some(receiver)

      val sentPI = PendingIntent.getBroadcast(this, 0, new Intent(SENT), 0)
      SmsManager.getDefault.sendTextMessage(recipient, null, msg, sentPI, null)

      promise.future

    case _ ⇒
      Future.failed(new IllegalStateException("Cannot send SMS: missing recipient or message"))
  }
}

// Cleanup in onDestroy
override protected def onDestroy(): Unit = {
  super.onDestroy()
  smsStatusReceiver.foreach(unregisterReceiver)
}
```

---

## Combined Patch Application Order

To apply all patches safely:

1. **Patch #1** - Package name (critical, do first)
2. **Patch #7** - Icon reference (low risk)
3. **Patch #5** - HTTPS (simple change)
4. **Patch #2** - Cursor leak (isolated change)
5. **Patch #4** - intersectionPromise (refactoring needed)
6. **Patch #3** - phoneNumberPromise (refactoring needed)
7. **Patch #8** - SMS error handling (depends on #3)
8. **Patch #6** - API username (optional, requires build config)

---

## Testing After Patches

```bash
# Build project
sbt android:package

# Run tests
sbt test

# Install on device
sbt android:install

# Check logcat for issues
adb logcat | grep -i whereat
```

Test scenarios:
1. Select contact multiple times
2. Get location multiple times
3. Send SMS to valid and invalid numbers
4. Test with airplane mode (network errors)
5. Test with location disabled
6. Monitor for cursor leaks in logcat

---

## Notes

- Patches #3 and #4 involve significant refactoring of the Promise-based architecture
- Consider whether the Promise pattern is the right choice for this use case
- An alternative would be using reactive streams (RxScala/Akka Streams) or simple var fields
- The sendSms patch with delivery confirmation adds significant complexity but provides better UX
- All patches maintain backward compatibility except the package name change which requires app reinstall
