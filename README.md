# 🚗 Vehicle Tracker APK
## Number Plate Scanner → LAN Excel Auto-Update

---

## APP KYA KARTA HAI?

1. **Camera kholta hai** → Number plate ka photo khichta hai
2. **OCR (AI)** → Automatically plate number padhta hai
3. **Excel update** → LAN/Network Drive ki Excel file mein row add karta hai:
   - Plate Number | Date | Time
4. **Local backup** → Phone mein bhi data save hota hai (offline ke liye)

---

## EXCEL SHEET FORMAT

App automatically yeh columns banata hai:

| S.No | Plate Number | Date | Time |
|------|-------------|------|------|
| 1 | MH 12 AB 1234 | 18/06/2025 | 10:30:45 |
| 2 | DL 01 CD 5678 | 18/06/2025 | 11:15:22 |

---

## ANDROID STUDIO MEIN BUILD KAISE KAREIN

### Step 1: Requirements
- Android Studio (latest version) install karein
- JDK 11 ya usse zyada chahiye
- Android device (Android 7.0+)

### Step 2: Project Open Karein
1. Android Studio kholo
2. **File → Open** → `VehicleTracker` folder select karo
3. Gradle sync ka wait karo (internet chahiye - dependencies download hogi)

### Step 3: Build APK
1. Menu mein **Build → Build Bundle(s)/APK(s) → Build APK(s)**
2. Wait karo... APK banega at:
   `app/build/outputs/apk/debug/app-debug.apk`
3. **"locate"** click karo APK dhundhne ke liye

### Step 4: Phone pe Install
- APK file phone mein transfer karo (USB/WhatsApp)
- Phone Settings → Security → **"Unknown Sources"** ON karo
- APK file tap karke install karo

---

## NETWORK PATH KAISE SET KAREIN (IMPORTANT!)

App install karne ke baad:

1. App kholo
2. Top-right mein **⚙ Settings** tap karo
3. **Network Drive Path** field mein apna path daalo:

### Path Format Examples:
```
\\192.168.1.100\SharedDrive\vehicles.xlsx
\\SERVERNAME\Shared\vehicle_log.xlsx
smb://192.168.1.100/SharedFolder/vehicles.xlsx
```

4. Agar network password-protected hai:
   - Username: `DOMAIN\username` ya sirf `username`
   - Password: network password
5. **Save Settings** tap karo

### Network Path Kaise Pata Karein?
- Windows PC mein: `Win + R` → `\\192.168.x.x` type karo
- Ya IT department se poochho: **Server IP** aur **Share folder name**

---

## APP USE KARNA

1. **📷 CAPTURE PLATE** button dabao
2. Camera khulega → Number plate ka photo khicho
3. App automatically plate number padhega (OCR)
4. Plate number check karo → agar galat ho to manually edit karo
5. **✅ SAVE TO EXCEL** dabao
6. Done! Excel mein automatically entry ho jayegi

---

## TROUBLESHOOTING

| Problem | Solution |
|---------|----------|
| Network error aaye | Phone aur server same WiFi/LAN par hona chahiye |
| OCR galat padhe | Manually edit karke save karo |
| Excel file nahi mili | Pehli baar app khud file banata hai (path valid ho) |
| Permission denied | Network share ka read+write access chahiye |
| Plate detect nahi hua | Acchi roshni mein, seedha photo khicho |

---

## DEPENDENCIES USED

| Library | Kaam |
|---------|------|
| ML Kit Text Recognition | OCR - plate number padhna |
| Apache POI | Excel .xlsx read/write |
| JCIFS-NG | SMB/LAN network share access |
| AndroidX | UI components |

---

## ZARURI NOTES

- Phone aur Excel server **same network (LAN/WiFi)** par hone chahiye
- Excel file ka extension **.xlsx** hona chahiye (.xls nahi)
- App pehli baar khud **header row** banata hai
- Agar network nahi mila to data **locally phone mein save** hota hai
- History screen mein saare scans dekh sakte ho

---

## SUPPORT

Koi problem ho to `ExcelUploader.java` mein SMB credentials set karo:
```java
// Add credentials in ExcelUploader.java
NtlmPasswordAuthenticator auth = 
    new NtlmPasswordAuthenticator("domain", "username", "password");
```
