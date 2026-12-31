# interFreund renderer memory audit

The audit covered page timers, repeated text updates, canvas drawing and
iframe replacement. A native Blood 0.0.21 development build ran on ARM64
macOS with an offline page, an 80 by 60 pixel viewport and virtual time.
The tests used the renderer's 96 MiB script limit and 192 MiB page limit.

## Timer and rendering measurements

An interval fired every 10 ms. Each callback incremented a counter, scheduled
a timeout with an object argument and cancelled it. The driver checked for a
frame every 100 ms and collected garbage every 1,000 callbacks. All 20,000
callbacks ran. The renderer produced no frames after the initial paint.

All 20 samples showed 306,507 bytes of JavaScript heap and 13 live roots.
Process resident memory measured 25,378,816 bytes at the first sample and
25,395,200 bytes at each subsequent sample. The process had already run the
three cases below. These samples do not measure peak memory.

Each of the following cases used a fresh page and 1,000 interval callbacks.
The driver collected garbage every 200 callbacks.

| Work per callback | Measurement | Callback 200 | Callback 1,000 |
| --- | --- | ---: | ---: |
| Evaluate the string `calls++` | Compiled metadata in bytes | 98,873 | 98,873 |
| Replace the body text with the counter | Document nodes | 6 | 6 |
| Replace the body text with the counter | JavaScript heap in bytes | 383,485 | 385,886 |
| Fill a rectangle on a canvas | JavaScript heap in bytes | 377,406 | 377,406 |
| Fill a rectangle on a canvas | Picture slots | 1 | 1 |

Before code reuse, the string timer retained 2,176 bytes of metadata per
callback. Before text storage reuse, the document reached 1,005 nodes.
The text case still allocated decimal strings. The collector compacts string
storage when it exceeds 1 MiB or a quarter of the script limit. The short
run did not reach that threshold.

## Repeated innerHTML replacement

The same macOS development build ran four offline pages at 96 by 64 pixels.
Each page alternated writes between two containers every 10 ms of virtual
time. The driver requested a frame every 100 ms and collected garbage every
1,000 writes. The table counts allocated DOM slots, including detached nodes.

| Content | Before reuse at 5,000 writes | With reuse at 5,000 writes | With reuse at 100,000 writes |
| --- | ---: | ---: | ---: |
| Decimal counter | 15,006 | 8 | 8 |
| Counter in a span with a class | 20,006 | 10 | 10 |
| Paragraph with bold text, a line break and emphasis | 40,006 | 18 | 18 |
| Alternating bold and italic fragments of different lengths | 21,672 | 11 | 11 |

With reuse, each count stayed constant across all 100 samples. The largest
sample of resident memory across the four cases was 26,116,096 bytes.
JavaScript strings still consume space between collections.

The parser used to leave a temporary HTML root, a fragment and the outgoing
children in the document arena on each replacement. The renderer now drops
the temporary nodes and reuses private slots for ordinary HTML content.
Saved elements, static query results and mutation records must continue
to refer to the outgoing nodes.

## Observed innerHTML replacement

The renderer now checks detached trees during full garbage collection.
It preserves trees reachable through JavaScript, pending records or browser
operations. It clears form and image state before reusing a slot. An
observer that disconnects returns its undelivered records to the arena.

An offline ARM64 macOS test used two containers at 96 by 64 pixels and
the same 10 ms write interval. A subtree observer kept the latest record.
The driver requested frames every 100 ms and let the runtime schedule
collection. Each case delivered all 100,000 changes. The counts below
stayed constant in all ten samples taken 10,000 writes apart.

| Content | DOM slots | Mutation record slots | Form state slots |
| --- | ---: | ---: | ---: |
| Bold counter in a paragraph | 526 | 129 | 0 |
| Button, input and inert script | 404 | 65 | 359 |
| Image without a source and a link | 354 | 86 | 0 |

The button case installed a listener, clicked the button and changed the
input value on every write. The largest resident memory sample across the
three cases was 31,817,728 bytes. This includes the test process and the
allocator's retained capacity. The image case did not load network data.

Separate regression tests keep detached nodes, static lists, inline styles
and mutation records across collections. They check that reattached nodes
survive and that further writes reuse space after the script releases its
references.

## Resources owned by detached elements

