# Language feedback

What writing the library in Ernest felt against the report's five principles, a line each. A line's issue on Ernest's tracker, https://github.com/ernest-language/ernest/issues, holds it whole, and the line goes when the issue closes.

- **`ern doc` writes a type's constructors under the last heading of its doc block, so under *Examples*.** ernest-language/ernest#192.
- **A manual page's signature is one line, however long.** ernest-language/ernest#193.
- **No function removes a directory with what it holds.** ernest-language/ernest#194. Ernest takes no such function, and the page of `Fs.makeTempDir` will show how its directory is removed, as `test/two_nodes.ern`'s `removedTree` does it.
- **A link to a package's page under `/projects/` ends in 404.** ernest-language/ernest#195.
