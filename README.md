# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by:SRINIVASAN S
Registeration Number : 212224220105
*/
```
## activity_main.xml
```JAVA
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/rootLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp"
    android:background="#388E3C">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="PROXIMITY SENSOR TEST"
        android:textSize="24sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:gravity="center"
        android:layout_marginBottom="24dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor..."
        android:textSize="26sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:gravity="center"
        android:padding="20dp"
        android:background="#2E7D32"
        android:layout_marginBottom="20dp"/>

    <TextView
        android:id="@+id/tvDistance"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Distance: N/A"
        android:textSize="18sp"
        android:textColor="#FFFFFF"
        android:gravity="center"
        android:padding="16dp"
        android:background="#20000000"
        android:layout_marginBottom="20dp"/>

    <TextView
        android:id="@+id/tvSensorInfoHeader"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="SENSOR DETAILS"
        android:textSize="14sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="8dp"/>

    <TextView
        android:id="@+id/tvSensorInfo"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Detecting sensor..."
        android:textSize="13sp"
        android:textColor="#FFFFFF"
        android:gravity="center"
        android:padding="12dp"
        android:background="#20000000"
        android:layout_marginBottom="20dp"/>

    <TextView
        android:id="@+id/tvNote"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Cover the front sensor area near the earpiece to test proximity.\n\nGREEN = FAR | RED = NEAR"
        android:textSize="13sp"
        android:textColor="#FFFFFF"
        android:gravity="center"
        android:padding="8dp"/>

</LinearLayout>
```
## MainActivity.java
```java
package com.example.proximitysensor;

import android.content.Context;
import android.graphics.Color;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

