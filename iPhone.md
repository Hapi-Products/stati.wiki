# Stați for iPhone

**Updated on** December 21, 2026 · **Updated by** Codex for Stați

The iPhone app combines **Send**, **Tasks**, **Profile**, and song search where your role allows it. The current development builds target iOS 26.3 or later. Check [Updates](https://github.com/Hapi-Products/stati/wiki/Updates) for the status of a specific build.

Find the current build’s highlights and earlier updates in **Profile → What’s New**.

In development build 95, tap your portrait in Profile or Account to choose a replacement photo. Review it before saving.

## Send a file or song text

1. Open **Send** and select the intended computer under the heading.
2. Tap the add button. Choose **Files**, **Photos**, or **Song text**.
3. If you chose **Song text**, enter a title and lyrics, then tap the checkmark.
4. Review the items in the queue and tap **Send**. Check the status for each item.
5. For eligible song submissions, **Save for Today** gives you a copy for the day while the computer reviews the submission.

In development build 95, readable text files, RTF and searchable PDFs can offer a song copy. Audio and video show no song switch. Embedded audio artwork colors the row. A checkmark means the file is ready, a ring shows upload progress, and a red octagon indicates a failure. Check the receipt for delivery. Swipe left on an unsent item to remove the queue copy. The source stays in place.

## Pause builds during service

Administrators can open **Profile → Features** and turn on **Pause Builds**. Turn it off to clear the manual pause. The toggle updates the release hold for Stați, including preview installs.

A selected service or live reader pauses releases automatically. Calendar events alone leave releases available. If a finished service is still selected, choose **None · Lyrics only** on the computer. A held build can be retried once all holds clear.

In builds 57–62, use the pause icon at the top of **Send**.

## Use iPhone as a live clicker

This feature requires build 58 on the iPhone and the leader’s iPad and the updated Stați server.

1. On iPad, start leading the active service for your worship group and open a song as **Slides** or a **PDF**.
2. On iPhone, sign in with the same leader profile and select the same computer in **Send**.
3. Tap the **Live Clicker** icon at the top left of **Send**. The screen shows the live song and page. Use the arrows to turn pages on the leader’s iPad and the tablets following it.
4. Tap **×** to leave the clicker. The service continues. If iOS Live Activities are enabled, tap the activity on the Lock Screen or Dynamic Island to reopen the clicker. You can also reopen it from **Send**.

In build 59, the clicker previews the live slide or PDF page. The layout icon in the top bar lets you choose **Middle** or **Bottom** for the arrows. Stați remembers your choice. Use the refresh icon in the top bar to retry the connection.

The iPad leader can also open a song from **Browse** and tap **Lead song** without an active service. Connect from the same iPhone clicker as usual.

The iPad needs to stay in the live reader with an internet connection. If leadership changes or the service ends, the phone can no longer turn its pages.

With build 60 and the updated server, Stați tells connected devices as soon as the live page changes. If that connection drops, the clicker and reader keep checking for the current page.

In development build 62, the clicker uses the confirmed page from each tap so you can press the next arrow as soon as Stați accepts the previous turn.

With development build 63 and the accompanying server update, keeping the clicker open lets the leader’s iPad show **Phone clicker connected** in the Service ready check.

Build 65 checks for page changes sooner during a live song if the notification connection drops. The corresponding server update also uses a single database call to read the tablet’s live page.

Build 67 uses the live session’s expiration time to show **Updates paused** when the clicker activity can no longer refresh. Tap the activity to reopen the clicker.

### Test the clicker before service

Open **Service → Ready check → Clicker Test** on the iPad. On iPhone, open **Live Clicker** from Send, tap the options icon, and choose **Clicker Test**. Use the same profile and computer on both devices. Start the test and leave both screens open for ten seconds. Stați sends five sample pages and shows how many the iPad acknowledged, plus the median time from the server receiving a page to the iPad’s acknowledgment. The test runs separately from the live reader.

In build 64, swipe the live preview to turn pages, or tap the page count to choose a specific page. The preview uses the PDF transition from the leader’s iPad and respects Reduce Motion.

## Find songs and use Shortcuts

Use the search icon and enter a title or part of a lyric. Choose the matching version from the results. The **Find a Song** Siri shortcut opens matching library results for you to choose from. Turn on Siri Shortcuts in **Profile → Features**.

In Stazi Beta, enable **Developer Mode** in **Profile → Features** to run Stați shortcuts on iOS 27.3 or later. On a compatible device, turn on **Siri AI Song Search** there too. See [Siri and Shortcuts](https://github.com/Hapi-Products/stati/wiki/Siri-and-Shortcuts) for available actions and example phrases. Open **Profile → Diagnostics** to see whether the device meets the Siri AI preview requirements, review recent errors or report a problem privately. **Save Song to a Service** opens a service picker for accounts that can plan services.

Song comments and corrections depend on your role and the song you opened. For an authorized correction, open the song and choose the correction action. Review the selected text before submitting.

[Phone apps](https://github.com/Hapi-Products/stati/wiki/Phone-Apps) · [Connect a computer](https://github.com/Hapi-Products/stati/wiki/Connect-a-Computer)

							68 container (settable)

## Choose files in development build 95

Open **Profile → File Providers**. For personal Drive access, sign into Google Drive and enable its location in Files. Choose the folder or browse individual files. For TurboScan, export to a folder visible in Files. While the folder screen is open, Stați refreshes its contents. Tap a scan for preview, chords, slides or sending when permitted.

## Older previews with shared Drive folders

Open **Profile → Features → File Providers** in development build 79. Choose the presentation computer above the Google Drive card. An iPhone administrator can tap **Approve Drive Folder** and choose `stati-music`, `stati-folder`, or `stati`. Use the card’s options menu to change or disconnect an approved folder.

In **Member Access**, set each person’s Google account limit for that computer. Set the limit to zero to turn off access. Approved members can tap **Add Google Account** and confirm the approved folder in Google Picker.
