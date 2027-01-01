# stevenmtikas.github.io

The developer website for Steven Tikas's games, served by GitHub Pages at
<https://stevenmtikas.github.io>. It's the "Website" on the Google Play listings.

| File | Why it's here |
|------|---------------|
| `app-ads.txt` | AdMob checks it at the root of the developer website, so only Google sells ads in these games under this publisher ID. Each line comes from AdMob → Apps → app-ads.txt. |
| `political-race/privacy.html` | Political Race's privacy policy, the URL given in Play Console and the AdMob consent message. A copy of `Political_Race/public/privacy.html`. |
| `hold-the-floor/privacy.html` | Hold the Floor's privacy policy, for its Play listing. Made from `Hold_the_Floor/public/privacy.html` by `npm run privacy:site` there, which fills in the contact address; don't edit it here. |
| `hold-the-floor/terms.html` | Hold the Floor's terms of service, made the same way from `Hold_the_Floor/public/terms.html`. |
| `hold-the-floor/privacy-es.html`, `hold-the-floor/terms-es.html` | The same two pages in Spanish, made the same way. |
| `ballot-bus/privacy.html`, `ballot-bus/privacy-es.html` | Ballot Bus's privacy policy, in English and Spanish, made from `Ballot_Bus/public/` by `npm run privacy:site` there. |
| `index.html` | A short page listing the games. |
| `.nojekyll` | Serve the files as they are, without Jekyll. |

When a game's `public/privacy.html` changes, copy it here and push before the build that needs it
ships. A new game gets its own folder (for example `campaign-tycoon/privacy.html`) and a card in
`index.html`. All games share the one `app-ads.txt`, since they share an AdMob publisher ID.
