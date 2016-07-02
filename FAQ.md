**Q:** Isn't Bash itself fundamentally a task runner?

Yes, you can use plain Bash to automate your tasks, but this task runner provides you convenience features, e.g. running individual tasks from CLI, autocompletion for task names, simple concurrency, etc.

**Q:** Why should I use it?

* It allows you to script your tasks like in any other task runner;
* This library is lightweight and easy to vendor within your project; (with just `src/runner.sh`)
* When you got nothing else, but `bash`;

**Q:** Why not to use `make` / `ant` / ...?

* `ant` has a benefit of being cross-platform (it has built-in *coreutils*-like
features and some others), and many implementations exist; but it comes with the
drawback of using XML - you write a lot just to do something very simple.
* `make` is awesome, because it uses a very compact syntax to describe relations
between files and recipes to produce them. Sometimes this is exactly what you need;
but sometimes you need some plain scripts, which aren't very convenient to write
with GNU Make.

I would also like to mention Manuel, which is a similar task runner. Feel free to check it out.