# Blueprint: Journal & Wellness App

## Overview
A beautiful, modern journal and wellness application built with Flutter. The app provides users with a way to track their daily reflections, set intentions, and visualize their emotional well-being through an intuitive and aesthetically pleasing interface.

## Features & Design
### Style & Aesthetic
- **Modern & Clean:** High use of whitespace, rounded corners, and soft shadows.
- **Vibrant Palette:** A mix of warm yellows, soft pinks, purples, and calming greens/browns.
- **Typography:** Expressive and clean sans-serif typography using Google Fonts (Roboto/Open Sans).
- **Interactivity:** Soft "glow" shadows and interactive elements.

### Screen 1: Home
- **Personalized Greeting:** Greeting with user profile.
- **Weekly Calendar:** Horizontal calendar for quick date navigation.
- **Daily Reflection Cards:** Large, prominent cards for the main journal entry.
- **Quick Journaling:** horizontal list of categorized reflection prompts (Pause & Reflect, Set Intentions, etc.).
- **Bottom Navigation:** Fixed bottom bar with Home, Explore, Quick Add (+), Journey, and Profile.

### Screen 2: Journal Details / Analytics
- **Summary Stats:** Large display of journal streaks or counts.
- **Emotional Analytics:** A visual bar chart showing the distribution of core emotions (Happy, Sad, Calm, Anxious).
- **Direct Action:** Large, clear "Create a New Journal" button.

## Implementation Plan
1. **Theming:** Define the `ThemeData` with Material 3, custom `ColorScheme`, and `TextTheme`.
2. **Architecture:**
   - **Models:** Simple `JournalEntry` and `EmotionData` models.
   - **State Management:** Use `Provider` for managing the theme mode and simple app state.
   - **Navigation:** Implement `GoRouter` for switching between Home and Journal Details.
3. **UI Components:**
   - Custom `CalendarStrip` widget.
   - `JournalCard` and `QuickJournalCard` components.
   - `EmotionChart` component for the analytics view.
   - Custom `BottomNavBar` with an elevated FAB.
4. **Screens Implementation:**
   - Implement `HomeScreen`.
   - Implement `JournalDetailScreen`.
5. **Final Validation:**
   - Verify layout and spacing against the reference image.
   - Ensure responsive behavior on different screen sizes.
