# ES task profiles viewer

A single-page, dependency-free viewer for [async-profiler](https://github.com/async-profiler/async-profiler) JFR recordings of
Elasticsearch nodes. It shows profiling data per Elasticsearch task and request instead of per thread: a waterfall of tasks
and their subtasks, linked across nodes, with a flame graph of the samples taken while threads worked for the selected tasks.

**Live version:** https://jonaskunz.github.io/es-profiling-viewer/

Recordings are parsed entirely in the browser; nothing is uploaded.

## Requirements

The recordings need `profiler.Span` events, which are emitted by the `task-profiler-spans` Elasticsearch module
([elastic/elasticsearch#169250](https://github.com/elastic/elasticsearch/pull/169250)) while async-profiler (4.6 or later)
is attached. Every span records the time a thread worked for a task and is tagged with the task's action, id, parent task,
trace id and originating REST request.

In addition, the recording needs wall-clock (`profiler.WallClockSample`) and/or CPU (`jdk.ExecutionSample`) samples, e.g.:

```sh
asprof -e cpu --wall 50ms -d 60 -f es-node-0.jfr <es-pid>
```

On macOS, `cpu` can't be combined with `--wall`; use `-e itimer` instead.

## Usage

Open the page and drop one or more JFR files onto it, or use **Open JFR…**. Record one file per node: recordings are aligned
by wall-clock time and tasks are linked across nodes through their parent task ids. **Add JFR…** adds recordings, e.g. of
other nodes, to the ones already loaded.

### Waterfall

- Every row is a task, nested below its parent task. Bars show the spans of the threads that worked for the task; a
  marker shows when a task with subtasks was registered.
- The root mode selects how requests are shown:
  - **split**: one row per request.
  - **group by route**: requests grouped by their REST route, e.g. all `POST /_bulk` requests together.
  - **combine by route**: the requests of a route merged into one tree, tasks matched by their position, on a time axis
    relative to the request start.
- The filter matches actions, routes, task ids and trace ids.
- Drag over the tracks to zoom; **Zoom to selection** and **Reset zoom** adjust the visible time range.

### Flame graph

Click a task to see a flame graph of the samples of all threads while they worked for it, or click a single span to see just
that span. ⌘/Ctrl-click selects multiple tasks or spans. Options:

- include the samples of subtasks,
- only include samples within the visible time range,
- running samples (on CPU), waiting samples (sleeping, blocked or parked) or both,
- top-down or bottom-up.

The **Samples** dropdown switches between the sample types in the recording, e.g. wall-clock and CPU.

## Loading recordings from URLs

When the page is served over HTTP, recordings can be loaded through query parameters:

| Parameter | Description |
|---|---|
| `jfr` | URL of a recording to load; repeatable for multiple nodes. |
| `from`, `to` | Only load this time window, in epoch milliseconds, e.g. the time range of a single benchmark challenge. Makes large recordings fast to load, as data outside the window is skipped. |
| `label` | Name of the window, shown in the status line. |

`from`, `to` and `label` also apply to recordings dropped onto the page afterwards, so a link without `jfr` can be shared
for a time window and the recording added manually:

```
https://jonaskunz.github.io/es-profiling-viewer/?from=1796911252584&to=1796911432726&label=avg_rate_cpu_by_host_5m_with_promql
```

To serve local recordings (e.g. for ease of use with AI agents), run a static file server in a directory containing `index.html` and the recordings:

```sh
python3 -m http.server 8765
# http://localhost:8765/index.html?jfr=node-0.jfr&jfr=node-1.jfr
```
