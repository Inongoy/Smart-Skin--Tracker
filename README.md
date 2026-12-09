# Smart Skin Tracker

A mobile and web app for tracking skin over time. You take or upload a face photo, the app shows four skin metrics, gives routine suggestions, and keeps a history with charts.

**Important:** the analysis is simulated. The scan function waits two seconds and then generates random numbers. It does not look at the photo. The app around it (camera, storage, charts, suggestions) works, but real image analysis still has to be added.

## Why I built it

I wanted to build a full app flow for a skincare tracker: capture, results, history and suggestions. I built the interface and data handling first. Real computer vision comes later.

My earlier version of this README described a Python and OpenCV app with a Flask dashboard. That is not what is in this repo. This repo is a React Native app, and I have rewritten the README to match it.

## Features

- Take a photo with the camera or pick one from the photo library
- A scan produces four values: acne count, whitehead count, hyperpigmentation level (0 to 100) and redness level (0 to 100). These are random for now
- Each metric gets a color and a label such as Low, Moderate or High
- Routine suggestions from simple rules on the latest scan, for example a salicylic acid cleanser when the acne count is above 5
- A Progress tab with a chart for each metric and a scan history where you can delete scans
- Scans are saved on the device with AsyncStorage

## Built with

TypeScript, React Native 0.81, Expo SDK 54 and Expo Router. Other libraries include expo-image-picker and `@react-native-async-storage/async-storage`. The project was generated with a template called "Natively", so the package name is `Natively`.

## Getting started

### Requirements

- Node.js and npm
- The Expo Go app on a phone, or an Android or iOS simulator

I did not pin a Node version, and I have not run the install on a clean machine.

### Install and run

```bash
git clone https://github.com/Inongoy/Smart-Skin--Tracker.git
cd Smart-Skin--Tracker
npm install
npx expo start
```

The npm scripts in `package.json` are `dev`, `android`, `ios`, `web`, `build:web`, `build:android` and `lint`. They set `EXPO_NO_TELEMETRY=1` in front of the command, which works in bash but not in Windows cmd or PowerShell. On Windows, run `npx expo start` directly.

## Usage

1. On the Home tab, tap Take Scan or Upload Photo.
2. Wait for the simulated analysis to finish.
3. Read the metrics and suggestions.
4. Open the Progress tab for charts and history, and delete scans there if you want.

## Known issues and next steps

- Replace the simulated analysis in `utils/imageAnalysis.ts` with real image analysis
- The suggestions are fixed rules, not personalized advice, and are not medical advice
- No tests
- `app.json` still has the placeholder name `Project`

## Project structure

```
app/         screens (Home and Progress tabs) and layouts
components/  metric cards, charts, tab bar and other UI pieces
hooks/       useSkinData: storage, history and suggestion rules
utils/       simulated image analysis and metric helpers
types/       TypeScript types for scans and suggestions
```

## Author

Innocent Ngoy. GitHub: https://github.com/Inongoy
