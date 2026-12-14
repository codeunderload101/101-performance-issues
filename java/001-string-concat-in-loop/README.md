# Issue 001 - String Concatenation in Loop

**Symptom:** p90 850ms, high CPU, GC spikes
**Root Cause:** `String + String` creates new object every loop
**Fix:** Use StringBuilder
**Result:** p90 850ms -> 210ms

### Before
String s = "";
for(int i=0; i<10000; i++){ s += i; }

### After
StringBuilder sb = new StringBuilder();
for(int i=0; i<10000; i++){ sb.append(i); }
