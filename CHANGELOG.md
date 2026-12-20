# Changelog

## [v1.1.0] — African Celebrities, Party Mix & Offline Guest Play

### Highlights
- **African Celebrities Deck:** Replaced the *Legends (Athletes & Icons)* deck with **56 celebrities from across Africa** spanning music, film, comedy, sports, and culture (*Burna Boy, Tyla, Lupita Nyong'o, Trevor Noah, Mohamed Salah, Didier Drogba, Nelson Mandela*, and more).
- **Party Mix & Unseen-First Shuffle:** Added the combined **336-word Party Mix** deck with session memory prioritizing unseen cards first across consecutive matches.
- **Guest Offline Play:** Added **Play Offline as Guest** so friends can jump straight into matches without signing in, while keeping Cloud Firestore leaderboard sync gated behind Google Sign-In.
- **Mode Cues, Pass Rules & Timer Pulse:** Added active-card mode banners, configurable **Tilt Sensitivity** (*Gentle*, *Standard*, *Firm*), **Passes Per Turn** (*Unlimited*, *3 Max*, *5 Max*), optional **Pass Penalty (-1 pt)**, and an animated final-5-second timer pulse.
- **Match Finale Upgrades:** Added Android share sheet export for final standings and a quick **Switch Deck** button.
- **CI Build Resilience:** Conditional debug signing fallback and `default_web_client_id` safety fallback so GitHub Actions builds succeed cleanly even when `debug.keystore` or `google-services.json` are absent.

## [v1.0.0] — Initial Public Release

### Highlights
- **3 Play Modes:** *Describe*, *Tilt* (accelerometer forehead tilt + touch pads), and *Act Out* (silent charades).
- **6 Curated Decks (336 Words Total):** 56 unique prompts in each deck — *Everyday Life*, *Kenyan Table*, *Places & Landmarks*, *Athletes & Icons*, *Act It Out*, and *Wildlife & Nature*.
- **Customizable Team Matches:** Play solo or with up to 6 named teams, configurable round timers (10s–300s) and round counts (1–5), optional card clues, sound effects, and haptics.
- **Uninterrupted Landscape Gameplay:** Keeps the screen awake during active rounds with bold high-contrast cards, `PASS` / `GOT IT!` controls, and post-round card review.
- **Google Sign-In & Cloud Leaderboard:** Sync scores and view match history via Firebase Authentication and Cloud Firestore.
- **Custom Branding & Icon:** Dark matte charcoal and golden-amber **GuessUp! Party Game** theme and adaptive launcher icon.