The collector follows host links from shadow roots, template contents and
attribute nodes. A script that keeps a node inside a closed shadow tree
also keeps its host. The renderer waits for custom element reactions,
resource events and pending loads before it reuses the affected nodes.

Canvas contexts and text tracks now stay alive through their owners and
script references. The renderer releases unused canvas surfaces and clears
media state before reusing a slot. Each media request carries a generation
number so that a late response cannot overwrite a new clip.

Detached stylesheets keep their rules while scripts can still read them.
After the last reference and load event, the renderer can reuse the sheet
and rule slots. A removed inline frame can return its document slot after
unload if it never navigated and has no script realm, window proxy, child
document, outstanding request or history entry.

The ARM64 Linux tests in `renderer/owner_tests.blood` force collection
between batches. They check 300 custom elements with closed shadow roots,
40 templates with saved attributes, 40 painted canvases, 20 transferred
canvases, 240 replacements of paired video and audio elements, 32 styles
and 40 inline frames. They check slot counts and the contents of saved
objects. These tests do not measure sustained playback or network loads.

## SVG and removeChild

The collector now accepts HTML trees containing inline SVG. It follows
saved SVG values back to their elements and clears animation clocks and
alarms when the tree dies. A script can still use the node returned by
`removeChild`, read it through a mutation record or attach it elsewhere.
Element, text and comment creation can reuse slots after collection.

An offline ARM64 Linux container ran each page at 96 by 64 pixels with
256 MiB of memory, no swap and the same two CPU cores. Each timer ran
200 changes and scheduled the next batch after 10 ms. The SVG page
replaced a span containing an SVG group, a rectangle and a counter.
The second page created a span, set its text, appended it and called
`removeChild`. Each page completed 60,000 changes.

| Page | Peak RSS at b71a39b | Peak RSS after fix | CPU seconds at b71a39b | CPU seconds after fix |
| --- | ---: | ---: | ---: | ---: |
| Inline SVG | 120.1 MiB | 22.2 to 23.2 MiB | 3.37 | 0.52 to 0.53 |
| removeChild | 54.4 MiB | 22.1 to 22.2 MiB | 0.08 | 0.08 to 0.10 |

The ranges cover two runs of the patched renderer. Linux reported process
CPU time in 10 ms increments. These measurements include startup and
exclude the compositor. The separate tests in `renderer/markup_tests.blood`
check DOM slot counts, saved SVG values, observer records and reattachment.

## MathML, XML and custom namespaces

The collector now follows parent, host and owner document links in every
namespace. It tracks removals during parsing and waits until parsing
finishes before reusing the slots. A reference in any script world keeps
the tree alive. The same rules cover trees a script creates and discards
without attaching them to a page.

The tests in `renderer/namespace_tests.blood` cover MathML mixed with
HTML and SVG, XML, XMLNS, XLink, custom namespaces and unqualified names.
They check saved nodes, attributes, document identity and template
contents after collection. A timer test checks that 10,000 calls to
`replaceChildren` use fewer than 2,000 DOM slots without a forced
collection. The method previously skipped the request for collection.

### ARM64 Linux measurements

The Mac Pro ran four offline pages in turn in a 256 MiB container with
two CPUs and no swap. Each timer made 50 changes and scheduled the next
batch after 10 ms. The renderer used a 96 by 64 pixel viewport. Each
page kept the first node, checked the new value after each update and
verified that the first node was detached and still held its original
text at the end. Chromium 156 reported the same final values and success
status on all four pages. The comparison covered DOM behaviour only.

| Page | Peak renderer RSS in 60,000 updates | Process CPU seconds |
| --- | ---: | ---: |
| MathML via `innerHTML` | 23.7 MiB | 2.54 |
| Custom element and attribute namespaces via `replaceChildren` | 22.5 MiB | 0.80 |
| XML parsing, import and deep cloning | 23.0 MiB | 4.43 |
| MathML adopted from parsed HTML templates | 23.0 MiB | 4.77 |

Before the scheduling fix the custom namespace case reached 69.8 MiB.
For a longer test, four renderers ran concurrently in one container with
the same limits. The driver sampled resident memory once per second.
The table shows the first sample after each milestone. All four pages
passed their checks. Linux reported zero swap use and no OOM events.

