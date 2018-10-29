# Change Key Bindings

This is about change mac os key bindings.

MacOS provide system-wide key bindings (which is called as Cocoa Text System) and belows describe how to change them.

## Brief Usage Example

Change Default Keybindings :

* `Home` and `End` : move cursor to the beginning (home) or end (end) of current line
* `PageUp` and `PageDown` : move cursor to the top (PageUp) and bottom (PageDown) of page

First, create (if not exists) Default Key Bindings setting file :

```
mkdir -p ~/Library/KeyBindings
vi ~/Library/KeyBindings/DefaultKeyBinding.dict
```

Second, chagne Default Key Bindings :

```
{
    /* home */
    "\UF729"        = "moveToBeginningOfLine:";
    "$\UF729"       = "moveToBeginningOfLineAndModifySelection:";

    /* end */
    "\UF72B"        = "moveToEndOfLine:";
    "$\UF72B"       = "moveToEndOfLineAndModifySelection:";

    /* page up/down */
    "\UF72C"        = "pageUp:";
    "\UF72D"        = "pageDown:";
}
```

Restart a application and the new keybinding will take effect in that application. (Note: Only applications that uses Cocoa Text System will support this)

Remember that you are changing system setting (in this case, just for the user you are logged in as) and you should always be careful when making system changes.

## Key Bindings Advanced

Prefix and Meanings :

| Prefix | Meaning
|--------|---------
| ~      | Option key
| $      | Shift key
| ^      | Control key
| @      | Command key
| #      | keys on number pad

Problems :

* Some combinations will not work
    - Key combination with the `Command` key usually will not work : Copy(`c`), Cut(`x`), Paste(`p`), Undo(`z`), Select All(`a`), Open(`o`), Close(`w`), Print(`p`), etc
    - Some combination with the `Option` key also will not work : combo-chars(`Option + n`, `Option + a`, etc)
* For some keypresses involving the `Shift` key such as typing "A" or "!", do not use `$a` or `$1`
    - just use the characters themselves like `A` or `!`. Use the dollar sign for special keys, for example: `$\UF72C` for `Shift + PageUp`
* It cannot set a key to launch a app or script.

Some standard function keys and their code designated by the Cocoa Text System :

| Key                     | Code
|-------------------------|----------
| Esc                     | `\U001B`
| Backspace/delete        | `\U007F`
| Tab                     | `\U0009`
| Enter/Return            | `\U000D`
| Enter (on number-pad)   | `\U0003`
| up arrow                | `\UF700`
| down arrow              | `\UF701`
| left arrow              | `\UF702`
| right arrow             | `\UF703`
| Home                    | `\UF729`
| End                     | `\UF72B`
| Page Up                 | `\UF72C`
| Page Down               | `\UF72D`
| Insert                  | `\UF727`
| Delete (forward delete) | `\UF728`
| F1                      | `\UF704`
| F2                      | `\UF705`
| F3                      | `\UF706`
| F4                      | `\UF707`
| F5                      | `\UF708`
| F6                      | `\UF709`
| F7                      | `\UF70A`
| F8                      | `\UF70B`
| F9                      | `\UF70C`
| F10                     | `\UF70D`
| F11                     | `\UF70E`
| F12                     | `\UF71F`
| F13                     | `\UF710`
| F14                     | `\UF711`
| F15                     | `\UF712`
| PrintScreen             | `\UF72E`
| ScrollLock              | `\UF72F`
| Pause                   | `\UF730`
| SysReq                  | `\UF731`
| Break                   | `\UF732`

The keycode for special key are defined in the file `/System/Library/Frameworks/AppKit.framework/Versions/C/Headers/NSEvent.h`.

Keybinding Action Code :

* Cursor movement : `moveUp:`, `moveDown:`, `moveLeft:`, `moveRight:`, `moveBackward:`, `moveForward:`, `moveWordBackward:`, `moveWordForward:`, `moveWordLeft:`, `moveWordRight:`, `pageUp:`, `pageDown:`, `moveToBeginningOfLine:`, `moveToEndOfLine:`, `moveToBeginningOfParagraph:`, `moveToEndOfParagraph:`, `moveToBeginningOfDocument:`, `moveToEndOfDocument:`
* Move Cursor and Extend Selection : `moveUpAndModifySelection:`, `moveWordLeftAndModifySelection:`, `moveToBeginningOfLineAndModifySelection:`
* Text editing :  `deleteBackward:`, `deleteWordBackward:`, `deleteToBeginningOfLine:`, `deleteToBeginningOfParagraph:`, `copy:`, `cut:`, `paste:`, `undo:`, `redo:`, `setMark:`, `yank:`, `deleteToMark:`, `selectToMark:`, `selectWord:`, `selectLine:`, `selectParagraph:`, `selectAll:`, `insertText:`, `insertNewline:`, `insertLineBreak:`

Key Sequence :

Set a sequence of keys for Save as `Control + x, Control + s` :

```
"^x" = { "^s" = "save:"; };
```

# References :

* [Cocoa Event Handling Guide - Text System Defaults and Key Bindings](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/EventOverview/TextDefaultsBindings/TextDefaultsBindings.html)
* [Mac: How to Change Keybinding](http://xahlee.info/kbd/osx_keybinding.html)
* [Mac OS X Keybinding Key Syntax](http://xahlee.info/kbd/osx_keybinding_key_syntax.html)
* [Mac OS X Keybinding Action Code](http://xahlee.info/kbd/osx_keybinding_action_code.html)
