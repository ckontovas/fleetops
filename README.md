# FLEETOPS — Multiplayer Ship Management Simulation

A static classroom game designed for a lecturer plus 20–40 students (and more, subject to the Supabase project's Realtime limits). The lecturer creates a session; students join with an eight-character code and vote individually within their teams. The lecturer closes each round and the team majority determines the official decision.

## Files

- `index.html` — game application
- `config.js` — Supabase project URL and public anon/publishable key

## 1. Create the free Supabase project

1. Go to https://supabase.com/ and create a project.
2. In the Supabase dashboard, open **Project Settings → API** (the exact navigation may vary).
3. Copy the **Project URL**.
4. Copy the **anon / publishable key**.
5. Edit `config.js` and replace the two placeholder values.

**Never use the `service_role` / secret key in browser code or commit it to GitHub.** The anon/publishable key is intended for client-side use. This game uses Supabase Realtime Broadcast channels and does not create database tables or store student records in Supabase.

## 2. Realtime configuration

The app uses public Realtime Broadcast channels with a random eight-character session code. It does not need SQL tables or database policies.

In Supabase, check **Project Settings → Realtime** (or the Realtime settings page) and ensure Realtime is enabled and public channels are allowed. Supabase project defaults and dashboard labels can change, so check the current Supabase documentation if the menu differs:
https://supabase.com/docs/guides/realtime

The app is designed for a normal seminar group (20–40 devices). Check the current Realtime connection and message-rate quotas for your Supabase plan before a large event:
https://supabase.com/pricing

## 3. Deploy to GitHub Pages

1. Create a new GitHub repository, for example `fleetops`.
2. Upload **both** `index.html` and `config.js` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The URL will normally be:
   `https://YOUR-GITHUB-USERNAME.github.io/fleetops/`
7. Open the URL on a phone and a laptop to test it before class.

If using an existing repository, upload these files into a folder such as `/fleetops/`; enable Pages for that repository and use the corresponding folder URL, or make `fleetops` its own repository.

## 4. Run the class

1. Open the deployed URL on the lecturer's laptop and choose **Create lecturer session**.
2. Enter team names and create the session.
3. Project the eight-character code.
4. Students open the same URL, choose **Join a session**, enter the code, their display name and team.
5. Students discuss each case in their teams and submit individual votes.
6. The lecturer watches participation and votes, then clicks **Close voting & reveal results**.
7. The most popular option within each team becomes its official decision. In a tie, the game uses the option with the higher governance score as the tie-break.
8. Click **Open next decision** to continue. The final round produces a leaderboard.

## Important operating notes

- Keep the lecturer's browser tab open throughout the session. It is the live session authority.
- Broadcast data is transient. If the lecturer closes/reloads the tab, the live session is lost. Create a new session if that happens.
- Student display names, team assignments and votes are visible to the lecturer and other connected participants in that session. Use first names or initials; do not collect sensitive personal data.
- This is a teaching simulation. All company names, prices, cost estimates, service levels and events are fictional and illustrative.
- GitHub Pages is static hosting; Supabase provides the real-time communication layer.
- A student joining after the lecturer has created the session can join by entering the code. The lecturer's tab will broadcast updated state when a join request is received.

## Troubleshooting

- **“Supabase is not configured”**: check that `config.js` is beside `index.html`, the placeholders have been replaced, and the site has been redeployed.
- **Students cannot connect**: check the Project URL/key, Supabase Realtime availability and that public Broadcast channels are permitted.
- **Wrong team or name**: rejoin using the correct team. The lecturer can see the connected roster.
- **Session disappears**: the lecturer tab was closed/reloaded or the browser lost the session. Start a new session.
- **Test before class**: create a test session, join from at least two phones/laptops and cast votes before sharing the link with students.
