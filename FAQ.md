**Q:** Isn't Bash itself fundamentally a task runner?

Yes, you can use plain Bash to automate your tasks, but this task runner provides you convenience features, e.g. running individual tasks from CLI, autocompletion for task names, simple concurrency, etc.

**Q:** Why should I use it?

* For automating various tasks with the usual Bash scripts;
* It's lightweight and easy to vendor within your project; (just `src/runner.sh`)

**Q:** Why not to use `make` / `ant` / ...?

* `ant` has a benefit of being cross-platform (it has built-in *coreutils*-like
features and some others), and many implementations exist; but it comes with the
drawback of using XML - you write a lot just to do something very simple.
* `make` is awesome, because it uses a very compact syntax to describe file targets
and recipes to produce them. Sometimes this is exactly what you need;
But if you're writing a Makefile with all `.PHONY` targets, chances are that
`bash-task-runner` is really what you want.
