# Themes

### Worked on by Brice Graulier

Themes help bring life and colour to our web page as well as set a mood. Three themes are proposed : 
- Light: This theme centres around a day theme. It is bright and is for being in a well lit room.
- Dark: This theme centres around a night theme. Dark and mysterious, perfect for night-time browsing.
- Plague: This theme is based on the colours of the game plague-inc. It sets the mood for our statistics.

The theming is done by modifying the value of a few key variables, most notably `--bg-current` and `--current-gradient`. These variables dictate the colour scheme across the web-app, and are dictated by the theme or in code `mode` the web-app is in.

The `mode` variable represents the different themes the app can be in and holds the value  'light', 'dark' or 'plague'. The default value is 'plague' but if the web-browser is currently in dark mode the web-app will automatically switch to dark theme too. 

Local storage is used to remember the user's selection so reloading the page won't reset the theme.

