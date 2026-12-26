# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`5618465`](https://github.com/Ajimaru/OctoPrint-BambuCam/commit/5618465671b13fc0fc8c9effb86c79ad0b8b042d)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_bambucam`](#octoprint_bambucam) · [`octoprint_bambucam.auto_led`](#octoprint_bambucamauto_led) · [`octoprint_bambucam.autosync`](#octoprint_bambucamautosync) · [`octoprint_bambucam.bambu_connector`](#octoprint_bambucambambu_connector) · [`octoprint_bambucam.connector_led`](#octoprint_bambucamconnector_led) · [`octoprint_bambucam.daemon`](#octoprint_bambucamdaemon) · [`octoprint_bambucam.ffprobe`](#octoprint_bambucamffprobe) · [`octoprint_bambucam.ftp`](#octoprint_bambucamftp) · [`octoprint_bambucam.gcode_thumb`](#octoprint_bambucamgcode_thumb) · [`octoprint_bambucam.ipcam_ftp`](#octoprint_bambucamipcam_ftp) · [`octoprint_bambucam.ipcam_sync`](#octoprint_bambucamipcam_sync) · [`octoprint_bambucam.mqtt`](#octoprint_bambucammqtt) · [`octoprint_bambucam.paths`](#octoprint_bambucampaths) · [`octoprint_bambucam.raw_files_ops`](#octoprint_bambucamraw_files_ops) · [`octoprint_bambucam.raw_library`](#octoprint_bambucamraw_library) · [`octoprint_bambucam.render_paths`](#octoprint_bambucamrender_paths) · [`octoprint_bambucam.render_presets`](#octoprint_bambucamrender_presets) · [`octoprint_bambucam.render_queue`](#octoprint_bambucamrender_queue) · [`octoprint_bambucam.render_registry`](#octoprint_bambucamrender_registry) · [`octoprint_bambucam.render_worker`](#octoprint_bambucamrender_worker) · [`octoprint_bambucam.timelapse_ops`](#octoprint_bambucamtimelapse_ops) · [`octoprint_bambucam.transcode`](#octoprint_bambucamtranscode)

