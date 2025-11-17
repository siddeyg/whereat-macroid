# Bug Analysis Report - WhereⒶt Project

**Date:** 2025-11-17
**Analyzed by:** Claude Code Analysis
**Project Version:** 1.0.0

---

## Summary

This document details 7 bugs discovered during comprehensive code analysis of the whereat-macroid project. Bugs range from critical (package naming) to moderate (resource leaks) and minor (insecure communication).

---

## Bug #1: Package Name Mismatch (CRITICAL)

**Location:** `src/main/AndroidManifest.xml:2`

**Severity:** CRITICAL - App may fail to launch

**Description:**
The AndroidManifest.xml declares the package as `org.tlc.template`, but all application code resides in the `org.tlc.whereat` package.

**Code:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="org.tlc.template"
    android:versionCode="0"
    android:versionName="0.1">
```

**Impact:**
- Activity references may fail at runtime
- App may not install or launch correctly
- Resource references may break

**Root Cause:**
Appears to be a leftover from a project template that wasn't fully renamed when creating the WhereⒶt application.

**Fix:** Change package name to `org.tlc.whereat`

---

## Bug #2: Cursor Resource Leak (HIGH)

**Location:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala:109-112`

**Severity:** HIGH - Memory leak

**Description:**
When retrieving contact phone numbers, the Cursor object is never closed, leading to potential memory leaks and resource exhaustion.

**Code:**
```scala
val cursor = getContentResolver.query(uri, projection, null, null, null)
if (cursor != null && cursor.moveToFirst()) {
  val numberIndex = cursor.getColumnIndex(CommonDataKinds.Phone.NUMBER)
  phoneNumberPromise.success { cursor.getString(numberIndex) } }
```

**Impact:**
- Memory leak with repeated contact selections
- Potential "Cursor window leaked" warnings in logcat
- May cause app slowdown or crashes with extensive use

**Root Cause:**
Missing cursor cleanup after data extraction

**Fix:** Add `cursor.close()` in a try-finally block or use managed resource pattern

---

## Bug #3: Promise Reuse in Contact Selection (HIGH)

**Location:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala:97`

**Severity:** HIGH - Feature breaks on second use

**Description:**
The `phoneNumberPromise` is created once as a class member. Scala Promises can only be completed once, so clicking "Get Contacts" a second time will fail silently.

**Code:**
```scala
var phoneNumberPromise: Promise[String] = Promise()

def getPhoneNumber: Future[String] = {
  val intent = new Intent(Intent.ACTION_PICK).setType(CommonDataKinds.Phone.CONTENT_TYPE)
  resolve(intent) foreach  { _ ⇒ startActivityForResult(intent, REQUEST_SELECT_PHONE_NUMBER) }
  phoneNumberPromise.future }
```

**Impact:**
- First contact selection works
- Subsequent selections fail silently
- User cannot change recipient after first selection
- Future never completes on second+ attempts

**Root Cause:**
Promise is not recreated between invocations

**Fix:** Create a new Promise each time `getPhoneNumber` is called

---

## Bug #4: Promise Reuse in Intersection Service (HIGH)

**Location:** `src/main/scala/org/tlc/whereat/services/IntersectionService.scala:32`

**Severity:** HIGH - Feature breaks on second use

**Description:**
Similar to Bug #3, `intersectionPromise` is created once and reused. This breaks location sharing on the second attempt.

**Code:**
```scala
var intersectionPromise = Promise[String]()

def parseGeocoding(res: IntersectionResponse): String = res.maybe match {
  case None ⇒ "Location not available"
  case Some(i) ⇒
    val res = i.toString()
    intersectionPromise.success { res }
    res }
```

**Impact:**
- First "Get Location" works
- Second attempt fails to update intersection promise
- Location sharing breaks after first use
- SMS may send old location data

**Root Cause:**
Promise should be recreated for each geocoding request

**Fix:** Create a new Promise for each geocoding operation

---

## Bug #5: Insecure HTTP Communication (MODERATE)

**Location:** `src/main/scala/org/tlc/whereat/services/IntersectionService.scala:48`

**Severity:** MODERATE - Privacy/Security issue

**Description:**
The GeoNames API is accessed over unencrypted HTTP, exposing user location data to network eavesdropping.

**Code:**
```scala
val url = "http://api.geonames.org/findNearestIntersectionJSON"
```

**Impact:**
- User location data transmitted in cleartext
- Vulnerable to man-in-the-middle attacks
- Contradicts the app's privacy-focused mission (stated in README)
- ISPs and network operators can monitor user locations

**Root Cause:**
Using HTTP instead of HTTPS for external API calls

**Fix:** Change to HTTPS URL: `https://api.geonames.org/findNearestIntersectionJSON`

