# Phase 1: Setup - Medical Shop App

This plan outlines the first phase of the Medical Shop App implementation, as detailed in your `sample.md` document. The focus of this phase is on initializing the Flutter project and setting up the foundational architecture.

## Proposed Changes

### Project Initialization
- Create a new Flutter project named `medical_shop_app` in the current directory (`d:\pg\124 medical\`).

### Dependencies Setup
- Add essential packages to `pubspec.yaml`:
  - State Management: `flutter_bloc`, `equatable`
  - Routing: `go_router`
  - PDF Generation: `pdf`, `printing`
  - Firebase: `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage` (Note: Firebase CLI setup will be required for full configuration).
  - UI Utilities: `google_fonts`

### Folder Structure & Clean Architecture
- Scaffold the `lib/` directory exactly as specified in the project structure:
  ```
  lib/
  ├── core/
  │   ├── utils/
  │   │   └── prescription_validator.dart
  │   ├── constants/
  │   │   └── prescription_types.dart
  │   ├── theme/
  │   │   └── app_theme.dart
  │   └── router/
  │       └── app_router.dart
  ├── features/
  │   ├── auth/
  │   ├── catalog/
  │   ├── cart/
  │   ├── orders/
  │   ├── admin/
  │   ├── invoice/
  │   └── prescription/
  │       ├── bloc/
  │       ├── models/
  │       ├── repositories/
  │       ├── widgets/
  │       └── screens/
  └── main.dart
  ```

### Base Configuration Files

#### [NEW] `lib/core/theme/app_theme.dart`
- Create the base light and dark themes using modern Material 3 design principles.

#### [NEW] `lib/core/router/app_router.dart`
- Initialize `go_router` with a basic shell routing setup for the app.

#### [MODIFY] `lib/main.dart`
- Update the main entry point to initialize Firebase (placeholder) and utilize `go_router` and the custom `AppTheme`.

## Open Questions

> [!IMPORTANT]
> 1. **Firebase Configuration:** Do you want me to run `flutterfire configure` to set up the actual Firebase project now, or just add the dependencies for now? If so, please provide the existing Firebase project ID, or let me know if you'll create it.
> 2. **State Management:** You mentioned `flutter_bloc` for state management. Are you comfortable with me using `freezed` for states/events, or do you prefer standard `equatable` classes?
> 3. **Directory Name:** The project name will be `medical_shop_app` (Flutter packages must be snake_case). Is this acceptable?

## User Review Required

> [!NOTE]
> Please review the proposed folder structure and initial dependencies. Once approved, I will run the flutter create commands and scaffold the Clean Architecture foundation.

## Verification Plan
1. Ensure `flutter create` runs successfully.
2. Verify that all directories and placeholder files are created.
3. Ensure the project builds successfully for Chrome/Android (`flutter build web` or `flutter build apk`) without any baseline errors.
