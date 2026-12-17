# File Handles

**Expose. Explore. Explain.**

File Handles is a read-only global Linux file-description and inode-allocation inspector using procfs.

Current release: **0.0.9**

Repository: <https://github.com/linspectacles/file-handles>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/file-handles.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/file-handles.png"
      alt="File Handles screenshot"
      width="900"
    >
  </a>
</p>

## Overview

File Handles answers a focused question: **what global file-description and inode allocation values is the running kernel reporting?**

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Allocated file-description information from `/proc/sys/fs/file-nr`.
- System file-description maximum from `/proc/sys/fs/file-max`.
- Allocated/free inode information from `/proc/sys/fs/inode-nr`.
- Derived file-description limit usage from the reported allocated count and `file-max`.
- Metadata keeps the procfs field origin visible rather than turning the values into a process-level handle list.

## Data sources and acquisition

- `/proc/sys/fs/file-nr`.
- `/proc/sys/fs/file-max`.
- `/proc/sys/fs/inode-nr`.

## Interface

File Handles follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

**Options** provides **Appearance**, **Sources**, **Export**, and **About**.

## Read-only and scope boundaries

This is a global kernel allocation view, not a per-process open-file browser. The applet does not change kernel limits, close file descriptions or modify inode state.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Show / hide Metadata Details | `F3` |
| Toggle Horizontal / Vertical details | `Ctrl+L` |
| Refresh inventory | `Shift+F5` |
| Options | `Ctrl+/` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

The standalone launcher imports the `linspectacles_file_handles` package. If your extracted source folder has a different name (for example, `file-handles-main` after downloading from GitHub), rename it to `linspectacles_file_handles` first. Run the following commands from its parent directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_file_handles/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_file_handles/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
└── file_handles/
    ├── __init__.py
    ├── _support.py
    ├── applet.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

The applet saves Metadata Details layout and Metadata Details visibility.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/file-handles>
- Issues: <https://github.com/linspectacles/file-handles/issues>

<p align="center">
  <a href="https://github.com/linspectacles/file-handles">
    <img
      src="file_handles/icon.png"
      alt="File Handles"
      width="256"
    >
  </a>
</p>
