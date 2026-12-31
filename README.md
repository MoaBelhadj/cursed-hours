# Cursed Hours

A Jujutsu Kaisen-themed Pomodoro timer in one HTML file. Open index.html in a browser.

Focus is cursed energy, breaks are reverse technique and domain expansion, and finished sessions raise your sorcerer grade. Fan-made, with no official artwork.

Each finished Focus session is followed by a Rest break, except every fourth one of the day, which is followed by a longer Domain break. Skip ends the current session without counting it: Focus moves on to a Rest break, even when a Domain break is due, and either break moves on to Focus. Reset puts the current session back to its full length. Picking a different session type above the dial readies it at full length and discards the session in progress; picking the current one does nothing. Your grade rises with lifetime finished Focus sessions: Grade 3 at 2, Grade 2 at 4, Semi-Grade 1 at 8, Grade 1 at 12, and Special Grade at 20.

Durations are whole minutes: Focus from 1 to 120, Rest from 1 to 60, and Domain from 1 to 90. A typed value is rounded and clamped into that range, and clearing a field keeps its previous value. Shortening the current session while it runs or is paused cuts the time left to the new length if it is longer.

Press Space to begin or pause, unless a button, duration field, or the bell checkbox has focus. Durations, the bell setting, and your session counts are saved in this browser's local storage and stay in sync across open tabs; the daily count resets at midnight.
