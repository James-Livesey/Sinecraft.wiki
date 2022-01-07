This page describes a list of recommended steps that you should take if you encounter a problem when playing Sinecraft. It's useful to refer to this page when any bugs arise with playing Sinecraft, or something happens and you don't quite know why.

## Failures when saving worlds or options
You may encounter unexpected crashes or failures (Sinecraft can also show a `Memory ERROR` debug message along with an error code) when saving a world or exiting the Options menu. The filesystem on Casio calculators can sometimes become a bit flaky over time, and so it's necessary to optimise the storage space (similar to defragmenting a computer's hard drive). You may also want to perform optimisation when saving or loading data such as your worlds is a bit slow (the `Saving...` message shows for around 0.5 seconds). Here's the steps to optimise your calculator's storage:

1. Exit to the calculator's main menu using the <kbd>MENU</kbd> button if you're not on the menu already.
2. Open the **Memory** app (on most calculators, this is shortcut key <kbd>tan</kbd> (F)).
3. Press <kbd>F5</kbd> to select the **Optimization** option.
4. Wait until your calculator has finished optimising its filesystem. This can take up to a minute.
5. Try playing Sinecraft and saving your world and/or options to see if the issue has resolved.

> **Note:** If your calculator crashed, then your worlds and/or options may not have saved and may have become corrupted.

### Explanation as to why this happens
Filesystem implementations on microcontrollers are often flaky in nature due to the way flash storage chips work. When saving data to flash storage, the original save file has to be deleted before the new save file is written (by replacing 1 bits with 0) — files can't be overwritten in storage. This can cause data to become fragmented over time since multiple copies of the file will be in storage (with only one copy being the new copy). Reading and writing to storage can then subsequently become slow and erroneous. Optimising storage rearranges the data and removes old copies of files before replacing the rest of the storage space with 1s again.

## "Update Sinecraft to play this world" when opening worlds
With some worlds, you may see the message "Update Sinecraft to play this world" upon attempting to open those worlds. This is usually possible when downloading worlds from the internet and putting them on your calculator. Sinecraft is backwards-compatible, meaning that older worlds can still be played on newer versions, but worlds created by newer versions of Sinecraft than the current installation of Sinecraft can't be played.

To fix this, download a new version of Sinecraft and copy the new `Sincft.g1a` file to your calculator, overwriting the old one. The worlds that are still on your calculator should still be playable, but newer worlds that encountered this issue should now also be playable.

### Explanation as to why this happens
Your calculator does not have a built in quantum time chip, and so cannot go into the future to understand how to open worlds created by versions of Sinecraft released after the present. Consider upgrading your calculator to a quantum computer to gain this capability (might cost a bit but definitely worth it in the long run).