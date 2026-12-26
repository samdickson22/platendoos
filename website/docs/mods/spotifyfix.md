# spotifyfix

Stops Spotify playlists from endlessly reloading themselves, and fixes a freeze that could stall every Spotify
download until you force quit rekordbox.

<ModInfo name="spotifyfix" group="Spotify" />

Turn it off with `spotifyfix=0` (restart).

::: details How it works
- **Reloading playlists.** Spotify reports a revision id that flips between two values for a playlist that hasn't
  changed. rekordbox then throws the track list away and loads it again, over and over. The mod treats those as
  unchanged; real changes still come in with the normal refreshes.
- **Download freeze.** A new Spotify token arriving while a playlist refreshes could deadlock rekordbox's Spotify
  client. The mod hands the token over so the two no longer wait for each other.
- **Loading a track (macOS).** rekordbox requests missing metadata of the Spotify rows it shows in the background.
  Loading a track during that could leave the window and a request each waiting for the other, for good. The load no
  longer holds on to what the request needs.
- **Logging out during downloads.** A logout (for example after a permission error) lets running downloads end
  first instead of locking up on them.
:::
