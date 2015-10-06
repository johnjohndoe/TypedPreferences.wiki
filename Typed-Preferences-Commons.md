# Typed Preferences Commons

Here are some common wrappers such as for the `GeoPoint`, `LatLng`, `CameraPosition` and `DateTime` (from [Joda-Time][joda-time]) classes.

## GeoPointPreference

```java
import android.content.SharedPreferences;
import org.osmdroid.util.GeoPoint;
import info.metadude.android.typedpreferences.DoublePreference;

public class GeoPointPreference {

    protected final SharedPreferences mSharedPreferences;
    protected final DoublePreference mLatitudePreference;
    protected final DoublePreference mLongitudePreference;

    public GeoPointPreference(final SharedPreferences sharedPreferences, final String key) {
        mSharedPreferences = sharedPreferences;
        String keyLatitude = key + ".LATITUDE";
        String keyLongitude = key + ".LONGITUDE";
        mLatitudePreference = new DoublePreference(mSharedPreferences, keyLatitude);
        mLongitudePreference = new DoublePreference(mSharedPreferences, keyLongitude);
    }

    public GeoPoint get() {
        double latitude = mLatitudePreference.get();
        double longitude = mLongitudePreference.get();
        return new GeoPoint(latitude, longitude);
    }

    public boolean isSet() {
        return mLatitudePreference.isSet() && mLongitudePreference.isSet();
    }

    public void set(final GeoPoint point) {
        mLatitudePreference.set(point.getLatitude());
        mLongitudePreference.set(point.getLongitude());
    }

    public void delete() {
        mLatitudePreference.delete();
        mLongitudePreference.delete();
    }

}
```

## LatLngPreference

```java
import android.content.SharedPreferences;
import com.google.android.gms.maps.model.LatLng;
import info.metadude.android.typedpreferences.DoublePreference;

public class LatLngPreference {

    protected final SharedPreferences mSharedPreferences;
    protected final DoublePreference mLatitudePreference;
    protected final DoublePreference mLongitudePreference;

    public LatLngPreference(final SharedPreferences sharedPreferences, final String key) {
        mSharedPreferences = sharedPreferences;
        String keyLatitude = key + ".LATITUDE";
        String keyLongitude = key + ".LONGITUDE";
        mLatitudePreference = new DoublePreference(mSharedPreferences, keyLatitude);
        mLongitudePreference = new DoublePreference(mSharedPreferences, keyLongitude);
    }

    public LatLng get() {
        double latitude = mLatitudePreference.get();
        double longitude = mLongitudePreference.get();
        return new LatLng(latitude, longitude);
    }

    public boolean isSet() {
        return mLatitudePreference.isSet() && mLongitudePreference.isSet();
    }

    public void set(final LatLng latLng) {
        mLatitudePreference.set(latLng.latitude);
        mLongitudePreference.set(latLng.longitude);
    }

    public void delete() {
        mLatitudePreference.delete();
        mLongitudePreference.delete();
    }

}
```

## CameraPositionPreference

```java
import android.content.SharedPreferences;
import com.google.android.gms.maps.model.CameraPosition;
import com.google.android.gms.maps.model.LatLng;
import info.metadude.android.typedpreferences.FloatPreference;
import com.example.android.LatLngPreference;

public class CameraPositionPreference {

    protected final SharedPreferences mSharedPreferences;
    protected final FloatPreference mZoomPreference;
    protected final LatLngPreference mTargetPreference;
    protected final FloatPreference mTiltPreference;
    protected final FloatPreference mBearingPreference;

    public CameraPositionPreference(final SharedPreferences sharedPreferences, final String key) {
        mSharedPreferences = sharedPreferences;
        String keyZoom = key + ".ZOOM";
        String keyTilt = key + ".TILT";
        String keyBearing = key + ".BEARING";
        mTargetPreference = new LatLngPreference(mSharedPreferences, key);
        mZoomPreference = new FloatPreference(mSharedPreferences, keyZoom);
        mTiltPreference = new FloatPreference(mSharedPreferences, keyTilt);
        mBearingPreference = new FloatPreference(mSharedPreferences, keyBearing);
    }

    public CameraPosition get() {
        LatLng target = mTargetPreference.get();
        float zoom = mZoomPreference.get();
        float tilt = mTiltPreference.get();
        float bearing = mBearingPreference.get();
        return new CameraPosition(target, zoom, tilt, bearing);
    }

    public boolean isSet() {
        return mTargetPreference.isSet() &&
                mZoomPreference.isSet() &&
                mTiltPreference.isSet() &&
                mBearingPreference.isSet();
    }

    public void set(final CameraPosition cameraPosition) {
        mTargetPreference.set(cameraPosition.target);
        mZoomPreference.set(cameraPosition.zoom);
        mTiltPreference.set(cameraPosition.tilt);
        mBearingPreference.set(cameraPosition.bearing);
    }

    public void delete() {
        mTargetPreference.delete();
        mZoomPreference.delete();
        mTiltPreference.delete();
        mBearingPreference.delete();
    }

}
```

## DateTimePreference

``` java
import android.content.SharedPreferences;
import org.joda.time.DateTime;
import info.metadude.android.typedpreferences.LongPreference;

public class DateTimePreference {

    protected final SharedPreferences mSharedPreferences;
    protected final LongPreference mDateTimePreference;

    public DateTimePreference(final SharedPreferences sharedPreferences, final String key) {
        mSharedPreferences = sharedPreferences;
        mDateTimePreference = new LongPreference(sharedPreferences, key);
    }

    public DateTime get() {
        long dateTimeInMillis = mDateTimePreference.get();
        return new DateTime(dateTimeInMillis);
    }

    public boolean isSet() {
        return mDateTimePreference.isSet();
    }

    public void set(final DateTime dateTime) {
        mDateTimePreference.set(dateTime.getMillis());
    }
    
    public void delete() {
        mDateTimePreference.delete();
    }

}
```

[joda-time]: http://www.joda.org/joda-time/