**JavaScript:** [`octoprint_bambucam/static/js/BambuCam.js`](#octoprint_bambucamstaticjsbambucamjs) · [`octoprint_bambucam/static/js/settings_help.js`](#octoprint_bambucamstaticjssettings_helpjs)

## Python

### `octoprint_bambucam`

BambuCam OctoPrint plugin.

Provides a webcam stream and snapshot endpoint for Bambu Lab printers by
managing a ``webcamd`` daemon and exposing it through OctoPrint's webcam,
settings, template and simple-API plugin mixins.

#### class `BambucamPlugin`

Bases: `TimelapseOpsMixin`, `AutoSyncMixin`, `IpcamSyncMixin`, `RawFilesOpsMixin`, `AutoLedMixin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.EventHandlerPlugin`, `octoprint.plugin.WebcamProviderPlugin`

Manage the BambuCam ``webcamd`` daemon and expose it to OctoPrint.

Note: several OctoPrint mixin hooks (the SimpleApiPlugin methods,
``is_template_autoescaped``) are annotated with overly narrow return types
in OctoPrint's base classes (``-&gt; None`` / ``Literal[False]``) even though
the real plugin API expects Flask responses / dicts / bools. We return the
correct values here; ``reportIncompatibleMethodOverride`` is disabled in
``pyrightconfig.json`` so those accurate overrides do not get flagged.

<details>
<summary>Methods (22)</summary>

**`initialize()`**

Create the webcamd manager with its state callback and HTTP logger.

**`on_after_startup()`**

Start the render pipeline and, if enabled and configured, the webcamd daemon.

Render pipeline failures are logged and never block the daemon start.

**`on_shutdown()`**

Stop the render pipeline, LED monitor and timers, then the webcamd daemon.

**`on_event(event, payload) -> None`**

Fan a printer event out to the post-print pipelines.

``AutoSyncMixin.on_event`` drives the render-gate flags, lists the
SD-card and ``/ipcam`` baselines after ``PrintStarted`` and runs the
serial post-print pipeline; ``on_auto_led_event`` switches the chamber
light on/off around the job.

Called explicitly rather than through ``super()`` because the mixins
each own the hook name; adding a consumer means adding a call here.

The Bambu connector reports a resumed print as started again, and every
event twice while a lost connection lingers. Unless the printer was idle
in between, such a start is dropped: it would move the baselines past the
footage recorded before the pause and forget that the light was switched
by hand. While it asks for the print options, the connector may also
report the end of the print before as the one of the new print; an end
before anything was printed starts no pipeline.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_settings_restricted_paths()`**

Restrict the printer access code to admins.

**`get_settings_version()`**

Return the current settings schema version.

**`on_settings_migrate(target, current)`**

Drop settings that no longer back anything (OctoPrint hook).

``current`` is ``None`` for a config written before this plugin had a
settings version — which is every install carrying the dead keys.

**`on_settings_save(data)`**

Save the settings and restart or stop webcamd when daemon settings changed.

**Returns:** The settings diff returned by OctoPrint's ``SettingsPlugin``.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped() -> bool`**

Enable autoescaping for the plugin's templates.

**`get_template_configs()`**

Register the plugin's templates.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets.

**`get_webcam_configurations()`**

Describe the BambuCam webcam (stream and snapshot URLs) for OctoPrint.

**`take_webcam_snapshot(webcamName)`**

Yield a JPEG snapshot fetched from the local webcamd daemon.

**Parameters**

- `webcamName`: Name of the requested webcam (only one is provided).

**Raises**

- `WebcamNotAbleToTakeSnapshotException`: The daemon is not running or the snapshot URL is not a local HTTP URL.

**`get_api_commands() -> dict`**

Return the simple API commands and their required parameters.

**`is_api_protected() -> bool`**

Restrict the simple API to logged-in users.

**`on_api_get(request) -> flask.Response`**

Serve thumbnails or the daemon status; requires the settings permission.

Query parameters ``raw_thumb`` and ``thumb`` return a thumbnail image;
without them the current status is returned as JSON.

**`on_api_command(command, data) -> flask.Response | None`**

Dispatch a simple API command, checking non-admin commands first.

**`get_update_information()`**

Software-update hook config consumed by OctoPrint's updater.

**`get_timelapse_extensions()`**

Teach OctoPrint's native Timelapse tab to also list ``.avi`` files.

Bambu P1/A1 printers record timelapses as ``.avi`` (alongside ``.mp4``
on some firmware). OctoPrint's built-in tab only recognizes
``mpg/mpeg/mp4/m4v/mkv`` (see ``octoprint.timelapse._extensions``), so a
copied ``.avi`` would land in the folder but never appear. Registering
this ``octoprint.timelapse.extensions`` hook adds ``avi`` to the
allow-list. ``.mp4`` is already covered upstream.

**`get_additional_backup_excludes(excludes, *args, **kwargs)`**

Exclude bulky render dirs from OctoPrint backups.

Chunks are re-harvestable from the printer's ``/ipcam`` folder and
the work/trash dirs are transient, so backing them up only bloats
the archive. When the user excludes "timelapse" from the backup the
rendered videos are gone anyway, so the whole render tree (incl.
thumbs/metadata) is dropped for consistency.

</details>

### `octoprint_bambucam.auto_led`

Automatic chamber light around a print job (opt-in).

When ``auto_led`` is on, ``PrintStarted`` switches the printer light **on** and
the end of the print (``PrintDone`` / ``PrintFailed`` / ``PrintCancelled``)
switches it **off**, each after its own optional delay in seconds.

Only one switch is ever pending: a new print event cancels the previous timer,
so a print started during a pending off-delay aborts the off (and vice versa).
A paused print is deliberately *not* treated as finished — you often pause
specifically to look inside, and ``_print_active()`` counts a pause as active.

A manual toggle on the live stream wins for the rest of the running print: the
automation then leaves the light alone until the next ``PrintStarted`` resets
the override.

The light is switched off rather than restored to its pre-print state: the real
state is often unknown (``_led_state`` stays ``None`` until the monitor reports,
and the connector read needs BambuConnector active), so a "restore" would
silently degrade to "off" much of the time — worse than a predictable rule.

A duplicate ``PrintStarted`` (observed on the A1 mini) just
re-arms the same on-timer, and setting the light to the state it already has is
a no-op on the printer, so the whole path is idempotent.

``AutoLedMixin`` is mixed into ``BambucamPlugin`` and drives the light through
the plugin's ``_apply_led`` — the same connector → monitor → one-shot-MQTT
fallback chain the manual API toggle uses, sharing its busy flag so the two can
never open two sockets on the printer's fragile broker.

#### class `AutoLedMixin`

Switch the printer light on/off around a print job.

<details>
<summary>Methods (1)</summary>

**`on_auto_led_event(event, _payload) -> None`**

Arm the on/off switch when a print starts or ends.

Returns immediately — the delay and the MQTT round-trip both happen on
a daemon thread, so OctoPrint's event thread is never blocked.

</details>

### `octoprint_bambucam.autosync`

Automatic timelapse pull after a print finishes (opt-in).

When ``auto_sync`` is on, a finished print schedules a background pull of the
printer's new timelapse(s). The pull only starts once the system is idle — the
printer is not printing AND OctoPrint's own timelapse renderer is done — so we
never run two ffmpeg encodes at once or read a half-written file. See plan §10.

``AutoSyncMixin`` is mixed into ``BambucamPlugin`` and reuses the transfer
machinery from ``TimelapseOpsMixin`` (``_run_batch``, ``_already_copied``,
``_print_active``, ``_make_ftp``) plus the plugin's settings/logger/messages.

#### class `AutoSyncMixin`

Trigger an automatic timelapse pull when a print finishes.

<details>
<summary>Methods (3)</summary>

**`on_event(event, payload) -> None`**

Track OctoPrint's render state and trigger auto-sync on print end.

**`note_own_movie(movie_path: str) -> None`**

Record a movie path we are about to fire ``MovieDone`` for, so the
event handler ignores it (otherwise our own copy would look like an
OctoPrint render and flip the gate flag).

**`handle_pipeline_status() -> flask.Response`**

Return the pipeline busy flag + harvest progress (UI polling).

</details>

### `octoprint_bambucam.bambu_connector`

Best-effort discovery of connection data from OctoPrint-BambuConnector.

If that plugin (id ``bambu_connector``) is installed, it already knows the
printer's host/serial/access_code, so we can offer an "auto" config mode that
reuses them. It keeps those on the OctoPrint 2.0 connection profile
(``printerConnection.preferred.parameters``), not in plain plugin settings, so
detection reads the profile (when ``connector == "bambu"``) and falls back to
the plugin settings. Best-effort throughout: never raises, never hits the
network, reports ``available=False`` (→ manual entry) when nothing is trusted.

#### class `ConnectorInfo`

What we could discover about the printer from BambuConnector.

``available`` is True only when the plugin is installed *and* we found at
least a host + access code we can reuse. ``hostname``/``access_code``/
``serial`` may be ``None`` individually.

<details>
<summary>Methods (2)</summary>

_property_ **`available() -> bool`**

True when there is enough to auto-fill the connection fields.

**`as_dict() -> dict`**

Serialize for the frontend. The access code is never sent back to
the browser as plaintext — only whether one is present.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`detect(plugin_manager, settings) -> ConnectorInfo`**

Best-effort probe for BambuConnector's printer connection data.

Never raises and never touches the network. Returns a
:class:`ConnectorInfo`; when nothing trustworthy is found, ``available`` is
False and the caller should leave the user in manual-entry mode.

</details>

### `octoprint_bambucam.connector_led`

Drive the printer light through OctoPrint-BambuConnector's connection.

The Bambu A1 mini's local MQTT broker tolerates only ~1-2 connections, and
OctoPrint-BambuConnector keeps one open permanently to drive the printer.
Opening a *second* connection from BambuCam therefore fails intermittently with
a TLS handshake timeout — which is what the standalone
:mod:`octoprint_bambucam.mqtt` client hits.

When BambuConnector is the active connection we instead drive the light over its
already-open connection: it wraps the printer with ``bambu_printer_manager``
(``bpm``), whose ``BambuPrinter`` object exposes a ``light_state`` property
(getter = real state, setter publishes the toggle over the open socket). We
reach it through OctoPrint 2.0 internals
(``printer.current_connection`` / ``printer._connection`` →
``ConnectedBambuPrinter._client`` → ``bpm.BambuPrinter``).

Every access is best-effort and defensive: any missing attribute or wrong type
means "not available" rather than a crash, so the caller can fall back to the
standalone MQTT client.

#### Functions

<details>
<summary>Functions (3)</summary>

**`available(printer, logger=None) -> bool`**

True when the light can be driven via BambuConnector's connection.

**`set_chamber_light(printer, on: bool, logger=None) -> bool`**

Set the printer light over BambuConnector's connection.

Returns ``True`` on success, ``False`` when the connector path is
unavailable (so the caller can fall back to the standalone client). Never
raises.

**`current_state(printer, logger=None) -> bool | None`**

Return the real light state from BambuConnector, or ``None``.

Reads ``bpm.BambuPrinter.light_state`` (a bool). Any missing attribute or
error yields ``None`` (state unknown).

</details>

### `octoprint_bambucam.daemon`

Process manager for the vendored webcamd-bambu MJPEG daemon.

Runs ``vendor/webcamd_bambu/webcam.py`` as a supervised child process:
start/stop/restart, stdout/stderr log pumping into the plugin logger, and a
watchdog that restarts the daemon with exponential backoff after unexpected
exits. The daemon's working directory is the vendor directory so that the
``--showfps`` watermark can resolve its bundled TTF font via a relative path.

#### class `WebcamdManager`

Supervise the vendored ``webcamd`` child process.

Handles start/stop/restart, pumps the child's output into the plugin
logger, and runs a generation-tracked watchdog that restarts the daemon
with exponential backoff after unexpected exits while guaranteeing only one
daemon ever runs at a time.

<details>
<summary>Methods (9)</summary>

**`__init__(logger, on_state_change=None, http_logger=None)`**

**Parameters**

- `logger`: plugin logger; child output is forwarded here
- `on_state_change`: optional callable(state: str, detail: dict) called on "started", "stopped", "crashed", "gave_up"
- `http_logger`: optional logger for the daemon's --loghttp output; those lines are routed here instead of the main plugin log

**`start(config)`**

Start the daemon with the given config dict (see plugin settings).

Returns (ok, error_message).

**`stop()`**

Terminate the running daemon (if any) and supersede its watchdog.

**`restart(config=None)`**

Stop and start again, reusing the last config unless one is given.

Returns (ok, error_message).

**`is_running()`**

Return True while the daemon process is alive.

**`status()`**

Return a snapshot dict of daemon state for the API/frontend.

**`fetch_info()`**

GET /?info from the daemon (always via loopback).

Returns a dict or None. The vendored daemon already redacts the access
code, but strip it again here so the frontend can never receive it even
if the vendor patch is lost in an upstream update.

_staticmethod_ **`port_in_use(port, bind_address='127.0.0.1')`**

Return True if the given port is already bound on the host.

_staticmethod_ **`test_connection(hostname, access_code, timeout=10.0)`**

Probe the printer camera port using the §2.2 handshake.

Returns (ok, reason) with reason in
("ok", "unreachable", "auth_failed", "timeout", "error").

</details>

### `octoprint_bambucam.ffprobe`

Probe a video file's metadata via ``ffprobe`` (JSON output).

The render pipeline needs duration, resolution, frame rate, codec and size of
the harvested ``/ipcam`` chunks to drive the library table and the render
defaults. ``FfprobeRunner`` wraps a single ``ffprobe -print_format json`` call
behind an injectable runner so it stays unit-testable without ffprobe present.

The ffprobe binary path mirrors the transcoder rule (plan §Opt. 16): the caller
passes an explicit plugin setting, falling back to the binary next to
OctoPrint's ``webcam.ffmpeg`` when that setting is empty.

#### class `FfprobeError`

Bases: `Exception`

ffprobe failed; carries a short ``reason`` for logging/UI.

#### class `FfprobeRunner`

Probe video metadata with ``ffprobe``, JSON output.

Construct with the resolved ffprobe path (empty/``None`` means ffprobe is
not configured and :meth:`available` is ``False``). ``runner`` is the
injection seam used by tests to avoid spawning a real process.

<details>
<summary>Methods (3)</summary>

**`available() -> bool`**

True when an ffprobe path is configured.

**`status() -> dict`**

Report ffprobe availability for the settings indicator.

``configured`` is True when a path is set; ``executable`` additionally
checks the file exists and is runnable (mirrors the transcoder status
contract so the UI can reuse the same indicator).

**`probe(video_path: str) -> dict`**

Return ``{duration, width, height, fps, codec, size}`` for a video.

Runs ``ffprobe -show_format -show_streams`` and reduces the JSON to the
fields the library needs. ``size`` is taken from the local file (not
the probe) so it is always present. Raises :class:`FfprobeError` when
ffprobe is unconfigured, the file is missing, or ffprobe fails.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`fallback_ffprobe_path(ffmpeg_path: str | None) -> str | None`**

Guess the ffprobe path sitting next to ``ffmpeg_path``.

OctoPrint only stores the ffmpeg binary; ffprobe normally lives in the
same directory under an analogous name. Returns ``None`` when ffmpeg is
unset or no sibling ffprobe exists.

</details>

### `octoprint_bambucam.ftp`

FTPS client for downloading Bambu Lab printer timelapse videos.

The printer's SD card is served over **implicit FTPS on port 990** (user
``bblp`` / LAN access code). ``ImplicitFTP_TLS`` adds the two things stdlib
``ftplib`` lacks: implicit TLS (wrapped from byte 0) and data-connection TLS
session reuse (`bpo-25437`), without which every ``LIST``/``RETR`` aborts.
``BambuTimelapseFtp`` is the lockable, context-manager service the plugin uses.

