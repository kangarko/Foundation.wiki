To have Folia support using Foundation in your plugin:

- Never call Bukkit#getScheduler()
- Instead, call Common#runX methods, which support both Folia and Paper.
- Replace all BukkitRunnable with SimpleRunnable.
- To cancel all tasks, call Common#cancelTasks
- To cancel a specific task, keep its copy from Common#runX and call the cancel() method inside of it.