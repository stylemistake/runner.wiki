**Q:** Isn't Bash itself fundamentally a task runner?

Bash is a scripting language, not a task runner by design. My library is a very
thin layer around `bash` for declaring tasks, which can be run concurrently and
individually, from CLI. It doesn't restrict you in any way, you write a script
as you always do.

**Q:** Why should i use it?

* This library is very lightweight and easy to bundle within your project.
* When you got nothing else, but `bash`.
* If you already know `bash`, there is no new syntax to learn!
* You can run tasks in parallel. Even single core systems may benefit from
this, especially if tasks are more IO oriented.

**Q:** Why not to use `make` / `ant` / ...?

* `ant` has a benefit of being cross-platform (it has built-in *coreutils*-like
features and some others), and many implementations exist; but if you need
something outside the box, you end up tying everything to existing OS
infrastructure anyway; it also has the drawback of using XML - you write a lot
just to do something simple.
* `make` is awesome, because it uses a very compact syntax and does a lot under
the hood, but it's very opinionated about it, so if you need to run a generic
script, you call it from `make`. If all you do is run scripts, then why `make`?
* Yet another dependency. If you're already using many build tools in
your project, another one will just add more confusion.

I would also like to mention [Manuel], which is a similar task runner for
`bash`. Feel free to check it out, too.