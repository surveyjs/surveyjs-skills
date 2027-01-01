# Several users fill in the same form

Use `CollaborationPlugin` from `survey-core/collaboration`. It ships inside `survey-core` (3.2.0
or later); there is nothing else to install. Do not build answer syncing on `onValueChanged`.

Read the official page for the setup code, the reference server, and the protocol:
<https://surveyjs.io/form-library/documentation/multi-user-form-filling.md>

| The plugin does | The app supplies |
| :-- | :-- |
| Turns answer changes into messages (`onEvent`) and applies incoming ones (`apply(message)`) | The connection, such as a WebSocket. The plugin opens none |
| Shows participants, their current question and cursor, an invite link, and recent changes | The server: one room per response, which keeps the answers, sends them to each new participant first, then forwards changes in order |
| Nothing about identity or permissions | Sign-in and room access checks. A room ID or an invite link is not a permission |

Import `survey-core/collaboration.css` in addition to `survey-core/survey-core.css`. Call
`dispose()` on the plugin and close the connection when the form is removed.

## Conflicts

The last write wins, per question value. Two users can edit different questions safely. An array
or object answer (a matrix, a Dynamic Panel, a composite question) is one value: if two users
change different cells at the same moment, one change is lost. Split a form that several people
fill in at once into separate questions instead of one large matrix.

Changes made while disconnected are lost in the reference client: on reconnect, the server's
answers replace the local ones.

## What the app must save

- **The shared answers**, in your database. Save the server's copy, not one client's `survey.data`.
  The reference server keeps rooms in memory only.
- **The final submission.** Collaboration does not submit the form: decide who can complete it
  and when the room becomes read-only, then save as in [data-and-events.md](data-and-events.md).
- **Uploaded files**, through `onUploadFiles` and `onClearFiles`. Share the file URLs as answers.
- **An audit trail**, if you need one. The Changes panel covers only the current connection.