import java.util.List;
import java.util.Locale;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    private static final String TAG = "VIVO_PROXIMITY";

    private SensorManager sensorManager;
    private Sensor proximitySensor;

    private View rootLayout;
    private TextView tvStatus;
    private TextView tvSensorInfo;
    private TextView tvDistance;

    private boolean listening = false;
    private int eventCount = 0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        rootLayout = findViewById(R.id.rootLayout);
        tvStatus = findViewById(R.id.tvStatus);
        tvSensorInfo = findViewById(R.id.tvSensorInfo);
        tvDistance = findViewById(R.id.tvDistance);

        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);

        if (sensorManager == null) {
            showUnavailable("Sensor service unavailable");
            return;
        }

        // Detect default proximity sensor
        proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);

        // Fallback sensor search
        if (proximitySensor == null) {
            List<Sensor> sensors = sensorManager.getSensorList(Sensor.TYPE_PROXIMITY);
            if (!sensors.isEmpty()) {
                proximitySensor = sensors.get(0);
            }
        }

        // Fallback search in all sensors
        if (proximitySensor == null) {
            List<Sensor> sensors = sensorManager.getSensorList(Sensor.TYPE_ALL);
            for (Sensor s : sensors) {
                if (s.getName().toLowerCase().contains("proximity") ||
                        (s.getStringType() != null && s.getStringType().toLowerCase().contains("proximity"))) {
                    proximitySensor = s;
                    break;
                }
            }
        }

        if (proximitySensor == null) {
            StringBuilder info = new StringBuilder();
            info.append("No proximity sensor found.\n\nAvailable sensors:\n");
            List<Sensor> sensors = sensorManager.getSensorList(Sensor.TYPE_ALL);
            for (Sensor sensor : sensors) {
                info.append("• ").append(sensor.getName()).append(" (Type ").append(sensor.getType()).append(")\n");
            }
            showUnavailable(info.toString());
            return;
        }

        displaySensorInformation();

        tvStatus.setText("SENSOR DETECTED");
        tvDistance.setText("Waiting for sensor event... (Hold phone to ear or cover sensor)");

        Log.d(TAG, "Sensor found: " + proximitySensor.getName() + " | MaxRange: " + proximitySensor.getMaximumRange());
    }

    private void displaySensorInformation() {
        boolean isVirtual = proximitySensor.getName().toLowerCase().contains("virtual") ||
                proximitySensor.getVendor().toLowerCase().contains("elliptic") ||
                proximitySensor.getName().toLowerCase().contains("palm");

        String info = "Name: " + proximitySensor.getName() +
                "\nVendor: " + proximitySensor.getVendor() +
                "\nType: " + proximitySensor.getType() +
                "\nMaximum Range: " + proximitySensor.getMaximumRange() + " cm" +
                (isVirtual ? "\n[Virtual / Software Proximity Sensor]" : "\n[Hardware Proximity Sensor]");

        tvSensorInfo.setText(info);
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (sensorManager != null && proximitySensor != null) {
            eventCount = 0;

            // Use SENSOR_DELAY_FASTEST to prevent Funtouch OS battery throttling
            listening = sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_FASTEST
            );

            Log.d(TAG, "Listener registered: " + listening);

            if (listening) {
                tvStatus.setText("LISTENING (READY)");
                tvDistance.setText("Cover top sensor or hold phone to ear");
            } else {
                tvStatus.setText("LISTENER REGISTRATION FAILED");
            }
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }

        listening = false;
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (proximitySensor == null || event.sensor.getType() != proximitySensor.getType()) {
            return;
        }

        if (event.values == null || event.values.length == 0) {
            return;
        }

        eventCount++;
        float distance = event.values[0];
        float maxRange = proximitySensor.getMaximumRange();

        // Robust detection supporting both Traditional Hardware Sensors (0 = near, maxRange = far)
        // and Virtual/OEM Sensors (maxRange <= 1.0 where 0 = far, > 0 = near)
        boolean near;
        if (maxRange <= 1.0f) {
            // Virtual sensor convention (Vivo/Xiaomi): 0 = far, > 0 = near
            near = distance > 0.5f;
        } else {
            // Hardware sensor convention: 0 = near, maxRange = far
            float threshold = Math.min(maxRange / 2.0f, 5.0f);
            near = (distance == 0.0f) || (distance < threshold) || (distance < maxRange && distance < 5.0f);
        }

        Log.d(TAG, "Event #" + eventCount + " | Distance: " + distance + " | MaxRange: " + maxRange + " | Near: " + near);

        if (near) {
            setNearState(distance, maxRange);
        } else {
            setFarState(distance, maxRange);
        }
    }

    private void setNearState(float distance, float maxRange) {
        tvStatus.setText("OBJECT NEAR");
        tvStatus.setBackgroundColor(Color.parseColor("#B71C1C"));
        rootLayout.setBackgroundColor(Color.parseColor("#D32F2F"));
        tvDistance.setText(String.format(Locale.US, "Raw Distance: %.2f cm\nMax Range: %.2f cm\nEvents: %d", distance, maxRange, eventCount));
    }

    private void setFarState(float distance, float maxRange) {
        tvStatus.setText("OBJECT FAR");
        tvStatus.setBackgroundColor(Color.parseColor("#2E7D32"));
        rootLayout.setBackgroundColor(Color.parseColor("#388E3C"));
        tvDistance.setText(String.format(Locale.US, "Raw Distance: %.2f cm\nMax Range: %.2f cm\nEvents: %d", distance, maxRange, eventCount));
    }

    private void showUnavailable(String message) {
        tvStatus.setText("PROXIMITY SENSOR UNAVAILABLE");
        tvStatus.setBackgroundColor(Color.DKGRAY);
        tvSensorInfo.setText(message);
        tvDistance.setText("Distance: N/A");
        rootLayout.setBackgroundColor(Color.GRAY);
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        Log.d(TAG, "Accuracy changed: " + accuracy);
    }
}
```

## OUTPUT

<img width="1917" height="1132" alt="image" src="https://github.com/user-attachments/assets/2c3f1d13-6b64-4db3-a161-1987151d2d55" />

<img width="1917" height="1145" alt="image" src="https://github.com/user-attachments/assets/4fef5e97-f831-4c70-8665-6e91ffb7808f" />


## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
