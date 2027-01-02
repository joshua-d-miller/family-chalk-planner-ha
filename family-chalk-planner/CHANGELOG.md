# Changelog

The app runs the board's own releases; these are their notes, newest first. Every release is also on
https://github.com/joshua-d-miller/family-chalk-planner/releases

## 1.7.1

## 1.7.1 — Moving pictures again
- **Fixed: pictures, drawings and words can be dragged again.** Since 1.7.0, dragging something to another day, or
  dragging its corner to resize it or its handle to turn it, did nothing.
- **Better: the month on a phone.** A day there is too small for words, so each event is a dot in its color (and a
  small can on trash day); tap the day to read them. The rows are all the same height, and the month's name no longer
  runs into List | Month.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.7.1

## 1.7.0

## 1.7.0 — Sharing the load
- **New: Home Assistant from any install.** A board in Docker or installed by hand connects to Home Assistant with
  its address and a long-lived token (admin console → ⚙️ Board → 🏠 Home Assistant): its calendars, to-do lists,
  alerts, motion sensors and turning screens off, as the Home Assistant app has. Signing in stays the board's own.
  Check connections says whether it's reached, and why not.
- **New: switch to Home Assistant's calendars, and back.** A board that already reads iCloud or Google, connected
  to a Home Assistant with the same calendars, offers to use Home Assistant's copies (found by their events, whatever
  they're called there). Your own account is kept, switched off, with **↩︎ Switch back**.
- **New: 🛒 Shopping list.** One list for the family, on every screen and phone. Each meal remembers its
  ingredients by name, and the meal plan adds them to the list, leaving out what's there and what 🥫 Pantry has.
  What's ticked off at the store can go in the pantry. Each thing can say how much, and the list is grouped by
  aisle (the board remembers each thing's aisle). It can be a page in the Notes column, or a button on the strip.
  With Home Assistant, one of its to-do lists is the list (never two copies).
- **New: 🎒 Packed lunches.** On the 🍎 School lunch page, the next school days with a line per kid, beside their
  school menu: what goes in it, and who's packing it only if someone chooses (else it's "to pack" for whoever gets
  to it). Tick it packed, or pack one the same as last time in one tap. Days off school are left out. What's
  still to pack goes on the shopping list in one tap.
- **New: 🙋 Who's taking what.** Any grown-up gives an event to someone, or takes it: **🙋 Who's taking it?** on the
  event, or a swipe to the left in a phone's list. Their face goes on the event (on the board, the phone and the
  printed month); the event keeps its own color. A repeating one is given just this once or every time. Nobody has
  to take anything. With Home Assistant, a message goes to their phone, and each evening what's theirs tomorrow.
- **New: 📋 My rundown.** What's yours today and the next few days (your events, your chores, the lunches still to
  pack) with everyone else's under it, lighter. On a tablet it's a page with a tab per grown-up; on a phone, **Mine**
  in the List. Say who you are once in ⚙️ Settings → 🙋 I'm….
- **New: ⚠️ two at once.** One person's two events at the same time (their name in it, or given to them) are
  marked on the day, the phone's List and the rundown. Never a pop-up.
- **New: 🦷 Due for.** Check-ups that come round (the dentist every 6 months), on the Reminders page: when none is
  on the calendar in that time, it says so there and in the Notes column. Nothing is booked by itself.
- **New: 📅 Just the month.** One tick in ⚙️ Settings → This screen takes the month's Notes column off that screen
  (for the wall: 📺 Screens → 🗒️ Notes on the month → Off (just the month)).
- **New: ⏲️ practice timers.** A timer with a kid's name on it ("Piano, 20 min") puts a piece in their jar when it
  runs out.
- **New: 📚 Reading.** Each book a kid reads is a small book on their shelf (a page of its own, and on 🌟 My day). A
  kid's tablet adds to its own.
- **New: ⭐ stickers they earn.** A routine finished 7 days in a row gives the kid a star sticker of their own.
- **New: 😄 joke of the day.** A Notes column page: a joke one day, a question for the family the next, in English
  or Spanish, shipped with the board.
