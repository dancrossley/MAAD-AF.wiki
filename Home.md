# MAAD-AF Wiki

This folder is a repo-local wiki for understanding how MAAD-AF is put together and how to operate it safely on a new host.

It is organized around the questions that come up most often when changing or testing the tool:

- [Getting Started](https://github.com/dancrossley/MAAD-AF/wiki/Getting-Started)
- [Execution-Flow](https://github.com/dancrossley/MAAD-AF/wiki/Execution-Flow)
- [Authentication and Access](https://github.com/dancrossley/MAAD-AF/wiki/Authentication-and-Access)
- [Feature to Session Matrix](https://github.com/dancrossley/MAAD-AF/wiki/MAAD-Feature-to-Entra-M365-Session-Matrix)

## What This Wiki Covers

- how MAAD-AF starts and loads its code
- how the menu dispatches feature functions
- why there are multiple access options in the `Access` menu
- which features depend on which service session
- where the current structure is strong, where it is fragile, and how to refactor it safely

## Notes

- This wiki reflects the current Entra-based branch structure and behaviour.
- Some feature paths still use alias-backed legacy AzureAD cmdlets internally, but their intended session model is documented here using the current Entra/Graph architecture.