#### class `FtpError`

Bases: `Exception`

An FTP operation failed, carrying a classified ``reason``.

``reason`` is one of ``unreachable`` / ``auth_failed`` / ``tls_error`` /
``timeout`` / ``network`` so the caller (and ultimately the UI) can show a
friendly, translated message without parsing raw FTP strings.

#### class `ImplicitFTP_TLS`

Bases: `ftplib.FTP_TLS`

``FTP_TLS`` variant for Bambu printers.

Adds implicit TLS on the control socket and control-&gt;data TLS session
reuse (vsftpd requires it).

<details>
<summary>Methods (3)</summary>

_property_ **`sock() -> socket.socket | None`**

The control socket (typeshed types this as a plain attribute).

**`sock(value: socket.socket | None) -> None`**

Wrap the control socket in TLS immediately (implicit FTPS).

**`ntransfercmd(cmd, rest=None)`**

Open a data connection, reusing the control TLS session.

</details>

#### class `BambuTimelapseFtp`

Lockable, context-managed FTPS service for the printer's timelapses.

One instance manages **one** connection (the printer allows ~1 at a time).
Open it as a context manager (or via ``open()`` / ``close()``) and call
``list_timelapses`` / ``download`` / ``delete`` on the open session.
All operations are serialized by a per-instance lock.

<details>
<summary>Methods (7)</summary>

**`open() -> None`**

Connect and log in. Idempotent within a batch.

**`close() -> None`**

Best-effort ``quit()`` then ``close()``.

**`list_timelapses() -> list[dict]`**

Return ``[{"name", "size", "date"}]`` for the timelapse videos.

Tries ``MLSD`` (size + modify time) first, falls back to ``NLST`` +
``size()``. An empty or missing folder is a valid empty result, not an
error. Filters to :data:`VIDEO_EXTENSIONS`. Lists ``LIST_DIR`` so
subclasses (``BambuIpcamFtp``) can point at another folder.

**`remote_size(name: str) -> int | None`**

Return ``ftp.size(name)`` for the disk-space pre-check / progress.

**`download(name: str, dest_path: str, *, progress_cb: Callable[[int, int | None], None] | None=None) -> int`**

Stream ``RETR &lt;name&gt;`` to ``dest_path`` atomically; return bytes.

Writes to a temp file in the **same folder** as ``dest_path`` (so the
final rename is an atomic same-device move), opened with
``O_EXCL|O_NOFOLLOW`` so a planted symlink can't redirect the write and
an existing file is never clobbered. On any failure the partial temp
file is removed. The caller is responsible for building a safe,
contained ``dest_path`` (see ``__init__.py`` / plan §5.7).

``progress_cb(transferred, total)`` is invoked from the chunk callback.

**`delete(name: str) -> None`**

Issue ``DELE &lt;name&gt;`` on the open session.

Rejects unsafe names first. Raises on FTP error so the caller can
classify/report. The caller (not this method) enforces the §5.9 guards
(print-active, confirmation, copy-verified-before-delete).

**`fetch_thumbnail(name: str) -> bytes | None`**

Return the JPEG preview bytes for video ``name``, or ``None``.

The printer stores ``/timelapse/thumbnail/&lt;videostem&gt;.jpg``. Streams it
into memory (capped at :data:`MAX_THUMBNAIL_BYTES`). A missing thumbnail
is a normal ``None`` result, not an error. Rejects unsafe names first.

</details>

### `octoprint_bambucam.gcode_thumb`

Locate a print job's gcode preview image (from OctoPrint-BambuConnector).

When the user opts in, the rendered clip's thumbnail is the print job's slicer
plate preview instead of a video frame. Bambu Connector stores that preview at
``&lt;basedir&gt;/data/bambu_connector/thumbs/&lt;gcode-name&gt;/plate_1.png``. This module
resolves that path safely (no traversal outside the connector thumbs dir) and
converts it to the ``.thumb.jpg`` OctoPrint's Timelapse list expects.

#### Functions

<details>
<summary>Functions (3)</summary>

**`gcode_thumb_source(plugin_data_folder: str, gcode_name: str) -> str | None`**

Path to a print job's gcode preview PNG by exact file name, or ``None``.

``gcode_name`` is the job's file name (e.g.
``OctoPrint-Upload_red.gcode.3mf``); its basename is the per-job
sub-directory under Bambu Connector's ``thumbs``. Returns the
``plate_1.png`` path only when it exists and stays contained inside the
connector thumbs directory. Used by the SD-timelapse path, which knows the
real gcode name from the PrintDone payload.

**`gcode_thumb_source_by_stem(plugin_data_folder: str, stem: str) -> str | None`**

Path to a gcode preview PNG matched by a print-id **stem**, or ``None``.

The Raw Files render only knows a group's print-id stem (a sanitized gcode
stem), not the original file name, so this scans Bambu Connector's thumbs
directory for the folder whose normalized name equals ``stem`` and returns
its ``plate_1.png``. Falls back to ``None`` when nothing matches.

**`write_gcode_thumbnail(ffmpeg: str, src_png: str, thumb_path: str, runner: Callable, timeout: int) -> bool`**

Convert the gcode preview PNG into ``thumb_path`` (JPEG); return success.

Uses ffmpeg (already required by the pipeline) to transcode the PNG to the
``.thumb.jpg`` OctoPrint expects, scaling it down to a sensible list size.
Best-effort: any failure returns ``False`` so the caller can fall back to a
video-frame thumbnail.

</details>

### `octoprint_bambucam.ipcam_ftp`

FTPS access to the printer's ``/ipcam`` raw high-res timelapse chunks.

The A1 mini records raw timelapse footage into ``/ipcam`` as a 160-slot ring
buffer of MJPEG ``.avi`` chunks named ``ipcam-record.&lt;dt&gt;.&lt;SLOT&gt;.avi`` (see
``RESEARCH-ipcam-highres-timelapse.md``). :class:`BambuIpcamFtp` reuses the
connect/download/delete machinery of :class:`ftp.BambuTimelapseFtp` and only
swaps the listing directory and adds slot parsing, so the implicit-TLS logic is
not copy-pasted.

#### class `BambuIpcamFtp`

Bases: `BambuTimelapseFtp`

List and download the printer's ``/ipcam`` ring-buffer chunks.

Inherits the single-connection, lock-serialized FTPS session from the
timelapse service; :meth:`list_ipcam` adds the ``slot`` field parsed from
the ring-buffer name pattern. ``index`` (a 4-byte counter file) is filtered
out by the inherited ``.avi`` video filter.

<details>
<summary>Methods (1)</summary>

**`list_ipcam() -> list`**

Return ``[{name, size, date, slot}]`` for the ``/ipcam`` chunks.

Delegates the directory listing to the inherited
:meth:`list_timelapses` (which lists ``LIST_DIR`` = ``/ipcam`` here)
and annotates each entry with its ring-buffer ``slot`` number.

</details>

### `octoprint_bambucam.ipcam_sync`

Auto-download a print's ``/ipcam`` chunks when it finishes (plan §3.2).

When ``auto_download_ipcam`` is on, ``AutoSyncMixin`` has ``/ipcam`` listed as a baseline
shortly after ``PrintStarted`` and ``PrintDone`` (after the ring-buffer delay) diffs it to
find this print's new/grown chunks, then downloads them raw into
``raw/chunks/&lt;print-id&gt;/`` with an ``order.json`` (concat order + per-chunk ``included``
default). No concat/render happens here — the user triggers that in the Raw Files tab, or
``auto_render_new_groups`` queues it automatically after a complete download. A
partial/failed download leaves the group ``incomplete`` and pushes a toast so the user can
re-harvest inside the ~24 h ring-buffer window.

``IpcamSyncMixin`` is mixed into ``BambucamPlugin`` and reuses the autosync
gate/cancel patterns plus the render paths/library the plugin builds.

#### class `IpcamSyncMixin`

Harvest a print's ``/ipcam`` chunks on completion.

<details>
<summary>Methods (3)</summary>