- The admin console can give a screen the 🛒 shopping list page in its Notes column too.
- **New: 🎀 the board decorates itself** (off unless turned on in 🎨 Style). The week before a holiday with a
  ready-made border, that border and a few of its pictures go up, and come down after; birthdays too, if picked.
  Never in your drawings, never over a border you set, and one tap takes them down for that holiday.
- **The wall downloads less to start** (498 KB down to 435): Settings and the chores and reminders pages come
  only when they're opened. Settings is fetched as the ☰ menu opens, so it still opens without a wait.
- **Screens start faster:** the board's surfaces (chalk dust, wear, the seasonal patterns) are pictures made
  ahead of time, not painted each time a screen starts, which took most of a second on a tablet. They look
  the same, and as sharp as before on every screen (a 4K wall or a phone gets a sharper set).
- **Fewer trips to the board:** a screen asks for each thing once, however many parts of it show it (about 60
  requests to start down to 44), and every part shows the same copy, so a change shows everywhere at once.
- A tap on the wall in the moment it opens no longer counts as a double tap (which started the photo frame).
- **Updated:** the libraries the board is built with, to their latest fixes.
- Security: the lint tools' copy of minimatch is updated past a slow pattern bug. It isn't part of the board itself.
- **Fixed:** changing or deleting a repeating event from a Google calendar in Home Assistant said "bad event".
  "Just this one" now works: a plain event takes its place and that day's repeat is deleted. Deleting one repeat
  or the whole event works. Changing the whole repeating event isn't possible from the board in Google's calendars
  (Home Assistant can't re-make its repeat rule), and the board now says so.
- **Fixed:** opening an existing event on a tablet no longer puts the cursor in its title, so the keyboard doesn't
  pop up over the event just to look at it. Adding a new event still starts in the title.
- **Fixed:** on older tablets and wall displays (Android 8, Silk on an Echo Show) a card that was taller than the
  screen ran off the bottom and couldn't be scrolled, so Save was out of reach. Cards now fit older browsers too
  (including Chrome < 79), show a scrollbar so it's clear they scroll, and the event card keeps Save and Cancel
  in view.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.7.0

## 1.6.2

## 1.6.2 — The Docker image and the Home Assistant app
1.6.1 for Docker and Home Assistant: their image for 1.6.1 failed to build, so they stayed on 1.6.0. Nothing you
do on the board changes, and a board updated with `deploy/update.sh` has had 1.6.1 already.
- **Fixed:** the image's screens are built once, on the build machine's own platform, instead of again under
  emulation for the Raspberry Pi (arm64), where the build crashed.
- **Fixed:** when a release stops partway, running its failed parts again finishes it, instead of failing
  because the tag and the release are already there.
- The README starts with badges: the latest release, the build, Node.js, Docker, the Home Assistant app, the
  license and the demo.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.6.2

## 1.6.0

## 1.6.0 — The paper planner
- **New: 📆 6 month outlook** (by Colby Way). This month and the next five on one screen, or four months, each a
  small calendar with its events. Tap a month to see it larger; add or change events from there. Its ⚙️ picks how
  many months, the events' size and font, and whether long names wrap, for that screen; the wall's are set in the
  admin console → 📺 Screens. Look at earlier or later months, and it comes back to this month next time. Made to
  work on small screens too: the buttons never cover a month; when a day is too narrow for names, each event shows
  as its emoji or a dot in its color, and tapping a day shows its events in full, to change one or add one there; a
  phone shows one month across, scrolling down through them. Each month shows in its own style, as it is on the
  board: a month given its own colors, fonts or background in 🎨 Board style looks the same here, with its colors
  kept readable on it. A month opened larger grows out of its place in the outlook and shrinks back into it when
  closed, and a tapped day's card pops up from that day (no motion where motion is turned down).
- **New: event size on the month** (by Colby Way). 🎨 Board style → Event size: tiny, small, normal or large. On a
  day with nothing at the top (no trash day or countdown), its events start beside the day's number, so a busy day
  fits more.
- **New: name the sections yourself** (by Jon Schiavi) (⚙️ Settings → 🏷️ Section names). Call the Meal Plan “School lunch”, or Up Next
  “Will's day” — whatever your family actually calls it. The name shows wherever that section does: on the wall, in the
  Notes column, under the week, and in the lists that pick them. Leave a box empty for the name it came with.
- **New: arrange the spaces under the week** (by Jon Schiavi) (⚙️ Settings → Week → ⊞ Arrange the spaces). In 🗓️ Week's Split View you
  could pick one thing for the left and one for the right; now you can drag each one to move it, drag its corner to make
  it bigger or smaller, and put up to six under one week. Buttons beside the picture do the same without dragging, so it
  works with a keyboard too, and **↩︎ Back to two spaces side by side** puts it back. A week nobody has arranged looks
  exactly as it did before.
- **New: a long list can scroll** (by Jon Schiavi) (⚙️ Settings → Week → A long list). A list too long for its space still ends with
  “+3 more”, which is right for a wall nobody touches; choose **Scrolls to the rest** and it keeps every line for you to
  scroll through with your finger, which suits a tablet or a touch screen on the wall.
- **New: ✍️ write in the days, like a paper planner.** Tap ✍️ Write in, tap a day and type “swim 6” or “piano
  4-4:30”; Enter puts it on your calendar, and Tab moves to the next day, so a whole week goes in quickly. A time you
  write is used as it is. With no am or pm, the board looks at your calendar: if swim is usually in the morning (or
  Sam's swim is), it picks the morning. It shows what it read before you save, with AM?/PM? and All day to fix it,
  and it remembers a fix for next time. ⚙️ Settings → ✍️ Writing in the days says where a bare number's morning
  starts.
- **✍️ Write in with a pen.** On an iPad with an Apple Pencil, or an Android tablet with a pen, write right on the line
  and the tablet turns your handwriting into text (Scribble on an iPad; on Android, S Pen or Gboard handwriting, which
  may need turning on in the tablet's settings). There's no Enter key on a pen, so tapping the next day saves what
  you wrote, like moving down a paper planner, and so does ✓ Save or ✍️ Done writing.
- **New: 🎨 Our drawings — scan a chalk drawing in as a picture.** Made for the drawings on the chalkboard on your
  wall: ⭐ Pictures → 🎨 Our drawings → **📷 Scan a drawing**, pick a chalkboard or paper, take a photo or choose one
  you already have, drag the dots around the drawing, and keep it. Each chalk keeps its own colour, with the solid
  strokes bright over the softer colouring-in, like the kids' stickers. It's on the board to place like any picture.
- **New: keep one part for all months** (asked for by Colby Way's family). 🎨 Board style opens on just this month,
  so a font picked in December was gone in January. The switch at the top now reads **December only | All months**,
  and on December only each part you change (a font, a color, the background) has **↻ Keep for all months** beside
  it: tap it and that part carries over to every month, while the rest stays December's. On All months the buttons
  go, since everything there is already for every month.
- **New: each person in their own color.** Write “Sam” in an event and it shows in Sam's color on the month, in
  the outlook and in Up next, with nothing to pick. The colors come from the family list in 🧹 Chores → Change
  the chores, where each person now has a color you can change; until you do, everyone gets their own chalk
  color.
- **New: 📝 This month, a notes box for the month.** Pick it as a page in the Notes column. Add lines like
  “Book Nora's checkup” or “Field trip money due” on a screen that edits; they belong to that month and stay
  with it, so next month starts with a clean box and last month's are still there to look back on.
- **New: 🗓️ Plan next week.** On Sundays a **🗓️ Plan next week** button sits beside ✍️ Write in (any day, it can
  be a quick button). It shows last week's events on the same days next week, ticked; untick what isn't
  happening again and add the rest in one tap. Anything next week already has, like a repeating event, isn't
  offered twice.
- **New: 🖨️ print the month.** ☰ Menu → 🖨️ Print the month (or 🖨️ in the 6 month outlook) gives a clean copy on
  white paper, in your board's fonts, with the month's notes underneath, for the fridge or a backpack.
- **New: chores that take turns.** In Change the chores, a chore with several people can be **🔄 Take turns**:
  one person's turn each day, week or month, in the family list's order. It shows under whoever's turn it is,
  only their tablet can tick it off, and it moves on to the next person by itself.
- **New: 📋 the chore chart.** On the Chores page, **📋 Chart** shows the week like the paper chart on the fridge:
  each person down the side, the days across, a ✓ for each day a daily chore was done. Today's boxes tick off
  right there. A chore people take turns at only has a box on that person's days.
- **New: stickers that become events.** Put a sticker on a day and a **📅 Make it an event** button comes up. It
  opens ✍️ Write in on that day with the sticker's name, ready to change ("Soccer 9", or just "Soccer" to use its
  usual time). ✕ keeps it just a sticker.
- **New: cross out and draw across days.** While ✍️ Writing in, a pen line through an event asks "Cancel Piano on
  Wednesday?" and takes it off the calendar. A line from one day to another makes one all-day event over those
  days (write what it is). A finger still swipes and taps as before.
- **New: Home Assistant alerts (the Home Assistant app).** The admin console → ⚙️ Board → Home Assistant alerts:
  pick something in Home Assistant, a state and the words ("🚗 The garage is open"). While it's in that state,
  the words wait at the top of the Notes column on every screen, and go when it changes.
- Updating from 1.5 is tested with a full board's database: chores, streaks, jars, notes and drawings are kept.
- **New: ▤ Minimal, an idea from Jon Schiavi.** ⚙️ Settings → This screen → Layout: the month and today at a
  glance for a small tablet or a phone, with everything the board does. It keeps the board's chalk look;
  **▭ Plain** (system letters, flat colors, light or dark) is there as an option. Standing up, Today, Tomorrow,
  chores and meals are under the month; sideways, beside it. A phone goes Minimal by itself and opens on a List of
  the days ahead. Drawings, stickers, the border and photos are set aside on that screen, never changed. The wall's
  is picked in the admin console → 📺 Screens.
- The wall downloads less: the sticker maker now comes only to a screen that makes a sticker.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.6.0

## 1.5.3

## 1.5.3 — Before asking for testers
- **Fixed:** going back during the first-time setup to change the username (or setting up in a second tab) left
  an unfinished admin in 👪 People for a few days. It couldn't sign in, but looked like a second admin. Now only
  the admin who finishes setup stays.
- **Running Home Assistant?** The admin console's first-time setup now says so: install the board as Home
  Assistant's app instead, where Home Assistant's admins are the board's admins and there's no setup code.
- **Fixed:** in the Home Assistant app, when the board couldn't reach Home Assistant, the admin console said
  "Only Home Assistant admins see the admin console", even to its admins. Now it says Home Assistant can't be
  reached right now, and to reload in a minute.
- **Fixed:** if the board, as the Home Assistant app, was opened from the sidebar but the request didn't come
  from Home Assistant's own proxy, the page loaded blank. Now it says why, and the app's Log tab says from where.
  Nothing is trusted because of it.
- **Smaller updates for Docker and the Home Assistant app:** the fonts, icon sets and the menu reader's language
  data (about 190 MB of the image) are now layers of their own that come out the same on every build. An update
  downloads them again only when one of them actually changed; most updates are about 60 MB instead of about
  250 MB.
- **The plans, in the open:** [ROADMAP.md](ROADMAP.md) is what's planned next (1.5.3, 1.6.0 and later ideas), and
  [ROADMAP-HISTORY.md](ROADMAP-HISTORY.md) keeps how each earlier release was planned, as it was written. The
  separate PLAN files are in it now.
- **Tested on a real Home Assistant OS:** a new check boots Home Assistant OS, installs the board's Home Assistant
  app through its Supervisor, and opens every page, from the sidebar and on port 3002. Nothing on it asks to
  create an admin: Home Assistant's admins are the board's admins.
- **Every release is tested first, in the open:** a release runs every test (browsers, Home Assistant, Docker),
  each shown in its run, before anything is published. Then it installs that release as the Home Assistant app
  on a real Home Assistant OS, and the app is offered the update only if that passes.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.5.3

## 1.5.2

## 1.5.2 — Safer pictures
A security check-up, from GitHub's code scanning: nothing you do on the board changes.
- **Fixed:** a color picked with **+** reaches a picture only as a color: anything else in the color box is
  left out of the picture's address, for a Game Icons picture and for a doodle or sticker on a light board.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.5.2

## 1.5.1

## 1.5.1 — Updates
Nothing you do on the board changes.
- **Updated:** the libraries the board is built with, to their latest fixes, among them the picture library
  (`sharp`), which fixes some memory leaks when resizing pictures.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.5.1

## 1.4.3

## 1.4.3 — Fixes
- **Fixed:** the weather could go missing from the Notes column for good: if the board couldn't get the forecast
  when a screen loaded, the screen never asked again. The board now tries again every minute until it has one
  and shows it on every screen, gets a new forecast every 10 minutes (so the wall's temperature keeps up through
  the day), keeps the last good one while the forecast can't be reached, and says why in its log.
- **Fixed:** while the weather service was busy, the board kept asking it, several times for each screen,
  which could keep a home turned away. Now it asks once however many screens want the weather, and after a
  failed try it waits (a minute, then longer, up to 10 minutes) before asking again.
- **Fixed:** in 🗓️ Week's Split View, a border's pictures (the lights) went over the Meal Plan and the other spaces
  under the week. The border now goes round the week and the spaces together, with the spaces inside it.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.4.3

## 1.3.0

## 1.3.0 — Screens that look after themselves, and more albums
- **New: what each screen does overnight.** In the overnight hours a screen can show the slideshow (as before), the
  calendar dimmed, a big dim **night clock**, a black screen, **turn the screen off**, or do nothing. A family screen
  picks in ⚙️ Settings → This screen; the wall's is in the admin console → 📺 Screens → 🌙 Overnight. A tap shows
  the calendar for 5 minutes. Under a dark screen nothing else moves (no weather, no GIFs).
- **New: turn the screen off.** In Fully Kiosk the screen really goes off, and comes back on when the overnight
  hours end. Anywhere else the board stops keeping the screen awake, so the device's own screen sleep turns it
  off (see the wall screens guide).
- **New: 🌙 Overnight hours, a section of its own** in ⚙️ Settings, with the days they're for and up to 3 more
  times (weekdays while everyone's out, say). A time past midnight belongs to the day it starts. Boards that
  had overnight hours keep them, every day, as before.
- **New: good morning.** When the overnight hours end, the first tap on a screen shows today's events and the
  weather for 30 seconds.
- **New: the month arrows can fade** when nobody's touching the screen (the usual on a family screen), stay, or
  go: ⚙️ Settings → This screen → The month arrows. **Tap the month's name** to go to any month of any year;
  ↻ Start the board again is there now too (what that tap used to do).
- **New: swipe through your pinned pages.** From the calendar a swipe to the left goes to the first pinned page
  (Chores when nothing's pinned), on through the others, and back to the right. Dots show where you are, and a
  page you swiped to goes back to the calendar after 2 quiet minutes (or 1, 5, 10 or never: ⚙️ Settings → This
  screen). The admin console → 📺 Screens picks any screen's pages to swipe to (the wall's too), its month arrows
  and how soon its pages go back.
- **New: more photo albums.** Admin console → ⚙️ Board → Photos → **More albums**: up to 8 more, each a shared
  album's link or an album on your Immich server (or Favorites, "on this day", or **a person** Immich knows:
  `person:Nora`). Only albums set up there can
  ever be shown.
- **New: Immich videos and memories.** Admin console → ⚙️ Board → Photos → **Videos: Videos too**, and videos
  (up to 2 minutes each) play in the slideshow, a slide of their own, without sound. A more album can be
  `memories`: Immich's memories for today.
- **New: which album shows where.** ⚙️ Settings → Photos picks the album beside the month's name and the one in
  the slideshow; a month can have one of its own (Christmas in December), and each overnight time can pick its
  own.
- **New: 📷 Albums**, a page with every album and its cover: tap one to play it full-screen, swipe for more, tap
  to stop. It shows once there's more than one album.
- **New: 📡 Now in the admin console → 📺 Screens:** what each screen shows right now, and whether it's kept
  awake. A screen that *can't be kept awake here* needs HTTPS (or its kiosk app's own setting).
- **New: the chalk look.** 🎨 Board style → **Chalk**: a **Chalk marker** board (bright and smooth, with a soft
  gloss) or **Stick chalk**, where everything written catches the board's grain like real chalk; a grid drawn
  **by hand**; and a board that looks **lightly** or **well used**, with eraser swipes and dust. Made once at the
  screen's own resolution, so it stays sharp and never slows a wall down.
- **New: lettering for the month's name.** 🔤 Month title → Lettering: a white outline like a sticker, inline, a
  drop shadow or neon, and marker streaks across the letters.
- **New: a look for each picture.** Select a picture and tap 🖍 for the next look: colored in with chalk marker
  (with a highlight, or a white outline like a sticker), only its outline in its own colors, or stick chalk. The
  board style picks the usual one. Each is drawn once, at the size it's shown, and kept.
- **New: flight paths.** ✏️ Draw → **Path** draws dashes, dots, dashes and dots, or little hearts, each laid down
  by hand. Select a picture and tap **✈ Add a path**: draw where it's been, and it lands at the end, facing the way
  it went. The two move together.
- **New: Doodles.** A pack in ⭐ Pictures of chalk doodles drawn for the board: flowers, a bee, hearts, stars,
  sparkles, a sun, swirls and leaves; a hand-drawn circle, a squiggle and an underline for big days; frames to
  go round an event that spans days, ribbon banners, and corners for every season.
- **New: a ribbon banner behind the month's name** (🔤 Month title), in the outline's color.
- **New: writing from neat to loose.** When you write on the board, pick Neat, Loose or Very loose: each letter
  is tipped a little and bobs up or down, the way chalk writing does.
- **Quicker on the wall:** a wall downloads about 30% less when it starts. The editors, the pages and the Spanish
  words load only on the screens that use them, ahead of time where they do, so nothing waits when you tap.
- **Screen care:** a paired screen moves the whole board by a pixel every 15 minutes, round a small square, so
  nothing stays on the same pixels all day.
- **For checking a slow screen:** add `?perf` to its address for a small box with its frames a second, how busy
  it is, its memory and how much it draws. A test now keeps the wall's download under a limit.
- **Steadier:** a screen that's been up all day starts again fresh once a night while it's asleep (only while it
  can reach the board), and one left open from before an update loads the new version instead of failing.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.3.0

## 1.2.8

## 1.2.8 — Safer pictures, links and limits
A security check-up, from GitHub's code scanning: nothing you do on the board changes.
- **Fixed:** "Add from link" could be pointed at the board's own computer or your home network with an address
  written the IPv6 way (`http://[::ffff:127.0.0.1]/`), which slipped past its private-network check. It's turned
  away now, like every other private address.
- **Safer:** every picture the board brings in from elsewhere (album photos, web pictures and their thumbnails,
  animated emoji, pictures from a link or an upload) is drawn again as a new picture before it's kept, so
  anything hidden in the original (a script, a second file tucked on the end, where a photo was taken) never
  comes along. GIFs still move with their own colors (unchanged unless a frame shows more than 255, the most a
  GIF frame holds), photos stay the right way up and as sharp as before (kept at quality 95 with full color
  detail, at their own size), and an animated emoji's still picture is now a PNG in the size each screen shows it
  (256 to 2048 pixels across): sharp even filling a 4K wall, and a small one never holds a big picture in a wall's
  memory.
- **Safer:** one check for every address the board fetches from (an Immich or calendar server, an album, and
  what those answer with): plain web addresses only, never one with a password in it or one no real server has,
  checked again where its name leads and on every redirect; the sign-in only goes on to the same server
  (never to another port, never down from https to http; up to https only on the matching port). Your own network is still fine for Immich and calendars, and iCloud's own servers still work.
- **Safer:** a limit on requests a minute, counted for each signed-in person, paired screen and Home Assistant
  person (anyone else by address), so a stuck device can't wear the board down. Far above what a home's screens
  use; sign-in and pairing keep their own, tighter limits.
- **Safer:** files the board keeps are always inside their own folder and written in one step; odd names in a
  board style, a month's look or a cookie are ignored (a style tweak named `__proto__` could make that request
  fail); what a screen or a sign-in sends can't start a fake line in the server log, and a screen's crash
  report still shows its steps one per line.
- Docker's actions in the release workflow are pinned to exact versions.
- **Note for a 32-bit Raspberry Pi OS:** keeping new pictures needs Bookworm or newer (the image library that redraws
  them needs it). On an older one the board still starts and shows everything it has, but new pictures aren't kept
  and the server log says why; the 64-bit Raspberry Pi OS, or Bookworm, fixes it (docs/install.md → Node.js).

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.2.8

## 1.2.7

## 1.2.7 — No crash when the board's answer is cut short
- **Fixed:** now and then a screen showed "A screen crashed" (seen in Firefox, on the board and while editing it),
  saying `e.photos is undefined`. When the board's answer to a screen didn't come through whole (cut off while the
  board restarted, say, or a page from something in between instead of the board's answer), the screen took it as
  an empty answer, and the photos had nothing to count. Such an answer is now treated as one that didn't arrive:
  the screen keeps what it already had and asks again on the next change, and the photos read safely either way.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.2.7

## 1.2.6

## 1.2.6 — Art drawn on a layer of its own
- **Fixed:** now and then, tiny blue or green dots could show up at the edges of clip art and words, mostly where
  they sat on or near the calendar's lines, until the page was reloaded (seen on an Apolosign). The art was painted
  in together with the calendar's lines and boxes, and on some screens a repaint of either left stray pixels there.
  The art is now drawn on a layer of its own and laid over the calendar (or under its writing, for art put behind),
  so neither is painted into the other. It's drawn at the screen's own resolution, as sharp as before; while zoomed
  in to draw it's painted in again, so it's never a stretched copy.
- 1.2.5's ⚙️ Settings → This screen → Drawing tests are gone: there's nothing to try out on the screen.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.2.6

## 1.2.3

## 1.2.3 — The ☰ button stays out of the slideshow, on every wall screen
- **Fixed:** 1.2.2's fix for the ☰ button over the slideshow's photos needed a newer browser than some wall screens
  have (one older than Chrome 105, such as an older Android tablet's). The button and the tab bar now step aside for
  the slideshow on every browser the board supports.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.2.3

## 1.1.1

## 1.1.1 — The wall moves to a new day by itself
- **A new day, without a reload:** at midnight every screen now moves to the new day by itself: today's ring, Up
  next, the countdowns, and a new month on the 1st. Before, a quiet wall could stay on yesterday until someone
  reloaded it. A screen that was asleep (turned off overnight) also catches up as soon as it's on again.
- **No more pull-to-refresh:** a swipe down on a wall or touch screen no longer reloads the board in Chrome-based
  browsers. In Fully Kiosk, also turn off its own pull-to-refresh setting if it's on.
- **A family screen where someone is also signed in** now opens the board ready to edit, with the cork or ☰ and
  working month arrows. Before, it showed the wall's view-only board instead.
- **The wall** no longer shows month arrows that do nothing.
- **↻ Reload the board** in the ☰ menu (instead of pull-to-refresh).
- **The ☰ button's drawer** is sized to the screen: it took about a third of a smaller wall screen.
- **Tested the way Colby runs it:** Chrome in kiosk mode on Linux, on 1080p, 2K and 4K touch screens, on every change.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.1.1

## 1.1.0

## 1.1.0 — Countdowns, looks and big photo albums
Nothing to do when updating. Two things are on from the start, and both can be turned off: the next countdown on the
overnight slideshow (⚙️ Settings → Photos), and kids' tablets counting down in sleeps (⚙️ Settings → This screen,
or the admin console → 📺 Screens).

- **Countdowns, made fun:**
  - A **picture** for each starred countdown (🎉 🎂 🎄 🏖️ ✈️ ⚽ and more), and a **badge on its day** ("🎉 5 days",
    "🎉 Today!").
  - **Kids' tablets** show the next countdown big above their chores, in **sleeps** ("5 sleeps to go"), with a
    **paper chain**: one link for each day left.
  - **It's today!** with a short burst of confetti on the day.
  - The **overnight slideshow** shows the next countdown in a corner, from 30 days out (Settings → Photos to turn
    it off).
  - **Sleeps or days**, per screen: Settings → This screen, or any screen in the admin console → 📺 Screens.
- **🎨 Look of cards and menus**, at the bottom of the ☰ menu and in Settings → This screen. Each screen picks a
  look for its cards, ☰ menu and Settings: **Chalk** (as before), **Light**, **Dark** or **High contrast**, plus an
  **accent color** for headings and what's picked, and **larger text** (Large or Larger) for reading from further
  away. It's saved on the board, so clearing the browser doesn't lose it. The calendar keeps its own style (🎨 Board
  style).
- **More backgrounds** (🎨 Board style → Style, Every month): navy and burgundy chalkboards, a felt letter board,
  brick, burlap, white barnwood and graph paper, plus **Your photo**: pick any photo and it becomes the background,
  dimmed so the writing stays readable.
- **🎨 Board style on tabs:** Style, Days, Events, Notes and Lines, instead of one long card to scroll through. Save
  and Cancel stay at the bottom, and a small dot marks a tab with changes of its own.
- **A ✕ to close every card**, at its top right, and on the ☰ menu. It stays at the top while a long card
  scrolls, so there's no scrolling down to Cancel or tapping outside the card. Like Cancel, it doesn't save.
- **Big photo albums** (like an Immich album with thousands of photos), in the admin console → ⚙️ Board → Photos:
  - **Which photos:** every photo, **only the ones you pick** (a new **Pick photos…** grid to tick them), or **a
    few at random**, new ones each day.
  - **Copies on the board:** a copy of every photo as before, or **only the last few shown** (5 unless you pick
    another number), so a giant album isn't copied onto the board. The rest are fetched from the album when they
    come up. If the album can't be reached, the last photo shown stands in, with a small **📷 Photos are offline**
    note.
- **Immich 3:** albums and Immich share links work with Immich 3, which no longer lists an album's photos with
  the album (the board reads them from its timeline, the way Immich's own album page does). Favorites, Everything and
  On this day now read every photo, not just the newest 250.
- **Check connections** (admin console → ⚙️ Board): reads the calendar, any extra calendars and calendar links, and
  the photo album right now and says what's wrong, with an optional real round trip (a test event added, read back
  and deleted).
- **"It's not you, it's them":** when the calendar can't be reached, the board looks at **Apple's System Status** (for
  iCloud) or **Google's Workspace Status Dashboard** and, if they report a calendar problem, says so instead of a bare
  error.
- **Admin console → 📺 Screens:** a paired screen's list now always shows 🧒 Kid's tablet. Before anyone is added
  in 🧹 Chores it's greyed out and says to add the family there first (it used to be missing, leaving only View
  only and Family).
- **Node.js 26:** the Docker image and the Home Assistant app run on Node.js 26, and **Update now** moves a Linux
  board installed from NodeSource up to it. A **32-bit Raspberry Pi OS** stays on Node.js 22 (the newest Node.js
  built for it), supported until April 30, 2027; the [install guide](docs/install.md#nodejs) says how to move to
  the 64-bit Raspberry Pi OS to keep getting updates after that.
- **Tested against real servers** on every change, with no accounts anywhere: a real CalDAV server (Radicale, the
  protocol iCloud uses) and a real, fresh Immich.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.1.0

## 1.0.0

The board becomes part of Home Assistant: it's in the sidebar, your Home Assistant login is your
board login (its administrators are the board's admins; everyone else gets a role you pick), it shows
the calendars and to-do lists already in Home Assistant, and it hides the sidebar while it's open.
Wall screens still use port 3002 and pair from the admin console.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v1.0.0

## 0.17.1

The first version as a Home Assistant app: Home Assistant installs and updates the board, its data is
in Home Assistant's backups, and the app's Configuration tab can reset the admin for a family locked
out of the console.

Full notes: https://github.com/joshua-d-miller/family-chalk-planner/releases/tag/v0.17.1