| Page | RSS after 300,000 updates | RSS after 600,000 updates | Elapsed seconds |
| --- | ---: | ---: | ---: |
| MathML | 24,352 KiB | 24,340 KiB | 150 |
| Custom namespaces | 23,412 KiB | 23,400 KiB | 131 |
| XML import and cloning | 23,544 KiB | 23,572 KiB | 166 |
| HTML template adoption | 23,624 KiB | 23,664 KiB | 167 |

Another page replaced 6,000 custom elements with closed shadow roots,
canvases, videos and styles, plus 60 inline frames. The observer saw
all 6,000 changes. Saved nodes, pixels and style rules retained their
values. Peak renderer RSS was 26.8 MiB.

### Display and recovery checks

With headless Weston at 1920 × 1080, the container reached 94.9 MiB
during the first MathML session. The renderer used 30.6 MiB at 20 seconds.
The display process exited with status 1 when the renderer terminated
and again 57 seconds after a second renderer was suspended. In a separate
640 × 360 session, the display process retried a failed load without
restarting. It signalled a live page after the configured URL changed to
a working offline page.

In four seconds, a page with a timer that only incremented a counter
produced one initial frame. A page that also changed its visible content
once produced two frames in the same interval.

## Unattached elements and EventSource reconnects

A page that only called `createElement` kept 50,005 DOM slots after
50,000 calls. No removal occurred to request collection. The JavaScript
heap counted the small wrapper objects and missed the larger native
allocations behind them. A partial collection could also queue detached
trees and clear the pending collection request before reclaiming them.

The runtime now requests a full collection after 512 new browser object
wrappers at the default heap threshold. The interval grows with the heap.
A partial collection preserves the request until the native caller
returns. This also covers events that accumulate as streams reconnect.
The tests in `renderer/collection_tests.blood` keep an unattached element
and a message event across collections. They check that the element can
still be inserted and that closing the stream releases its request.

The Mac Pro ran fresh ARM64 Linux builds of `9cb6519` and the patched
source side by side. Each build ran three pages in a container limited to
two CPUs and 256 MiB with no swap. Each page had a 96 by 64 pixel viewport.
The table gives peak renderer RSS and process CPU time in that run.

| Work | Previous RSS | Patched RSS | Previous CPU seconds | Patched CPU seconds |
| --- | ---: | ---: | ---: | ---: |
| One million unused elements | 112.2 MiB | 21.5 MiB | 0.93 | 1.96 |
| 4,000 responses with automatic retries | 25.6 MiB | 22.6 MiB | 0.98 | 0.98 |
| 4,000 responses with streams reopened by script | 28.7 MiB | 22.2 MiB | 0.84 | 0.89 |

The element page created 1,000 elements per timer callback. The stream
pages used 16 concurrent sources and short `data:` responses. Each
response contained one message, an event ID and a retry interval.

In a longer run the patched renderer used 22,420 KiB at both five and
ten million unused elements. A script that repeatedly closed and reopened
streams used 22,892 KiB at 30,000 responses and 23,052 KiB at 60,000.

A separate HTTP server on the container's loopback interface closed each
response after one message. With 16 concurrent sources and automatic
retries, the previous renderer grew from 29,736 KiB at 10,000 responses
to 36,684 KiB at 20,000. The patched renderer grew from 23,688 KiB to
23,912 KiB over the same interval. With 64 concurrent sources, every
sample from 50,000 through 100,000 responses measured 24,836 KiB.
This run lasted 159 seconds and used plain HTTP on loopback. It did
not exercise TLS or a physical network link.

## Remaining risks

* The runtime retains linked scripts for the life of the realm. Repeated
  calls to `Page.evaluate` in the test driver grew the heap by 4,423 bytes
  per submission of the same scheduling script. Timer reuse checks the
  latest 64 units for matching source, document URL and realm. It skips
  declarations, nested functions, template literals and debugging or
  coverage runs.
* The document keeps distinct names and custom namespace URIs in its
  string table. The namespace tests reuse a fixed set of names and URIs.
* Debugging and mutation logging can disable slot reuse. Scripted frames,
  navigated frames and frames with outstanding references can retain
  document records.
* Sustained operation on a Zero 2 W remains unverified. Board measurements
  need the actual firmware split and kernel command line, memory and CMA
  totals and availability, CPU use, swap activity, restarts and visible
  errors under load. The container runs exclude the board's graphics
  stack, yBrowser restart service and other system services.
