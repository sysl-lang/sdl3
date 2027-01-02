# sdl3

SDL3 for sysl — a window, an accelerated renderer, the event queue, keyboard, mouse and touch, the
clipboard, the system file dialog, queued audio playback and microphone recording, and the monotonic
clock a frame loop is paced by.
It binds what a phone needs as well as what a desktop does: the safe area, the display scale, the
on-screen keyboard, and the lifecycle events an app is stopped and restarted by.

*An independent sysl package for SDL. It is not affiliated with or endorsed by SDL's authors or trademark holders.*

```
dependencies {
  sdl3 { git = "github.com/sysl-lang/sdl3", version = "0.3.34" }
}
```

```sysl
import sh.sysl.sdl3.*

main()
    init(INIT_VIDEO)

    val window = create_window("hello", 640, 480, WINDOW_RESIZABLE).expect("a window")
    val renderer = window.create_renderer().expect("a renderer")

    var running = true

    while running
        while true
            poll_event() match
                Some(e) -> if e.kind() == EventKind.Quit then running = false
                None -> break

        renderer.clear_to(rgb(20, 20, 30))
        renderer.fill_circle(320.0, 240.0, 80.0, rgb(220, 80, 60))
        renderer.present()
```

There is no teardown. The renderer and the window go when the last reference to each does, and the
process ending does the rest.

## Two layers, and where the line falls

`sh.sysl.sdl3.c` holds the link directive, the six opaque handles, the ABI structs and the hundred
and thirty declarations. `sh.sysl.sdl3` is what an application imports — and it is the **only**
thing an application imports.

The split keeps two jobs apart. The lower one has to be **faithful** — a signature that disagrees
with the header links perfectly and corrupts the call at run time — and the upper one has to be
**pleasant**, which is a different question and would otherwise be answered in the same breath.

**What decides the layer is whether an application has to name the thing, not whether it is a C
artifact.** SDL's three hundred numbers are `c const` blocks, and a `c const` needs a header clause —
as C as anything in this package. They are in the upper layer anyway, in `constants.sysl`, because
`INIT_VIDEO` and `WINDOW_RESIZABLE` are what a program spells to open a window. Nothing in `c` ever
read one of them.

```sysl
import sh.sysl.sdl3.*

init(INIT_VIDEO)
create_window("hello", 640, 480, WINDOW_RESIZABLE)

if keyboard_state().held(SCANCODE_W) then …
```

**The masks and scancodes stay numbers rather than becoming variants**, which is a separate question
from which module they sit in. They are an index space rather than a small closed set —
`KeyboardState` is literally an array indexed by scancode, and SDL has two hundred and forty of
them — so there is nothing for the upper layer to improve about them beyond carrying them.

**The structs a drawing call takes are named up here too, as transparent aliases.** They could not
be *moved* the way the constants were: `c`'s own declarations take them — `SDL_RenderFillRect` is
written against a `*Rect` — and a module may not depend on a module that depends on it. So
`types.sysl` names them from above instead:

```sysl
type Rect = c.Rect
type FRect = c.FRect
type FPoint = c.FPoint
type Vertex = c.Vertex
type AudioSpec = c.AudioSpec
type DialogFileFilter = c.DialogFileFilter
```

An alias declares no type. A value built through either name is the same value, crosses to C through
the same pointer, and satisfies both names everywhere — so this costs nothing at run time and the
package's tests check it by handing a value built above to a declaration written below. `rect`,
`frect` and `fpoint` still build one without naming the type at all, which covers most uses.

This needs sysl **0.7.7**, the floor in `sysl.hocon`: the raw-form imports and the `sysl.hocon`
manifest name arrived with it. The 0.5.x line stays on v0.3.10.

**`Surface` is the one name deliberately not aliased.** `sh.sysl.sdl3` already declares an owning
`Surface` that frees what it points at when the last reference goes; SDL's raw `SDL_Surface` is a
different thing wearing the same name, and giving it that name here would hide the owning one. The
only caller that wants the raw type is `sdl3-ttf`, and it still names `sh.sysl.sdl3.c.Surface`.

## The numbers are asked for, not written down

Every constant this package uses is a `c const` block: the C compiler works the value out from
SDL's own headers, for the target being built. `design/15 §7` calls a transcribed constant "correct
on one machine" with "nothing checking it".

**Converting the 262 that were transcribed found two that were wrong.** Neither was anything a test
here could have caught, because the number it would have compared against is the number that was
wrong:

| written down as | which is actually | what happened |
|---|---|---|
| `WINDOW_ALWAYS_ON_TOP = 0x8000` | `SDL_WINDOW_MOUSE_RELATIVE_MODE` | a window asking to stay above the others had the pointer hidden and warped instead |
| `EVENT_TEXT_EDITING = 0x304` | `SDL_EVENT_KEYMAP_CHANGED` | an input method's composition events never matched anything |

Both compiled, linked and ran.

## Installing SDL3

Nothing is vendored here. SDL is a large C project with its own build system and its own platform
backends, so a package carrying it would be maintaining a port rather than binding a library.

```
brew install sdl3                     # macOS
sudo apt install libsdl3-dev          # Debian / Ubuntu
```

**The headers are needed as well as the library**, because of the section above. Neither is something
you name:

```
sysl run prog.sysl
```

`sysl.hocon` declares `requires { pkg_config { sdl3 = … } }`, so the compiler asks pkg-config for
both ends at once. Without SDL3 installed the refusal names SDL3 and says how to install it, rather
than clang reporting a file the caller never wrote.

Until 0.2.1 this took two flags, and the include one had to know that the path to give is the
directory *above* `SDL3` — which is exactly the sort of thing pkg-config knows and a reader should
not have to.

**The prefix still cannot live in this file**, and that has not changed: `design/15 §8` refuses both a
`@link_path` attribute and a `sysl.hocon` field for one, because where a prefix lives is a fact
about somebody's laptop rather than a property of the package. What changed is who answers the
question. `--include-path sdl3=<dir>` and `--link-path <dir>` still answer it and take precedence, and
`LIBRARY_PATH` and `CPATH` work too since clang reads them. **Needs sysl 0.0.56.**

