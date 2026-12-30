# AI Smart Auto Clicker — Starter Project

यह शुरुआती Android/Kotlin project है। इसमें:
- Hindi-friendly मुख्य स्क्रीन, चार target tiles और ON/OFF control
- Floating overlay bubble और चार draggable target icons
- Icon size, icon visibility और floating bar visibility के लिए settings
- Accessibility gesture service का आधार
- GitHub Actions workflow जो debug APK बनाकर artifact अपलोड करता है

## अभी क्या पूरा नहीं है
यह अभी **symbol-detection वाला पूर्ण auto-clicker नहीं है**। स्क्रीन पर Cross/CLOSE/अंगूर/आम की विश्वसनीय पहचान, target-region capture, calibration और detection-triggered click अगला विकास चरण है। इस starter build में drag/drop पर चुनी गई जगह सेव होती है, लेकिन detection loop चालू नहीं है। App को किसी गेम में इस्तेमाल करने से पहले Android overlay और accessibility permissions की जरूरत होगी।

## APK बनाना
GitHub पर project push करें। Actions → Build Android APK → सफल run → Artifacts में `AI-Smart-Auto-Clicker-debug` डाउनलोड करें। APK artifact के अंदर होगा।

## तकनीकी जानकारी
- Kotlin, Android Gradle Plugin 8.9.2, Gradle 8.11.1
- minSdk 26, compileSdk 35
- Debug APK only; अभी Play Store release/signing configuration नहीं है।
