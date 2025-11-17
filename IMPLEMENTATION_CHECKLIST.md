# Implementation Checklist & File Locations

## Phase 1: Session History & Progress Dashboard (3-4 hours)

### Backend Modifications

- [ ] **lambdaSpeechToScore.py**
  - [ ] Add session result metadata to response (difficulty, timestamp, word_count)
  - Location: After line 104, before return statement
  - Add: `'session_metadata': {'difficulty': difficulty, 'timestamp': time.time()}`

- [ ] **webApp.py**
  - [ ] Add new endpoint: `/saveSession` (optional backend persistence)
  - Location: After line 54
  - Or rely on frontend IndexedDB only (recommended for MVP)

### Frontend Modifications

- [ ] **templates/main.html**
  - [ ] Add "Statistics" tab/button to header
  - Location: Around line 60 (near Score display)
  - Add modal div for statistics dashboard
  
- [ ] **static/javascript/callbacks.js**
  - [ ] Add IndexedDB initialization function
  - Location: After line 30 (after variable declarations)
  - Function: `initializeIndexedDB()`
  
  - [ ] Add session save function
  - Location: After line 150 (in getNextSample function)
  - Call: `await saveSessionResult(currentText, currentScore, sample_difficult)`
  
  - [ ] Add statistics query function
  - Location: After line 590 (bottom of file, before module end)
  - Functions: `getSessionsLastDays()`, `displayProgressChart()`, `displayStats()`

- [ ] **static/css/style-new.css**
  - [ ] Add styles for statistics modal
  - Location: After line 470 (end of media queries)
  - Add: `.stats-modal`, `.chart-container`, `.stat-row`

### Dependencies to Add
- [ ] Chart.js library (CDN link in main.html)
  - Add to line 8 (after Bootstrap): 
  ```html
  <script src="https://cdn.jsdelivr.net/npm/chart.js@3.9.1/dist/chart.min.js"></script>
  ```

---

## Phase 2: Phoneme-Level Diagnostics (3-4 hours)

### Backend Modifications

- [ ] **lambdaSpeechToScore.py**
  - [ ] Create phoneme-level alignment data structure
  - Location: Before line 94 (in lambda_handler)
  - Add function: `createPhonemeBreakdown(real_transcribed_words_ipa)`
  - Returns: List of phoneme pairs with match status and timing
  
  - [ ] Add phoneme breakdown to response
  - Location: Line 104, add to res dict:
  ```python
  'phoneme_breakdown': phoneme_breakdown_data
  ```

- [ ] **pronunciationTrainer.py**
  - [ ] Add phoneme timing information
  - Location: Around line 90
  - Enhance: `getWordLocationsFromRecordInSeconds()` to return phoneme-level timing
  - Or create new method: `getPhonemeLocationsFromRecordInSeconds()`

### Frontend Modifications

- [ ] **templates/main.html**
  - [ ] Add phoneme breakdown modal
  - Location: After line 130 (after word IPA pair display)
  - Add: `<div id="phoneme-breakdown-modal">`
  - Include: Table, problem sounds heatmap section

- [ ] **static/javascript/callbacks.js**
  - [ ] Add phoneme visualization function
  - Location: After line 235 (after generateWordModal)
  - Function: `displayPhonemeBreakdown(phonemeData)`
  
  - [ ] Parse phoneme breakdown from response
  - Location: After line 358 (after accuracy accuracy display)
  - Add: `displayPhonemeBreakdown(data.phoneme_breakdown)`
  
  - [ ] Add problem sounds heatmap
  - Location: After displayPhonemeBreakdown
  - Function: `generateProblemSoundsHeatmap(phonemeStats)`

- [ ] **static/css/style-new.css**
  - [ ] Add phoneme breakdown styles
  - Location: After line 470
  - Add: `.phoneme-table`, `.phoneme-match`, `.phoneme-mismatch`, `.heatmap-item`

---

## Phase 3: Spaced Repetition & Adaptive Practice (3-4 hours)

### Backend Modifications

- [ ] **lambdaGetSample.py**
  - [ ] Modify sampling strategy to support SRS
  - Location: Around line 45 (in lambda_handler)
  - Change: Get category parameter, add optional `review_mode` parameter
  - Add function: `calculateNextReviewDate(last_score, days_since_practice)`
  - Algorithm: See CODEBASE_ANALYSIS.md for details

### Frontend Modifications