**Note:** Verify that GeoNames API supports HTTPS for this endpoint.

---

## Bug #6: Hardcoded API Username (MODERATE)

**Location:** `src/main/scala/org/tlc/whereat/msg/IntersectionRequest.scala:13`

**Severity:** MODERATE - API quota abuse potential

**Description:**
The GeoNames API username is hardcoded as "aguestuser", which is likely a shared/demo account.

**Code:**
```scala
def urlWithQuery(url: String, req: IntersectionRequest): String =
  s"$url?lat=${req.lat}&lng=${req.lng}&username=aguestuser"
```

**Impact:**
- All users share the same API quota
- API calls may fail when quota is exceeded
- Cannot track individual usage
- Violates GeoNames terms of service for production apps

**Root Cause:**
Development/testing credential left in production code

**Fix:** Move username to configuration file or require users to register their own GeoNames account

---

## Bug #7: Invalid Icon Drawable Reference (LOW)

**Location:** `src/main/AndroidManifest.xml:18`

**Severity:** LOW - Visual issue

**Description:**
The application icon reference syntax appears incorrect. The format `@drawable/android:star_big_on` mixes drawable and Android system resource syntax.

**Code:**
```xml
<application
    android:label="WhereⒶt"
    android:icon="@drawable/android:star_big_on">
```

**Impact:**
- App may display default Android icon instead of intended icon
- Build warnings may occur
- Professional appearance diminished

**Root Cause:**
Incorrect resource reference syntax

**Fix:** Use either:
- `@android:drawable/star_big_on` (for Android system resource)
- `@drawable/ic_launcher` (for custom app icon)

---

## Bug #8: Missing SMS Error Handling (MODERATE)

**Location:** `src/main/scala/org/tlc/whereat/activities/MainActivity.scala:117-121`

**Severity:** MODERATE - User experience issue

**Description:**
The SMS sending method doesn't handle potential exceptions or provide delivery confirmation.

**Code:**
```scala
def sendSms: Future[Unit] = {
  phoneNumberPromise.future flatMap { recipient ⇒
    intersectionPromise.future flatMap { msg ⇒
      SmsManager.getDefault.sendTextMessage(recipient, null, msg, null, null)
      Future.successful(()) } } }
```

**Impact:**
- No feedback if SMS sending fails
- User assumes message sent even if it failed
- Silent failures due to network issues, invalid numbers, or permission problems
- Poor user experience

**Root Cause:**
Fire-and-forget pattern without error handling or delivery confirmation

**Fix:**
- Add try-catch around sendTextMessage
- Use sentIntent and deliveryIntent parameters
- Provide user feedback on success/failure

---

## Priority Recommendations

### Immediate (Critical/High):
1. **Bug #1** - Fix package name mismatch
2. **Bug #2** - Close cursor to prevent memory leaks
3. **Bug #3** - Fix phoneNumberPromise reuse
4. **Bug #4** - Fix intersectionPromise reuse

### Short-term (Moderate):
5. **Bug #5** - Switch to HTTPS
6. **Bug #6** - Externalize API credentials
7. **Bug #8** - Add SMS error handling

### When convenient (Low):
8. **Bug #7** - Fix icon reference

---

## Testing Recommendations

After applying fixes:
1. Test contact selection 3+ times consecutively
2. Test location sharing 3+ times consecutively
3. Monitor logcat for cursor warnings
4. Verify HTTPS connection to GeoNames
5. Test SMS sending with invalid numbers
6. Verify app launches correctly with new package name
7. Test with network errors/offline mode

---

## Notes

Several bugs (#3, #4) stem from a fundamental misunderstanding of Promise semantics in Scala. Promises can only be completed once - they're write-once, read-many. For features that can be invoked multiple times, either:
- Create a new Promise each time
- Use a different pattern (e.g., callbacks, reactive streams)

The privacy/security bugs (#5, #6) are particularly concerning given the app's stated mission of protecting activist communications from surveillance. These should be high priority fixes.
