Assets folder for the Improva website.

WHAT IS HERE
------------
  logo.png                 The app icon (512x512): three rising bars on the
                           Today wash. The Organization logo in the JSON-LD.
                           The header draws the same mark as inline SVG.
  favicon.svg              Favicon (vector), and favicon.png (32x32) for
                           browsers without SVG favicons.
  apple-touch-icon.png     Apple touch icon (180x180), linked from every page.
  og-image.png             Social share image (1200x630): the mark, "Plan your
                           week. Show up." and the line under it on the Today
                           wash, beside an iPhone with the week's plan (store
                           panel 1). Made 12 Dec 2026 by screenshots/store-2026-12/
                           work/compose.py in the app repo. Linked from the Open
                           Graph / Twitter tags.
  The icon files are drawn from the bars geometry in
  screenshots/redesign-2026-11/work/compose.py (rendered at 4x, downsampled).

  Homepage screens (webp, real captures from screenshots/store-2026-12/
  captures/ in the app repo, framed or cropped as that folder's work/compose.py
  does with phone() and card(); sized for 2x). The last November captures
  were replaced 13 Dec 2026 (FIX_PSYCH_AUDIT_B_PUBLIC):
  hero-tiles.webp          The six fortnight-overview tiles (hero). Recaptured
                           5 Dec 2026 from screenshots/store-2026-12/captures/
                           fortnight-overview.png (the "App lock" tile).
  blocking-toggle.webp     The "Enable the app lock" switch (lock band), from
                           the same set's settings-app-blocking.png.
  lock-card.webp           Home's Apps locked card, from home-locked.png
                           (card rows 366 to 1163, 880 wide).
  done-card.webp           Home's done card, "Done. Your apps are open.", from
                           home-done.png (rows 366 to 1003, 880 wide).
  spare-key-card.webp      Home's "Spare Key lock on" card, a paired lock, from
                           P4b_spare_key.png (rows 366 to 902, 840 wide).
  coach-intake.webp        Running coach setup, "What's your goal?" (training
                           band, behind), from P5c_coach_goal.png, phone(502).
  coach-plan.webp          Running plan preview (training band, in front),
                           from coach-plan-preview.png, phone(543).
  micronutrients.webp      Home's "Vitamins and minerals" card. Recut 5 Dec
                           2026 (FIX_8) from screenshots/store-2026-12/
                           captures/P6_micronutrients.png: cleaned as that
                           folder's work/compose.py clean_micro() does, the
                           card's rounded top put back, phone(shot, 707), the
                           top 1010 px only (739 x 1010), because the band's
                           edge crops the rest.
  meal-week.webp           The meal week (meal-plan band, in front), from
                           P7a_mealweek.png, phone(584).
  shopping-list.webp       The shopping list (meal-plan band, behind), from
                           P7b_shoppinglist.png, phone(461).

  app-store-badge-black.svg / app-store-badge-white.svg
                           Apple's official "Download on the App Store" badge,
                           downloaded from Apple's marketing tools. Not shown
                           yet: Apple requires it to link to the live listing.
                           The markup is commented out in index.html.
  fonts/                   Archivo SemiExpanded ExtraBold (headlines) and
                           Archivo SemiBold (subtitles, eyebrows, pills), woff2
                           subset to Latin, with the licence, Archivo-OFL.txt.
                           Converted from the app's FitnessLocker/Resources/Fonts.

Keep the filenames, or update the references in the HTML and style.css.