- [ ] **static/javascript/callbacks.js**
  - [ ] Add SRS state to IndexedDB schema
  - Location: After line 30 (with other variable declarations)
  - Track per-sentence: `{sentence_id, last_score, last_practiced, next_review_date}`
  
  - [ ] Add rating UI after recording
  - Location: Around line 395 (after unblockUI in onstop handler)
  - UI: Three buttons: "Too Easy" / "Just Right" / "Challenging" / "Very Hard"
  - Call: `recordSentenceDifficulty(sentence, accuracy, rating)`
  
  - [ ] Add review mode toggle
  - Location: Around line 158 (near difficulty radio buttons)
  - Toggle: "Practice Mode" vs "Review Mode"

- [ ] **templates/main.html**
  - [ ] Add difficulty rating buttons
  - Location: After line 130 (after results display)
  - Add: `<div id="difficulty-rating">`
  
  - [ ] Add "Review Mode" toggle
  - Location: Around line 139 (near difficulty selection)
  - Add: Checkbox for "Practice sentences I'm struggling with"

---

## Phase 4: Gamification & Badges (2-3 hours)

### Frontend Modifications

- [ ] **static/javascript/callbacks.js**
  - [ ] Add achievement checking function
  - Location: After line 390 (after accuracy display)
  - Function: `checkAchievements(sessionData)`
  - Check: Perfect scores, streaks, phoneme mastery, total time
  
  - [ ] Add badge unlock notifications
  - Location: In checkAchievements
  - Function: `displayAchievementNotification(badge)`
  - Show: Toast/modal with celebration animation
  
  - [ ] Track daily streaks
  - Location: In IndexedDB schema
  - Calculate: Consecutive days with at least 1 session
  
  - [ ] Add points calculation
  - Location: In updateScore (around line 106)
  - Formula: `base_score * difficulty_multiplier * accuracy_multiplier`

- [ ] **templates/main.html**
  - [ ] Add badges/achievements section
  - Location: After line 130
  - Add: `<div id="achievements-panel">`
  - Show: Earned badges, progress to next badge
  
  - [ ] Add streak counter
  - Location: Around line 60 (near Score display)
  - Add: `<span id="streak-counter">0 days</span>`
  
  - [ ] Add daily challenge section
  - Location: Top of main content area
  - Add: `<div id="daily-challenge">`

- [ ] **static/css/style-new.css**
  - [ ] Add badge/achievement styles
  - Location: After line 470
  - Add: `.badge`, `.earned-badge`, `.locked-badge`, `.achievement-notification`

---

## Phase 5: Mobile Optimization & PWA (2-3 hours)

### Frontend Modifications

- [ ] **templates/main.html**
  - [ ] Add PWA manifest link
  - Location: Line 7 (in head)
  - Add: `<link rel="manifest" href="/static/manifest.json">`
  
  - [ ] Add service worker registration
  - Location: Before closing `</body>` tag
  - Add: 
  ```html
  <script>
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('/static/service-worker.js');
    }
  </script>
  ```

- [ ] **static/css/style-new.css**
  - [ ] Enhanced mobile media queries
  - Location: After line 361 (improve existing media query)
  - Add: Breakpoints at 375px, 480px, 768px, 1024px, 1440px
  - Fix: Button overlaps, text sizing, container widths
  - Test: iPhone SE, iPhone 12, iPad, iPad Pro

- [ ] **Create static/service-worker.js** (NEW FILE)
  - [ ] Cache strategies for offline support
  - Content: 
    - Cache HTML, CSS, JS on install
    - Cache API responses
    - Implement stale-while-revalidate strategy
    - Periodic sync for results when online
  - Size: ~100-150 lines

- [ ] **Create static/manifest.json** (NEW FILE)
  - [ ] PWA manifest
  - Content:
    ```json
    {
      "name": "AI Pronunciation Trainer",
      "short_name": "Pronunciation",
      "icons": [...],
      "start_url": "/",
      "scope": "/",
      "theme_color": "#467387",
      "background_color": "#ffffff",
      "display": "standalone"
    }
    ```

---

## Quick Wins (1-2 hours each)

### Dark Mode Toggle (1 hour)
- [ ] **static/css/style-new.css**
  - Location: After line 470
  - Add: `:root` CSS variables for colors
  - Add: `.dark-mode` class with inverted colors
  - Add: Media query: `@media (prefers-color-scheme: dark)`

- [ ] **static/javascript/callbacks.js**
  - Location: Around line 30
  - Add: `darkModeEnabled` variable
  - Add: `toggleDarkMode()` function
  - Storage: Save preference in localStorage

- [ ] **templates/main.html**
  - Location: Around line 60
  - Add: Dark mode toggle button near language selector

