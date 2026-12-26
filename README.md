name: Build GUJJAR'S PAY Android APK

on:
  workflow_dispatch:
  push:
    branches: [main, master]

jobs:
  build-apk:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 22
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 10

      - name: Setup Java 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Install dependencies
        run: pnpm install --no-frozen-lockfile

      - name: Build web app
        env:
          VITE_API_URL: ${{ vars.VITE_API_URL || '' }}
        run: pnpm build

      - name: Add and sync Capacitor Android
        run: |
          if [ ! -d "android" ]; then
            npx cap add android
          fi
          npx cap sync android

      - name: Install launcher icons
        run: |
          for res in mdpi hdpi xhdpi xxhdpi xxxhdpi; do
            mkdir -p "android/app/src/main/res/mipmap-$res"
            cp public/icons/icon-192.png "android/app/src/main/res/mipmap-$res/ic_launcher.png"
            cp public/icons/maskable-512.png "android/app/src/main/res/mipmap-$res/ic_launcher_round.png"
          done

      - name: Build Debug APK
        working-directory: android
        run: ./gradlew assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: gujjars-pay-debug-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