## The companion libraries are separate packages

| package | library | what it adds |
|---|---|---|
| [`sdl3`](https://github.com/sysl-lang/sdl3) | `SDL3` | this one |
| [`sdl3-ttf`](https://github.com/sysl-lang/sdl3-ttf) | `SDL3_ttf` | text rendered from a font file |
| [`sdl3-image`](https://github.com/sysl-lang/sdl3-image) | `SDL3_image` | PNG, JPEG and the rest, decoded |
| [`sdl3-mixer`](https://github.com/sysl-lang/sdl3-mixer) | `SDL3_mixer` | mixing, looping and fading sound |

**That split is forced rather than chosen.** A link directive is never pruned — every unit of a
compilation contributes its libraries, whether or not the program reaches it — so one package
holding all four would put `-lSDL3_ttf -lSDL3_image -lSDL3_mixer` on the link line of every program
that used any of it, and a machine with only SDL3 installed could not link a program that draws
rectangles. Depend on what you use.

## Handles own what they point at

`Window`, `Renderer`, `Texture`, `Surface` and `AudioStream` are each reached through a `&T` with an
`impl Drop`, so the C object goes when the last reference to it does. **`destroy` is not part of
this API.** A window closed twice, or drawn into after it was closed, is no longer something a
program can express.

**Anything that creates one answers `Option`.** SDL says "failed" with a null pointer and the reason
in `error()`; an `Option` is the same information in the shape the language already reads, and a
null handle cannot be passed on by accident.

**Everything else answers `bool`, exactly as SDL does.** A binding that invented a richer failure
type than the library gives would be inventing the failure cases too. When something answers
`false`, `error()` says why.

**`quit()` frees everything SDL made, so nothing may still be holding a handle when it is called.**
That is SDL's rule rather than this binding's, and a destructor cannot know about it. In practice a
program that never calls `quit()` is fine — the process ending does the same work — and one that
does should let its handles go out of scope first.

### Cursors are two types, because SDL gives no other way to say it

`create_system_cursor` answers a `&Cursor` this program owns. `current_cursor` and `default_cursor`
answer a `BorrowedCursor`, which can be made active and **has no destructor at all**.

Cairo's binding solves the same problem with one type, by taking a reference on anything the library
lends. SDL has no `SDL_ReferenceCursor`, so the honest answer is that a lent cursor is a different
thing — and a type says it in a form the compiler reads, where the previous version of this package
said it in a comment beginning *"never for what `default_cursor` answers"*.

## Enumerations rather than piles of constants

Thirteen of them: `EventKind`, `PixelFormat`, `Colorspace`, `BlendMode`, `TextureAccess`,
`ScaleMode`, `MouseButton`, `AudioFormat`, `SystemCursor`, `FileDialogKind`, `TextInputType`,
`Capitalization` and `SystemTheme`. Each has a `code` for going out
to SDL; the ones SDL ever *answers* also have an `of` and an `Other` arm for a value this package
does not name, which is an ordinary answer rather than a failure.

```sysl
poll_event() match
    Some(e) ->
        e.kind() match
            Quit -> running = false
            KeyDown -> if e.key_scancode() == SCANCODE_ESCAPE then running = false
            MouseButtonDown -> if e.mouse_button() == MouseButton.Left then click(e.mouse_x(), e.mouse_y())
            _ -> ()
    None -> ()
```

Each also has a `Display`, so a report says `window pixel size changed` rather than `519`.

A program that drives itself, a test above all, makes its events and pushes them. They come back from
`poll_event` as real ones do:

```sysl
push_event(mouse_wheel_event(id, 0, 0.0, -0.25))                     // a trackpad's glide, in steps
push_event(mouse_wheel_event(id, 0, 0.0, -2.0, ticks_y = -2, flipped = true))
push_event(key_event(id, 0, SCANCODE_A, 97, 0, true, repeat = true)) // the key held down
```

`mouse_motion_event`, `mouse_button_event`, `text_input_event` and `user_event` make the others.

## Callbacks

SDL takes a C function pointer, and a `*extern` cannot capture. So the closure APIs here —
`add_event_watch`, `show_file_dialog` — keep the closure in module storage and hand SDL a single
static trampoline that finds it again. For a file dialog, the calls to reach for are the ones in
[File dialogs](#file-dialogs), which never run a callback on SDL's thread.

**A closure captures a plain local by copy** (`design/12 §7`), so a watch that counted into a `var`
beside it would count into its own field and the caller would see nothing. Capturing a `&T` retains
it, and a write through the reference reaches the one object:

```sysl
struct Tally
    n: int

val t: &Tally = Tally(0)

add_event_watch(e -> if e.kind() == EventKind.Quit then t.n += 1)
```

## File dialogs

The system's own Open, Save and folder panels. Ask from the main thread and carry on; the answer
comes back on the main thread, when the frame or event loop calls `deliver_dialogs`:

```sysl
ask_open_file((r) ->
    r match
        Chosen(paths) -> load(paths[0])
        Cancelled -> ()
        Failed(message) -> report(message),
    Some(window), [FileFilter("Models", "obj;stl"), FileFilter("Everything", "*")], title = "Open")

loop
    handle_events()
    deliver_dialogs()
    draw()
```

`ask_open_file`, `ask_save_file` and `ask_open_folder` all answer a `DialogResult`: `Chosen(paths)`,
never empty; `Cancelled`; or `Failed(message)`, SDL's text. Each callback runs exactly once, and a
dialog that could not open answers `Failed` the same way, so there is nothing to check at the call.
`examples/file-dialog` is a whole program.

**Delivery is a locked queue, with a pushed event to wake the loop.** SDL's callback may run on a
thread SDL made, and it returns before anything else could read the list it was given, so it copies
the outcome into a `Mutex`-guarded inbox and pushes one event. The queue owns the strings, which a
fixed-size C event could not without leaking them when nobody polls; the event ends a `wait_event`,
which a queue alone could not. That event polls as `EventKind.Other`, a type of its own, and can be
ignored. Only the outcome crosses: the closure stays on the main thread, so it is an ordinary `&Fn`
and may capture anything, and it and the filter strings are held until the callback has run.

**Pass the window.** With none, macOS runs the panel modally and the `ask_` call does not return until
the user is done. Filters are advisory, as SDL says, so never assume a returned path matches one. On
Android the paths are `content://` URIs.

**Bound:** `SDL_ShowOpenFileDialog`, `SDL_ShowSaveFileDialog`, `SDL_ShowOpenFolderDialog` and
`SDL_ShowFileDialogWithProperties` in `sh.sysl.sdl3.c`, with `SDL_DialogFileFilter` and
`SDL_DialogFileCallback`'s shape. The `ask_` calls go through the properties form, because that is the
one with a title and button labels. `show_file_dialog` and its three wrappers remain, for a caller
that wants the callback at once on whichever thread SDL calls it.

**Deliberately absent:** the callback's selected-filter index, which SDL documents as `-1` wherever a
platform does not report it, so a program has to read the extension anyway; a way to cancel an open
dialog, which SDL does not have; and a blocking "ask and wait" call, which would stop the frames the
panel exists not to stop.

## Message boxes

The system's own alert box, for "Save changes?":

```sysl
val buttons = [message_button(1, "Save", on_return = true), message_button(2, "Don't Save"),
               message_button(3, "Cancel", on_escape = true)]

ask("Save changes?", "The model has unsaved edits.", buttons, Warning, Some(window)) match
    Ok(Some(1)) -> save()
    Ok(Some(2)) -> discard()
    Ok(Some(_)) -> ()
    Ok(None) -> ()
    Err(message) -> report(message)

show_message("Exported", "The file was written.", Information, Some(window))
```

`ask` answers the chosen button's `id` (any non-negative number, not a position), `None` when the box
was closed without a choice, or `Err` with SDL's text. `on_return` and `on_escape` mark the buttons
those keys choose. `MessageKind` is `Information`, `Warning` or `Error`. `show_message` is the one-button
form. **Both block until answered**, on the main thread, so pass the window and expect your own frames
to stop meanwhile; unlike the file dialogs there is no callback. `examples/message-box` is a whole
program. A field declares no default, so a button is made with `message_button(...)`, or with
`MessageButton(id, text, on_return, on_escape)` written out.

**Bound:** `SDL_ShowMessageBox` and `SDL_ShowSimpleMessageBox`, with `SDL_MessageBoxData`,
`SDL_MessageBoxButtonData`, `SDL_MessageBoxColor` and `SDL_MessageBoxColorScheme` in `sh.sysl.sdl3.c`,
their sizes and offsets pinned to clang. **Deliberately absent:** a custom color scheme (the pleasant layer
passes null, so the system's colors apply) and the button-order flags `LEFT_TO_RIGHT` and `RIGHT_TO_LEFT`.
Strings are copied so each ends in a NUL whatever it was sliced from.

## The clock

`ticks()` and `ticks_ns()` count from `init`, and `performance_counter()`/`performance_frequency()`
are the raw pair behind them. **This is the only clock a sysl program has** — the language has no
time source of its own — so a frame loop measures its step with it:

```sysl
val now = ticks_ns()
val dt = real(now - last) / 1e9        // seconds, for the physics
last = now
```

It is **monotonic**: it counts forward from `init` and does not jump when somebody changes the
system time, which is what makes it right for a frame time and useless for a date. `delay_precise`
is the companion for pacing — it spins out the last of the interval rather than handing the whole of
it to the scheduler, and costs a core while it waits.

## The safe area, which is the whole window until it is not

`window.safe_area()` answers the part of the window it is safe to put something the user has to see
or touch. On a desktop that is the whole window and asking is a formality; on a phone it is the
point.

**A modern Android app draws edge to edge whether it asks to or not.** From API 35 that is the
default and there is no opting out by targeting lower, so the surface runs under the status bar at
the top, under the gesture bar at the bottom, and under a camera cutout where there is one. Lay out
against `size()` and the buttons are drawn correctly, in the right colours, underneath the system's
own — and cannot be tapped. iOS has had the same shape since the notch.

```sysl
val safe = window.safe_area()

renderer.fill_rect(f32(safe.x), f32(safe.y), f32(safe.w), f32(safe.h))
```

**It is the alternative to going fullscreen, not a supplement to it.** `window.set_fullscreen(true)`
hides the bars and hands the program the glass, which is what a game wants. A program that keeps them
wants this instead. Fullscreen makes the safe area the whole window, so code written against it stays
correct either way — which is the argument for writing against it by default rather than only on the
platforms that need it.

Where SDL cannot answer, this returns the whole window rather than reporting a failure. That is the
one place it differs from the C, and it is deliberate: it is the only thing a caller could usefully
do with `false`, and it is what SDL itself answers on a platform with no insets.

## The display scale, which is what an interface is laid out in

`window.display_scale()` answers the factor to multiply a size by so that it comes out the same
*physical* size on every display. Write a button as 44 units tall, multiply by this, and it is a
44-unit button on a laptop panel, on an external monitor and on a phone. Write it as 44 **pixels**
and it is a thumb-sized button on one of them and a scratch on another.

```sysl
val scale = window.display_scale()
val row   = 44.0 * scale
```

**It changes while the program runs.** The window is dragged to a monitor with a different setting,
or the setting itself is changed, and `EventKind.WindowDisplayScaleChanged` says so — ask again
there rather than reading it once at startup. `EventKind.WindowDisplayChanged` is its neighbour, for
the window moving to another display at all, and carries the new display's id in `window_data1()`.

**`window.pixel_density()` is the other one and is not a substitute.** The density is only the ratio
between `size()` and `size_in_pixels()` — how many pixels back a unit of window. The scale combines
that with what the user asked for in the display's own settings, which is the part that makes a
phone's 2.75 different from a retina laptop's 2.0. Size a *texture* with the density; lay out with
the scale.

Both answer `1.0` where SDL cannot tell, rather than the `0.0` the C returns. There is nothing a
caller could do with zero except substitute one, and a zero reaching a layout multiplies every size
in it to nothing — an interface drawn perfectly at no size at all, which is a much worse failure
than an unscaled one. `display_content_scale(id)` is the same number for a display, for a program
that has to size something before it has a window to ask.

## Touch, and the tap you would otherwise handle twice

`EventKind.FingerDown`, `FingerUp`, `FingerMotion` and `FingerCanceled` are a finger on a
touchscreen or a trackpad, with `finger_x()`, `finger_y()`, the movement since the last motion, the
pressure, and the two ids that say which finger on which device.

**Most programs should ignore all four.** SDL synthesizes mouse events from touch, so a tap arrives
as `MouseButtonDown` with a position already in window coordinates — that is the whole of the input
for anything that only wants taps, it is what `sysl-lang/androidkit` does, and the same source then
runs on a desktop. These are for what a mouse cannot say: which finger, how many at once, and how
hard.

**Read both and every tap is handled twice**, which is the trap this section exists for. SDL
delivers each touch as a finger event *and* as a synthesized mouse event, so one of the pair has to
go. Each carries a sentinel naming the device it really came from:

```sysl
// Keep the finger events, drop the mouse events that were really fingers.
if e.kind() == EventKind.MouseButtonDown && e.mouse_which() == c.TOUCH_MOUSEID
    continue
```

`c.MOUSE_TOUCHID` is the mirror image — the `touch_id()` of a finger event that was really the
mouse — for a program that would rather keep the mouse events.

**A finger's position is normalized to `0..1`, and every other event's is not.** This is the one
place the two disagree about units and the disagreement is silent: `0.5` used as a coordinate lands
in the corner rather than the middle. `finger_pos_in(w, h)` does the multiplication.

```sysl
val (x, y) = e.finger_pos_in(f32(win_w), f32(win_h))
```

**`window_id()` is wrong on a touch event — use `finger_window_id()`.** SDL puts the window at the
*end* of the touch struct rather than at the front where every other variant keeps it, so the
general accessor reads the low half of the 64-bit touch id and answers a plausible number that is
not a window. It is the only place in this union where one field is not in one place, and there is
no way for a single accessor to serve both.

**`FingerCanceled` is the one most easily left out.** The system took the gesture away — an incoming
call, a notification pulled down, a system back-swipe that started at the edge — and the finger that
went down will never come up. A widget tracking a drag has to let go on it, or it stays captured by
a finger that is gone.

## The application lifecycle, which is watched rather than polled

`Terminating`, `LowMemory`, `WillEnterBackground`, `DidEnterBackground`, `WillEnterForeground` and
`DidEnterForeground` are what the system says when it, rather than the user, decides what the
program is doing. Android delivers them from `onPause`, `onResume`, `onTrimMemory` and `onDestroy`;
iOS from the matching `UIApplicationDelegate` methods. On a desktop they barely fire.

**SDL's header says each of these "must be handled in a callback set with SDL_AddEventWatch()", and
that is not advice.** They arrive synchronously from inside the platform's own callback, while the
program still has the CPU — and it may not be given it back. A `DidEnterBackground` seen through
`poll_event` is seen after the system already stopped scheduling the loop that polls, which on
Android can be after the process has been killed.

```sysl
add_event_watch(e -> if e.kind() == EventKind.DidEnterBackground then save_everything(app))
```

They reach the queue as well, which is enough for anything that only wants to stop animating.

## A text field on a phone

Three things separate a text field that works on a phone from one that only works on a desktop, and
none of them is the typing.

**Tell the platform where the field is, or the keyboard covers it.** `window.set_text_input_area(r,
cursor)` is how the system knows what to scroll above the on-screen keyboard, and where to put an
input method's suggestion window so it sits beside the text rather than over it. Without it a field
in the lower half of a phone screen disappears behind the keyboard the moment it is tapped and the
user types blind.

```sysl
window.start_text_input()
window.set_text_input_area(rect(x, y, w, h), caret_x - x)
```

Call it again whenever the caret or the layout moves. `clear_text_input_area()` when the field stops
being edited.

**Say what the field is for, or a PIN field offers a full QWERTY.**

```sysl
window.start_text_input_with(TextInputType.Email)
window.start_text_input_with(TextInputType.PinHidden)
```

Nine types — text, name, e-mail, username, password hidden or visible, number, PIN hidden or
visible. On a desktop none of it changes anything, which is exactly why it is easy to leave out and
be told about by somebody holding a phone.

The three optional properties are `Option` because **SDL derives them from the type when they are not
set**, and passing a value where you meant "let SDL decide" is worse than not passing one:
capitalization defaults to sentences for ordinary text, words for a name, and *none* for an e-mail
address, a username or a password. Send `Capitalization.Sentences` to every field and you capitalize
e-mail addresses.

```sysl
window.start_text_input_with(TextInputType.Text, Some(Capitalization.Words), Some(false), Some(true))
```

**Know whether the keyboard is up.** `window.screen_keyboard_shown()` for right now, and
`has_screen_keyboard_support()` for whether this machine has one at all — the second is what decides
whether a layout needs to reserve space for it, and a desktop answers false to both.

**And for an input method, the composing region.** `EventKind.TextEditing` carries the text being
formed before it commits; `composition_start()` and `composition_length()` are the part of it the
input method has selected, which is what draws the underline a CJK keyboard shows mid-word. Both are
`-1` where the platform does not say, which is ordinary — underline the whole composition then.
`window.clear_composition()` throws away a composition in progress, which a field does when it loses
focus so the half-formed text does not commit into whatever takes focus next.

`window.text_input_active()` answers whether SDL thinks the field is being edited, so a widget need
not keep that flag itself and keep it synchronised.

## Light or dark

```sysl
val bg = if system_theme() == SystemTheme.Dark then rgb(18, 18, 22) else rgb(250, 250, 252)
```

`Unknown` is an ordinary answer rather than a failure — a platform with no such setting reports it,
so an interface wants a scheme it falls back to rather than an error path.

**Ask again on `EventKind.SystemThemeChanged`.** A phone switches at sunset on a schedule the program
is never told in advance, and a desktop switches when the user does. Read once at startup and the
interface is the wrong colour for the rest of the session. `EventKind.LocaleChanged` is its
neighbour, for `preferred_locales()`.

## Opening a URL

`open_url("https://sysl.sh")` hands a URL to whatever the system opens it with — a browser for
`https:`, a mail client for `mailto:`, the file manager for `file:`. It is how a link in an interface
works at all, since a program drawing its own pixels has no link for the platform to notice.

**`true` means the system accepted it, not that the user saw anything**, and nothing comes back. On a
phone the program is backgrounded by the act of opening one, so the lifecycle events fire.

## The screensaver, and the two Android calls

**SDL keeps the display on while video is up**, unless `HINT_VIDEO_ALLOW_SCREENSAVER` is "1" at
`init`. `enable_screen_saver()` lets it sleep again, `disable_screen_saver()` holds it on, and
`screen_saver_enabled()` says which; on Android the switch is the window's `FLAG_KEEP_SCREEN_ON`.

`send_android_message(command, param)` posts a number pair to the activity's `onUnhandledMessage`,
on the UI thread — the way into Java that needs no JNI on this side. Commands start at
`ANDROID_COMMAND_USER`; the ones below are SDL's own and are refused rather than sent.

`request_android_permission("android.permission.CAMERA", answer)` puts the question to the user.
`answer` is a `&sync Fn(bool) -> unit` because SDL may call it on another thread, much later; a
permission already held is answered at once.

**Both answer `false` off Android and touch nothing**, so a program that runs in both places calls
them unconditionally. SDL exports them from its Android build only, which is why their two
primitives sit under an `#if android` with a `false`-answering twin in its `#else`.

## Where an application keeps its own files

`pref_path("org", "app")` answers the directory an application may write its settings and saved
state to, creating it on the first ask and ending it with a separator. It is the one directory that
means the same thing everywhere: the app's private internal storage on Android, and
`~/Library/Application Support/org/app/` on macOS. It needs no `init()`. `None` is the platform
declining, with the reason in `error()`.

## Text with nothing installed

`renderer.debug_text(x, y, "hello")` draws a line in a fixed 8x8 bitmap font **carried inside SDL
itself**, so a program that only wants to say something needs no font file, no `sdl3-ttf`, and
nothing shipped beside the binary.

```sysl
renderer.set_draw_color(rgb(220, 220, 230))
renderer.debug_text(16.0, 16.0, "hello from sysl")
```

It draws in the current draw colour, so `set_draw_color` is what chooses the ink, and
`c.DEBUG_TEXT_FONT_CHARACTER_SIZE` is 8 for a caller that wants to compute a width.

**SDL's own documentation is blunt that it is for debugging rather than for an interface**: one size,
one face, ASCII, no shaping, no wrapping. Where any of that matters `sdl3-ttf` is the answer and this
is not. What it is very good at is the first thing a new program does — putting a legible line on the
screen before anything else works.

## Reading the frame back

`renderer.read_pixels()` answers what is in the target as a `&Surface`, which is what a screenshot,
a colour picker and a test that checks *where* a call drew are all written with. `read_pixels_rect`
takes one rectangle instead, in the target's own pixels.

**Read before `present`, not after** — presenting is allowed to leave the backbuffer undefined, so a
shot taken afterwards is a bet on the driver. And it is slow by nature: it waits for the GPU and
pulls the pixels back across the bus, so it belongs on a key rather than in a frame loop.

```sysl
val shot = renderer.read_pixels().expect("the frame")

save_png(shot, "screenshot.png")        // sdl3-image
```

## Controlling a running program

`sh.sysl.sdl3.control` lets a running program be driven from outside, the way a browser is through
its developer tools: HTTP on a private Unix socket, with `curl` as the complete client. A person
watching the window sees what is happening, and a frame can be asked for at any moment.

```sysl
import sh.sysl.sdl3.control.{listen, json}

val control = listen("/tmp/app.sock", Some(window)).expect("the control socket")

loop
    control.poll()              // once a frame, before draining events; it never waits

    // drain events, draw ...

    control.capture(renderer)   // after drawing and before present; it does nothing unless asked
    renderer.present()
```

```sh
S=/tmp/app.sock
curl --unix-socket $S http://app/click -d x=120 -d y=80
curl --unix-socket $S http://app/drag -d from=100,100 -d to=500,300 -d duration=1000
curl --unix-socket $S http://app/key -d key=s -d mods=ctrl,shift
curl --unix-socket $S http://app/type --data-urlencode "text=hello, world"
curl --unix-socket $S http://app/wait -d frames=2
curl --unix-socket $S http://app/state
curl --unix-socket $S http://app/shot -o shot.png
```

| route | parameters | what happens |
|---|---|---|
| `GET /` | | this list, as text |
| `GET /state` | | the frame, the pointer and the window, as JSON |
| `GET /shot` | | the frame as a PNG, 503 if the program delivers none within five seconds |
| `POST /click` | `x`, `y`, `button`, `clicks`, `mods` | the pointer travels there, presses, holds, lets go |
| `POST /drag` | `from=x,y`, `to=x,y`, `duration` (ms), `button`, `mods` | it travels to `from`, presses, moves with the clock, lets go at `to` |
| `POST /key` | `key`, `mods` (`ctrl`, `shift`, `alt`, `gui`) | the modifiers go down, the key goes down and up, the modifiers come up |
| `POST /type` | `text`, `pace` (ms) | a character at a time; a newline or tab is that key instead |
| `POST /wait` | `frames` and/or `ms` | answered when the input queued before it has gone in and this has passed |

**`mods` makes a shift-click.** `/click`, `/drag` and `/key` take `mods=shift,ctrl,alt,cmd` (any subset,
comma-separated; `ctrl`, `shift`, `alt`, and `gui`/`cmd`/`super`/`meta` for the Command or Windows key; a
form-encoded `shift+cmd` reads the same; an unknown word is a 400 naming it). The modifier keys go down
as tagged key events before the gesture and come up after it, and SDL's modifier state
(`mod_state()`, which is where a program reads modifiers during a mouse event, since a mouse event has no
field for them) holds them for the whole gesture and is put back to what it was after the last event, so
a click without `mods` right after a shift-click sees none. The real keyboard is held off for the
gesture, as for `/key`.

Parameters are form-encoded or in the query. A key is SDL's name for it in any case (`Return`, `a`,
`F5`, `=`), and `enter`, `esc` and `del` work too. A command is answered when its last event has
gone in, so a `/shot` that follows it shows what it did. Bad input is a 400, 404, 405, 408 or 413
carrying `{"error": …}`.

**The real mouse and keyboard are held off while a command runs.** A person watching often has a hand on
the mouse over the window, and its motion would otherwise land between the controlled events and pull
the pointer away mid-drag. From the frame a command is queued until one frame after its last event,
the real mouse motion, buttons and wheel for the control's window (every window when it has none) are
dropped while a pointer command (`/click`, `/drag`) runs, and the real keys and text while a `/key`,
a `/type` or a pointer command with `mods` runs; the other device is left alone. Before and after, everything passes. Controlled events
carry a tag in the event's reserved word (`Event.tag()`, zero on every event SDL makes), which is what
tells them apart, and the filter is an SDL event filter installed only while it is needed, calling the
program's own filter for whatever it lets through and putting it back afterwards. **No change to the
program's event loop is needed.** `control.real_input(true)` turns it off and lets everything through;
the default is held off.

**The input is watchable, and it is real.** Everything goes in by `SDL_PushEvent`, at most one event a
frame, so the program cannot tell it from a mouse and keyboard, and what would flash by takes the time
a person takes: `Options` sets how long the pointer takes to arrive, how long a press is held and how
long between characters, and zero still gives each event a frame of its own. **SDL's own mouse state
does not move** — `mouse_state()` still answers the real mouse — so a program that reads the pointer
rather than its events asks `control.pointer()`, which is also what it draws a pointer and a press
marker from:

```sysl
val p = control.pointer()     // x, y, down, button, seen

if p.seen then renderer.fill_rect(p.x - 3, p.y - 3, 6, 6)
if p.down then renderer.draw_rect(p.x - 10, p.y - 10, 20, 20)
```

**Add routes with a closure** from a request to an optional response. It sees each request before the
built-in commands, and it runs inside `poll` on the frame loop's thread, so it reads the program's
state with no lock:

```sysl
control.route((req) ->
    if req.path == "/score" then Some(json(200, f"{\"score\":${game.score}}\n")) else None)
```

`req.method`, `req.path`, `req.header(name)`, `req.param(name)` and `req.body` are what it has to go
on, and `json`, `text`, `bytes` and `error_response` make what goes back.

**A route can also forward to the built-in commands.** One added with `handle` answers a `Routed`:
`Respond(response)`, `Pass`, `Later(check, limit_ms)` (below), or `Forward(request)`, which runs the request through the built-ins
exactly as if a client had sent it. That is how a layer above names a target its own way and still
gets the watchable pointer: a forwarded `/click` puts in the same events, in the same frames, as a
client's `/click` with those coordinates, and the client is answered when the release is done.
`req.rewritten(path, query)` keeps the method, the headers and the body, so a parameter the new query
does not name (`button`, `clicks`) still comes from the client:

```sysl
control.handle((req) ->
    if req.path != "/click" then return Pass

    req.param("ref") match
        None -> Pass
        Some(name) -> ui.find(name) match
            Some(at) -> Forward(req.rewritten("/click", f"x=${at.x}&y=${at.y}"))
            None -> Respond(error_response(409, f"nothing is called $name")))
```

**A route can answer later.** `Later(check, limit_ms)` keeps the client waiting until `check` has an
answer, for a command that starts something whose end nobody can name beforehand. `check` is asked
once a `poll`, on the frame loop's thread, first in the poll that routed the request, until it answers
`Some`:

```sysl
control.handle((req) ->
    if req.path != "/fling" then return Pass

    list.fling()

    Later((last) ->
        if list.at_rest() then Some(text(200, "at rest"))
        else if last then Some(error_response(504, f"still moving at ${list.offset}"))
        else None, 2000))
```

Once the limit has passed it is asked one last time, and only then is `last` true, so it can answer with
how far things got; if it answers `None`, the client gets a 504 saying how long was waited. A limit of
zero or less asks once, with `last` true. Only that client waits: the window draws, other connections
are served, several may wait at once, and input sent after it is not held up. A client that hangs up
drops its check at the next poll. `control.active()` holds while one is waiting.

Routes of both kinds are asked in the order they were added. A forwarded request goes straight to the
built-ins, not back through the routes; a path no built-in has is a 404, the wrong method a 405, and
bad parameters a 400, as for a client's own. `reason_phrase` knows the common statuses a route
answers (201, 202, 204, 401, 403, 409, 410, 415, 422, 429, 501 besides the module's own).

`Window.title()` reads back what `create_window` or `set_title` set, which a test of a program's
title wants.

**A program drawing with the GPU** delivers the frame itself, only when one is wanted, so it reads back
nothing otherwise: `if control.wants_shot()`, copy the frame to a transfer buffer as `gpu_tests.sysl`
does, then `control.deliver_rgba(width, height, pixels)`. A window created with `WINDOW_HIDDEN` works
the same, since the events go on SDL's queue and the renderer draws where it draws.

**A program that sleeps** until an event has to wake to `poll` a few times a second, since a client
arriving raises no SDL event, and should keep drawing while `control.active()` holds. The whole of
this is `examples/control`.

**The socket** is created owner-only: it is bound in a private directory, given its mode there and
only then renamed into place, so at no moment is it open wider. A socket a dead program left is
replaced; a live one, or anything at the path that is not a socket, is refused. `control.close()`, or
the last reference going, removes the file. Nothing here blocks the frame: the listener and the
connections are non-blocking, a poll reads at most 64 KB and spends at most 2 ms writing, and a client
that stalls is hung up on after ten seconds. A send to a client that has gone is an error
(`sysl.net`'s `peer_closed`), so it costs the connection and nothing else; the process's `SIGPIPE`
disposition is left alone. Accepted connections get a 4 MB send buffer, so a large `/shot` is not
carried 8 KB a frame.

Connections are one request each, and the answer closes them. Deliberately absent: keep-alive and
chunked uploads, JSON request bodies (a parameter is what `curl -d` writes), and any access control
beyond the socket file's owner.

## Events

`SDL_Event` is a union of about thirty structs in 128 bytes. `c` declares it as the header every
event begins with plus a view per variant, and the accessors here reinterpret into whichever view a
field belongs to — so there is no shim and no hand-written offset arithmetic at a call site.

A field is only meaningful for the matching kind. That is what a union means and no binding can make
it otherwise: match on `kind()` first.

`register_events(count)` reserves a range of event types for the program's own use and answers the
first, or `None` when SDL has none left; `user_event_of(kind, code)` builds one to `push_event`, and
it polls back as `EventKind.Other(kind)`.

`window.properties()` answers the window's property bag, where SDL keeps the native handles:
`pointer(name)` is `Option[*u8]` (`None` where absent), and `number`, `text`, `boolean` and `has`
read the other types. The names are `PROP_WINDOW_COCOA_WINDOW_POINTER`,
`PROP_WINDOW_COCOA_METAL_VIEW_TAG_NUMBER`, `PROP_WINDOW_WIN32_HWND_POINTER`,
`PROP_WINDOW_X11_DISPLAY_POINTER`, `PROP_WINDOW_X11_WINDOW_NUMBER` and
`PROP_WINDOW_WAYLAND_SURFACE_POINTER`. The bag is borrowed from the window and not destroyed by the
program; under the dummy driver none of the native handles exist.

`get_hint(name)` reads a hint back as `Option[string]` (`None` where unset) and
`get_hint_boolean(name, default)` as a flag, beside `set_hint` and `reset_hint`. Every `SDL_HINT_*`
name in `SDL_hints.h` is a `HINT_*` constant, such as `HINT_QUIT_ON_LAST_WINDOW_CLOSE` and
`HINT_VIDEO_DRIVER`, spelled as the header spells it.

A window is asked to `maximize()`, `minimize()` and `restore()`, and `sync()` waits for the platform
to act; `is_maximized()` and `is_minimized()` read the state back from `flags()`. Under the dummy
video driver the requests may be refused, so the tests pin that the readers agree with the flags.
`window_count()` is how many windows SDL holds open now.

## One loop for SDL and kairos: the `kairos` feature

SDL waits for events in `SDL_WaitEventTimeout`, and a [kairos](https://github.com/sysl-lang/kairos)
event loop waits for its timers and sources in its driver; each would block the main thread where
the other cannot see it. With the `kairos` feature on, `sh.sysl.sdl3.pump` is a kairos `Pump` over
SDL's queue, and `pumped` from `sh.sysl.kairos.pump` composes it with any kairos driver into one wait:

```
dependencies {
  sdl3 { git = "github.com/sysl-lang/sdl3", version = "0.3.34", features = [kairos] }
  kairos { git = "github.com/sysl-lang/kairos", version = "0.1.18" }
}
```

```
import sh.sysl.kairos.event_loop
import sh.sysl.kairos.host.host
import sh.sysl.kairos.pump.pumped
import sh.sysl.sdl3.Event
import sh.sysl.sdl3.pump.sdl_pump

val sink: &Fn(Event) -> unit = (e) -> route(e)
val lp = event_loop(pumped(host(), sdl_pump(sink).expect("on the main thread")))
```

**Where an event goes is the caller's.** `sdl_pump(sink)` takes a `&Fn(Event) -> unit`, and every
event the pump takes off SDL's queue goes to it, in order, on the loop's thread. The pump keeps one
event type for itself — its wake, a user event of a type `register_events` reserved, never
`EVENT_USER`, so a program's own `user_event` is never mistaken for it — and that one never reaches
the sink; `wake_type()` names it.

| member | |
|---|---|
| `active` | SDL's events subsystem is initialised. Before `init` the loop is its inner driver's alone, so a pump may be made at start-up, before the program knows it will open a window |
| `wait` | `SDL_WaitEventTimeout`, the timeout rounded up to whole milliseconds and clamped to `i32` (`SDL_WaitEvent` with none), then the queue drained |
| `poll` | the queue drained, without waiting |
| `busy` | a window is open, which keeps the loop alive while a task waits for input on it |
| `waker` | pushes the wake event from any thread, at most one queued however many wakes arrive |

`sdl_pump` answers `Err(PumpError.NotMainThread)` anywhere but the main thread, since SDL's waits
belong there and the pump's wait runs inside the loop's pass, and `Err(PumpError.NoEventType)` when
SDL has no user event type left to reserve. With the feature off the module is empty and kairos is
neither fetched nor built.

## Audio

Playback is on the **queue model**: SDL runs its own audio thread and pulls from the stream, and the
program pushes a finished buffer. Nothing in this package is ever called from SDL's audio thread.

That is deliberate. SDL's other model hands the device a callback it invokes on a thread sysl did
not start, which would mean adjusting reference counts outside anything this package has established
the atomicity of. The queue model asks that of nobody and costs a buffer's latency. `sdl3-mixer` is
the answer for anything more.

**Recording is the same model run the other way**: SDL's thread fills the stream from the microphone,
and the program takes what has arrived whenever it likes — once a frame is the usual rhythm.

```
val mic = open_recording_stream(48000).expect("a microphone")   // mono f32 by default
var samples: []f32 = [0.0; 4096]

loop
    val n = mic.read(samples).unwrap_or(0)      // as many as have arrived, never more than fit
    analyse(samples[0..<n])
```

`available()` is the byte count a read would take, in the format the program asked for;
`read_bytes` is the same read in the stream's own sample format.

**Opening the microphone is a permission, asked at the open.** On Android the application's
`AndroidManifest.xml` has to declare

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

and SDL's Android layer then asks the user from inside `open_recording_stream`, which blocks until
they answer. A refusal — or a manifest without the line, which Android refuses without asking — makes
the open answer `None`, with `error()` saying *"This app doesn't have RECORD_AUDIO permission"*. On
macOS the system asks once, on behalf of whatever launched the program: the terminal, for a program
run from one.

## GPU

`SDL_GPU` is bound for drawing a 3D scene: a device, shaders, graphics pipelines, vertex and index
buffers, transfer buffers, textures (colour and depth), samplers, command buffers, render and copy
passes, draws, the swapchain, fences and texture readback. The numbers (`GPU_TEXTUREFORMAT_*`,
`GPU_COMPAREOP_*`, and the rest) come from `SDL_gpu.h` by the C compiler, like every other constant
here.

```
init(INIT_VIDEO)
val dev = gpu_device(GPU_SHADERFORMAT_MSL, debug = true).unwrap()
val vs = dev.shader(source, GPU_SHADERFORMAT_MSL, GPU_SHADERSTAGE_VERTEX, "vertex_main").unwrap()
val color = dev.texture(GPU_TEXTUREFORMAT_R8G8B8A8_UNORM, GPU_TEXTUREUSAGE_COLOR_TARGET, 64, 64).unwrap()

val cmd = dev.command_buffer().unwrap()
val pass = cmd.render_pass([color_target_clear(color, 0.0, 0.0, 1.0, 1.0)]).unwrap()
pass.bind_pipeline(pipeline)
pass.draw(3)
pass.finish()
cmd.submit()
```

- **Creation answers `Result[&T, string]` and the `Err` is the driver's own reason.** SDL's Metal and
  Vulkan drivers report a shader that will not compile through the log and leave `error()` empty, so
  the binding points SDL's log at a capture for the length of each creation call. That state is
  process-wide: create resources from one thread at a time.
- **Everything made from a device holds the device**, so it is destroyed after the last thing made
  from it. Command buffers, passes and a window's swapchain texture are not owned handles: a command
  buffer is spent by `submit`, a pass by `finish`.
- **A device needs the video subsystem, and no window.** `init(INIT_VIDEO)` is enough; the tests render
  into a texture and read it back, and open nothing. SDL's `dummy` video driver has no GPU backend, so
  the tests use the platform's own driver, which on macOS needs a shell inside the desktop session.
- **Shaders are the program's.** SDL takes MSL source or metallib on Metal, SPIR-V on Vulkan, DXIL on
  Direct3D 12; `shader_formats()` says which a device takes, and a shader in another format is an
  `Err` rather than the assertion SDL raises.
- **`create_gpu_renderer`, `offscreen_gpu_renderer` and `gpu_renderer_device`** bind the 2D renderer on
  a GPU device, with a window or drawing into a target texture. `gpu_texture_view` lets that renderer
  draw a texture the device made, without a copy, and `BlendMode.Premultiplied` composites pixels whose
  colour is already multiplied by their alpha. The tests use the offscreen one; `sysl-lang/syslui-sdl`'s
  `examples/cube` runs the windowed one, swapchain included.
- **Absent on purpose:** compute passes and pipelines, indirect draws, `SDL_BlitGPUTexture`, mipmap
  generation, and the Xbox suspend calls. A viewport draws; the rest is mechanical to add when a
  program needs it.

## Tests

```
sysl test .
```

A hundred and twenty-four tests, run headless against a real SDL3 — the dummy video and audio drivers create
windows, renderers, textures and devices and draw into memory, so nothing here needs a display or a
sound card. `sysl test` on the package turns every feature on; `sysl test --no-default-features .`
leaves the `kairos` feature off and runs the rest without fetching kairos. No test opens a file
dialog's panel: `dialog_tests.sysl` calls the function SDL calls, with SDL's lists, from a second
thread as well as the first, and one test builds `examples/file-dialog`, so `sysl` has to be on the
`PATH` and the run has to start at the repository's root. The pump's
fourteen need only SDL's events subsystem: a wake or an event pushed from a second thread ends a wait with no timeout, a kairos timer
and an SDL event run in one loop over `pumped(host(), …)`, and the wake never reaches the sink.

**The eleven GPU tests are the exception to "headless"**: SDL's dummy video driver has no GPU backend,
so they start the platform's own video subsystem and need a macOS shell inside the desktop session
(`launchctl managername` says `Aqua`). They still open no window. Two overlapping triangles at
different depths are drawn into a colour texture with a depth texture, in both draw orders, and the
pixels are read back and asserted exactly; a third test draws with the depth test off and shows the
last draw winning instead, which is the evidence the first two are about depth.

**Half of them exist to pin the enumerations.** Every `code` and `of` is a `match` against a name
the C compiler resolved, so a *typo* is impossible — but that the right variant sits on the right
side of an arrow is checked by nothing at all, and a mapping with two lines swapped compiles, links
and asks SDL for the wrong thing. So each enumeration is walked both ways, and several are pushed
through SDL itself: the name it gives a format, the flags it reports for a window it made, the
number it stores in a texture's property bag, and the pixel that comes back after a blend — which is
the only way to see that `BlendMode.Blend` reached the library rather than merely type-checked.

The struct layouts are pinned the same way: `SDL_Event` is 128 bytes, `SDL_Surface` 48, `SDL_Vertex`
32, and every variant view is built as C lays it out and read back through the public accessors, so
a field at the wrong offset fails a test rather than answering plausible nonsense.

## License

ISC — see [LICENSE](LICENSE).
