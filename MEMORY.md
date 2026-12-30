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

## Remaining risks

* The runtime retains linked scripts for the life of the realm. Repeated
  calls to `Page.evaluate` in the test driver grew the heap by 4,423 bytes
  per submission of the same scheduling script. Timer reuse checks the
  latest 64 units for matching source, document URL and realm. It skips
  declarations, nested functions, template literals and debugging or
  coverage runs.
* Delayed reuse covers `innerHTML` in a single HTML document after parsing.
  Separate lifetimes still prevent reuse for shadow and template trees,
  custom element registries, foreign markup, materialized attribute nodes,
  canvases, embedded documents, media and stylesheet owners. Other DOM
  removal paths can still retain detached nodes. The iframe test checks
  pixel storage across 12 replacements. It does not measure retained
  document or media records.
* Sustained operation on a Zero 2 W remains unverified. Board measurements
  need the actual firmware split and kernel command line, memory and CMA
  totals and availability, CPU use, swap activity, restarts and visible
  errors under load. The local runs excluded the compositor and system
  services on the board.