### Settings Panel (1 hour)
- [ ] **templates/main.html**
  - Location: Add new tab/modal for settings
  - Options:
    - [ ] Sound effects on/off
    - [ ] Playback speed (0.5x - 2x)
    - [ ] IPA detail level (basic/advanced)
    - [ ] Theme preference

- [ ] **static/javascript/callbacks.js**
  - Location: Around line 40
  - Add: `userSettings` object
  - Functions: `saveSettings()`, `loadSettings()`, `applySetting(key, value)`

### Keyboard Shortcuts (1 hour)
- [ ] **static/javascript/callbacks.js**
  - Location: Around line 300 (add event listener)
  - Add: `document.addEventListener('keydown', handleKeyboardShortcut)`
  - Shortcuts:
    - [ ] Space: Record/stop
    - [ ] G: Get next sample
    - [ ] P: Play current sentence
    - [ ] R: Play recording
    - [ ] 1-4: Select difficulty
    - [ ] D: Toggle dark mode
    - [ ] S: Show statistics

### Favorite Sentences (1 hour)
- [ ] **static/javascript/callbacks.js**
  - Location: Around line 30
  - Add: `favorites` set to store favorite sentences
  - Add: `toggleFavorite(sentence)` function
  - Storage: Save in localStorage
  
- [ ] **templates/main.html**
  - Location: Around line 115 (next button area)
  - Add: Heart/star icon to bookmark sentence
  - Add: "My Favorites" view to filter saved sentences

---

## Testing Checklist

### Unit Tests to Add
- [ ] **unitTests.py** (expand from 8 tests)
  - [ ] Test IndexedDB persistence (mock)
  - [ ] Test SRS algorithm calculations
  - [ ] Test phoneme breakdown generation
  - [ ] Test achievement detection logic
  - [ ] Test service worker cache strategies

### Manual Testing
- [ ] **Desktop Testing**
  - [ ] Chrome (all features)
  - [ ] Firefox (all features)
  - [ ] Safari (audio recording, PWA)
  - [ ] Edge (all features)

- [ ] **Mobile Testing**
  - [ ] iPhone SE (375px)
  - [ ] iPhone 12 (390px)
  - [ ] iPad (768px)
  - [ ] iPad Pro (1024px)
  - [ ] Android Chrome
  - [ ] Android Safari

- [ ] **Offline Testing**
  - [ ] Service worker caching
  - [ ] Record offline, sync online
  - [ ] Load cached sentences offline

- [ ] **Performance Testing**
  - [ ] Page load time < 2s
  - [ ] IndexedDB query < 100ms
  - [ ] Chart rendering < 500ms

---

## Known Issues & TODO

- [ ] **callbacks.js line 498: TODO - Check if fallback is correct**
  - [ ] Verify speech synthesis fallback for unsupported languages
  - [ ] Add test case
  - [ ] Document expected behavior

---

## Files to Create/Modify Summary

### New Files (3)
1. `static/service-worker.js` - Offline support
2. `static/manifest.json` - PWA configuration
3. `CODEBASE_ANALYSIS.md` - Documentation

### Modified Files (4)
1. `templates/main.html` - UI for all 5 features
2. `static/javascript/callbacks.js` - Logic for all 5 features  
3. `static/css/style-new.css` - Styles for all 5 features
4. `lambdaSpeechToScore.py` - Phoneme breakdown data

### Optional Backend Files (2)
1. `lambdaGetSample.py` - SRS algorithm (recommended)
2. `webApp.py` - New `/saveSession` endpoint (optional)

---

## Estimated Time Breakdown

| Phase | Duration | Priority |
|-------|----------|----------|
| Session History | 3-4h | Critical |
| Phoneme Diagnostics | 3-4h | High |
| Spaced Repetition | 3-4h | High |
| Gamification | 2-3h | Medium |
| Mobile/PWA | 2-3h | Medium |
| Quick Wins | 8-10h | Low-Medium |
| Testing & Polish | 4-5h | High |
| **TOTAL** | **28-36h** | ~1 week |

---

## Success Criteria

- [ ] Users can see progress trends (30% → 50% DAU increase)
- [ ] Phoneme-level feedback available for all attempts
- [ ] SRS algorithm suggesting reviews for weak areas
- [ ] Badges and streaks visible to users
- [ ] Mobile UI responsive at all breakpoints
- [ ] Offline mode works with cached data
- [ ] No regressions in existing tests
- [ ] Performance metrics met (load time, API latency)