**`handle_harvest_ipcam(_data=None) -> flask.Response`**

API entry for the manual "Fetch from printer" button.

Refused while a print runs — the FTPS pull would compete with the
printer's slow link and lag the touchscreen mid-print.

**`handle_cancel_harvest(_data=None) -> flask.Response`**

API entry for the Stop button beside the harvest progress bar.

Sets the running harvest's cancel event: the download progress
callback raises on the next block, so even a long FTPS chunk transfer
aborts promptly. Chunks already saved are kept (the group is left
``incomplete`` with a re-harvest hint); the cancelled outcome reaches
the UI through the normal terminal ``ipcam_download`` push. For the
post-print pipeline the shared cancel event is set, which is safe —
the harvest is the pipeline's last stage. ``not_running`` when no
harvest is active (e.g. it finished just before the click).

**`harvest_now(when=None, gcode=None) -> dict`**

Manual ``/ipcam`` harvest fallback (the "Fetch from printer" button).

Diffs ``/ipcam`` against an empty baseline (everything currently on the
card for the most recent print) and downloads it on a worker thread.

A manual harvest no longer **cancels** an in-flight one — that was what
produced abandoned ``.part`` files and phantom groups when a user
clicked while the post-print harvest was still running. Instead each
manual harvest **queues** behind the ``_ipcam_harvest_lock`` and runs
only when the previous one (and, via the FTP session lock, any pipeline
harvest) has finished. The gcode name falls back to the most recent
recorded print job so a manual pull is labelled with the real print
instead of ``unknown-print``. Returns ``{ok}`` immediately.

</details>

### `octoprint_bambucam.mqtt`

MQTT client for controlling and observing the Bambu printer's LED.

Bambu printers run a local MQTT broker on **port 8883** (TLS, self-signed),
user ``bblp`` / LAN access code — the same credentials the FTPS timelapse
download uses. Commands are published to ``device/{serial}/request``; the LED
is toggled with a ``system.ledctrl`` payload, and the printer reports its full
state (including ``lights_report``) on ``device/{serial}/report``.

Two clients live here:

- :class:`BambuMqttClient` — a one-shot connect → publish → disconnect used to
  fire a single command when no monitor is running.
- :class:`BambuMqttMonitor` — a long-lived connection that subscribes to the
  report topic, tracks the real ``chamber_light`` state, and publishes commands
  over the same socket. Started/stopped with the webcam tab.

Neither ever logs the access code. ``serial`` is required (only
OctoPrint-BambuConnector can supply it); without one we fail fast with
``no_serial``.

#### class `MqttError`

Bases: `Exception`

An MQTT operation failed, carrying a classified ``reason``.

``reason`` is one of ``no_serial`` / ``unreachable`` / ``auth_failed`` /
``timeout`` / ``publish_failed`` so the UI can translate it without parsing
raw broker errors.

#### class `BambuMqttClient`

One-shot MQTT control client for a single Bambu printer.

Build it with the printer's host/access_code/serial, then call
:meth:`set_chamber_light`. Each call opens its own short-lived connection
(the printer tolerates few concurrent clients), serialized per instance.

<details>
<summary>Methods (1)</summary>

**`set_chamber_light(on: bool) -> None`**

Turn the printer's LED on or off. Raises :class:`MqttError`.

</details>

#### class `BambuMqttMonitor`

Long-lived MQTT connection that tracks the printer's light state.

Subscribes to ``device/{serial}/report``, parses the ``chamber_light``
state out of each report, and invokes ``on_change(bool)`` whenever it
changes. Also publishes ``ledctrl`` commands over the same connection
(:meth:`set_chamber_light`), so only one socket is ever open.

The connection runs on paho's background loop with automatic reconnect.
Start it with :meth:`start` and always pair it with :meth:`stop`. The last
known state is available via :meth:`current_state` (``None`` until the
first report arrives).

<details>
<summary>Methods (4)</summary>

**`current_state() -> bool | None`**

Return the last known chamber-light state, or ``None`` if unknown.

**`start() -> None`**

Connect, subscribe to reports, and request a full state dump.

Raises :class:`MqttError` if the printer is unreachable, the serial is
missing, or the access code is rejected.

**`set_chamber_light(on: bool) -> None`**

Publish a ledctrl command over the live connection.

**`stop() -> None`**

Disconnect and tear down the background loop. Idempotent.

</details>

### `octoprint_bambucam.paths`

Filename-safety constants and helpers shared by the plugin modules.

These back the §5.7/§5.8 path rules (sanitize, fallback stem, suffix/collision
caps, disk-space margin) used by both the plugin entry point and the timelapse
transfer mixin.

#### Functions

<details>
<summary>Functions (2)</summary>

**`sanitize_filename(name: str) -> str`**

Wrap OctoPrint's ``sanitize_filename``, returning ``""`` on rejection.

