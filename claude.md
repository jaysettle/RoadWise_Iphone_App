# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RoadWise is a native iOS app that narrates interesting facts about your surroundings as you drive. It uses GPS tracking to discover points of interest ahead of you and speaks them via text-to-speech. This is the iOS port of the web-based RoadWise app.

## Build Commands

```bash
# Build from command line
xcodebuild -project RoadWise.xcodeproj -scheme RoadWise -sdk iphonesimulator build

# Run tests
xcodebuild -project RoadWise.xcodeproj -scheme RoadWise -sdk iphonesimulator test

# Clean build
xcodebuild -project RoadWise.xcodeproj -scheme RoadWise clean
```

Or open `RoadWise.xcodeproj` in Xcode and use Cmd+B to build, Cmd+R to run, Cmd+U to test.

## Architecture

### Core Files

| File | Purpose |
|------|---------|
| `RoadWiseApp.swift` | App entry point, creates main window with ContentView |
| `ContentView.swift` | Main UI with MapKit map, speed display, and fact button |
| `LocationManager.swift` | GPS tracking via CLLocationManager, calculates speed/heading |
| `ClaudeService.swift` | API client for Claude via Tailscale proxy, handles fact prompts |

### Data Flow

1. **LocationManager** watches GPS position, publishes `location`, `speedMPH`, `heading`
2. **ContentView** observes location and auto-centers map when `autoCenter` is enabled
3. User taps "Get Fun Fact" button → **ClaudeService** sends prompt with GPS context
4. Claude returns fact with metadata (city, place, coordinates, summary)
5. Fact is parsed into `RoadWiseFact`, added to map as `FactMarker`, spoken via `AVSpeechSynthesizer`

### Key Types

- `RoadWiseFact` - Parsed fact with text, nearestCity, referencePlace, coordinates, summary
- `FactMarker` - Map annotation with coordinate, fact reference, and isCurrent flag
- `ClaudeResponse`/`ContentBlock` - Codable models for Claude API response

## Backend Dependency

The app connects to a Claude API proxy running on jasLinux server via Tailscale:

```
https://jaslinux.tail23d264.ts.net/claude-proxy/v1/messages
```

This proxy must be running for fact fetching to work. The proxy configuration and troubleshooting info is in `claude.md` (the web app's documentation file).

## Anti-Repetition System

`ClaudeService` tracks up to 30 fact summaries in `factHistory` to prevent Claude from repeating similar topics during a drive session. The history is sent with each prompt as "Previously used topics".

## iOS Requirements

- iOS 16+ (uses older Map API for compatibility)
- Location permission: `NSLocationWhenInUseUsageDescription` in Info.plist
- No background location updates (foreground only)
