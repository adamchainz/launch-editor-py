=========
Changelog
=========

Unreleased
----------

* Detect the connected editor in remote sessions of VS Code and its forks, such as in WSL, over SSH, or in dev containers.

  Thanks to srosthai for the original change in `launch-editor PR #178 <https://github.com/vitejs/launch-editor/pull/178>`__.

* On macOS, skip running editors whose command isn’t installed on ``PATH``, such as Cursor without its ``cursor`` command, moving on to the next option.

  Thanks to Ym for the original change in `launch-editor PR #179 <https://github.com/vitejs/launch-editor/pull/179>`__.

1.3.0 (2026-12-06)
------------------

* Detect Zed running on Linux.
  Its app process is named ``zed-editor``, which wasn’t matched.

  When Zed is detected running on Linux, use its command under the names some distributions rename it to: ``zeditor`` or ``zedit``, falling back to ``zed``.
  Those names also open at a given line and column.

  `PR #8 <https://github.com/adamchainz/launch-editor-py/pull/8>`__.
  Thanks to 0froq for the original change in `launch-editor PR #175 <https://github.com/vitejs/launch-editor/pull/175>`__.

* Support the `Athas <https://athas.dev/>`__ editor, detecting it running and opening it at a given line and column.

  `PR #9 <https://github.com/adamchainz/launch-editor-py/pull/9>`__.
  Thanks to Mehmet Ozgul for the original change in `launch-editor PR #158 <https://github.com/vitejs/launch-editor/pull/158>`__.

1.2.0 (2026-11-08)
------------------

* Lazily import dependencies on Python 3.15+.
  This reduces the import time by about 4ms / 20%.

  `PR #7 <https://github.com/adamchainz/launch-editor-py/pull/7>`__.

1.1.0 (2026-11-05)
------------------

* Add ``terminal`` argument to ``launch_editor()`` and ``guess_editor()``.
  Pass ``terminal=False`` to skip terminal editors, such as Vim, when they would take over the terminal of a web server.

  `PR #4 <https://github.com/adamchainz/launch-editor-py/pull/4>`__.

* Only pass the line and column as separate arguments to the ``LAUNCH_EDITOR`` command, not to other editors chosen while it’s set.

  `PR #5 <https://github.com/adamchainz/launch-editor-py/pull/5>`__.

1.0.0 (2026-10-29)
------------------

* Initial release, ported from `launch-editor <https://github.com/vitejs/launch-editor>`__ 2.14.2.
