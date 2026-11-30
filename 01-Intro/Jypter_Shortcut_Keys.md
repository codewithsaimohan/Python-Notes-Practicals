# Jupyter Notebook Shortcut Keys

A beginner-friendly reference guide to useful keyboard shortcuts in
Jupyter Notebook. Learn to run cells, switch modes, manage cells, and
work more efficiently.

## Contents

-   [Jupyter Notebook Modes](#jupyter-notebook-modes)
-   [Most Important Shortcuts](#most-important-shortcuts)
-   [Command Mode](#command-mode)
-   [Edit Mode](#edit-mode)
-   [Cell Execution and Kernel](#cell-execution-and-kernel)
-   [Practice Workflow](#practice-workflow)
-   [Beginner Tips](#beginner-tips)
-   [Notes](#notes)

## Jupyter Notebook Modes

Jupyter Notebook has two main keyboard modes:

1.  **Command Mode** -- Manage cells: select, insert, delete, copy,
    move, or change their type.
2.  **Edit Mode** -- Type or modify content inside a cell.

-   Press `Esc` to enter Command Mode.
-   Press `Enter` to enter Edit Mode.

> **Tip:** Single-letter shortcuts such as `A`, `B`, `M`, and `Y`
> generally work in Command Mode. Press `Esc` first.

## Most Important Shortcuts

  Shortcut          Action
  ----------------- --------------------------------------
  `Shift + Enter`   Run cell and move to the next cell
  `Ctrl + Enter`    Run cell and stay in the same cell
  `Alt + Enter`     Run cell and insert a new cell below
  `Esc`             Enter Command Mode
  `Enter`           Enter Edit Mode
  `A`               Insert cell above
  `B`               Insert cell below
  `D`, `D`          Delete selected cell (press D twice)
  `Z`               Undo cell deletion
  `M`               Convert cell to Markdown
  `Y`               Convert cell to Code
  `C`               Copy selected cell
  `X`               Cut selected cell
  `V`               Paste cell below
  `Shift + V`       Paste cell above
  `H`               Show keyboard shortcuts help

## Command Mode

Press `Esc` before using these shortcuts.

  Shortcut       Action
  -------------- ------------------------------
  `A`            Insert a cell above
  `B`            Insert a cell below
  `D`, `D`       Delete the selected cell
  `Z`            Undo cell deletion
  `M`            Change cell to Markdown
  `Y`            Change cell to Code
  `C`            Copy cell
  `X`            Cut cell
  `V`            Paste below
  `Shift + V`    Paste above
  `Shift + M`    Merge selected cells
  `Up Arrow`     Select previous cell
  `Down Arrow`   Select next cell
  `H`            Show keyboard shortcuts help

## Edit Mode

Click inside a cell or press `Enter` to enter Edit Mode.

  Shortcut             Action
  -------------------- -------------------------------------------------------
  `Tab`                Indent or show code completion
  `Shift + Tab`        Show contextual help
  `Ctrl + ]`           Indent selected lines
  `Ctrl + [`           Dedent selected lines
  `Ctrl + /`           Comment or uncomment selected lines (where supported)
  `Ctrl + Z`           Undo text editing
  `Ctrl + Shift + Z`   Redo text editing
  `Ctrl + A`           Select all text in the cell
  `Ctrl + Home`        Move to beginning of cell
  `Ctrl + End`         Move to end of cell

## Cell Execution and Kernel

  -----------------------------------------------------------------------
  Shortcut                            Action
  ----------------------------------- -----------------------------------
  `Shift + Enter`                     Run cell and move to the next cell

  `Ctrl + Enter`                      Run cell and stay in the same cell

  `Alt + Enter`                       Run cell and insert a new cell
                                      below

  `I`, `I`                            Interrupt the running kernel (press
                                      I twice in Command Mode)

  `0`, `0`                            Restart the kernel (press 0 twice
                                      in Command Mode)
  -----------------------------------------------------------------------

## Practice Workflow

Try this sequence in a notebook:

1.  Press `B` in Command Mode to insert a cell below.

2.  Press `Enter` to edit the cell.

3.  Type this Python code:

    ``` python
    name = "Sai"
    print("Hello", name)
    ```

4.  Press `Shift + Enter` to run the cell.

5.  Select a cell, press `Esc`, then press `M` to convert it to
    Markdown.

6.  Press `Esc`, then `B` to insert another cell below.

7.  Use `Y` in Command Mode to convert the selected cell to Code.

## Beginner Tips

-   Start with `Shift + Enter`, `Esc`, `Enter`, `A`, `B`, `M`, `Y`, and
    `D`, `D`.
-   `D`, `D` means pressing the `D` key twice in succession.
-   Use Markdown cells for headings and explanations; use Code cells for
    Python instructions.
-   Press `H` in Command Mode to view shortcuts available in your
    environment.
-   Practise a few shortcuts each time you work in Jupyter Notebook.

## Notes

-   Shortcuts may differ between classic Jupyter Notebook, JupyterLab,
    and other notebook interfaces.
-   Operating-system and browser settings can affect some key
    combinations.
-   On macOS, some shortcuts may use `Cmd` instead of `Ctrl`.
-   If a shortcut does not work, open the shortcut help and check the
    active keymap.

------------------------------------------------------------------------

**Happy Learning!** Keep practising as you work through your Python
notes and practical exercises.
