Welcome to the emacs-scripts wiki!

Here, I will explain my customization setup those are different from vanilla GNU emacs.


### vc-dirx

*vc-dirx* provides `vc/dir`, a convenient alternative to `vc-dir`.

I've been using lots of version control system, Clearcase (ek!), CVS, Subversion, Bitkeeper, now GIT.  Although Emacs provide /vc/ package, there are many rich alternatives, pcvs (now it's built in to vanilla version), and magit (excellent GIT frontend).  My favorites are pcvs for CVS, and magit for GIT.  Even though the entry point of those functions are different, I do want to use single entry point shortcut for raising entry point command similar to `vc-dir`.

    (defvar vc/dir-function-alist
      '((Git . (vc/magit-status egg-status git-status))
        (SVN . svn-status)
        (CVS . vc/cvs-status))
      "association list for (VC-SYSTEM . DIR-FUNCTIONS)")

Here, for example, if the current buffer belongs to the GIT repository, `vc/magit-status` will be called if available.  If not, `egg-status` will be called, otherwise `git-status` will be called.  If none of those works, then `vc-dir` is called.

I already bound `vc/dir` to `f12` key like this:

    (when (locate-library "vc-dirx")
      (global-set-key [f12] 'vc/dir)
      (global-set-key [(control ?x) ?j] 'vc/dir))

### sunrise commander

Admittedly, I do not use sunrise commander a lot.  However, if I were dealing with lots of file operations, I would definitely use sunrise commander.  If you don't know the sunrise commander, it's a file manager very similar to the [midnight commander](https://www.midnight-commander.org/). Here are some of customization that I made:

Sunrise commander requires wide windows.  You'll need about 160-character-wide window if you want to feel comfortable.  Since I usually stick to 80-character-wide window, it is very inconvenient to switch to 160-width from 80-width or vice versa.

My idea was, when I entry the sunrise commander, I want to wide the current frame to launch the sunrise commander.  And, if I am to quit, I want the current frame to back to the my previous setting, normally 80-character-width.   In addition to this, when widening the current frame, I do not want to move the frame coordinate unless the widen frame does not fit to the display system.  For these requirements, I already bound helper functions to `sr-init-hook` and `sr-quit-hook`.

Another thing is, I usually uses two monitors (in one huge display mode), and have several Emacs frames.  So it's natural that I want to visit a file from Sunrise commander to another frame, not the same frame that Sunrise commander resides.   See [_sunrise.el](https://github.com/cinsk/emacs-scripts/blob/master/init/_sunrise.el#L87-L88) for this setup.  In addition to this,  in a file visiting frame, if you run `sunrise-cd-frame` (which already bound to `C-c C-j`), you'll back to the frame that Sunrise resides.

### shell

I'm trying to use `eshell` intentionally, however, some complicated command-line won't run in `eshell`.  Perhaps I did not provide the command with proper `eshell` syntax, but I don't have enough time and memory to fix them.

* `C-c d` will invoke `M-x shell`.
* `*shell*` buffer will be the login shell.  (easy to test `.profile` or `.bash_profile`)
* `*shell*` will aware of UTF-8 encoding. (Perhaps it's okay in recent Emacs without this.)
* `*shell*` will support ANSI colors
* `C-M-?` will invoke `eshell` and move to the directory of the current buffer.

### mail

I've already set up Emacs for sending mails using my Google account.  Feel free to read (mail.el)[https://github.com/cinsk/emacs-scripts/blob/master/init/mail.el]. If you want to use `M-x mail` using your Google account, create `$HOME/.authinfo` looks like this:

    machine imap.gmail.com login USER@gmail.com password PASSWORD port 993
    machine smtp.gmail.com login USER@gmail.com password PASSWORD port 587

Make sure that `.authinfo` has the access mode, 600.

### Korean

I am using 3-bul-sik keyboard layout to type Korean.   Feel free to read (korean.el)[https://github.com/cinsk/emacs-scripts/blob/master/init/korean.el].

### Fonts

I create simple key bindings to zoom in/out the current font size using the mouse wheel in 
(fonts.el)[https://github.com/cinsk/emacs-scripts/blob/master/init/fonts.el#L25-L54]

There are some known problems on CJKV glyph handling on current Emacs.  The thing is, characters of CJKV are wider than latin-based alphabets, and most of them are fixed width.  Tranditionally, it's best that the CJKV glyphs have exactly double width of fixed latin glyphs.   Unfortunately, most of the font providers ignore this fact, so that CJKV glyphs does not have double width.  Worse, some of CJKV fonts have very poor latin glyphs, so most CJKV people are accustomed to use two fonts; one for CJKV, and another for the latin glyphs.
 



