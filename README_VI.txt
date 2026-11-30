MEOW GAMES SPEED RUN - ANDROID PROJECT

Cau hinh:
- Minimum SDK: Android 7.0 (API 24)
- Target SDK: 35
- Application ID: com.meowgames.speedrun
- Version: 1.0
- Game HTML duoc dong goi tai app/src/main/assets/index.html
- WebView bat JavaScript va DOM Storage de game luu tien trinh.

Luu y ket noi:
HTML goc dang tai Tailwind CSS tu cdn.tailwindcss.com va font tu fonts.googleapis.com.
Vi vay APK can Internet khi tai game lan dau/de hien thi day du giao dien va font. Phan HTML/gameplay nam trong APK.

Cach tao APK:
1. Cai Android Studio (ban co Android SDK 35 va JDK 17).
2. Mo thu muc MeowGamesSpeedRun bang Android Studio.
3. Cho Gradle dong bo va cai Android SDK Platform 35 neu duoc hoi.
4. Chon Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug nam tai app/build/outputs/apk/debug/app-debug.apk.

Co the tao ban release ky so trong Build > Generate Signed Bundle / APK.
