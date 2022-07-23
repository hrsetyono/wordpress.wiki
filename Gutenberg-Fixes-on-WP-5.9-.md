WordPress 5.9 introduced many breaking changes into Gutenberg, such as:

- **New Gallery markup** - The new one is better, but older theme doesn't support it
- **New Group markup** - The useful inner container is removed for unknown reason
- **Inspector getting more complex** - Now there are options to change padding, margin, and border in Group block. Although I can see this being useful, I don't want my client to have more options to mess up the layout even further.
- **Huge CSS on Head?** - Those CSS are written directly into Head, so it can't be cached properly.
- **Extra wrapper on blocks?** - Some blocks like Group and Buttons has this `wp-container-xx` class. The styling for those are inside Head too, which is bad. Moreover, this makes the CSS DevTools looks dirty.