OctoPrint's helper *raises* ``ValueError`` on names containing ``/`` or
``\`` rather than stripping them; we treat that as an empty (unsafe) result
so the caller falls back to a safe default (plan §5.7 #1/#6).

**`bambu_sort_key(name: str) -> str`**

Chronological sort key from a Bambu timelapse name.

Returns the timestamp digits (``YYYYMMDDHHMMSS``) so names compare in
capture order as plain strings, or ``""`` when the name has no recognizable
timestamp (those sort first and never advance the high-water mark).

</details>

### `octoprint_bambucam.raw_files_ops`

API handlers and wiring for the Raw Files render tab (plan §3.7).

``RawFilesOpsMixin`` is mixed into ``BambucamPlugin`` and exposes the render
pipeline to the frontend: scanning the footage library, harvesting ``/ipcam``,
queueing/cancelling renders, deleting groups, and reporting queue/ffprobe
status. It also builds the raw-preview thumbnail (the last frame of a group's
last chunk) and serves it.

The mixin lazily constructs the pipeline objects (paths, ffprobe, library,
queue, worker) the first time they are needed and caches them, so the plugin
entry point stays small and the pipeline only spins up when the render feature
is used.

#### class `RawFilesOpsMixin`

Render-pipeline API surface for ``BambucamPlugin``.

<details>
<summary>Methods (12)</summary>

**`start_render_pipeline() -> None`**

Build the queue and run startup recovery. Call on_after_startup.

**`stop_render_pipeline() -> None`**

Stop the render worker and retention timer if they were started.

**`handle_list_raw_footage() -> flask.Response`**

Return the cached library groups plus the render-queue jobs.

**`handle_scan_raw() -> flask.Response`**

Rescan ``raw/chunks/`` (+ ffprobe) and return the fresh list.

**`handle_start_render(data) -> flask.Response`**

Validate and queue a Concat+Render job for one group.

**`handle_cancel_render(data) -> flask.Response`**

Cancel a render job by id.

**`handle_delete_group(data) -> flask.Response`**

Permanently delete a group's chunks from disk (the "Discard" button).

Unlike the retention sweep (which honors ``move_to_trash``), an explicit
user Discard removes the group directory outright — the user asked for
the footage to be gone, so it is deleted immediately, not parked in
``trash/``.

**`handle_delete_chunks(data) -> flask.Response`**

Permanently delete selected chunks (with their slot-pair siblings).

Chunks that share a recording (same ``&lt;dt&gt;`` in
``ipcam-record.&lt;dt&gt;.&lt;slot&gt;.avi``) belong together, so any requested
chunk pulls in its pair siblings. Deletion is immediate and
irreversible — no trash. ``order.json`` is rewritten so the group's
remaining chunks stay consistent, and an emptied group is forgotten.

**`handle_render_status() -> flask.Response`**

Return the render-queue jobs (polling fallback for the UI).

**`handle_ffprobe_status() -> flask.Response`**

Report ffprobe availability (mirrors ``ffmpeg_status``).

**`handle_render_ffmpeg_status() -> flask.Response`**

Report the render pipeline's ffmpeg availability.

Unlike ``ffmpeg_status`` (the transcoder's ffmpeg for the Timelapse
tab), this resolves the Render-tab ``ffmpeg_path`` override with
OctoPrint's ``webcam.ffmpeg`` fallback — the binary render jobs
actually run.

**`handle_raw_thumb(print_id) -> flask.Response`**

Serve a group's raw-preview JPEG, or 404.

</details>

### `octoprint_bambucam.raw_library`

Footage registry for the harvested ``/ipcam`` chunk groups.

Each print's raw chunks live under ``raw/chunks/&lt;print-id&gt;/`` with an
``order.json`` listing their concat order and per-chunk inclusion default
(plan §3.2/§3.3). :class:`RawLibrary` scans those directories, ffprobes the
group once, caches the metadata, and reports a per-group state the UI lists.

Group states (one vocabulary, plan §3.3/§3.5):

``incomplete``
    Download ran but did not finish (a partial harvest); shown with a warning
    badge and manual harvest/discard buttons.
``chunks_ready``
    All chunks downloaded and probed; eligible for "Concat + Render".
``rendered``
    A ``rendered.json`` marker exists (written by the render worker on
    success). The chunks stay on disk, so the group remains listed with a
    "Rendered" badge and can be re-rendered or discarded.

``rendering``/``failed`` are owned by the render queue, not the scan.

#### class `RawLibrary`

Scan and cache the harvested chunk groups under ``raw/chunks/``.

Construct with the :class:`render_paths.RenderPaths` and an
:class:`ffprobe.FfprobeRunner`. :meth:`scan` rebuilds the in-memory group
map; :meth:`groups` returns the cached, UI-shaped list without re-probing.

<details>
<summary>Methods (5)</summary>

**`scan() -> list`**

Rescan ``raw/chunks/`` and return the fresh group list.

Each directory whose name is a valid print-id becomes one group. The
group is ``chunks_ready`` when its ``order.json`` lists chunks that all
exist on disk, else ``incomplete``. ffprobe metadata is cached per
group so :meth:`groups` is cheap.

**`groups() -> list`**

Return the cached groups as a list sorted newest-first.

**`get(print_id: str) -> dict | None`**

Return one cached group dict, or ``None`` if unknown.

**`forget(print_id: str) -> None`**

Drop a group from the cache (after a discard/cleanup).

**`refresh(print_id: str) -> dict | None`**

Re-scan a single group in place (e.g. after a render marked it).

Drops the group from the cache when its directory is gone; returns the
rebuilt group dict (or ``None``).

</details>

### `octoprint_bambucam.render_paths`

Storage layout and path-safety helpers for the render pipeline.

The render feature keeps its working files under the plugin data folder
(``&lt;plugin_data&gt;/render/``) split into the directories the safety rules
(plan §3.6/§6) require: raw chunks, work, thumbs, trash, metadata. The final
``.mp4`` is **not** stored here — it lands in OctoPrint's timelapse folder.

``RenderPaths`` centralizes building those directories and re-asserting that
every derived path stays inside its base (realpath containment), reusing the
``paths.sanitize_filename`` rules for the print-id and chunk names.

#### class `RenderPaths`

Resolve and contain the render pipeline's storage directories.

Construct with the plugin data folder (``get_plugin_data_folder()``).
Each accessor returns an absolute path that is guaranteed to live inside
``&lt;data&gt;/render``; :meth:`ensure_dirs` creates them once at startup.

<details>
<summary>Methods (13)</summary>

_property_ **`root() -> str`**

The ``&lt;data&gt;/render`` base directory.

_property_ **`raw_chunks_dir() -> str`**

Directory holding each group's downloaded ``/ipcam`` chunks.

_property_ **`work_dir() -> str`**

Scratch directory for in-progress concat/render output.

_property_ **`thumbs_dir() -> str`**

Directory holding the per-group raw-preview JPEGs.

_property_ **`trash_dir() -> str`**

Directory holding soft-deleted (discarded) groups.

_property_ **`metadata_dir() -> str`**

Directory holding the persisted pipeline metadata.

_property_ **`jobs_file() -> str`**

Path to the persisted render-job registry file.

**`ensure_dirs() -> None`**

Create all render directories (idempotent).

**`group_dir(print_id: str) -> str | None`**

Absolute, contained ``raw/chunks/&lt;print-id&gt;/`` path, or ``None``.

Returns ``None`` when ``print_id`` is not a valid print-id or escapes
the raw-chunks base.

**`order_file(print_id: str) -> str | None`**

``order.json`` path for a group, or ``None`` when contained fails.

**`rendered_marker(print_id: str) -> str | None`**

``rendered.json`` marker path for a group, or ``None``.

**`thumb_file(print_id: str) -> str | None`**

Contained ``thumbs/&lt;print-id&gt;.jpg`` path, or ``None``.

**`chunk_path(print_id: str, chunk_name: str) -> str | None`**

Contained path to a chunk file inside a group, or ``None``.

``chunk_name`` is rejected if it contains a path separator or escapes
the group directory, so a tampered ``order.json``/API payload can never
point ffmpeg outside the group.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`build_print_id(when: str, gcode_name: str | None) -> str`**

Build a ``&lt;YYYY-MM-DD_HHMM&gt;__&lt;gcode-stem&gt;`` print-id (plan §Opt. 5).

``when`` is the real PrintDone wall-clock time as ``"YYYY-MM-DD HH:MM"``
(never the SD clock). ``gcode_name`` is the print's file name; its stem is
sanitized via OctoPrint's helper and falls back to
:data:`FALLBACK_PRINT_STEM` when missing/unsafe. The result is
filesystem- and URL-safe and sorts chronologically as a plain string.

**`is_valid_print_id(print_id: str) -> bool`**

True when ``print_id`` matches the canonical print-id shape.

Guards API inputs and directory scans against traversal: a value with a
slash, ``..`` or any character outside the print-id grammar is rejected.

**`is_contained(dest: str, basefolder: str) -> bool`**

True when ``dest`` resolves inside ``basefolder`` (realpath check).

**`collision_safe(basefolder: str, stem: str, ext: str) -> str | None`**

Return a non-clobbering filename, appending ``-N`` (cap reused).

Mirrors ``timelapse_ops._collision_safe`` so the render output lands in
OctoPrint's timelapse folder under a unique name.

</details>

### `octoprint_bambucam.render_presets`

Render presets (height/speed/crf) for the encode step.

Three viewing profiles plus an ``original`` archive profile. ``height`` is the
largest picture height, ``None`` keeps the recorded size; a smaller recording is
never enlarged. ``speed`` is a whole playback multiplier (``N×``): only every Nth
recorded picture is used, which keeps the recording's frame rate.

#### Functions

<details>
<summary>Functions (3)</summary>

**`get_preset(name: str | None) -> dict`**

Return the preset dict for ``name``, falling back to the default.

**`preset_names() -> list`**

Return the preset keys in display order.

**`build_vf(preset: dict) -> str`**

Build the ffmpeg ``-vf`` filter string for a preset.

Surplus pictures are dropped first, so only those in the clip are scaled.

</details>

### `octoprint_bambucam.render_queue`

Single-worker render job queue with idle-gating and recovery.

Runs at most one render job at a time (a Pi cannot afford parallel x264
encodes, plan §3.5). Jobs wait in the :class:`render_registry.JobRegistry`;
the worker thread starts a job only when the idle gate is open (printer not
printing, OctoPrint not rendering, no FTP batch in flight). Cancel kills the
running ffmpeg; recovery on startup clears the ``work/`` scratch dir, reclaims
stale locks, and fails any job a crash left mid-render.

The actual ffmpeg work (concat + render) is supplied as a ``run_job`` callable
so this module stays free of subprocess details and unit-testable.

#### class `RenderQueue`

Serialize render jobs behind an idle gate and a single worker thread.

``run_job(job, cancel, progress_cb)`` performs the encode and returns the
final output path (or raises). ``gate_open()`` reports system idleness;
``notify(job, state, **extra)`` pushes progress to the UI. Construct one
per plugin instance and call :meth:`start`/:meth:`recover` from startup.

<details>
<summary>Methods (7)</summary>

**`enqueue(print_id: str, preset: str, chunks: list) -> dict`**

Queue a render job for a group; return ``{ok, jobid|reason}``.

Rejects a second job for the same group (one render per group at a
time) and a queue that is already at capacity.

**`cancel(jobid: str) -> dict`**

Cancel a queued or running job; return ``{ok, reason?}``.

**`start() -> None`**

Start the worker thread (idempotent).

**`stop() -> None`**

Signal the worker to exit and cancel any running job.

**`recover(stale_lock_timeout: int) -> None`**

Startup recovery (plan §3.5/§12): clean work, locks, dead jobs.

Removes everything under ``work/``, reclaims ``*.lock`` files older
than ``stale_lock_timeout`` seconds, fails any job a crash left in a
running state (its group falls back to ``chunks_ready`` via the scan),
and drops jobs naming a group that is no longer on disk. Re-queues
nothing — the user restarts renders manually.

**`jobs() -> list`**

Return the active jobs (queued/running) for the UI queue table.

Terminal jobs (``done``/``failed``/``cancelled``) are not live work —
a finished group leaves the Raw Files tab entirely — so they are pruned
from the registry here rather than lingering in ``jobs.json`` and the
render-queue table forever.

**`jobs_active_for(print_id: str) -> bool`**

True when a queued/running job holds this group (blocks delete).

</details>

### `octoprint_bambucam.render_registry`

Atomic job registry and cross-process lockfiles for the render pipeline.

Implements the TimelapsePlus safety rules (plan §3.5/§6): a single lock-guarded
map of render jobs persisted atomically to ``metadata/jobs.json`` (tmp +
``os.replace`` + ``fsync``), plus advisory ``*.lock`` files created with
``O_CREAT|O_EXCL`` so a second process (ffmpeg, cleanup, an external watcher)
cannot grab a group already owned by a running job.

This module owns *job* state (``queued``/``concat``/``render``/``done``/
``failed``/``cancelled``); the *group* state (``incomplete``/``chunks_ready``)
lives in :mod:`raw_library`.

#### class `LockError`

Bases: `Exception`

A lockfile is already held by another owner.

#### class `JobRegistry`

Lock-guarded, atomically-persisted map of render jobs.

Construct with the ``jobs.json`` path. All mutations take the internal lock
and persist immediately so a crash never leaves the on-disk state behind
the in-memory state by more than one operation.

<details>
<summary>Methods (8)</summary>

**`load() -> None`**

Load ``jobs.json`` into memory (missing/corrupt → empty).

**`add(job: dict) -> None`**

Insert a job (keyed by ``jobid``) and persist.

**`update(jobid: str, **fields) -> dict | None`**

Merge ``fields`` into a job and persist; return the job or None.

**`remove(jobid: str) -> None`**

Drop a job and persist.

**`get(jobid: str) -> dict | None`**

Return a copy of one job by id, or ``None`` if unknown.

**`all() -> list`**

Return copies of every job (insertion order).

**`active_for_group(print_id: str) -> dict | None`**

Return an active (queued/running) job for a group, if any.

**`reconcile_active() -> list`**

Fail jobs left ``concat``/``render`` by a crash; return their ids.

Called on startup recovery: a job whose process died mid-render is no
longer running, so it is moved to ``failed`` with a ``reason`` of
``interrupted`` and its group falls back to ``chunks_ready``.

</details>

#### class `Lockfile`

Advisory cross-process lock via ``O_CREAT|O_EXCL`` (plan §3.5/§8).

:meth:`acquire` creates ``&lt;path&gt;`` atomically with the owner's PID and a
timestamp; a second caller gets :class:`LockError`. A stale lock (older
than ``stale_after`` seconds) is reclaimed. Use as a context manager.

<details>
<summary>Methods (2)</summary>

**`acquire() -> None`**

Take the lock, reclaiming it first if the holder went stale.

Raises :class:`LockError` when the lock is held and not yet stale.

**`release() -> None`**

Remove the lock file if this instance holds it (idempotent).

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`clear_stale_locks(directory: str, stale_after: int) -> int`**

Remove ``*.lock`` files older than ``stale_after`` seconds.

Used by startup recovery and the diagnostics danger-zone. Returns the
number of locks removed. A missing directory is a no-op (0).

</details>

### `octoprint_bambucam.render_worker`

FFmpeg concat + render worker producing the final timelapse ``.mp4``.

A render job runs in two ffmpeg steps (plan §3.4): a lossless concat of the
selected chunks (``-c copy`` — every MJPEG frame is a keyframe) followed by an
H.264 re-encode with the chosen preset's height/speed/crf. The output is written
to a ``work/`` temp and atomically moved into OctoPrint's timelapse folder, then
``MovieDone`` is fired so the native tab refreshes. On success the raw chunk
group is kept and stamped with a ``rendered.json`` marker so the Raw Files tab
can show it as ``rendered`` (and offer a re-render/discard) instead of the
group silently vanishing.

The worker reuses the ffmpeg runner from :mod:`transcode` for live progress and
the no-shell argv discipline. ``RenderWorker.run`` is the callable the
:class:`render_queue.RenderQueue` invokes.

#### class `RenderError`

Bases: `Exception`

A render step failed; carries a short ``reason``.

#### class `RenderOptions`

ffmpeg encoding knobs for a :class:`RenderWorker`.

Groups the tuning/injection parameters (kept out of the constructor's
positional deps) so the worker stays under the argument-count limit.
``runner`` is the injection seam for tests so no real ffmpeg is spawned;
``gcode_thumb`` is an optional preview PNG to use as the clip thumbnail
instead of a video frame.

#### class `RenderWorker`

Concat + re-encode a chunk group into OctoPrint's timelapse folder.

Construct with the resolved ffmpeg path, the :class:`RenderPaths`, the
timelapse output folder, and callbacks the plugin supplies
(``fire_movie_done``, ``output_name``). ``runner`` is the injection seam
for tests so no real ffmpeg is spawned.

<details>
<summary>Methods (2)</summary>

**`available() -> bool`**

True when an ffmpeg path is configured.

**`run(job: dict, cancel, progress_cb: Callable) -> str`**

Execute a render job; return the published ``.mp4`` path.

``job`` carries ``print_id``, ``preset`` and ``chunks`` (the selected
chunk file names). ``cancel`` is checked between/within ffmpeg steps;
``progress_cb(phase, percent)`` reports ``concat``/``render`` progress.
Raises :class:`RenderError` on any failure. Cleans up its ``work/``
temps in all paths.

</details>

### `octoprint_bambucam.timelapse_ops`

Background timelapse copy/move/delete and local-``.avi`` conversion.

Split out of the plugin entry point as a mixin so the plugin module stays
within Pylint's module-line cap. ``TimelapseOpsMixin`` is mixed into
``BambucamPlugin`` and relies on attributes/methods the plugin provides
(``_settings``, ``_logger``, ``_plugin_manager``, ``_identifier``,
``_printer``, ``_ftp_lock``, ``_ftp_busy``, ``_make_ftp``).

#### class `TimelapseOpsMixin`

Timelapse transfer/convert machinery for ``BambucamPlugin``.

### `octoprint_bambucam.transcode`

Transcode a Bambu timelapse ``.avi`` (Motion-JPEG) into a playable ``.mp4``.

The MJPEG/AVI the printer records does not play in most browsers, so after a
copy/move we re-encode to H.264 ``.mp4`` and drop the ``.avi`` (the SD-card
original is untouched). Reuses OctoPrint's own webcam ffmpeg config.

#### class `TranscodeError`

Bases: `Exception`

ffmpeg transcoding failed; carries a short ``reason`` for the UI.

#### class `TimelapseTranscoder`

Re-encode an ``.avi`` to ``.mp4`` using OctoPrint's ffmpeg settings.

Construct with the resolved ffmpeg parameters (so the plugin pulls them
from ``self._settings`` and this class stays unit-testable with a fake
runner). ``ffmpeg_path`` of ``None``/empty means ffmpeg is not configured
and :meth:`available` is ``False``.

<details>
<summary>Methods (5)</summary>

**`available() -> bool`**

True when ffmpeg is configured (path set in OctoPrint webcam).

**`status() -> dict`**

Report ffmpeg availability for the settings indicator.

``configured`` is True when OctoPrint has an ffmpeg path set;
``executable`` additionally checks that the file exists and is runnable
(a stale/typo'd path is configured-but-not-executable). ``path`` is the
configured path (or ``""``) so the UI can show it.

**`transcode(avi_path: str, mp4_path: str, *, progress_cb: Callable[[int], None] | None=None) -> None`**

Re-encode ``avi_path`` → ``mp4_path`` (H.264), atomically.

Writes to a temp ``.part`` next to ``mp4_path`` then renames, so a
failed/interrupted run never leaves a half ``.mp4`` behind. Raises
:class:`TranscodeError` on any failure (caller keeps the ``.avi`` and
reports a warning). ``progress_cb(percent)`` is invoked as ffmpeg
reports progress (0-100, whole percents).

**`create_thumbnail(mp4_path: str, thumb_path: str) -> bool`**

Best-effort ``&lt;mp4&gt;.thumb.jpg`` from the **last** frame.

A timelapse's first frame is an empty bed (a blank white tile in the
native Timelapse list); the last frame shows the finished print, which
makes a far more useful thumbnail. We therefore grab a frame near the
end with our own ffmpeg command (``-sseof``), independent of whether
OctoPrint has an ``ffmpegThumbnailCommandline`` configured — on recent
OctoPrint that template is often unset, so relying on it produced no
thumbnail at all. Returns True on success; a failure is non-fatal.

**`create_gcode_thumbnail(src_png: str, thumb_path: str) -> bool`**

Write ``thumb_path`` from a gcode preview PNG; return success.

Scales the slicer plate preview down to a list-friendly size. Best-
effort — a failure returns False so the caller can fall back to a
video-frame thumbnail.

</details>

## JavaScript

### `octoprint_bambucam/static/js/BambuCam.js`

View model for BambuCam.

Binds the settings dialog (status panel, connection test, restart button)
and the webcam tab (MJPEG `<img>` with the computed stream URL).

**@author** Ajimaru  
**@license** AGPL-3.0-or-later

#### `BambucamViewModel(parameters)`

Knockout view model bound to the BambuCam settings dialog and webcam tab.

**Parameters**

- `parameters` (Array): OctoPrint-injected dependencies: `[settingsViewModel, loginStateViewModel, printerStateViewModel]`.

<details>
<summary>Members (92)</summary>

**`presetLabel(preset)`**

Name of a render preset, as in the settings.

**Parameters**

- `preset` (string): Preset key.

**Returns (string):** Translated name; an unknown key itself.

**`_defaultPreset()`**

The preset chosen in the settings, preselected for every group.

**Returns (string):** Preset key; the first preset when the setting is unknown.

**`phaseLabel(phase)`**

Name of a render job's phase.

**Parameters**

- `phase` (string): `queued`, `concat` or `render`.

**Returns (string):** Translated name.

**`showSub(which)`**

Switch between the Timelapse and Raw Files subtabs; the raw library loads on first open.

**Parameters**

- `which` (string): `timelapse` or `raw`.

**`dateKey(f)`**

Date order sorts by the same date the row displays: the real
corrected date (copied file's mtime or recorded PrintDone time)
when we have one, else the name-derived camera-clock date. Both
are "YYYY-MM-DD HH:MM" strings, so string compare is
chronological. Sorting by name instead would follow the frozen
camera clock and scatter corrected entries through the list.

**Parameters**

- `f` (Object): Timelapse row.

**Returns (string):** Sort key.

**`setTimelapseSort(order)`**

Set the sort order of the timelapse list.

**Parameters**

- `order` (string): `name_desc`, `date_desc` or `size_desc`.

**`_formatDate(name, raw)`**

Derive a human-readable date for a timelapse row.

The printer's FTP server often omits the MLSD `modify` fact (and the
NLST fallback has none at all), leaving the column empty. Bambu names
its timelapses `video_YYYY-MM-DD_HH-MM-SS.avi`, so parse the date from
the file name first and fall back to the raw `modify` timestamp
(`YYYYMMDDhhmmss`) when the name does not match.

**Parameters**

- `name` (string): The video file name.
- `[raw]` (string): Optional MLSD `modify` timestamp.

**Returns (string):** e.g. `"2026-05-18 17:18"`, or `""` if unknown.

**`_makeRow(f)`**

Build a Knockout row object for one timelapse file.

**Parameters**

- `f` (Object): Server file record `{name, size, date, copied}`.

**Returns (Object):** Row with observables used by the table bindings.

**`_updateEta(row, data)`**

Update a row's ETA text from a download progress event.

Computes the transfer rate over the elapsed wall-clock window since
the transfer started and projects the remaining bytes onto it.

**Parameters**

- `row` (Object): The timelapse row being downloaded.
- `data` (Object): The progress message (`transferred`, `total`).

**`_formatEta(seconds)`**

Format a duration in seconds as a short ETA string.

**Parameters**

- `seconds` (number): Remaining seconds.

**Returns (string):** e.g. `"~2m 05s"`, `"~12s"`.

**`_thumbUrl(name)`**

Build the API URL that proxies a file's SD-card preview JPEG.

**Parameters**

- `name` (string): The video file name.

**Returns (string):** A `simpleapi` GET URL with `?thumb=<name>`.

**`showThumbnail(row)`**

Open the clicked row's preview in the full-size lightbox overlay.

**Parameters**

- `row` (Object): The clicked timelapse row.

**`hideThumbnail()`**

Close the lightbox overlay.

**`onThumbError(row)`**

Hide the preview cell when the SD card has no thumbnail (404).

**Parameters**

- `row` (Object): The row whose image failed to load.

**`_humanSize(bytes)`**

Format a byte count as a human-readable string.

**Parameters**

- `bytes` (number): Size in bytes (may be null/undefined).

**Returns (string):** e.g. `"12.3 MB"` or `"?"` when unknown.

**`_rowByName(name)`**

Find a timelapse row by its SD-card file name.

**Parameters**

- `name` (string): File name.

**Returns (Object|undefined):** Row.

**`refreshTimelapses()`**

Fetch the SD-card timelapse listing over the simple API.

**`_refreshTimelapse()`**

Auto-refresh the Timelapse list, but hold while a copy/harvest runs.

The post-print pipeline holds a single FTP session; an automatic list
reload mid-copy would queue behind it and disturb the flow. So while
`pipelineBusy` we skip the fetch, remember that one is due, and flush
it once `_handlePipeline` sees the busy→idle edge. User-initiated
refreshes (the toolbar button) still call `refreshTimelapses`
directly — this hold only applies to automatic triggers.

**`_makeLocalRow(f)`**

Build a Knockout row for a local .avi awaiting conversion.

**Parameters**

- `f` (Object): `{name, size}` record from `list_local_avi`.

**Returns (Object):** Row observable bundle.

**`_localRowByName(name)`**

Find a local `.avi` row by file name.

**Parameters**

- `name` (string): File name.

**Returns (Object|undefined):** Row.

**`refreshLocalAvi()`**

Fetch the list of local .avi files awaiting conversion.

**`_startConvert(names)`**

Start converting local `.avi` files to `.mp4`; progress arrives as `convert_op` pushes.

**Parameters**

- `names` (string[]): Files to convert.

**`convertOneLocal(row)`**

Convert one local `.avi` file.

**Parameters**

- `row` (Object): Row of the local file list.

**`convertAllLocal()`**

Convert every listed local `.avi` file.

**`_startOp(command)`**

Start a copy, move or delete batch for the selected rows; progress arrives as
`timelapse_op` pushes.

**Parameters**

- `command` (string): `copy_timelapses`, `move_timelapses` or `delete_timelapses`.

**`_opRejected(reason)`**

Show why the server refused a batch.

**Parameters**

- `reason` (string): `busy`, `printing`, `bad_name` or `error`.

**`_showConvertingToast()`**

Show the persistent "converting" toast (no-op if already up).

**`_hideConvertingToast()`**

Remove the persistent "converting" toast (no-op if not up).

**`_showHarvestToast()`**

Show the persistent harvest toast (no-op if already up).

**`_hideHarvestToast()`**

Remove the persistent harvest toast (no-op if not up).

**`_showAutoSyncToast(text)`**

Show the persistent auto-sync copy toast (no-op if already up).

**`_hideAutoSyncToast()`**

Remove the persistent auto-sync copy toast (no-op if not up).

**`copySelected()`**

Copy the selected timelapses; asks first if some were copied before.

**`moveSelected()`**

Move the selected timelapses after confirmation; the SD original is deleted only after
a byte-for-byte verify.

**`deleteSelected()`**

Delete the selected timelapses from the SD card after confirmation.

**`_confirmDestructive(title, names, onConfirm)`**

Show a confirmation dialog listing the affected files before a
destructive (move/delete) SD-card operation.

**Parameters**

- `title` (string): Dialog title.
- `names` (Array&lt;string&gt;): Affected file names.
- `onConfirm` (Function): Callback run on confirm.

**`_handleTimelapseOp(data)`**

Apply a `timelapse_op` push message: update a row's progress/error,
mark copied/remove on done, and show the batch summary on completion.

**Parameters**

- `data` (Object): The plugin message payload.

**`_opRowReason(reason)`**

Text for a failed row of a batch.

**Parameters**

- `reason` (string): Machine-readable reason from the server.

**Returns (string):** Localized text.

**`_handleConvertOp(data)`**

Apply a `convert_op` push message for the local-.avi conversion list.

**Parameters**

- `data` (Object): The plugin message payload.

**`_handleAutoSync(data)`**

Handle an `auto_sync` push message: a print finished and the plugin
is automatically pulling the new timelapse(s). Inform the user and
refresh the list so the per-file progress rows are visible.

**Parameters**

- `data` (Object): `{state, count, action}`.

**`_transcodeWarning(reason)`**

Text for a copy whose `.avi` → `.mp4` conversion did not happen.

**Parameters**

- `reason` (string): `transcode_failed`, `no_ffmpeg` or `printing`.

**Returns (string):** Localized text.

**`streamUrl()`**

Compute the stream URL for the browser `<img>`.

Returns `stream_url_override` if set; otherwise rebuilds the loopback
URL against the host the browser is currently talking to.

**Returns (string):** The MJPEG stream URL.

**`_configuredHost()`**

Resolve the host the configured bind address maps to from a browser.

`0.0.0.0` (all interfaces) → the current browser host; anything else
stays loopback (`127.0.0.1`, OctoPrint host only).

**Returns (string):** `location.hostname` or `"127.0.0.1"`.

**`_configuredUrl(action)`**

Build a daemon URL for the given action against the configured host.

**Parameters**

- `action` (string): Query action, e.g. `"stream"` or `"snapshot"`.

**Returns (string):** The fully qualified URL.

**`copyToClipboard(text)`**

Copy text to the clipboard, falling back to a hidden input + execCommand.

**Parameters**

- `text` (string): The text to copy.

**`copySnapshotUrl()`**

Copy the snapshot URL to the clipboard.

**`copyStreamUrl()`**

Copy the stream URL to the clipboard.

**`_loadStream()`**

(Re)load the MJPEG `<img>` source with a cache-busting query param.

**`onStreamLoaded()`**

`<img>` load handler — mark the stream as live.

**`onStreamErrored()`**

`<img>` error handler — flag the error and retry in 10 s (the daemon
may still be starting up).

**`_fetchLedAvailability()`**

Ask the server whether LED control is possible (i.e. the printer
serial is known) and show/hide the overlay button accordingly.

**`_startLedMonitor()`**

Open the standing light-state monitor (a live MQTT connection that
reports the real chamber-light state). Started when the webcam tab
becomes visible; safe to call repeatedly.

**`_stopLedMonitor()`**

Close the standing light-state monitor when leaving the webcam tab.

**`toggleLed()`**

Toggle the printer light over MQTT. Optimistic: flip the observable
up front. Rapid clicks are coalesced — while a command is in flight
the desired state is just remembered, and the difference (if any) is
sent once the current command settles. This stops fast on/off taps
from stacking connect/publish cycles on the printer's broker.

**`_sendLed(target)`**

Send a single set_led command and, once it settles, flush any state
the user requested in the meantime (click coalescing).

**Parameters**

- `target` (boolean): Desired light state.

**`fail()`**

Undo the optimistic light state, unless a newer request is queued, and show an error.

**`detectConnector()`**

Probe whether OctoPrint-BambuConnector is installed and can supply
the printer IP / access code, and fill the read-only auto fields.

Best-effort: on any failure or when no usable data is found, the
"Auto" option stays disabled and the user keeps manual entry.

**`fetchFfmpegStatus()`**

Probe whether OctoPrint's ffmpeg (used for .avi→.mp4 conversion) is
configured and runnable, for the Timelapse-settings indicator.

**`testFfprobe()`**

Probe whether ffprobe (used to read raw-footage metadata) is
configured and runnable, for the Render-settings indicator.

**`testFfmpeg()`**

Probe whether the render pipeline's ffmpeg (the Render-tab path
override, or OctoPrint's webcam ffmpeg as fallback) is runnable,
for the Render-settings indicator.

**`testConnection()`**

Test the camera connection with the values in the dialog; in auto mode the server uses
the access code from the Bambu Connector.

**`fetchInfo()`**

Fetch the daemon's `/?info` diagnostics (access code redacted) and
pretty-print the JSON, or show an error reason.

**`restartDaemon()`**

Request a daemon restart and refresh the status panel afterwards.

**`_fetchStatus()`**

Poll the daemon status endpoint and update the observable panel
fields (running, PID, encode FPS, session count, last error).

**`onSettingsShown()`**

OctoPrint callback: poll the daemon status every 10 s and check connector and ffmpeg.

**`onSettingsHidden()`**

OctoPrint callback: stop the status polling.

**`onSettingsSaved()`**

OctoPrint callback: reload the stream (the daemon may have restarted on a new port) and
apply the Raw Files subtab visibility.

**`onBeforeBinding()`**

OctoPrint callback: expose the settings and apply the Raw Files subtab visibility.

**`onStartupComplete()`**

OctoPrint callback: load the stream and read whether the light can be switched.

**`onTabChange(current, previous)`**

Lazy-load the timelapse list the first time the tab is shown (FTP is
slow and single-connection, so don't fetch eagerly).

**Parameters**

- `current` (string): The id of the now-active tab.

**`_syncHeaderBackground()`**

Match the sticky table header to the active theme.

Themes (incl. Themeify dark modes) color the page background at
different ancestors and leave the elements above our header
transparent, so neither a fixed color nor CSS `inherit` is reliable.
Walk up from the tab and copy the first opaque (non-transparent)
computed background-color into the `--bambucam-header-bg` custom
property, which the sticky `<th>` consumes (see BambuCam.css).

**`onDataUpdaterPluginMessage(plugin, data)`**

Data-updater handler for `daemon_state` push messages: shows an
error PNotify on `gave_up`, an info PNotify on `offline`, reloads the
stream on `started`, and refreshes the status panel.

**Parameters**

- `plugin` (string): Originating plugin identifier.
- `data` (Object): Message payload (`{type, state, detail}`).

**`_fmtSize(bytes)`**

Format a byte count as a short human-readable string.

**Parameters**

- `bytes` (number): Size in bytes.

**Returns (string):** e.g. "1.2 GB".

**`_fmtDuration(secs)`**

Format a duration in seconds as ``M:SS`` (or ``—`` when unknown).

**Parameters**

- `secs` (number): Duration in seconds.

**Returns (string):** Formatted duration.

**`_makeGroup(g)`**

Wrap a raw group payload from the API into a knockout row model.

**Parameters**

- `g` (Object): Group payload from `list_raw_footage`/`scan_raw`.

**Returns (Object):** Observable-backed group row.

**`_rawThumbUrl(printId)`**

Build the API GET URL for a group's raw-preview thumbnail.

**Parameters**

- `printId` (string): The group's print id.

**Returns (string):** Thumbnail URL with a cache-busting token.

**`_findGroup(printId)`**

Find a loaded group row by its print id.

**Parameters**

- `printId` (string): The group's print id.

**Returns (Object|undefined):** The row, or undefined.

**`scanRaw()`**

Rescan the local raw-chunk library and refresh the table + queue.

**`_applyRaw(resp)`**

Apply a `groups`/`jobs` API response to the observables.

**Parameters**

- `resp` (Object): Response with `groups` and `jobs` arrays.

**`harvestIpcam()`**

Trigger a manual `/ipcam` harvest (admin fallback / re-harvest).

**`cancelHarvest()`**

Abort the running /ipcam harvest (Stop button beside the bar).

Chunks already downloaded are kept; the backend answers with a
terminal `ipcam_download` push (reason "cancelled") that shows the
toast and rescans the library, so no extra handling is needed here.

**`startRender(group)`**

Queue a Concat + Render job for a group with its chunk selection.

**Parameters**

- `group` (Object): The group row.

**`cancelRender(group)`**

Cancel the running/queued render job for a group.

**Parameters**

- `group` (Object): The group row.

**`deleteGroup(group)`**

Discard a group's chunks (soft-delete to trash).

**Parameters**

- `group` (Object): The group row.

**`deleteChunk(chunk)`**

Permanently delete one chunk (and its slot-pair siblings).

The backend expands the selection to the whole recording, so this
removes every slot of the chunk's pair. Deletion is irreversible —
confirm before calling. Rescans afterwards so size/status/emptied
groups update.

**Parameters**

- `chunk` (Object): A chunk row (`printId`, `file`).

**`_rawError(resp)`**

Show a short error PNotify for a failed raw-files API call.

**Parameters**

- `resp` (Object): The API response carrying `reason`.

**`_handleRenderJob(data)`**

Apply a `render_job` push message to the matching group + queue row.

**Parameters**

- `data` (Object): `{print_id, jobid, state, percent, ...}`.

**`_syncQueueRow(data)`**

Update (or insert/remove) the render-queue table row for a job.

**Parameters**

- `data` (Object): Render-job push payload.

**`_handleIpcamDownload(data)`**

Apply an `ipcam_download` push: toast on done/failed and rescan.

**Parameters**

- `data` (Object): `{print_id, state, reason, count}`.

**`_ipcamFailText(data)`**

Build a specific failure message for a failed /ipcam harvest.

The printer serves /ipcam slowly (~180 KB/s), so a partial pull is
the common failure. Report the reason and how many of the expected
chunks were secured so the user knows whether to just retry.

**Parameters**

- `data` (Object): `{reason, got, want}`.

**`_handlePipeline(data)`**

Apply a `pipeline` push: mirror the post-print pipeline's progress.

While busy the Raw Files buttons lock and the harvest bar shows; the
Timelapse tab holds its auto-refresh. On the busy→idle edge a
deferred Timelapse refresh is flushed and the raw library rescanned.

**Parameters**

- `data` (Object): `{busy, stage, chunk_done, chunk_total, bytes_per_sec}`.

**`_fetchPipelineStatus()`**

Fetch the current pipeline status once (tab open / after reload) so
the UI reflects an in-flight copy/harvest even if we missed its push.

</details>

### `octoprint_bambucam/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
