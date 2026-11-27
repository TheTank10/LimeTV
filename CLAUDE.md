# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

LimeTV is an Expo/React Native streaming app (React Native 0.88, React 19, Expo SDK 58, TypeScript) that browses movies/TV shows via TMDB and resolves streams through FebBox and MovieBoxPro backends. It ships as a native iOS/Android app (dev client) and as a web player on GitHub Pages.

## Common commands

```bash
npm start            # expo start (Expo Go / dev client)
npm run android      # start on Android
npm run ios          # start on iOS
npm run web          # expo start --web
npm run proxy        # node dev-proxy.js (Node dev proxy for Expo Go iOS HEVC patching)
npm run lint         # eslint with @typescript-eslint, react, import/order
npm run lint:fix     # eslint --fix
```

Type checking: `npx tsc --noEmit` (tsconfig uses `esModuleInterop`, `moduleResolution: bundler`, `customConditions: ["react-native"]`, strict mode).

There is **no test framework installed** (no vitest/jest) and no test scripts. When adding code, match existing style; verify with lint + tsc rather than tests.

Lint rules of note: `@typescript-eslint/no-explicit-any` is `warn`; `import/order` groups are `builtin, external, internal, parent, sibling, type` with newlines between; `src/types` may not import from other folders (`import/no-restricted-paths`); `no-console` is off.

iOS builds run in GitHub Actions (`.github/workflows/build.yml`): `npm install --legacy-peer-deps`, `npx expo prebuild --platform ios --clean`, `pod install`, `xcodebuild build ... -sdk iphoneos`. Web (`web/`) deploys to GitHub Pages via `.github/workflows/deploy-pages.yml` on changes to `web/**`.

Native folders (`ios/`, `android/`) and `bs/` are gitignored and generated locally; do not commit them.

## Architecture

**Entry**: `index.ts` → `registerRootComponent(App)`. `App.tsx` sets up a native stack navigator (`Home`, `Detail`, `Player` as full-screen modal, `Settings`) with deep-linking prefixes `limetv://` plus `expo-linking` web URL, and mounts the global `FebBoxResolverModal` (WebView-based Cloudflare resolver for FebBox share keys).

**Screens** (`src/screens/`): `HomeScreen` (hero + category rows + search + tab filter all/movie/tv), `DetailScreen` (details, cast, episodes, seasons, trailers, similar, share link), `PlayerScreen` (expo-video playback, subtitles, continue-watching, casting), `SettingScreen` (FebBox tokens, subtitle languages/styles, server picker, 4K toggle, MovieBoxPro-for-movies toggle).

**Hooks** (`src/hooks/`, barrel at `src/hooks/index.ts`) are organized by domain: `Home` (`useContentLoader`, `useSearch`, `useDebounce`, `useScrollAnimation`), `Detail` (`useContentDetails`, `useSeasonData`, `useSubtitlePreferences`, `useShareKey`, `useStreamFetcher`), `Settings` (`useFebBoxTokens`, `useSubtitleLanguages`, `useFebBoxServer`, `useFebBox4K`, `useMovieBoxPro`), `Shared` (`useSubtitleStyling`, `useContinueWatching`).

**Services** (`src/services/`): `tmdb.ts` (axios client with Bearer TMDB key, cache-buster `_cb` param, identity Accept-Encoding to avoid CloudFront gzip issues; also exposes `getImdbId`, `getMovieTitle`), `febbox.ts` (token validation, stream resolution, `febboxResolverManager` single-task queue), `movieboxpro.ts` (AOneRoom/MovieBox ecosystem API with HMAC secret key and host pool), `streamProxy.ts` (iOS URL rewriting: native Swift proxy in IPA/Dev Client, Node dev-proxy `http://<dev-machine>:8080` in Expo Go, passthrough on Android), `opensubtitles.ts`, `cast.ts`.

**Constants** (`src/constants/`): `config.ts` (TMDB API key, base URLs, image URLs, `ITEMS_PER_CATEGORY = 10`, search debounce), `endpoints.ts` (TMDB route map by media type with hero/priority/lazy categories), `theme.ts` (`COLORS`, `SPACING`, `FONT_SIZES`, `BORDER_RADIUS`, `SHADOWS`), `languages.ts`, `index.ts` barrel.

**Types** (`src/types/index.ts`): `Movie`, `Category`, `MediaType`, `RootStackParamList` (navigation param types), detail types (`MovieDetails`, `TVDetails`, `CastMember`, `Episode`, `SeasonDetails`, `ContentDetails`), `ContinueWatchingItem`, `TokenState`, `SubtitleLanguage`. Rule: `src/types` must not import from non-types folders.

**State**: `@react-native-async-storage/async-storage` keys: `@febbox_tokens`, `@febbox_server`, `@febbox_4k_enabled`, `@continue_watching`, `@mylist_updated`, `MOVIEBOXPRO_MOVIES_STORAGE_KEY`.

**Platform-specific streaming flow**: `useStreamFetcher` picks FebBox (TV) or FebBox/MovieBoxPro (movies, per user setting) → returns `streamUrl` (+ optional `rawStreamUrl`) → `PlayerScreen` calls `getPlayableStreamUrl` from `streamProxy.ts` → on iOS rewrites through the proxy (patches `hev1`→`hvc1` FourCC in the moov atom so AVPlayer can play HEVC). The Node dev proxy (`dev-proxy.js`) runs locally on port 8080 for Expo Go; production/IPA use the on-device Swift proxy (`modules/stream-proxy`).

**Web**: `web/index.html` (app landing with deep-link generation `limetv://detail?id=...`) and `web/player.html` (hls.js player with entry-code screen). Deployed to GitHub Pages independently of the native app.

**Python reverse-engineering scripts** (`bs/MovieBoxPro.py`, `bs/4khdhub.py`) are gitignored reference tooling for the MovieBoxPro API — not part of the RN app.

## When editing

- Prefer editing existing files in place; don't scaffold new patterns without checking `src/hooks`, `src/services`, `src/components` first.
- TMDB API key lives in `src/constants/config.ts` — treat as committed secret; don't rotate without updating all consumers.
- Adding a screen: register it in `App.tsx` stack + `RootStackParamList` in `src/types/index.ts` + add the screen file under `src/screens/`.
- Run `npm run lint` and `npx tsc --noEmit` before considering a change complete.
