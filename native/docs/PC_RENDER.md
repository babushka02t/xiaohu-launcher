# The PC renderer

The game's own renderer decides what to draw; on the console it wrote packets for the console's graphics chip. Here the engine's functions that wrote
those packets are ours, and they make ordinary Direct3D 12 calls on Windows: `crates/xiaohu-native-pc/src/render`. The device the engine asks for everything,
its queues, lists and fences, the loading of the game's textures and the picture on the screen are ours as well. Nothing stands between the engine and
Direct3D, and nothing is translated while the game runs: its shaders were rebuilt once, as PC programs, and lie finished in a pack.

The rest of the system is in `docs/PC_SYSTEM.md`.

## The engine's functions

`hooks.rs` has the table, with `hooks_rays.rs` for ray tracing: 85 functions. A place is compared with what this build of the game has there before the first one is changed; one
difference and nothing is changed, and the start stops with an error.

* **Ours**: draws (five kinds), dispatches (graphics and compute contexts), clears, copies, queries, barriers, structures for rays and their memory.
  The engine's code does not run.
* **Passed on**: waits for other queues, writes behind the work, segment ends. The engine's code runs and puts them into its own list, which is an
  object of ours; our list ends before them (see "Submission"), but for two the engine itself does not wait for: a list closed for another one of the same segment, and a word that says how far the card came.
* **Listened to**: lists taken, a texture's first use in a segment, the writing of a view's record, entries of its ready tables, the arena, buffers made, unlocked and released, the end
  of a query segment, the end of the frame.

Calls are entered with every argument register and the vector registers kept. Nothing unwinds into the engine: a panic is counted, the call
returns. A hook of a context that comes from inside another of the same context is refused and counted (`busy`).

A yes or no among the engine's arguments is one byte; the rest of its register is whatever was in it (`hooks::yes`).

## The engine's state

`engine.rs` has the places in the engine's context that passes write and the flushes read: targets, viewport, scissor, topology, vertex and
index buffers, root tables and constants, the pipeline or the program, and the mask of what changed. The mask is used for the engine's tables
only; everything else is compared with what our list has.

There is one main graphics context (`+0x75DEFE8` points at it) which other code of the engine borrows, one graphics and one compute context for each
recording thread, and more for async compute: 11 in all, 9 without async compute. A recorder belongs to a context, not to a thread.

Constants with nothing bound have a record of their own at `+0x75E7540` (views at `+0x75E7570` and `+0x75E7598`): an empty slot is named by
these, never by nought.

## The card

`card.rs`. A console has one graphics chip and its game never asks what that can do. A PC has any card, or several, so this is asked first: shader model
6.6, a million views (binding tier 3), memory filled in piece by piece (tiled resources tier 2), mesh shaders and
enhanced barriers. The first card that has all of it, in Windows' order for games, is the one; if there is none, the game does not start
and the message says what each card lacks. Memory of the card's that the processor writes in place (resizable BAR) makes it faster, and is asked for too;
without it what the processor writes goes to the card by copies ("Memory", "Without Resizable BAR"). Ray tracing out of ordinary programs (DXR 1.1) is asked
for as well: without it the game runs with ray tracing off ("Light without rays"). `xiaohu-native.exe` then makes programs in which every ray hits nothing
(`nvidia-32-without-rays`), as such a card refuses one that traces, whatever else the program does.

Where Windows or the driver has no such heaps, NVIDIA's driver may still make them through NVAPI (`cvv.rs`, setting `nvapi_cvv = on`, `XIAOHU_NATIVE_CVV=1`; from the
next start). It is asked only if the setting is on, and is good enough if it shows the processor more than 256 MiB, which is what a card without resizable
BAR shows. Those heaps then are what the renderer's memory for the processor is placed in. The log's `space:` line says how much of the
card's memory the driver shows, and how much of that is free: a card can show less than it has.

The device and the queue for graphics are made here, before anything asks for one, with the debug layer (`XIAOHU_NATIVE_D3D12_DEBUG=1`) or the record of
what the card is at (`XIAOHU_NATIVE_D3D12_DRED=1`) in front of it if they are wanted.

## The device

`device.rs`. The engine asks one object for everything it draws with, by the places of its methods in the console's table (160 of them). It was found
to call 45 of those; it calls them through twelve copies it keeps of the device's address (`+0x75DEFF8` to `+0x75DF048`, and `+0x8759D00`), so
the object itself is ours and not a few of its methods. Everything else in the table answers "not there" and is said once in the log, with who
called it (`objects::missing`). Methods that give back a structure get the place for it first and the device second.

What it hands out is what the engine's own code goes on with. Nothing on the card is made for it:

| asked for | is |
|---|---|
| a buffer or a texture | an object that says what it was described as and where it lies in the title's memory (`resources.rs`): in memory the engine has, at a handle of our loader's (see "The files' textures"), or in memory of its own from the title's allocator |
| how large something is | the console's answer, by its way to lay out textures (`sizes.rs`): the engine checks its files against it |
| a view's record | ours, see "Records"; a sampler's is a number in 16 bytes (`samplers.rs`), a target's says object and view (`targets.rs`) |
| a pipeline | the description in the words of the list on disk (`created.rs`) |
| a queue, a list, memory for lists, a fence | see "Submission" |
| a root signature, a heap for queries, a signature for indirect commands | an object that is only there: ours do without theirs |
| what it can do, its screens | what the engine's data and programs are made for |
| the beginning of a frame | see "Pace" |

**An object's place is never memory of something else later.** The engine's code (and ours) looks at objects it may have let go of; the places are ours
for good, the first thing in one says whether an object is there, and a place rests until 1,024 others were used. So a texture of ours goes when the
engine lets go of its object (`Hears::gone`), and no thread has to look for those that went.

### Pace

`pace.rs`. The engine tells its device how long a frame is to be and waits for events: the beginning of a frame, which it only looks at, and the
turn of the picture, for which it does wait before each present. One clock stands for both. It ticks once in the length of a frame, counted from
its start, so being late once does not add up; an event happens once a tick; and what has happened since the last wait is not waited for again. The
length is what the limit in the engine's settings says (`frame_rate`, `XIAOHU_NATIVE_FRAME_RATE`), from the moment they become current, and not what the engine
asks for: that is whole refreshes of a screen of 60, and for the limit before the last change, because it asks before it takes over new settings.

`stay_under_screen` (`frames.rs`) lowers that rate where the finished frames, generated ones too, would be more than the window's screen shows: a little
under its rate (116 for 120 Hz, 138 for 144), divided by how many pictures there are to each of the engine's frames now, and never under 30. The screen's
rate is what Windows says of the one the window is on, asked again when that changes. Off unless the player turns it on.

`refresh.rs` counts by the screen instead: `sync_interval` has every present wait for so many of its refreshes, and `pace` keeps each frame of the world
for the same number of them. Its `auto` begins near 30 frames a second and goes down by a refresh every 48 frames while nearly all of them have the time
for it; after the first one that does not hold it tries only now and then. Where the screen has a variable rate its next refresh comes only with the
frame that waits for it, or after 20 ms and more (a laptop stood at 21.5 frames a second that way, its card half idle): after a few such waits the
clock says when a frame is due. The wait lies in the present, so the figures (F3) show it as PRESENT with a
card that has little to do. Menus are not paced: frames of fewer than 200 draws, if thirty in a row are, as the open map has about that many. `idle.rs`: with `pause_idle`, a game that is paused and untouched for that long makes five frames a second until somebody
touches something. That is a longer wait in our own clock; the card's clocks and power are not touched.

## Memory

`space.rs`. The engine has one address for processor and card, does arithmetic on it and stores it in views. So the card has the same space:
reserved buffers of 4 GiB, one every 2 GiB; card memory stands behind the 64 KiB granules that hold buffers, from the first buffer there until
six frames after the last one went (frames that count, see below). It is card memory the processor writes in place (`GPU_UPLOAD`, resizable BAR).

* **What the engine only writes lies in the card's memory. What it reads back lies in ordinary memory, with a copy on the card.** The processor
  needs 649 ns to read a word of the card's memory and 10 ns for one of its own; with the whole block of the frames' data (220 MiB: arena, frame
  heaps, the pool of materials' constants) on the card the game ran at 12 frames a second. So the first 120 MiB, which the engine only writes, are
  the card's, mapped, and the last 100 MiB behind them (three frame heaps, pools of transforms, the lasting data of what is placed in the world) are
  ordinary memory: one stretch for the processor, for the engine takes one address from another to get the card's.
  The card never sees the ordinary part, so Windows is asked for it at the very address where the card's ends. (Until 12-26 both were heaps and lay so by
  luck: in 16 of 94 players' logs of v2026.12.26.01 none of thirteen pairs did, and all 220 MiB were ordinary memory. One PC measured 2 to 3 frames a second
  less in such starts.) If something lies there,
  such a stretch is found by making some of both kinds in turn until two of them lie in a row. Windows gives rising addresses, Linux falling ones, where it is
  the *next* memory of the card that lies before the ordinary one: all pairs are looked at. (Until v2026.12.26.01 only the two of one try were. So under
  Wine all 220 MiB were ordinary memory, in every log there was, and the sizes of dispatches with them; an RTX 3080 read some of its pages as they had been
  before, and hung in the first scene, three times with a size from there.) Where none is found and the card is seen to read ordinary memory wrong (`alike.rs`),
  or is an NVIDIA card under Wine (one read none wrong in one start of six), all of it is the card's.
  Windows gives the engine the block anywhere, over the beginning of a window too. Then what lies behind that is shown in both windows, as with buffers.
  (It was refused at first, and one PC, where it lay so in ten starts of twelve, had a sky and no world.)
* **The engine says when the card is to see the copied part** (`cached.rs`). On the console it is memory the processor keeps in its caches, which the
  card does not look into, so the engine has them written back over each stretch it is done with (`+0x4E4B670`, a loop of `clwb`, called from 33
  places: the frame heaps and the lasting data once a frame in a job (`+0x2678250`) the card waits for, single draws as they are described). That is
  where the bytes go to the card's copy: 17 MiB a frame on the street, nothing watched or guessed. Reading them over the bus instead cost the card 1.5 ms
  of a frame at 2560x1440 (lists of culled things, cables).
  The engine forgets one thing: `+0x35A3B80` says a draw's block is done and then writes the draw's record of 92 bytes behind it. The function that puts
  the draw into a batch says so again; the record of a draw that goes into none stays in the caches, from where it reaches the console's memory by itself,
  for the caches are small. We say it at the call (`draw_described`). `XIAOHU_NATIVE_PC_RENDER_CACHED_CHECK=1` finds such things: it keeps what was said, and
  at each turn of the frame heaps looks whether what was written by the turn before has been said since, by whom how much, and now and then
  at all of the memory. What is left there are the links between the free pieces of the transforms' pools, which are the processor's own.
  Of the lasting data hardly anything changes from one frame to the next (a contributor counted 0.3% on the street). With `XIAOHU_NATIVE_CACHED_LASTING_DIFF=1` the
  processor keeps what the card was given last and sends the lines that are others now. A block of 64 KiB that somebody was done with a piece of since then goes whole: his bytes went
  to the card without the processor's note of them. That is off: it sent 73% less, but to
  look for the changes took 0.3 ms a frame longer than to send all of it (the contributor's measurement, 0, 1, 1, 0 in one build). `=2` sends all and counts.
* **The frame heaps' turn does not overtake the copying** (`turns.rs`). With each frame the engine counts on (`+0x302810`), starts that job, and soon
  after turns the heaps (`+0x26784B0`: its variables name the memory of the frame after). The job reads the variables as it comes to each heap, and
  nothing keeps the turn from being first; on the console the job was over in time. Copying takes longer: 0.7 ms a frame, and 34 ms in a build with
  counters in every loop. There a job copied heaps that had just begun anew, the frame's own data never reached the card, and it drew with what two
  or three frames before had left: arms without skin for single frames, and in the strand hair's programs numbers of descriptors that are none, which
  lost the device (an MMU fault, always at the same instruction). So what is to be copied is written down at the count, a job takes the oldest frame
  that is left, the counts reach the card's queue in their order, and a turn that would use a heap again before it was copied waits for that or does
  it. `XIAOHU_NATIVE_PC_RENDER_LATE_FRAMES=<ms>` has every job come so much later, to see that it does no harm.
* **The newest bytes win.** Of two that write a line back from a cache none can put old bytes over new ones; of two that copy, one can. The job copies the
  lasting data whole while threads go on with it, so it looks behind every 64 KiB whether somebody said meanwhile that a piece there is done, and
  copies those again.
* **Without Resizable BAR** (`carry.rs`): the memory behind the engine's buffers is the card's alone, and what the engine writes for it is copied there by a
  queue of our own. Nearly all of it goes through one function (`Space::write`), when the engine says that it is done with a buffer: some 70 writes with
  10 MiB a frame. Whoever submits lists lets their queue wait for what was written before, and a word the engine's processor says for a queue
  follows the copies too. What the processor writes all the time (the frames' data, tables of views, constants) lies in ordinary memory that the card
  reads over the bus. What it reads of a buffer it reads in the engine's own memory, where the copy came from; the log counts writes that came from
  elsewhere. `XIAOHU_NATIVE_PC_RENDER_GPU_UPLOAD=0` without `nvapi_cvv` does the same on any card.
  An NVIDIA card shows the processor some 200 to 256 MiB even so. With `XIAOHU_NATIVE_PC_NOREBAR_WINDOW=1` (off until measured) the first 120 MiB of the
  frames' data lie there, which the engine only writes and never says it is done with: constants, and the heap in which the card's programs count
  and list what is to be drawn. The log says what was free before and after ("in what the driver shows of the card's memory"); if a small window
  does not absorb the heap it falls back to ordinary memory, and `crawl.rs` watches it when active.
  Where one copy lies over another a barrier stands between them, but not on AMD's cards under Windows: their driver stops the card for good at a
  global barrier on a queue that only copies. There the list ends, and another goes on with a call of its own (`orderly.rs`; the files' textures are
  copied so, too). `XIAOHU_NATIVE_COPY_BARRIERS`: `1` a barrier on every card, `0` on none.
* **Crawling** (`crawl.rs`): on a few PCs the card reads what the processor wrote into its memory in place hundreds of times too slowly: half a frame a second,
  1.9 s of the card's time a frame, nearly all of it in programs that read buffers. By copies the same PC had 54 frames a second. Nothing the card, its
  driver or Windows says tells such a PC apart, and why it is so is not known. So where the frames looked at (`clock.rs`) take the card 180 ms or more, and it is not more than a tenth over its memory, a
  note goes into `card-by-copies.txt` beside the settings, the player is asked to restart, and the next starts go by copies. If the card crawls by copies
  too, the note says so and they are not tried again. It counts for this card, driver and Windows; `XIAOHU_NATIVE_PC_RENDER_GPU_UPLOAD` goes before it.
* **Under Wine** Direct3D 12 is somebody else's, and tiles of a reserved buffer go another way through the driver than buffers of their own. Whether the
  card reads there what the processor wrote is looked at (`alike.rs`): once as the first frame is over, with memory that nobody else has, by each of a
  tile's 16 pages, through a window and as a buffer of its own ("at the start the card ..."); and later now and then in the memory in use. The log
  has both. (Two players on Linux with NVIDIA cards had broken pictures from the first scene on, and lost the card as the world began; in one the card read
  a size from the frames' data that the engine had never written.)
* **The title's own memory is shown to the card only where somebody needs it** (`Space::show`, `Wants`). Some buffers are the processor's and the
  card's at once, without a word when one of them has written; those lie in the title's own memory, which the card reaches over the bus. So do the rows
  of a texture that the processor reads in place (`InPlace`), for as long as the engine has the texture. (Where the card has memory of its own from a
  buffer that is just gone, the rows wait for a later frame's end, 60 of them at the most: `rows for the processor lie where the card has memory of its
  own` in the log is what never got there.) And so does what is named by an address of
  which nobody said what lies there, or until when: rows for one copy, results of queries and clocks. The piece of 16 MiB around it is opened as a
  whole, but only the granules asked for are shown, and it is kept who needs them and which bytes were named.
* **Streamed memory is not.** Windows opens memory for the card by its address, and then reads the first byte of every page and writes it back (`pieces.rs`):
  what another thread wrote there in between is lost, and the page never goes back to Windows. So only pieces that were opened when they were new are
  shown. In streamed memory lie the dents of cars: the engine makes a mesh's vertices anew, in memory both processors use, when something hits it. They get
  a copy when the engine has filled them, like any other vertices (`Buffers::filled`). And a view of streamed memory that no buffer was announced for yet
  shows the place on the card where that will be. (Until 12-23 each such page was opened by its address. In the log that was "did not go back".)
  What still is says so in the log ("OpenExistingHeapFromAddress1"), with who asked and what came of it; memory that does not go back to
  Windows names those of them that lie over it.
* **A buffer of the card's alone takes their place** (`Space::hold`) unless a buffer that both use, or something named beside its bytes, lies in the same
  64 KiB. What was named within its bytes was this buffer, before the engine said so, or is gone: no two things lie at one address. The engine writes a
  buffer's views before it says that it made it; a view nobody has said anything about for 0.2 ms shows the title's memory until then
  (`Views::settle`), and when a buffer takes the place the views written before are written again (`Views::moved`).
* Until 12-23 the whole piece stayed shown for good: after a few changes of the lighting's settings its work buffers lay behind the bus, or partly nowhere,
  and the picture was blurred, dark, and took up to five times as long. The log's `space:` line counts what is named and which buffers lie with
  others; `XIAOHU_NATIVE_PC_RENDER_SPACE=1` writes down each (`vtest\named_memory.py` reads that).
* **Memory goes back.** Granules are dealt out of 1 MiB heaps, or of 4 MiB under Wine and on cards that are not NVIDIA's
  (`XIAOHU_NATIVE_PC_RENDER_BUFFER_HEAP=1` or `4` says which), the first heaps first. Up to 48 MiB of empty heaps stay for reuse. The rest
  go back to the card after 300 empty frames or five seconds, or at once when the card's memory is short. Places in the windows still show a
  heap's tiles after their buffers went, so before a heap goes those are pointed at
  nothing: they read as noughts, and no stray read finds memory that is somebody else's or nobody's. The field that structures for rays lie in
  does the same with blocks of 2 MiB (`field.rs`). (Until 12-22 nothing went back: at 2560x1440 a trip from the street to the beach left 3.5 GB of
  heaps for 1.4 GB of buffers and 1.6 GB for 0.2 GB of structures, the card's 12 GB ran over, and the game went at 3 to 5 frames a second.)
  A Radeon under Windows keeps its empty heaps, and gives back only as many as bring 896 MiB free (`RADEON.md`, "In the renderer").
* **What there is only so much of is counted** (`room_left.rs`): once a minute the log has a line "limits:" with each as `name now/there are (most)`, and behind
  that what happened when one was full. "nearly full" warns from eight of ten on. Blocks of the views' ring and pieces of the tables' buffer that the card still
  reads are never handed out again: a frame whose follower would not have enough waits at its end, 100 ms at the most, until the card is through with older
  ones (`Blocks::makes_room`), and a draw that still gets none is left out (`Recorder::had_room`). The engine's allocators are all taken after a while, as each page of the frames' memory
  keeps its own until it is used again: that is no fault. `allocators_twice_on_a_page` above nought is one ("Submission"). Its things by name reach 27,000 of 60,000 on the way into the world and fall to 16,000 to 18,000.
* **A frame counts only when the card is through with the older ones** (`ends.rs`). What lists used goes to others six frames after nobody wants it any
  more: granules, textures, views and their places, structures for rays, memory for the processor's copies. That is long enough while the engine waits
  for the card, which it lets fall two frames behind. But a loading screen goes by at four milliseconds a frame while another thread still fills a
  list; lists there took up to 58 ms, and six such frames are over in 25. So all these counters go on together (`Renderer::frame`), and only when the
  card is through with every list that was begun before the last three frames that counted (`Submission::through`, which pipelines go by as well). Until
  then a frame of the engine's changes nothing. After ten seconds they go on all the same, and the log warns: there is a list that does not
  end. The log's line with the frames says how many did not count.
* **When there is not enough**, Windows puts some of it away into ordinary memory, and what it put away stays there for a while after there is
  room again. It begins with what counts least, and by itself Direct3D counts only textures that are drawn to for more than the rest: structures
  for rays in a heap of ours went first, and the light then read them from there, at 3 frames a second. So those come above everything, the
  engine's buffers beside the drawn textures (`card::stays`), and the textures of the files are the first to go. Every five seconds the
  log says what lies on the card and beside it.
* **The old pictures go before the new ones come.** After a change of some settings the engine gives up 2 GB of pictures and makes as much in one
  frame. A texture that is given up otherwise waits for six frames to pass; both sets were more than the card had, and who went through such
  settings quickly had one more with each, until there was no memory at all. The engine puts the new ones into the memory of the old ones: so when it
  makes their *objects*, neither the card nor anybody who records for it uses the old ones. That is the moment (`Textures::make_room`, from
  `Hears::made`): when 256 MiB are waiting, the renderer sees to it that no list of its own is begun that the card is not through with
  (`Submission::still`; none can be begun meanwhile), takes the old ones out of every view (the engine's tables have records of them for longer) and
  lets them go. It takes a millisecond to come to that. If it does not in 20, the frames pass as before. A texture somebody still holds waits too.
  The log tells of both (`pictures anew: …`). When a list first *uses* a new one it is too late for this: others are begun by then, and may have
  copies of views of the old. Doing it there lost the card after eighteen changes.
* **One change at a time.** The next change of a setting goes to the engine when less than 512 MiB of the pictures before are left to go
  (`settings::asked`).
* **Nobody waits for memory.** Memory of the card that the processor sees takes 0.35 ms for each MiB to make and 0.25 ms to give back, whatever
  the size of the heap (a heap only the card sees: 0.2 ms). So a thread keeps 32 MiB ready and gives back what is not needed (`Space::work`).
  Putting tiles behind addresses is work of a queue, done 0.1 ms later (`mapper.rs`). The processor needs none of it: it writes through the
  heap's own address. The card's queues wait for it before the next list, on the card, if it is not done yet (`Submission::run`).
* **What is to be mapped goes to that queue in one go.** One call and its signal take 40 to 60 us, for one tile or a hundred, and until 12-23 each buffer had
  its own, under the lock all others wait at: when a street came into sight, 283 of them took 12 ms of a frame of 38. Now it is only written down, and a thread
  that does nothing else takes it to the queue a moment later, or whoever submits lists before that. Of a place that was asked for twice the last counts.
* A buffer the processor fills is copied there when it is made and at each unlock (`buffers.rs`).
* Memory both read and write at any time is shown to the card where it lies (a placed cross-adapter buffer over it). That takes whole granules of
  64 KiB that Windows gave in one piece. The title commits its heap for both processors page by page, so for this mode it is laid out larger and
  committed in granules, and those the card sees are not given back (`system/memory.rs`).

**Never ask Windows about memory (`VirtualQuery`) on a path that runs in every frame.** It walks to the end of the region of the same kind: 136 us for
64 MiB, 2.1 ms for the title's gigabyte. One such question for each word a queue waits for, under a lock, brought the game from 50 to 10 frames a
second. `files::word` reads one without asking.

The programs name constants by an address below 2 GiB. Constants above get a second, short address that shows the same memory. The stretch for those is
taken as the program begins (`space::keep_low`): where Windows deals addresses out from the lowest on, a PC on which its randomizing of them is switched
off, the drivers and the engine fill it while the game starts. If there is none, the log says what lies there.

The stretch is 1 GiB, and a granule keeps its second address as long as it has memory, so in a long game all of them are given out (in the logs of 36
players after 2 minutes to 98). Constants that get none are copied (`kept.rs`), once until they are written again. The copies need low addresses too:
64 MiB of the stretch are for memory of ours alone (`ASIDE`). Without that the constants were read back from the card for every draw: in one log 17 MB in
the few seconds in which a frame took 44 ms instead of 33.

So with less than a quarter of them left, second addresses nobody has asked for in 600 frames and no view shows go to others, 512 at a time and first those
left alone for longest (`Space::seconds_go`; `XIAOHU_NATIVE_PC_SECONDS_BACK=0`: not). Each says in which frame it was asked for last. Whoever has one: a view
of the engine's, which is looked for among the slots (now and 128 frames ago); the arena, which keeps its own for good; memory of ours, which has them from
`Space::near` and is not in these books; or a list, and frames do not count while one that is older is open or on its way (`ends.rs`). Where frames count all
the same because a list does not end, none goes. `XIAOHU_NATIVE_PC_SECONDS_LOW=1000000` has it happen from the start on. The log's line "limits" says once a
minute how many are taken, how many were asked for lately (those cannot go), how many went back and how many constants got none.

The space spans 47 bits; only stretches that hold something are reserved. A view must begin at a multiple of its element, counted from its buffer's
beginning. That is given by where the buffers begin for all elements but one: **texels of 12 bytes** (three floats). For those there are more windows
over the same memory, which begin one and two granules earlier (a granule is 4 more than a multiple of 12), so that one of the three fits any
address (`Space::on_twelve`). They are made on demand; the log counts their granules.

### Constants

A PC card takes constant buffers on multiples of 256 bytes, the console's on 16. So: constant buffers get memory on 256 when they are made
(`hooks.rs::constants_memory`); the pool of materials' constants hands out blocks on 256 (`pool.rs`, and see Sizes); where the engine asks its allocators for room
for constants of a frame, the number in its code that said 16 says 256 (`on256.rs`, 18 places); constants inside the files' memory are copied once and kept until their 64 KiB are written again (`kept.rs`, which tells by
`Space::stamp`). Whatever is left is copied for the list that uses it and counted (`beside`). Copies of constants that the card itself writes would go
stale; no such constants are copied since they lie on 256 from the start.

### Sizes

The engine has fixed sizes for what it keeps constants in, measured with 16 bytes from one to the next. With 256 they fill up faster, and nothing
of the engine's says so. **Whatever has a fixed size and holds constants has to be watched.**

* **The pool of materials' constants** had 18 MiB, of which the old path used 3 to 13. With blocks on 256 it ran full within four minutes, in
  one burst of 18,000 blocks as the camera came close to the player. The engine's own way of taking a block then answers with the address 16
  bytes before the pool and marks everything up to its cursor as taken for good. Now it has 64 MiB: the engine reads how large the parts of
  the frames' data are to be at one place (`+0xA943918`) and how they are shared out from a list of numbers in KiB (the eighth of the first
  argument of `+0xCC8170`); both are raised before it reads them, and the block, the pool, its map and the views of all that come out right by
  themselves. When it is full all the same, everybody gets the same spare piece at its beginning: a wrong colour, not a wrong write. (Another project makes
  do with 32 MiB, by the bytes in use: 7.7 MiB there, and up to 13.0 in a player's log of ours. But a block of 48 bytes takes 256. The log has both numbers
  now, and the second one decides how small the pool may be.)
* **Pages of the frames' memory** (216 of 128 KiB): a thread that finds none sleeps a millisecond at a time until the card is done with the oldest
  one. A street takes 65 a frame. The log says how long threads waited.
* **The frame heaps** (draw records, transforms, lists of instances) stop the game when they run over; they hold no constants. The log has the
  most a frame used of each.
  At the start the thread that draws may ask for room before the first thread has given them a size (nothing of the engine's keeps it from that, and
  two players' games stopped there a second after they began): it waits until they have one, 15 seconds at the most (`heap_room`).
* **Memory for lists**: one object for a page, see Submission.

## Textures

`textures.rs`. A target, a depth texture or one that shaders write is a texture of ours, made from the engine's description in the PC's own layout
**when something is first done with it**: it is bound as a target, copied into, or a barrier of the engine's says that shaders write it next. The
engine makes 1,190 of them while it starts, 4 GB at 2560x1440 (on the console, too, their memory is dealt out up front); a frame works in 380 to 540, about half
of that. Views written before show nothing; `Views` notes them by the object, and `Views::born` writes them anew when the texture is made. A use
that is missed shows as something missing in the picture, never as a card that stops. The log counts the textures nothing was done with yet and
those of them that have a view for shaders to write. One of the game's files that is copied into becomes ours at its first copy, and begins as the
file's: what is not copied over stays.

A depth texture cannot be written by shaders on a PC. One the engine writes so has a twin for each plane (`Tex::twins`) in a plain format; it is copied
there before and back behind. The engine's formats 118, 119 and 120 are depth formats that are read as 32-bit, 16-bit and packed ones.
(The light classes depend on it: a program writes each block's class into a depth texture, and the lighting's draws test for "equal". Without the
twin whole blocks of 128 pixels stayed dark.)

### What the processor reads

The game's code reads a few textures the card draws (the exposure, what lies under the crosshair, a map's tiles). It lays exactly those out in plain rows
(word 11 of the description is `0x100`), one level and one slice; 68 at the beach. At the end of a frame in which the card wrote one, its rows
are copied to where the title expects them, over the bus into its own memory (`Tex::in_place`, `Recorder::rows_in_place`): 9 MB and 0.38 ms a frame. Items
of the engine's that read a level of any other texture are copied into a block of the title's when the engine asks (`copy_item`). The title reads
either a frame or more later, without a fence. The phone's photo is read by its item's pitch (`read_back.rs`, `photo_rows`): the engine took its rows to
lie as close as their pixels, which slants a photo whose rows do not end on 256 bytes.

Most of those rows nobody reads (the working textures of the water's simulation). Who reads needs the address, and the title has it only if it gave the
memory, wrote it down, or asked the object, which is ours. With `XIAOHU_NATIVE_PC_ROWS_ASKED=1` (off until a run has shown the same water, exposure and tracks;
`asked.rs`) what nobody has the address of is left out after its first 64 copies, and comes at the next frame's end once somebody asks. The textures' line
counts what was left out; among the parts that take turns it is `rows_asked`. The log names each of them once, and says when somebody asks for one later. With
`XIAOHU_NATIVE_PC_ROWS_NET=<frames>` besides, they come all the same once in so many frames: who had a way to them that nobody knows of would find rows
that old at the most.

Buffers it reads come in rings of three: the card writes one, the engine notes the frame (`+0x53f1950`), and looks into it some frames later. Where the
title's own memory is shown to the card there is nothing to do, but the card's programs work over the bus then. With `XIAOHU_NATIVE_PC_RINGS=1` (off until it
is measured; `rings.rs`) the bounds of the particles' emitters, which take seven atomic operations for every particle, lie in the card's memory. They
are copied right behind the engine's note, and are in the title's memory when the card is through with that list. The line of the buffers counts them.

### Programs newer than the player's pack

A pack is made once by each player. Where a fix in `shaders/replace` leaves a compute program's bindings as they were, its new code is also in the
program (`shaders/programs`, `render/renewed.rs`) and takes the place of the pack's; the pipelines of just those programs are made anew.

One of them, `0aa7934094794dbf` (animation graphs, worked out in rounds), does so on AMD cards under Wine and Proton alone (`renewed.rs`,
`ROUNDS_ON_RADV`; `card.rs` says which card it is). It is in no pack: a pack knows the card, but not Wine.
`renewed/rounds.rs` runs it on this PC's card and on WARP against the same sums done by the processor.

The sun's ray traced shadows (`RTShadowTrace32*`, twenty programs of `shaders/replace`) cut leaves out of their cards: `sun_uv_alpha.hlsli` tests the
leaf's texture at a hit, as the lamps' pass does. They come with the pack, not from here: the lists of lighting tiles they read have another word since
then, and a copy with the old one would undo that. `renewed/leaves.rs` runs the test itself on this PC's card.

### Leaves at night

The program that gathers the indirect light over the frames (`34fb51b8a0312e82`) takes a point's light from the four texels of the frame before that it
came from, by depth, kind and direction. The title's own shows this frame's few rays as they are where none fits, and keeps a light for one frame only where
that of the nearest probe is unsteady: the program that gathers the probes leaves a number from 0 to 15 for it with each point. Leaves in the wind have both
all the time. At night, by the light of a few lamps, they flicker (issue 1216).

Ours (`shaders/replace/light_nearby.hlsli`; after a description of what another port, NOTICE#05, does there, written anew) changes the diffuse light, most of all of leaves (the stencil's kind 3):

* leaves keep a light that fits for 8 frames whatever that number says;
* where none of the four fits, leaves take the light of the frame before from a texel or two further on, by the same tests, counting for 8 frames at most (4 where the point
  mirrors: its reflections go by the same number and have no light from nearby). For leaves a direction up to a right angle off will do;
* all else, and leaves for which that finds nothing either, take the mean of this frame's light round the point, of its kind and at its depth.

In v2026.12.26.01 the second was for every point. Ground that comes out from behind a wheel finds light within two texels only along the wheel's edge as
it was, so a thin ring stood there. pixzl found the same cause, and saw in the game that
the ring is gone with the light from nearby for leaves alone and the mean for all else.

`renewed/nearby.rs` runs it on this PC's card with a made-up picture, and, given a player's pack, beside the title's own program: where a light is found and it is not
on leaves, all eleven things written are the same. At 2560x1440 a run took 0.77 ms where the translated program took 0.85; with a fifth of the points without a
light 1.16, with none at all 1.21, against 0.85 for both. NVIDIA's cards had the translated program in their pack until version 5; it has a form with its views
at registers now (`.compute.tabled`). Nobody has yet looked at leaves with it in the game.

### Textures nobody writes

The engine gives up few of the textures it draws into: what the map, a photograph or a lamp in some room once needed keeps its memory. In long sessions of
players their number grows (1268 MiB after five minutes, 1794 after 95 on a card with 6 GB). The log's line of the textures says how many nobody wrote for
3,600 frames and which sizes have most of it (`stale.rs`), and how much is surely over with: another one was written since in the same memory of the engine's,
or it is as large as the pictures of a frame and none of them. The others may be read without being written, as maps of shadows are.

Some starts keep a second set of the frame's pictures that was drawn into in one frame of loading: 250 MiB at 2560x1440, 500 at 3840x2160 (measured by
Baphomet's agent, six short starts; at 3840x2160 the three starts that had it were the slow ones).

What is surely over with counts least for Windows (`SetResidencyPriority`), so it leaves a full card before the files' textures do; a picture of the frame's
size after 1,200 frames, others after 3,600. (Sizes are compared rounded up to 32: the second set is 3840x2176 beside a frame of 3840x2160.) It counts as before as soon as something is done with it. With room on the card nothing changes. What it gives in
the game is not measured.

## The files' textures

`files.rs` (the books), `files_card.rs` (memory, textures, the queue that copies), `files_tiles.rs` (how a texture lies in its bytes).

The engine streams a texture's levels by itself: it decides which it wants, asks its storage queue for their bytes, and writes the views. The
functions in which it took, grew and gave back their memory are replaced for good (`engine/textures.rs`), so there is no console memory for
them on the PC: where the engine kept an address it has a **handle** (`handles.rs`), which they put where the engine's own
streaming put an address.

| | |
|---|---|
| whole | all levels from one on, read as one piece; a texture that gets finer gets a new handle |
| in place | grows and shrinks under the same handle, one read for the new levels, or one for each level and slice |
| loaded | came whole with its resource; the title's memory is free as soon as the handle is there |

A handle has a row of **changes**: the levels it is to have next. The way of one:

1. Its reads land in ordinary memory of ours (`Blocks`). Requests come in any order and may overlap; bytes are counted once.
2. The thread that brings a read's last byte finds the levels that lie whole in it and lays their tiles out in rows (`Read::lay`, about 2 GB/s for
   each thread), in buffers the card can read.
3. When all reads of a change are there, and it is the handle's oldest, it is completed: a texture for exactly these levels, filled with the rows
   and with the levels the older texture has. If a read failed, or levels in between never came, the older one stays. What is whole is never given
   up for something that is not.
4. The thread `pc-files` makes the texture and sends the copies to a **copy queue** of its own. When that has passed its fence, the slots that show
   the handle are written anew (`Shows::arrived`). No list of the frame waits for it, and no slot shows a texture that is not finished.

Such a texture is written by nobody once it can be seen. It lies in the layout COMMON for good: no barriers.

**Work that is done only once** must not find a texture that is still on its way. The engine copies tiles of a map out of a texture it has just
loaded, once, and lets go of it; on the console the bytes are there by then. A tile copied from nothing stays empty (a patch of the sea was
missing at the beach, in two visits of ten). So a slot says that something is coming (`Views::is_coming`), and a draw or dispatch that is about to
read it waits (`Views::bring`), up to 50 ms, for one that is on its way; never for one that is not there at all.
`XIAOHU_NATIVE_PC_RENDER_LATE_FILES=<ms>` makes all of them late, to see what depends on it.

What somebody waits for goes before everything that is not on its way to the card yet (`Card::first`), with what it builds on: whatever comes before it
for the same handle, and whatever fills a texture it takes levels from. A list takes 16 MiB or 256 textures at most, and no textures move together
while somebody waits. A player's log had a frame of 51 ms with 25.7 of them in one such wait, where 432 textures came at once and others moved. In a
test like that (`how_long_one_is_waited_for_in_a_burst`) the last of 430 textures was waited for 8 ms, and 15 to 18 while others moved, 25 at the most;
now 2 and 3.5, 5 at the most. All of them together take no longer.

Those who bring it stand under the engine's threads otherwise (`render/lend.rs`): with every processor busy such a thread may not run for a while, and
whoever waits stands still for it. So he lends them a rank above the engine's as long as he waits. In players' logs of these versions 569 waits ended
at the limit of 50 ms, most of them for a map of 128x72 the title writes anew in every frame.
Such a one is no work that is done only once: when the title has written a texture 16 times since the slot shows it, it is waited for 8 ms
at the most (`BRING_AGAIN`), and the slot shows the one before.

Whole textures nobody shows any more are kept by their name in the files and their first level, for as long as Windows says the card has room (1 GB is left
to everybody else, and with more than 12 GB a third of what is beyond them), the oldest go first. When the engine wants one again nothing is read.

When such a texture is evicted from the card, its detiled rows may be copied to a snapshot in GPU-visible system memory (`CUSTOM / WRITE_BACK / L0`,
one copy queue per texture) and restored by the copy queue without reading the file again, unpacking it, or laying its rows out on the processor.
Snapshots exist only for evicted textures; while a texture lies in VRAM there is no duplicate. A snapshot stays for 30 seconds from its eviction and
is not renewed by restoring the texture into VRAM; evicting the same texture again within that time keeps and renews it. Admission only snapshots
when the card is really short of memory (`room - used < 3/4` of the reserve) or the texture has a live snapshot to renew, so an 11–16 GB card that
fits its working set does not copy cold evictions caused only by the reserve. Captures in flight hold their source VRAM until the copy fence and are
bounded in bytes; failed copies never publish a texture or enter the cache. F1 > Memory > `host_cache` picks `auto` (default, a quarter of the PC's memory at the most, from free RAM and
commit headroom up to 16 GiB), off or a fixed size; F3 shows `RAM CACHE`, `CACHE SAVED` and `CACHE KEPT`.

Memory comes in heaps of 64 MiB, dealt out in steps of 64 KiB; textures whose finest level has at most 64 KiB come from heaps of 4 MiB in steps of 4 KiB. The
first heap with room is taken, so that the last ones run empty and go. When the card is short of memory, and when many heaps have holes, the textures that are
left in the emptiest move together: each is copied into a new place, its slots change over, and the old one goes when the last list that read it
is done. (A trip into the rain went 824 MB over the card's memory before, 52 MB with it.)

On a full card one heap that became empty stays for five seconds, for the next texture that needs one: given back at once it had to be made again a
moment later. A heap is only chosen for that when the others have a stretch for each of its textures, and what moves together never gets a heap made for it. (That much
is free in all of them together was enough before. Where one texture of 5 MiB lay alone in a heap and the others had holes of one or two, it went into a
new heap, which was the emptiest then and the next to go: in the log of a PC with 8 GB up to four times a second, 22,961 heaps and 137 GiB of copies in
one session.) A heap that has to stay is looked at again after 20 seconds. The line of the files' textures counts those ("left as they are for want of room
elsewhere"), and has how many heaps were made and how long that took.

**Nobody hands a slot what it is to show.** A slot hears "look again" and looks itself, under its own lock (`Shows::arrived`, `awaited`: they get a
function to ask, not an answer). Two threads that each carry an answer of their own time to a slot may arrive in the wrong order: the older one stood
there for good, and draws waited 50 ms for something that had come.

Textures of the game's that lie in its own memory at a plain address (about ten in a frame) are read from there by the same books: when the engine makes
an object there, when it closes a lock it wrote through, when its film player has a picture ready, and now and then, for what nobody says.

### What Windows moved out comes back

When the programs of a PC want more of the card for a moment than it has, Windows puts some of it into ordinary memory, and leaves it there when there is room
again. The card reads it there over the bus. `QueryVideoMemoryInfo` goes on counting it as the card's; the counter `GPU Process Memory\Shared Usage`, which
Task Manager shows, grows by it (`strayed.rs`). In a player's session of two and a half hours (12 GB card, 1920x1080 with DLAA) nothing was outside for the
first 45 minutes. Later up to 860 MiB were, with about 2 GB free on the card, and the surfaces of the same place took 12 ms of the card instead of 3.

Graphics inside a processor has no memory but the PC's, and all of it would pass for moved out: nothing of this runs there.

By itself nothing is moved back since 4.1.1: what follows is for `XIAOHU_NATIVE_FETCH_BACK=always`.

Windows does not say what it took. So when 192 MiB or more are outside, and 384 MiB of the budget (1,280 as long as textures nobody shows can make the room) have been free for ten seconds, all textures of the
files move into new heaps, one heap of each kind at a time (`Card::fetch_back`). What is outside after that is something else, and only more than that
starts it again. The log says when it begins and what is left; the line of the files' textures and those
about the card's memory say how much is outside now, and the F3 panel shows it as MOVED OUT from 64 MiB on. Not under Wine, which has no
such counter.

Textures nobody shows give way for it as well ("A full card"), and what those two do together is told there.
With `=1` it is done seldom: only after the card was nearly full (less than 384 MiB left of what Windows gives, whatever limit the player set) and five minutes
apart. While a player's game started, 400 to 656 MiB counted as outside with a quarter of the card in use, and hardly any of it came back.

By itself it is no sure cure. The logs of 12 players of the project this comes from, where nothing gives way for it, have 37 such moves that came to an end.
About a third of those in play brought most of it back, but the frames afterwards were no shorter (many of those players had a limit of 30 fps, where a gain
would not show), and some moves came with a pause of half a second or more. One player's frames went from 33 to 65 to 75 ms within a second of a move's
beginning, and stayed long for 45 seconds.

## A limit for the card's memory

By itself the renderer goes by what Windows gives the game of the card's memory, and keeps a part of that free (`SHORT`, `RESERVE`). `limit.rs` takes
less than that as the whole: `XIAOHU_NATIVE_CARD_BUDGET_MB`, or the menu's "Video memory limit" while the game runs. Everything that asks how much there is goes
by it: whether a card counts as a small one (at the start only), when textures of the files are taken away, the figures, the log.

`XIAOHU_NATIVE_RRB=1` (the menu's "Reverse ReBAR") is for a card that is too small for the textures of the files: when there is no more room, further heaps for
them are made in the PC's memory, where the card reads them over the bus, instead of taking textures away. Only these textures go there: the card
only samples them, and they are far more than anything else. As soon as there is room on the card for a heap, and 512 MiB beside it, one of those outside
gives its textures back and they come again into the card. 2 GiB of the PC's memory stay free. The log's line of the files' textures ends with
"N MiB of heaps beside the card". What it costs in frames is not measured.

F3 names what nobody shows any more and only stays while there is room "KEPT FOR LATER", beside the files' textures. It fills a card up to 1 GiB below what
Windows gives (one of 24 GB up to 3.3 GiB below), and goes first when anything needs the room; so it does not count where F3 decides whether to write the card's memory in red.

## A full card

**A change of size.** At a change of the resolution, the upscaler or a preset the engine gives up all its pictures and makes others in one frame. The first time the
renderer waits for the card in that (`textures.rs`, `make_room`), so that the old ones go before the new ones come, everything else of the old size goes with them
(`reset.rs`): DLSS's features and the pictures made for them, what generated pictures have, and all textures nobody shows. Before that they lay beside the new ones for five
seconds, and 16.6 GB were on a card of 16. The log says what went, how much the card had before and after, and how long it took ("a change of size: ...").
`XIAOHU_NATIVE_PC_RENDER_RESET_ROOM=0`: as before.

When there is more on the card than Windows gives us, Windows moves some of it into ordinary memory, and a frame that needs that takes many times as long. So the
game gives some back before that (`guard.rs`; `XIAOHU_NATIVE_CARD_GUARD=0` turns off what is new in it), in the order below.
What Windows takes first goes by rank. Buffers, tables, pictures and structures for rays count much. While the card is short of memory, the heaps of the files' textures
count by how much of their used bytes is in view (`files_card.rs`, `rank`; a quarter of them is looked at every 250 ms): nothing, and they are the first to go; anything in
view never ranks below normal (and comes back to normal at once when shown again). On a card with room nothing is ranked at all. `XIAOHU_NATIVE_TEXTURES_RANK=0`: all of
them alike, as before. When what lies outside changes by 64 MiB the log says of which rank it is, by Windows' own count (`strayed.rs`, loaded from `gdi32.dll` at run time). The order in which the game gives back:

1. What is only kept for later: the files' textures nobody shows, empty heaps. (Short of memory is a card with less than 768 MiB free; it is so until 832 are.)
   These textures also give way when Windows has had 64 MiB more outside for four seconds than while the card had room, whatever it says is free
   (`unseen.rs`). From then on they leave 512 MiB and what went out free beyond what they always do, 256 MiB more every ten seconds while it is still out (every
   thirty once that much is free), and 3 GiB or a quarter of the card at the most. As long as some are left to go, textures move into new heaps to bring
   back what went only with 1,280 MiB free, else with 384 as ever; and while something is out for them they do so from 64 MiB outside on. What is still out after
   that is something else, and does not count any more; but where nothing came back and more can give way they move once more, with 512 MiB more free. Then they
   rest for three minutes, unless 192 MiB more go out. `XIAOHU_NATIVE_KEPT_GIVE_WAY=0`: neither.
2. Detail of textures. A card with less than 10 GiB begins with less and gets more while it has room (`system/aim.rs`). One with more has all the console has, and
   gives some back, down to five eighths, only after three seconds with less than 256 MiB free, an eighth of the way each second. Once
   there has been room for ten seconds it comes back, half as fast.
3. Generated pictures: after ten seconds with 128 MiB more in use than Windows gives. They take 270 to 530 MiB up to 2560x1440, some 860 at 3840x2160, and with 6x there
   up to 1.4 GiB. They come back by themselves when what they took and 128 MiB more have been free for five seconds (a minute, while more than 64 MiB of ours lie
   outside), after a rest of 30 s that doubles, up to 8 minutes, when they had to go again soon; textures kept for later give way to make that room. Our generators
   and Streamline keep the window's buffers and queue meanwhile; Intel XeSS tears down and rebuilds its swap chain to give its memory back.

What Windows gives goes up and down by some 50 MiB all the time; the mean of the last 32 frames counts, and a step of more than a sixteenth at once.

**What goes first when the card is full.** Windows puts what is drawn into above all other textures, the larger the higher (the number for "high", and its size in steps of
10 MB behind it). Our heaps for the engine's buffers get that number too, those of the structures for rays the last one of that range: `MAXIMUM`, which they had, is not
for every program, and a heap that is refused it counts as little as a texture of the files. A picture that counted least for a while gets its size back
(`XIAOHU_NATIVE_RESIDENCY_RANK=0`: the plain numbers). What NVIDIA's library makes for DLSS counts as the files' textures do, though every frame reads it: with
`XIAOHU_NATIVE_NGX_PRIORITY=1` we make it, and it counts as pictures do (`ngx_memory.rs`; off until it has run).

**What is there twice or for nothing.** The card has no depth texture that shaders write, so there is another one beside each that they may write. That
is made when the engine first says that shaders write it (`XIAOHU_NATIVE_LATE_TWINS=0`: with the texture); until then a slot for that shows
nothing. Whoever needs it makes it with no lock held, and waits as for any texture where there is no memory; is that in vain, shaders write nothing there for 30 frames. And what is surely over with ("Textures nobody writes"), was not written for 3,600 frames and is in no list and no view, goes when the card or the PC is short of memory
(`XIAOHU_NATIVE_FREE_OLD_TARGETS=0`: it stays); the log's line of the textures says how much went. That is nothing as a rule, for the engine keeps its views of them.
With `XIAOHU_NATIVE_FREE_DEAD_TARGETS=1` (off by itself: no run has shown it yet) those that were written over in the engine's memory go although views show them, once less than 768 MiB
are free or Windows has moved some out: the views show nothing and wait, as for a texture nothing was done with yet, the memory goes when the card is through with all lists begun
before that, and the engine gets another texture when it does something with the object again (`Textures::dead_go`, `Views::wait_again`). They must have been left alone for 3,600
frames (`XIAOHU_NATIVE_FREE_DEAD_FRAMES`, 600 at the least), and four times as long after they came back once. `=all`: so do pictures of the frame's size that are none of the
frame's. Those may still be read by somebody who has not written them, and a whole set of them comes back in one frame: for measuring only.

## A PC with little memory

* **Asked again.** What lies on the card counts in Windows' promise byte for byte. When a heap, a texture or a buffer is refused for want of memory, those who keep
  some give it back, and it is asked for four more times in half a second (`promise.rs`, `again`; `XIAOHU_NATIVE_MEMORY_AGAIN=0`: once). After that was in vain nobody waits for
  20 seconds. Nobody sleeps meanwhile with the books that those who give back need.
* **Pieces for what the processor writes** (without Resizable BAR): those of a burst stay for 5 s, for the next; one is made at the start and kept for when there is none to be had.
* **16 GB or less** (`XIAOHU_NATIVE_SMALL_PC=0`: as any other): 64 MiB of streamed memory stay filled instead of 256, 128 MiB of rows for textures are on their way instead of
  256, the cache of textures in memory takes 1 GiB at the most by itself, and what the driver has mapped of its files goes back from 5 GB free on instead of 3.
* **Textures nobody shows** are kept as long as the card, and Windows' promise with a grown page file, have room (3.9 GB after 15 minutes in the city).
  `XIAOHU_NATIVE_KEPT_TEXTURES_MB=auto`: with 16 GB or less a gigabyte at the most, and down to a quarter while Windows could promise less than 4 GB
  without them; `<n>`: so many on any PC. `XIAOHU_NATIVE_KEPT_TIGHT=1` (off by itself): caps them at 256 MiB under a card budget below 9 GiB (8 GB cards and
  the 8 GB video memory limit, with RAM snapshot capture on >= 20 GB PCs), counts compaction-floor holes on all cards so 12 GB+ heaps do not deadlock near the
  reserve, and on 16 GB or less follows free physical RAM (with 512 MiB hysteresis) as well as commit when `XIAOHU_NATIVE_KEPT_TEXTURES_MB` is unset.
* `XIAOHU_NATIVE_PRETEND_RAM_MB=<n>`: a larger PC takes itself for one with so many (`system/ram.rs`): for trying all of this. `XIAOHU_NATIVE_CARD_BUDGET_MB` does it for the card.

## Views

`views.rs`. The engine names a view by its number in one heap of its own; slot `n` of the card's heap is view `n`, written when the engine writes
the view's record. Programs read a table of words, one for each entry: the slot, or the short address of constants. The words of all persistent
views lie in the engine's order, so its ready tables need no copy at all. A table the engine puts together for a draw is a run of words of ours.

| slots | what |
|---|---|
| 0 .. 606,781 | the engine's persistent views |
| 606,782 | nothing (null) |
| 606,783 | the arena, raw |
| 606,784 .. +3 | tables, shifts, null, strides: the table every root signature has |
| behind | a ring for the views made for one draw |

A raw view on the PC begins at a multiple of 16 bytes; the rest is a shift, which stands in the word of a table and in `t253`.

### Records

The engine keeps a record of 32 bytes for each view and has its device write it (`Writer`). Ours (`records.rs`) are a tag, the kind of view, and all
that a view needs, with nothing to look up elsewhere. Copies of a record are as good as the record. The functions in place of the title's
streaming write views of handles without a device; they come to the same `Writer` (`pc_interop::own_views`).

**A record outlives what it is of.** The engine keeps copies in its ready tables and never says that one is old. On the console such a record shows whatever
is in the memory by then, which does no harm. Ours name the object, whose address is used again, so a record says which of the objects at that address it
means (`resources::Name`: 16 bits that count them). One that is gone shows nothing. (When a setting makes the engine set up its pictures anew, some
2,300 records of that kind are read in a second. Before they had the count, one of a stencil came upon a buffer, and the card's device was gone.)

**No view reaches the card that it could not make**, for it answers with the loss of the device: a texture is asked for its dimensions, levels, slices and
formats first (`Tex::view`, `Tex::target_view`, for the files' textures `files_card.rs`), and the card for the formats it reads buffers in.

**Places of single views go back late** (`given_back.rs`). The engine takes them from a list of free places and gives one back while lists that read it are
still on their way; on the console a counter of the queue holds it. Ours keeps what was given back for as many frames as the card may be behind and
then puts it on the engine's list: 1.3 million in five and a half minutes of driving between two places, at most 38,330 held at a time.

### Copies of records

**A persistent view is always in the slot with its place's number.** Many programs index the heap by such numbers out of the game's data, so nothing may
stand elsewhere, and nothing else may stand there.

The engine fills its ready tables with copies of persistent records. A place of a table need not have a view of its own then: it may **borrow** the slot of
the place it was copied from (`places.rs`). But the engine also makes views in one scratch place, copies them and uses the scratch place again. So a
borrower keeps to the slot only for as long as the view in it is made from the very words the borrower holds; it gets a view of its own before the
lender's slot is written with other words. Nobody borrows from a place that changed within the last 120 frames. (Without this rule a table named
whatever the scratch place held last: the sky's light came out orange.)

## Barriers

`layouts.rs`. Every texture is in the layout `COMMON` at both ends of every list of ours. In a list, three things leave it: what shaders write
(the engine says so by its barriers and by first uses), targets while they are bound, and depth. A barrier of memory waits for everything before it.
A texture's change of layout names exactly what is done in the layout it is written in (`Layout::uses`): with "anything by anybody" on both
sides such a change costs the card 2.6 us, with the use named 0.5 us, whatever else is in the call (`barriers_cost.rs` measures it). With 2,000 to
3,000 changes a frame that was 1 to 1.6 ms. In the lists for a compute queue the programs that draw are not named among them (`for_compute`).

* **The engine's waits as it says them** (`exact_waits`, off; `waits.rs`). A wait for everything between two dispatches is always right, but then the card does
  nothing side by side, and the engine says exactly what waits for what: stages, and what they did to memory. With the switch that is given to the card
  as it is, for all memory (a buffer of the engine's is a piece of one of ours). Everything it is still: on compute queues, in front of and behind commands of our
  own, at the end of every list, at every end of a list of the engine's inside one of ours, for "nothing before", and for a stage or an access nobody here
  knows or Direct3D does not take together. The engine forgets waits itself: for the windows far away, and around the exposure's histogram. Those are put
  in by name; who sees something flash with the switch on and not with it off has found another.
* **One wait between two lists** (`ONE_WAIT`, on). Every list for the graphics queue ends with a wait for everything, so the next one begins without one.
  (Lists of compute queues copy rows for the processor behind theirs, and keep both.)
* **One change for each part** (`FEWER_CHANGES`, on). Before a command only the way from a part's first layout to its last counts, for no command has seen
  the ones between. What overlapped before took another call each, and levels that changed one by one a barrier each; now they are parts that have
  nothing in common, joined where neighbours do the same, in one call (`Tracker::settle`). A part that went to and fro leaves a wait for everything. Where a
  depth texture's twins take over, texels are copied on the way, and every step stays.

* **What is not needed any more** (`DISCARDS`, off by itself). The card has no depth texture that shaders write, so the texels go to a twin and come back. Where the
  engine says that what was there is not needed any more (`DISCARD`, as it does in front of two of the three programs that write the scene's depth), nothing
  is copied there; what the program leaves comes back as ever.

All of these are parts of `engine/parts.rs`: `XIAOHU_NATIVE_PC_PARTS=exact_waits,one_wait,fewer_changes,discards,nothing` has them take turns in one run and says what each is
worth.

## The recorder

`recorder.rs`: one for each context of the engine. It opens a list at the first command, compares the context with what the list has, and sets
what differs. A draw waits for a pipeline that is not made yet, up to five seconds (`XIAOHU_NATIVE_PC_RENDER_WAIT=0` leaves it out instead): the engine draws
many things once and keeps the result, and a draw that is left out is missing for good. The engine's own small object for a pipeline is made there and
then as well: for nearly all it draws the engine would put that on a list for a thread of its own, and leave the draw out meanwhile. Where the driver has been at one pipeline for more than half a
minute, no draw waits for that one any more: it may never be done with it, and every frame would wait its five seconds. What cannot be drawn is counted
by reason, and the first of each reason is logged.

The recorders of the engine's threads share no counts: each has its own and hands them in when a list ends. Adding to a shared one from eight threads
at each draw cost a third of the frame.

With `XIAOHU_NATIVE_PC_RENDER_RELATIVES=1` (`relative.rs`, off until a run has shown it) fewer draws wait. A pipeline has a usual form and one that leaves out pixels of
each four, for what fades. Where the second is not there yet and the first is, that draws the world's colours, whole, until it is; where only the second is there it draws
in any pass and leaves nothing out. Everything else waits as before, and nothing is left out for it: a thing whose depth was drawn first and whose colours were left out
would be a hole.

Corner cases that are the console's: rectangles are three corners (`Rectangles`), fans and quads use the engine's own index buffers, a part of
each quad of pixels is drawn by the program's own form for it (stage `Quad`).

### A second thread for long jobs

`scribe.rs`, off until it is measured (`XIAOHU_NATIVE_PC_SCRIBE=1`). In a job that usually takes 2 ms or more (`engine/order.rs` knows) the recorder has a stand-in
for its list: an object with the API's own table of functions, of which some forty only write the call down in a ring. A thread of ours makes the calls on the real list
meanwhile. All other functions have the ring done first and go to the real list, and so does the end of the list, so nothing outside `Recorder` knows of it. Where the
second thread has no processor the recorder makes the calls itself, a few at a time. There are one, two or four of them, by the processors. No list has one while the
card's time is taken, its commands are written down, or the runtime keeps them for a lost device.

### Big buffers beside the engine's threads

`porter.rs`, off until it is measured (`XIAOHU_NATIVE_PC_PORTER=1`). The copy of an unlocked buffer of 256 KiB and more is left to a thread, in pieces. Before lists go to
the card, before a word is written that it waits for, before other bytes go to the same place and before the memory goes back, whoever does that sees to what is left,
and copies along.

## Pipelines before play

The engine creates every pipeline it has while it starts, some 84,000, and never says which it will draw with; it draws with a few thousand. The first
compile of a pipeline takes the driver 100 to 400 ms, and with `XIAOHU_NATIVE_PC_RENDER_WAIT` a draw stands still that long: the first visit to a place
stuttered for half a minute. So, as other games of the PC do it, everything is compiled before play and kept:

* **`compiled.rs`: what the driver made** (its "cached blob") is kept in `pipelines/pc/` of the cache folder: `pipelines.bin` with the blobs one
  behind the other, `pipelines.list` with a line of 48 bytes for each. Both only grow, a blob first and its line behind it, so breaking off costs one
  pipeline at the most. They begin with the card, the driver's version and the build of Direct3D (the program's own, `D3D12\D3D12Core.dll`; what
  one build kept another refuses, Windows' own too): with another one both begin anew. The name of a blob is made of the
  pipeline's description, its root signature and the digests of both programs, so a changed program makes only its own pipelines compile again.
  A blob the driver refuses is counted and made anew. From disk a pipeline takes about a millisecond, but only if its other half is there, too:
* **The other half is with Windows.** The blob has the first half of the compiler's work, five sixths of it. The code the card runs is the second. The driver
  gives that to Windows, which keeps it in a folder that belongs to the path of the program (`D3DSCache\<number>` in the user's `AppData\Local`), and
  no call says whether it has one. Where it is missing, a pipeline with a blob takes 14 ms in the middle and up to 660, and for each the driver's own threads
  ("D3D Background Thread") go on for 0.28 s behind the game's back. So `finished.rs` writes down the names of those that were made in a program at this
  path (`finished-<number>.bin`, beside the blobs). It begins with the time Windows' file was made: if somebody empties the folder, as Windows
  offers when it tidies up, there is another file afterwards, and nothing counts as finished.
* **And Windows' file is not always at hand.** It is a database that every lookup of the driver's goes through. While the game runs the driver compiles some
  programs again by what it saw of them, and puts them in there; once a minute or so Windows works 4 MB of its journal into the file, which takes 60 to 90 ms on
  this PC's disk, and whoever looks for a program meanwhile waits that long (`D3DSCache.dll` holds a lock; seen in the stacks of the long frames of 12-23). In
  22 minutes of driving this made nearly all of the longest frames. Seven of ten programs made in that time had been drawn with before and were only not
  there. So all of those are made at the start, and stay (below). For one a draw waited 20 ms and more for, the log says how much of that its thread was at
  work: next to nothing means that it stood at that lock.

  What was tried with 568 pipelines that had been drawn with, on one thread, each time in a program at a path the driver had never seen
  (`trial.rs`, 12-23, driver 621.47):

  | | made in | the driver's own threads |
  |---|---|---|
  | with our blobs | 27.5 s | 160 s |
  | the same program started again | 0.9 s | 1.4 s |
  | with blobs taken anew when the driver was through | 26.9 s | 157 s |
  | from a library of Direct3D's (`ID3D12PipelineLibrary`) | 26.9 s | 157 s |
  | started again without the driver's own file (`NVIDIA\DXCache`) | 0.9 s | 1.4 s |
  | started again without Windows' folder | 27.3 s | 158 s |
  | started again without blobs | 118.5 s | 1.3 s |
* **`ahead.rs`: what was drawn with** is written down in `drawn.bin` when a draw first wants it, and every two minutes which of them were drawn with
  since. The next start makes them, three quarters of what may stay (below), behind what draws wait for: what was drawn with last first, because that is
  where the player goes on.
  (The lists of the last minutes begin so that a version that does not know them passes over them. When there is too much of them, a start writes the
  file anew in the order they say.)
  What is drawn with for the first time where a player comes into a shop stands together in that list, too. With `XIAOHU_NATIVE_PC_RENDER_BESIDE=1` a draw that has to wait for one of its
  pipelines has the 64 or 128 beside it made as well (`Beside`, at most once a minute for each piece of the list, and only what is on disk). A draw asks
  for its pipeline when it needs it, so without this they come one behind the other: 64 of them from disk took 76 ms in the middle of twelve groups and
  134 at the longest, asked for together 23 and 48 (12-28, the test `what_draws_wait_for_pipelines_that_are_wanted_together`).
* **`usual.rs`: what runs usually draw with.** What a run draws with for the first time comes from disk in the middle of play, and may stand at the lock
  of Windows' file: up to 976 ms for one in a run of 12-24. In two walks of 150 s through the city (12-28, RTX 4070, Ryzen 7 9800X3D) 43 of the 45 frames of
  35 ms and more that the log names stood still for such pipelines. But other runs were there before. So this program carries what those drew with, 8,449
  pipelines with the engine's descriptions (`render/usual.bin`, in the form of `drawn.bin`, first what was drawn with in most stretches of two minutes of native runs, then what most lists have). A start makes these, too, behind what
  this PC drew with and within the same room, as far as they are on disk; with less than 9.5 GB of memory free (or left for Windows to promise) only the first 3,072, with less than 8 GB 2,560, with less than 6 GB 1,024, with less than 4 GB 256. The step before play
  compiles them first, also where no list of the engine's pipelines is there yet. Of the 3,476 the native engine had drawn with by then, our classic engine's
  lists alone have 3,468. `XIAOHU_NATIVE_USUAL_LIST=0`: without the list.
  The file is made by a script from the lists of our classic engine and those of native runs. It has hashes of the game's programs and the states they draw with.
  The log says when everything is there (`what was to be made ahead is there ... s after it was begun`), and the line `pipelines:` ends with how often a draw stood
  before one that was not.
* **Not all stay.** The driver has 0.3 to 0.5 MB of ordinary memory for a state, none of the card's. The engine's 84,000 are out of the question, and all
  that was ever drawn with grows with every hour of play. So 4,096 stay at the most, 8,192 on a PC with 32 GB, or with 16 GB of which 10 are free as the
  game starts, and 16,384 on one with more, but 4,096 wherever NVIDIA's driver has less than 1 GiB for the game's programs (its usual 512 MiB, without the
  launcher's tool), and with 16 GB also where it does not say
  (`XIAOHU_NATIVE_PC_RENDER_PIPELINES=<n>`): once a second
  (`Pipelines::turn`, the thread `pc-pipelines`) those nobody wanted for longest go, but none that a draw wanted within the last minute. When a
  draw wants one again it is made from disk, in two thousandths of a second. The driver does not give the memory back to Windows, but takes it for the
  next ones: 4,454 pipelines made one after the other took 1.1 GB when 1,000 could stay, and all of them together 2.0 (`ahead.rs` has the test that
  measures it).
  * A draw first notes the turn in the pipeline and then looks for its state; who takes the state away takes it first and looks at the note then. So one
    of the two always sees the other. A draw that finds none asks for it behind the same lock the state is taken away under.
  * A list does not hold on to the states set in it. One that was taken away goes when the card is through with all lists begun before that
    (`Submission::through`).
* **`prepare.rs`: the step before play.** What is kept is of use to one driver only, so a first start and every new driver leave nothing. The start then has
  everything compiled that the engine is known to create, and shows a window (`panels/waiting.rs`): how far it is, how long that takes, and "Play now" for
  whoever does not want to wait. What is done by then stays, and the next start goes on there.
  * Whether something is missing takes two seconds to find out (the lists have 111,000 pipelines, and each asks for its programs in the pack). From a hard
    disk it was 36, so the pack is read ahead there, in order: 6. Once nothing is missing, `ready-<number>.bin` says so (a number for each path the program
    was started from), with a name made of the card, its driver, the build of Direct3D, the pack and the lists, how long the list of what is kept was, and
    which file Windows had its half in. With that a start looks at six files.
  * Another process compiles: this program once more, from the same place, because of Windows' half. So what the compiler takes of memory goes with it. It
    runs below normal priority, on all of the processor's threads but two. The two share a page of memory: how many are done of how many, whether the game
    wants to begin, and at the end which files the driver and Windows have something of it in. If the game goes, the other one does, too, and one that
    gives no sign of life for two minutes before it has said how much there is to do is ended. Its log is a file of its own beside the game's
    (`...-pipelines.log`), and each one that follows a crash has another.
  * **When the driver's compiler crashes** it takes that process with it (`broken.rs`). What is written by then stays. In the shared page each thread also
    notes the name of what it compiles, and that outlives the process; so whoever started it starts another, which first makes what was in hand then,
    one at a time. A pipeline it crashes on alone, too, goes on a list, `broken.txt` beside the blobs, with its name and programs, and the log says so: first `for now`,
    and then it is made alone once more, for a compiler that found no memory crashes as well; if that crashes, too, `for good`. A line with neither word is of 4.0.0,
    which left out for good after one crash alone, and is tried again once. What is on the list
    is not compiled, here or in play: what draws or computes with it is left out, as with one the driver refuses. The names are those of the
    blobs and the list begins with the same card, driver and build of Direct3D, so with another driver or another program everything is tried again.
    One the driver refuses after more than a minute goes on the list, too: a driver took all of the PC's memory and minutes over a program of ours, at
    every start again. And where it is one of ours that runs in the place of the pack's (`renewed.rs`), the pack's own runs again.
    Some older NVIDIA drivers refuse the 32 forms of one program at once, on RTX 30 and 40 cards, at every start: the pass that gathers the light of lamps. The pack
    has those in a second, plain form (MAKING_THE_PACK.md, form 3). When the driver refuses the usual form, that one goes on the list and the plain one is made in
    its place, in the same start; whoever has a driver that takes the usual form never sees the other.
    **A form for NVIDIA's cards the driver does not take** (`nvidia.rs`) has the usual one behind it. Where both bind the same, that is made in the same
    pipeline. The others find their views another way, so the usual one is a pipeline of its own (`Shared::usual_for`), and draws go on with that and its plan
    (`Made::instead`); it is made after the other was refused, so what draws with it may be missing for those frames. The refused one goes on the list, and
    from the next start on only the usual one is asked for. So it is with one the compiler crashes on, from the start after. A usual one that is refused
    as well does not go on the list, unless there is a plain form behind it, nor does any that is not what was written in the pack (`Pack::came_to_harm`). The log says `FORM NOT TAKEN` with
    the programs, and `THE PACK LACKS PROGRAMS` with the switches that are on while `render.pack` has nothing for them; REPORT has both.
    So that no PC stands still over such a program even once, the process looks at its own memory ten times a second (`filling.rs`). With 16 GB, or with
    half of the PC's while less than an eighth of that is free (or Windows has less than 2 GB left to give), it ends itself with Windows' error for no memory.
    That counts as a crash: what was in hand is made alone, and what takes as much again alone goes on the list. (4,000 pipelines on 14 threads: 1.2 GB at
    the most, no more at the end than after the first thousand.)
    In play it is another question, for the game has 10 GB and more of its own there. So the game looks once a second at what the driver has been compiling
    for longest. When that is one pipeline for a minute, and since it began 4 GB have come to the process with little left as above (or 16 GB, whatever is
    left), the pipeline goes on the list and the game begins again without it, with its saves on disk. If the list cannot be written, the game only ends.
    **No pipeline stays on the list because the PC was short of memory** (`XIAOHU_NATIVE_MEMORY_BLAME=0`: as it was before). In play nobody can tell the
    compiler from the rest of the game that grew meanwhile, so that one stands there "for now": the game begins again without it, and before the next play it is
    made alone. If it is made, it is off the list; if it takes 4 GB for itself, it stays. When the process that compiles ends over one that is made alone
    while the PC has less than 2.5 GB free (or Windows less than that to give), and that one had not taken 4 GB itself, this round goes on without it, the game leaves it out for now, and the next start tries again
    (the slot's `SHORT` and `ASIDE`). That is asked right before the driver gets it, ten times a second while it is at it, and by the next process once more; and where there
    is no memory for one that is to be made alone, it is waited for, twenty seconds in all, and with less than a sixteenth free it is set aside without a try. What the driver refuses at such a moment is not put down either, and in play it is asked again three times.
    So many threads compile as there is memory for: all with 5.75 GB free (14 of them), one less for each 256 MB below that, one always. The maker of the
    pack does the same, from 5 GB on (`XIAOHU_NATIVE_MEMORY_WORKERS=0`: all, always).
    (The longest of 1,043 pipelines that players' draws waited for was there after 3.3 seconds.)
    What takes too long is measured by a clock that stands while the PC sleeps (`xiaohu_native_core::Awake`).
    After 30 crashes, or three in a row that brought nothing, it is over, and the next start goes on there. Only an end by an error of
    Windows' (0xc...) is a crash; one that was ended from outside is none.
  * With AMD's compiler (a Radeon under Windows) some of this is otherwise. It takes 400 to 600 MB a thread and is known to crash under load, so 8 threads compile at the most,
    6 on a PC with 16 GB and 4 with less than 12, one less for each 600 MB that are missing; in play 6, or 4 with 16 GB and less. (A number the player chose counts.) An end by a warning of
    Windows' (0x8...) or by a library that gives up (3) is a crash there, too. A pipeline it has been at for five minutes among others, or for two alone, it does
    not come back from: the process ends itself then as one that crashed (twice as long while the PC has no memory left; what was made alone then is left out "for now", and
    for good if it is so again). One that is found so does not use up the patience: only after four such ends in a row that found nothing out, forty minutes for all of them, or
    fifteen in which nothing came at all, the game begins, and the next start goes on. One it refuses goes on the list as well, for this build of ours, or every start would ask again.
    And in play what it has in hand stands in `in-hand.bin`, a file that is memory: if the game crashes (not if somebody closes it, or the card stops), the next start leaves that out "for now", and the step before the
    play after that makes it alone. None of this has run on such a card yet.
    In play such a crash ends the game, but for AMD's compiler under Windows (`parked.rs`; `RADEON.md`, "In the renderer").
  * How far it is goes by what is left to do and not by how many: a pipeline whose two programs the driver has just had takes it 3 ms, the first of a pair
    220 on average and one of the large programs of compute 15 seconds. The driver's time goes with the length of a program's code
    (`Pipelines::work`: so many milliseconds for each KiB, by kind), and what is expected this way was within 5 % of what it took.
  * Where there is no list at all (a build of `xiaohu-native.exe` without one, below), the pipelines of compute are compiled, for each is a program of the pack and nothing else (`alone`): 2,682, the very
    ones the engine creates. By `Pipelines::work` that is 2,909 s of a thread, 860 of them take more than a second each and have 83 % of it; on 14 threads
    some three and a half minutes. In a first session up to the world (12-23) they were 85 % of what was drawn with. What draws has a state besides its
    programs, which only the engine says: that is still compiled when it is first drawn with. Such a step never says that nothing is missing.
  * With less than a minute of one thread's work missing there is no window, unless it takes longer than six seconds. What this PC's own list has (below)
    is compiled beside the game, a few after each run. With `XIAOHU_NATIVE_PC_RENDER_MET_AHEAD=1` what no list had when the engine creates it is made at once, behind what draws wait
    for, the first 256 of a run (`met.rs`): in a session of another project's one of those held a frame up for 442 ms, compiled only when it was drawn with.
  * The window stays until the game's own is in front: otherwise Windows gives the foreground to another program, and the game begins behind that one.
  * `XIAOHU_NATIVE_PC_RENDER_COMPILE=<threads>` (1: all of the processor's but two) starts a process that only does this and ends, by hand as well.
    `XIAOHU_NATIVE_PC_RENDER_PREPARE=0`: the start does not look. `later: <why>` is xiaohu-native.exe's: it looked just before, so this start and those the menu
    makes after it do not, and the log says why; Preload shaders and Clear shaders do not heed it.

  `render.pipelines` is made on the player's PC at a start (`xiaohu-native pipeline-list <out>` by hand): from the list `xiaohu-native.exe` carries and those the runs
  here wrote. The one it carries is handed in when it is built (`XIAOHU_NATIVE_LIST`) and has the hashes of the programs and the states the engine draws
  with, no program. `xiaohu-native pipeline-list <out> --carry --from <list>` makes it: each pipeline once, sorted, all padding nought. It has 99,168, and all of
  the 83,498 that the engine created in a run here (12-24). In a build without it the game has to have been in its world once; until then only the
  pipelines of compute are compiled before play. A run lists the shadow maps' pipelines of one map size alone. The
  engine multiplies the clamp and slope of their depth bias, four values each, by 1024 / the size, and the command makes the other sizes' pipelines with
  the values and sizes it reads from the player's `game_scarlett_master.exe` (one known build). Measured on 12-23: one run's list of 83,506 became one with
  98,506 of the ready file's 99,168 (`--against <list>` counts them), and 5,000 for maps of 4096 that the ready file does not have.

  Known is what this PC saw (`created-pipelines.bin`, which grows with every run) and what any run saw (`<name of the pack>.pipelines` beside
  the pack, in the same format). It takes both: the engine makes nearly all of its pipelines while it starts, but some only where it needs
  them. A trip over the whole map met seven that a list of 83,600 did not have; the lists of four caches together have 99,168. In order of how much
  they are wanted: what was drawn with, what shares its programs, the rest, and at last the forms with the quad mask (what fades in or out is drawn with
  those) of every kind that was ever drawn with it, and of the world's passes (`ahead::WORLD`) also when nothing was drawn yet. Among those that are wanted alike, first one of each pair of programs, the largest first, and then all
  the others, which cost next to nothing by then; so no long one is left for the end, when only a few threads would have something to do. All 99,162 took
  8.5 minutes with 14 threads (on a Ryzen 7800X3D, 12-23), 3.2 GB of memory at the most and 2.2 GB on disk; breaking off and beginning again is fine.
  Six cannot be made: a pixel program without a plain form. Where the blobs are there and only Windows' half is missing (the program lies somewhere else
  now, or the folder was emptied), 111,426 took 2.9 minutes and 1.0 GB in Windows' folder.

  Making only what is likely to be drawn with is no way out: of 368 pipelines that a drive through the city met for the first time, 120 stood among the
  first 16,000 of that order and 139 among the first 64,000.

The driver keeps something of its own besides, in files that belong to the path of the program, too (`NVIDIA\DXCache`). Where Windows is
set up for developers a program can switch that off (`ShaderCacheControl`), but with it goes Windows' half, by which a pipeline from disk is fast: v2026.12.23.01
did so, and each took 33 to 72 ms there. So both are switched on (`driver.rs`), and names that version wrote down as finished count only if Windows' file is
large enough for them (`finished.rs`). The driver opens its file at the first pipeline it has
to compile itself, and reads it whole. With one of 4 GB, which is what compiling everything once left, the game stood still for 2.3 seconds in the
middle of play and had 3.6 GB less memory from then on; and it is of no use to us, as the table says. Hence:

* the process that compiles says at its end which files these are, and the game deletes them before the driver has opened them there;
* at every start the driver gets a small program to compile that it cannot know (`driver::wake`; not AMD's in play), so what it loads and opens, it does then.

`XIAOHU_NATIVE_PC_RENDER_KEEP=0` does without all of this.

**What a start costs can be tried** (`trial.rs`): with `XIAOHU_NATIVE_PC_RENDER_TRY=<folder>` the process of `XIAOHU_NATIVE_PC_RENDER_COMPILE` makes pipelines as a run does
instead, and writes how long each took into `trial.csv` there, and what it could keep of them into `trial.kept`. `_MOST=<n>`: so many of those drawn with
(1,000); `_PART=<from>-<to>`: of the step's whole order, on all threads; `_FROM=<trial.kept>`: with the blobs of another trial (an empty file: with none);
`_LIBRARY=write` or a file: with a library of Direct3D's; `_WAITS=0`: ends without waiting for the driver's own threads. It says nothing true about a first
time in a program at a path that was there before.

### Samplers in programs

Most of the game's programs have samplers of their own ("static" ones, in the root signature). NVIDIA's driver has a table of all different ones, in the
order it hears of them, and what it compiles has their places in that table in it. So has what we keep, and the driver takes it in the next run
whatever the places are then: the pipeline reads through other samplers, and neither an error nor the log says so. (Seen as few colours and
blotches on faces: the table the last pass looks colours up in was read without mixing. The driver's own files do not have this mistake.)

Hence `sampler_places.rs`: the 27 samplers of the game's 27,649 programs are named to the driver before anything else is made with the device, always in
one order, and stay. **The list may only grow at its end.** A pipeline with a sampler that is not in it is not kept. And because somebody else may
have been first, an overlay or a mod, one program is kept with the others (`places.bin`) that reads through all 27 and has to read what it should;
if it does not, the kept pipelines are left alone in this run, and the log says why. That takes 5 ms. It is kept twelve times, for one that read wrong is
found in the driver's own files the next time and reads right, whatever is kept.

Under Wine what we keep is only a reference into the driver's own files, and there a signature does not name its samplers to the driver where that has
`VK_EXT_descriptor_heap`: vkd3d-proton hands them over with each pipeline. Then the places are given in the order our threads compile, another one in
every run, and every start compiles again. So with NVIDIA under Wine each sampler of the list also gets a small pipeline of its own first (`meet`).
Not tried there by us; `VKD3D_CONFIG=no_descriptor_heap` does the same from outside.

### For NVIDIA's cards

`nvidia.rs` takes other forms of some programs than the usual ones, which the pack for such a card has beside them ([MAKING_THE_PACK.md](MAKING_THE_PACK.md), "Forms for NVIDIA's
cards"). All were measured in the translating engine on an RTX 4070, none in this one yet. The choice is made whole before the root signature is, since the forms bind
different things: a pair (never with a wide build, which was not compared there), else one of ours or a wide build, else the usual form, which also stands in where one of
ours does not fit the program beside it. A switch changes nothing but the pipelines of its own programs. It is part of the notes that say that everything is
compiled, so what is missing then is compiled before play. Two codes of a pair that the driver refuses go on the list, and the pipeline is made of the forms without a pair. Under Wine
the wide builds have to be asked for.

## Structures for rays

On the console the engine builds these with programs of its own, in the console's format. Ours are the card's: `rays.rs` (memory and what is in it),
`structures.rs` (the builds), `hooks_rays.rs` (the engine's fifteen places: memory, sizes, release, files' structures, and the build, copy and unpack
functions of both kinds of contexts), `shaders/rays.hlsl`.

* **Memory.** The engine asks for memory for a structure and gets an address of a reserved buffer of ours (2 GiB, filled as it is dealt out). It is
  the card's own address, so the engine's instance descriptions and views name the right structure without any translation. Sizes come from the
  driver. The same numbers are reserved among the processor's addresses, with nothing behind them (`apart`): the engine names a file's structure by
  where the file lies until there is one of ours, and a file at a structure's number would pass for ours and never be built.
* **The engine's arena.** Structures that change each frame lie in one stretch the engine deals out itself; it gets a stretch of the same buffer.
* **Structures of the game's files** are in the console's format. What we build comes from the geometry the file's record names, at the time the
  engine asks for the copy.
* **Packed geometry.** Triangles packed by the console's tool and positions of 8 bytes are unpacked on the card before the build
  (`triangles`, `corners` of `rays.hlsl`).
* **Corners.** One program (reflections) also looks up where the corners of the triangle lie that a ray hit. Each structure of triangles has them
  in a pool (`u254`), and a top level has a list, one word for each instance, of where (`u248`, `u249`). The word is `all ones` where there is
  none: the program has a path for it.
* **Normals in the place of corners** (`XIAOHU_NATIVE_RAY_NORMALS=1`, off by itself). The six programs that look a triangle up make its normal of the three
  corners and nothing else, so 4 bytes do for the 36 (`normals` of `rays.hlsl`; the angle is off by 0.004 degrees at the most). They run in a newer form
  then, which is in the program (`shaders/programs`, `render/renewed.rs`) and binds what the pack's own binds, so no pack is made anew. The switch does
  nothing where one of the six is another: in a pack for a Radeon or for a card without rays. A program that knows corners alone finds "no geometries" in
  front and no triangle. The line `structures:` ends in "beside them are normals alone" where it is on.
* **Smaller copies.** A finished size is written into the engine's own buffer for it; nought there means "not yet, ask again". On NVIDIA cards an update
  neither carries the flag for this nor asks for a size: the driver may hang.
* **AMD's cards keep the memory** (`field.rs`, `keeps`): under Windows none is taken from behind the structures and their triangles while the game
  runs, though nothing uses it any more. Three of four runs on an RX 9060 XT ended with the card stopped otherwise, in another project.
  `XIAOHU_NATIVE_RT_STAYS_MAPPED`: `1` on every card, `0` on none.
* **AMD's cards** (`Rays::may_be_updated`, `at_once`): a structure of instances is always built anew, never brought up to date, and so is one whose
  flag for a smaller copy is another than at its build; both can stop the card for good. On RX 6000 cards at most four builds run beside each other, and
  nothing of ours beside them.
* **What cannot be built** becomes an empty structure and is counted, so that rays come through.
* **An entry's address says nothing about which structure it is.** The engine keeps its entries (one a structure) in two pairs of hash tables and
  carries those in use over from one half to the other each frame, so the place an entry stood in belongs to somebody else soon after. What was not
  carried over goes on a list, and the function that works that list off is the only one that gives a structure of a file back. Ours are given back
  there and nowhere else (`hooks_rays.rs`). (Until 12-22 a structure was also given back when a new one came to the same entry: other builds
  got its memory while instances still named it, and in some runs a piece of far scenery stood over the street and kept the sky's light out.)
* **As many materials as on the larger console.** The engine has a list of the materials of all that rays may hit in a frame: 16384 on the larger
  console, 8192 on the smaller one. What finds no room there is left out of the frame, and its structure is given back; a frame later it may have
  room again, and is built anew. In some places runs with the smaller console's settings built some 7000 structures of files a second for minutes
  (with the other's hardly ever, and then for seconds), while something behind glass came and went from frame to frame. That this list was the
  reason is likely, not proven. One function says how many fit (the tables are made by it as well); it says 16384 for both now. The log's line on
  structures tells how full the lists were (`State::how_full`).
* **Lists of instances are cleaned** all the same, as a guard: a card's builder may never come back from an instance whose address is no structure.
  The build takes a copy of the list, in which `instances` of `rays.hlsl` has struck out (address 0) every instance whose structure is not a
  built one of ours or that lies nowhere. The list of places tells: `all ones` is "no structure here", one less is "a structure without
  corners". It is marked when the memory of a structure that was given back goes, six frames later: the engine gives one back a frame or two after
  its last use, and the card may not have built that frame's list yet. (Until 12-24 it was marked at once: what the structure belonged to could be
  missing from that frame's reflections.) With the crash record on (`XIAOHU_NATIVE_D3D12_DRED=1`) each such instance is counted with its reason:
  there should be none.
* **Addresses as numbers.** The 13 programs that trace also read their structure's address (they compare it to tell what a hit is in). The word
  comes out of the same view (`Source::Address`).

A program names a structure by a view in a table; it is bound as a root view (`t248` and on). `rt_pack.py` of the notes puts these rows into the
binding data. The setting `ray_tracing` = off (`XIAOHU_NATIVE_RAY_TRACING`; `XIAOHU_NATIVE_PC_RENDER_RAYS=0` does the same) builds nothing: every structure is an empty one,
and the engine is told that one of geometry takes no memory, so it keeps none for them. It counts from the start of the program.

**Programs written by hand take a table's word as a view's number** wherever they do not read constants with it. The binding data has to
name those entries (`slot_views`), or the recorder hands out the short address the other programs understand as well, the program looks up
an empty view and reads zeros. Six of the 13 are such programs. (Until render-3.pack those rows were missing: every ray of the reflections and of the shadows that go with
them began at "not a number", which looks like glass that reflects nothing but sky.)
Which entries those are is read out of the compiled program (`table_reads.py` beside the pack's tool): every load from t252 is followed back to the word of `b0` and the entry it belongs to, and
an entry counts as "a number only" when nothing asks for its top bit. All 64 programs of the game that trace rays are written by hand or converted and in the pack since render-4.pack, with them
the six that do not convert at all (their data comes from their `.interface` files), so no program of the game is missing.

What to look at when rays go wrong: `XIAOHU_NATIVE_PC_RENDER_LOOK=rays` with a `shot` keeps all structures of the frame, each one's life (`-past.txt`), the lists of
instances and the corners.

## Light the player leaves out

`light.rs`. Some of the engine's passes are known by the sums of their programs, and a draw or dispatch with one is not recorded while the player wants it so:
shadows of far lights by rays (`distant_rt_shadows`), the light in the depth of water (`water_light`), and the heap's defragmentation with the shimmering air
(`leave_out`). What they write stays as it was. Without rays the memory of the layer one sees through is left out as well: glasses glow indoors with it.
A left-out draw counts as `left out` in the log's line of counts.

## Light without rays

`estimate.rs`, `shaders/estimate.hlsl` (from Xiaohu Native's `ambient.rs`, `mirror.rs` and `light_records.rs`). With `ray_tracing` off the engine's rays find
nothing, and its programs leave the sky's light or none where walls, floors and lamps should give some. Programs are known by the sums of their code, and
passes of ours follow right behind them in the same list; with rays on none of this runs.

| Behind the engine's program that | Ours | Setting |
| --- | --- | --- |
| keeps the light surfaces send out | adds it up in 64x36 cells, and their slow mean | |
| resolves the light from others | gathers the cells at 160x90 points and writes the light of each pixel in place of the engine's | `light_estimate` (0.8) |
| the same | writes one grey light everywhere instead | `neutral_probe` (off) |
| lights the air, and the layer one sees through | no brighter than a multiple of the light around | `fog_cap` (1; for the second always 1) |
| gives reflections without a hit the sky | the sky is left out; with the setting, the gathered light along the reflected ray | `reflection_estimate` (off) |
| measures light at places (a phone's screen has its light from there) | no less than three times the light around | |
| makes a mirror's mask, then draws the sky into the mirror's view | the light around on the colours of what the mirror shows | `mirror_light` (1) |

As the light of the engine's probes is written over whole, `XIAOHU_NATIVE_RAYLESS_PROBES=1` starts the game with `global_illumination_quality = low` where rays are off,
the estimate is on and nobody chose a quality. Off until a run has shown the same shine on rough things and the same reflections, and that the log still says of
every program above that the estimate follows it.

The settings count from the next frame on; their variables are `XIAOHU_NATIVE_AMBIENT`, `XIAOHU_NATIVE_PROBE_NEUTRAL`, `XIAOHU_NATIVE_AMBIENT_AIR`, `XIAOHU_NATIVE_AMBIENT_SPECULAR` and
`XIAOHU_NATIVE_MIRROR_AMBIENT`, with any number. Water keeps the sky it reflects. The log says once for each program
`light estimate: follows the engine's program that Resolves, 2560x1440, at 0.8`; if a program takes the depth from the heap by its number instead of
at a register, as ours for AMD's cards does, it is looked for among those numbers too; if something is not where it is looked for, the reason is among those
of the line of counts and the engine's light stays.

## Filters of our own

`smooth.rs`, after NOTICE#08's filters. Two of the engine's steps make a picture of a few rays a frame and lean on the frames before for the rest. Ours run
right behind them, over what they wrote, in a list by itself (`Recorder::aside`). Whatever is not as it has to be (a texture that is not found, another
size or format, a camera that is none) leaves the engine's picture as it is, and the log says once why. Both are off until the player asks (F1) and count
at once.

* **Fog and smoke** (`smooth/fog.rs`, `fog_even.hlsl`). The engine traces one point in four of them in a frame. Where the light in them moves, new points
  and old ones differ in a pattern that comes again every four points. Five points in a row with the shares 1, 2, 2, 2, 1 of 8 have it no more, along rows
  and then along columns; points far before or behind count for nothing. Only the picture the engine goes on with is changed, not the one it keeps for the
  next frame. The program is found by its hash: `db967f7b25eba39a` and `e1a4af1d3785a7ab` for the whole picture, `982f3cccd5c04294` for tiles, which runs
  behind `d9978c76c746d809` (the tiles where something hides part of the fog). For tiles all textures are one entry further in the table.
* **What water mirrors** (`smooth/water.rs`, `water_gather.hlsl`). The engine sends one ray for each four points of water and blends the frames before over
  them (`9a33a94e28209a2f`). Ours takes for each point the rays around it that fit the slope of its own wave, and its own light of the frames before from
  where that wave was, held to what the rays around it say. The camera of the frame before stands in the engine's constants (at 0x1a0). Two pictures of 8
  bytes a point are kept for it. Not with Ray Reconstruction, which wants the rays as they are. With a ray for each point the engine uses another step
  (`441c0b3940ddfa2d`); that one is left alone.

What they take of the card at 2560x1440 (`what_the_filters_cost`, a measurement to run by name): 0.04 ms for fog, 0.05 ms for a picture without water, 1.1 ms
where all of it is water. Neither has been looked at in the game yet.

## Copies

`transfer.rs`: clears with the values the engine keeps for them, copies between textures, buffers and rows of texels in memory, and queries with
heaps of ours whose answers go where the engine reads them.

## Submission

`objects.rs` (what the engine takes for the console's queues, lists and fences) and `submit.rs` (what goes to the card).

The engine's lists are the order. A list of the engine's is an object of ours with a row of orders in it: run this list of ours, wait until a word is at
least so much, write a word, tell when the card is here. Our recorder's lists are filed there as they end; the waits and writes come from the
engine's own code, which calls the list's methods for them. When the engine gives a list to its queue the row is taken out at once: it uses the list
again right after the call.

The queues: one for graphics and four for computing, each a queue of the card's. `Submission::go` works the rows off: what follows one another without a
wait goes to the card in one call (110 calls a frame before, about 5 now).

* **Words.** The engine's waits compare for "at least", and its values only rise; each word is a place in the title's memory. A write behind work of ours
  becomes a signal of the queue's fence, and a wait for that word a wait for the signal, on the card. A wait for a word the processor writes
  (one a frame) holds that queue's row back until the word is there.
* **Whoever sleeps on a word has to be woken.** On the console the engine's threads watch the memory of a word; here they sleep on it (`Word::wait`, in
  place of the engine's `+0x4FB0A90`), so `Word::reached` stores and wakes. Without the call they woke by their time-out: 40 frames a second
  instead of 47. The log says how many waits ended which way; "not woken" has to stay at nought.
* **Allocators.** The engine has an object "memory for lists" for each page of its arena (216 for each kind) and nobody there checks for an empty
  pool (`+0x188430`: with none left it calls nothing at all). A page gives its own back as it is used again (`+0x4E9B480`), and only then does the context take one:
  with one a page there is always one, also with all 216 taken. Two on one page are one too many, so `tokens.rs` has a context keep its own over a segment's end
  without an open list. Whatever else gives a page a second one is counted and warned of, and with none left just then the page's own is taken again
  (`Left::takes`). Ours are only there to be asked for: the allocators of our lists are the recorders'.

What this brought: the frames of a still camera follow each other within 0.1 ms (2.3 to 2.8 ms before), and computing beside the graphics works
(50 frames a second at the beach against 47 without, with five recording threads instead of eight).

## Present

`present.rs` knows when a frame ends, `screen.rs` shows it. When the engine calls its queue's present, on the thread that feeds the queues, one small list
draws a triangle into the next buffer of the window: the engine's picture, its interface over it, the panels, and for a test scene a copy to read back.
Then the window's present (`screen.rs`; the window itself is `system/window.rs`). The picture's
buffers are ours, three of them. HDR is the player's setting and changes the buffers' format and the last step of the shader (`shaders/screen.hlsl`).

`canvas.rs` says where the picture lies in them. If the window has another shape there is black beside it (`stretch`: it is stretched instead). If
the engine draws a larger picture than the window is for (`supersampling`), or than the screen the window is on, a pixel is the mean of what is under it, as
light: the buffers are never larger than the screen, so that neither Windows nor the display's own hardware has to make them smaller. Beside an interface that
is narrower than the picture all is black while a menu stops the game (`pause_bars`), and the engine's bars of its scenes go on there. A picture of a
size the engine does not have gets into its list of sizes (`engine/shapes.rs`).

### HDR

`render/hdr.rs`. The engine asks once, as it starts, whether its picture goes out in high dynamic range. With the setting `hdr` (`XIAOHU_NATIVE_HDR`; off by
itself) and HDR on in Windows for the screen the window is on, it is told so, with the screen's darkest and brightest. Then the window's buffers are
HDR10 (ten bits a colour, PQ, BT.2020) until the program ends. Otherwise nothing changes, and the log says why. Windows' own switch is never touched.
`XIAOHU_NATIVE_HDR_PAPER_WHITE` (80 to 500 nits, 150 by itself; the menu changes it at once) is how bright the interface's white is, `XIAOHU_NATIVE_HDR_MAX_NITS` stands for the screen's brightest,
`XIAOHU_NATIVE_HDR_MIN_NITS` (0.0001 to 10) for its darkest.

### Reflex

`render/reflex.rs`. On an NVIDIA card the driver may hold the engine's thread before each tick of the game until the card can take the frame the tick
makes, and it is told where a frame's simulation, its lists and its present begin and end. The frame's number goes from the tick over the turn of the
frame heaps and the thread that draws to the one that feeds the card. The setting `reflex` (off, on, boost; `XIAOHU_NATIVE_REFLEX`) counts at once. The log says
how often and how long a tick waited, and how many presents had a tick's number.

With `XIAOHU_NATIVE_CARD_AWAKE=1` (`render/awake.rs`, off until it is measured) the mode "on" goes with boost while the frames are as light as a menu's, so that the
card's clocks are up when the world comes back.

While we make pictures between the engine's, the driver takes each present of the window for a frame: it reckons with half of one and never holds a tick.
(Telling it of the window's queue, or marking the presents on it, does not help: v2026.12.24.04, driver of an RTX 5070.) How long a tick waits is our own
reckoning then (`render/lead.rs`), and the driver's low latency mode is off for as long, and `boost` with it (a player's RTX 40 held
pictures back at 3x when it was asked for boost alone). A tick begins sooner than the card is through with the frame
before, by a lead that follows how early the lists were and how much that varies; a frame takes no longer than 1.75 times what lies between two frames; and
ticks are kept as far apart as the card works on a frame. A frame the card is through with before it is handed over counts as well: left out, the next
tick waited for one frame too many, and the card stood, again and again. At 2560x1440 (RTX 5070, DLAA, 2x) over the city: 74.0 to 45.7 ms from the tick until the card is
through, for 38.2 to 36.5 frames of the engine's a second. While Streamline makes the pictures its own sleep is asked. On a card that is not NVIDIA's
there is no wait, as before.

What the player wants of the finished picture stands in `laid.rs`, and the same draw does it. `exposure` multiplies the light of the engine's picture, on a
screen in HDR in nits, on another one with a gamma of 2.2; the interface and the panels stay as they are. `color_temperature` multiplies
red and blue of the same light, one up and one down, so that grey stays as bright as it was. `hud_scale` and `hud_placement` are for the radar: the
lower left corner of the interface's picture (a fifth of its width, a quarter of its height) is laid down larger, smaller or further left than the rest.
A menu may have something in that corner, so this is done only while the engine draws into the texture its radar has for itself. On a picture wider than
the interface, that lies in the middle in its own shape. At 3840x2160 the engine by itself gives the interface no picture of its own; `engine/budget.rs` has it do so there too (with `XIAOHU_NATIVE_UI_PLANE_4K=0` it does not, and neither option does anything).

On an output wider than 16:9 the interface's picture is as wide as the output (`engine/budget.rs`: 7680x2160 for 5120x1440, 64 MiB more on the card), and
`engine/wide_interface.rs` has the engine use all of it. Until then what stands beside something in the world was too close to the middle: the engine works
out its place for the whole picture, and the interface lay in the middle 16:9. The radar is where the game puts it then, at the left end, and its two
options are left out.

### When generated pictures are shown

`screen.rs` (`Front`), `screen_generated.rs`, `Pace` in `generate.rs`. While we make the pictures ourselves, the window's buffers belong to a queue of their
own with a high priority. On the engine's queue a picture whose time has come would wait for all the engine has sent since, and with a card that has all it
can do, that is a frame or two. A thread of ours shows a frame's pictures at even steps from when the card has made them; the steps are as long as the
card takes for a frame lately. A high priority does not break off what the card is at: a long piece of work (a large effect, neural rendering) keeps a
picture waiting for what is left of it, and at 6x a step is only 7 ms. So each picture is drawn into the window's next buffer as soon as the one before is
shown (`draws_ahead`), and only handed over at its time. If another one is due by then, that one is drawn over it. Up to three frames wait, each with textures of its own. What is not generated (a menu, a film) goes by the same queue, behind
the engine's drawing and before what it draws next. Without generated pictures, and with Streamline, there is no such queue. The buffers are made anew when
that changes, but not for a cutscene.

The test `generated_pictures_come_evenly_on_a_busy_card` measures it: with 26 ms of work a frame and the processor two frames ahead, half of the pictures
came right behind the one before when all went by one queue, and none do now. (Copies are its work, not the game's own drawing.) Half of the work is
programs of 5 ms each, or of `XIAOHU_NATIVE_DLSSG_LONG`. On an NVIDIA card at 6x with 38 ms a frame, the middle eight of ten pictures came so far apart:

| pieces of | drawn at their time | drawn ahead |
|---|---|---|
| 2 ms | 4.2 to 9.1 ms | 6.7 to 7.5 ms |
| 5 ms | 0.0 to 12.3 ms, a fifth right behind the one before | 6.8 to 7.6 ms, none |
| 10 ms | 0.0 to 17.6 ms, a third | 4.7 to 10.0 ms, one in twelve |

The log says it every ten seconds (`even.rs`), and for how many pictures the card was not through when their time came.

### Frame generation through Streamline

`render/streamline.rs`. DLSS's pictures come from our own path (`dlssg.rs`, shown by a thread of ours: `screen_generated.rs`) or from NVIDIA's Streamline, which
makes them and sees to their times at the window's present. F1's row "Frame generation pacing" (`fg_backend`, `XIAOHU_NATIVE_FG_BACKEND`) says which, from the next
start on. It is settled once, before the card is opened, because Streamline has to be there by then; never do both make pictures.

* Automatic, and `xiaohu-native`: ours, and nothing of Streamline is loaded. Ours makes pictures behind other windows too; Streamline makes none there.
* `streamline`: tried on any NVIDIA card, if DLSS frame generation is on and the upscaler is not off at the start, and `sl.interposer.dll`, `sl.common.dll`,
  `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll` and `nvngx_dlssg.dll` are there, Streamline's five signed. They are looked for where `XIAOHU_NATIVE_STREAMLINE_DIR`
  says or in `streamline` beside `xiaohu-native.exe`, then where DLSS's libraries are (`nvidia_files.rs`). Else ours.
* Turned on in F1 after a start without it, frame generation is ours until the next start.

When the engine makes its pictures anew (another resolution or quality of the upscaler, and many other settings, in the same size too), it goes off with all it
has and comes when the world has been calm for three seconds, as at the start: NVIDIA wants it off meanwhile, and with it on some players lost the card then.

The queue for graphics is then the one behind Streamline's, and the window has four buffers, made by its factory. Before each present it is told the frame's
constants (camera, jitter, scale of the movements) and given depth, movements and the picture without interface and panels, if there are any over it. Reflex and its
markers go through it, and Reflex is on while it generates, whatever the setting says. It rests while another window is in front, in menus, films and loads.

What fails at the start leaves all of it to ours. A failed present, buffers that are refused, or 60 frames one after the other that should have had pictures and
got none, do so while the game runs: the window's buffers are made anew without it. So does a Streamline that stands still again and again: five times in a minute
it said that it had waited half a second for the card, for which the window shows nothing (`Late`). And one that shows nothing though it should (`Silent`): five seconds without a generated picture by its own count, or ten
behind another window while the game goes on. A start that does not come to its 60th present, or to 60 frames with
pictures, is counted in `streamline-tries.txt` beside the pipelines; after two before its first pictures, or one at them, it is ours until `streamline` is picked anew in the menu and goes well (the player's own end is none).
Frame Warp turns the picture first and names its field (a tag as well) on either way. With black beside the picture in the window (1440 lines on
a screen of 1600) the window's buffer has a tag of its own that names the picture's part: pictures are made of that part, and the rest is copied as it is. With
Frame Warp on as well it gives up as above, because the field is for a picture that fills the window. "Out of VRAM" is a warning of its own that comes with every
answer while Windows gives this program no more of the card's memory than it has: its pictures go on, and the log says it once. The log says `Streamline:` for
all of this, and has a line with the other figures. `files of others in the game` (`strangers.rs`) names every
library that is neither Windows' nor NVIDIA's own as it signed it: overlays, and mods that make the pictures in Streamline's place.

### Neural rendering

`render/neural.rs`, the options `neural_rendering` and `neural_rendering_scale` (off unless chosen, changed while the game runs). NVIDIA's model works on
the engine's picture before the interface and the panels are laid over it; its answer lies in a texture of ours, which the present draws in the picture's
place. It needs the frame's depth and movements: they are copied where the engine calls its upscaler (`neural::copied`, `neural::recorded`), so there is
nothing for it while the engine's own upscaler makes the picture. NVIDIA's `nvngx_dlssnr.dll` is the player's: it is looked for (`render/nvidia_files.rs`)
where `XIAOHU_NATIVE_DLSS_PATH` says, in `dlss` beside the program, and beside the program; a signed one goes first.
With frame generation on, it comes first: the pictures between are made of its answer (`screen_generated.rs`), and both use one copy of depth and movements.
If the card's device is lost after the model has worked, the next start turns the option off and says so in the log and the settings' menu. (Not if the report of the lost card names a program that another option brings: then that option goes back to its default instead. So far that is `rt_local_shadows`, whose two programs for the shadows of hair the card was lost at.)
If file, card or driver will not do, the log has one line that says which, and the picture stays as it is.
A file that NGX refuses is not used: the log says so, and the picture stays as it is.

### Panels

`src/panels/`: how the game runs, in a corner of the picture (F9: how fast, all of it, off), what limits it and what helps (F2), and the player's settings (F1, or F10). Nothing of a panel is
`src/panels/`: how the game runs, in a corner of the picture (F3: all of it or nothing; F9: one line, all of it, off), and the player's settings (F1, or F10). Nothing of a panel is
drawn by the card but the panel itself: a thread of ours works out what it says (`page.rs`), Windows' own drawing makes a picture of it in ordinary
memory (`panels/brand`), and the present lays that over the frame, texel for texel, from memory the card reads directly. A panel is painted anew when
something on it changes, the figures twice a second at most. While none is open, that is a look at one number a frame, and the thread sleeps.

How everything looks is said in one place, `panels/brand`: the colours (`ink.rs`), the letters, sizes, distances and the name (`mod.rs`), and Classic's own
drawing (`canvas.rs`, `grid.rs`, `cards.rs`, `tabs.rs`, `font.rs`), so that the fps line, the panel of figures, the notices, the trophies and the menu are
Classic's to the texel where Classic has the same. The letters are fonts Windows has; none is given out. All of it lies in the game's picture, not in the black
beside it (`brand::picture_lies`).

The figures (`panels/overlay/`) come from the frames' times, from `render/figures.rs` (what the renderer counts, the card's memory by what it is for, what the
picture is made with) and from Windows. The panel has Classic's rows by itself. What only this engine knows is there if it is wanted: `XIAOHU_NATIVE_PANEL_GAME`,
`PICTURE` (with "held up", what `render/slow.rs` notes for each frame and all threads together, so it is no part of the frame's time), `SPECS`, `GPU_TEMP` and
`COST`, each `=1`; and `FPS`, `GPU`, `MEMORY`, `CPU`, `GRAPHS` can be left out with `=0`. `XIAOHU_NATIVE_PANEL_CORNER` (`top-left`, `top-right`, `bottom-left`,
`bottom-right`; else `panel_side`), `XIAOHU_NATIVE_PANEL_OPACITY` (how much the fps line's ground covers, in percent), `XIAOHU_NATIVE_PANEL_SMALL_DETAIL=1` (more
than the frame rate on it), `XIAOHU_NATIVE_PANEL_SEE` (percent one sees through the panel's ground) and `XIAOHU_NATIVE_UI_PCT` (its scale) are the other options;
`overlay::set` changes them while the game runs, by the menu's names.

The keys come from the window (`panels::message`, before the input side sees them), pads are read by the thread while the menu is open, and the game
hears of neither then.

Pixels are drawn four at a time, and at a panel's edge some of the four lie outside of it. Nobody sees what comes of those, but they read too, and
memory given by its address alone has no length the card could hold them to: the first version lost the device. The shader keeps them inside.

## Very many dispatches

A frame has two to three thousand dispatches. In a few places, most of all where many people stand together, it has ten to seventeen thousand, and then the
card takes a third longer. After a frame with 6,000 and more the next one is looked at (`many.rs`), at most once in 1,800 frames and 40 times in a run: "very
many dispatches: 16715 in a frame, of 212 programs: 8210x cs=<program> (4 groups each), ..." with the eight programs that have the most.

## Long frames

`render/slow.rs`. A player feels the few long frames. Whatever of ours can hold one up adds how long it did to a sum of its kind: a draw that waits for its
graphics program or for a texture, a texture that is made, memory that is mapped or comes from Windows, lists and pictures handed over, a thread that
sleeps until the card is so far. When the window shows a frame that took half as long again as they did before (and 6 ms more), the sums' growth since the
last frame is kept; with the rate, every five seconds, the log has the four longest: their number, how long they took, when they were over, and what there
was of each kind. All threads count together, so it can be more than the frame took. What is usual is the middle one of the last ninety.

A frame of the world over 50 ms has a line at once, `long frame <n>`: the longest wait of each kind and how many there were, what is left unexplained
when the usual time and the longest of all are taken away, the card's memory against its budget, and how much the driver's own threads work (they compile
again what it learnt: `XIAOHU_NATIVE_PC_RENDER_LEARN=0`). Then what the PC did meanwhile: the longest of the engine's last ticks and how much of it its thread was
at work (`tick.rs`), and (`meanwhile.rs`) how many processors this program and all others had, the pages Windows put in place for it and what it read. Many
pages at once mean memory that was taken away or is new; a tick mostly not at work waited for somebody. `compiling programs`: a pipeline that was not on disk; `programs from disk that stood still`: Windows'
lock; `lines for the log`: the many lines every 300 frames; `waiting for the textures' books`: a thread had to wait for another one that had them, for
example while textures nobody shows were let go (`files.rs`, `trim`).

If next to nothing is there, the engine itself was slow. `XIAOHU_NATIVE_PC_RENDER_LOOKS=1` shows with what (`render/looks.rs`): a thread waits for the next picture,
and when that is late it looks at the stacks of all threads, every eight milliseconds until the picture is there. Each is stopped for some microseconds
then; in usual frames nobody is, but for one look every three seconds to compare with. The log has the stacks by numbers.

With the same switch the calls into the driver are timed (`slow::begins`): one that takes a millisecond or more has a line of its own, with the programs,
how long ago their state was made and how often a list had it set. (The first dispatch or draw with a program costs no more than the others, a microsecond,
measured with 300 of the game's programs that came from disk. What takes long now and then is the driver putting another version of a program in place, one it
compiled behind our back while the game ran.)

Nothing slow happens under a lock that every draw needs: textures of the engine's are made outside the book's lock and only entered under it (two threads
may make the same one at once; the first in stays), and each of the engine's shared tables has a lock of its own while it is written (`engine/tables.rs`).

## Looking at it

* Every `XIAOHU_NATIVE_PC_RENDER_EVERY` frames (300) each part writes a line of counts. What was refused, and why, is in the first and the last line.
* F2, F9 and the menu say how busy the card is: the driver's word, or how much of a usual frame the graphics queue worked on our lists (`work.rs`),
  whichever is more. A pause makes the driver's far too little. Lists have that clock only while one of these is open.
* `XIAOHU_NATIVE_PC_RENDER_TIMES=1`: the card's own time for each program, target and kind of work (`clock.rs`); `=2` names more. Without it eight frames of every
  3,600 are looked at, and the log says "the card's time per frame over 8 frames": a session that gets slower can be held against its own beginning.
  Eight are looked at as well once 20 in a row took 150 ms or more (or five a second or more), at most every five minutes: at half a frame a second the
  3,600th never came.
  `=0`: never.
  A second line, "what the card's time per frame went to", adds up all of it by what it is for (`purpose.rs`), also the hundreds of kinds too short for the
  first: shadows, light, light around, reflections, air and sky, water, things, what is seen through, the upscaler, what comes after the picture and so on, each
  with its longest programs. It goes by the names the engine's compiler left in the programs. A draw counts with the first program of its kind.
* "the card worked 28.3 ms for a frame" in the regular lines (`work.rs`): with a limit of the frame rate, a card that needs longer and longer shows in nothing else.
* `shot` also writes `<shot>-list.txt`: each draw and dispatch with its programs and what was bound, the order the lists ran in (`RAN`) and what was
  left out (`LEFT OUT`). `t2.5=` is entry 5 of the table in slot 2; `n2.5=` one a program takes by its number alone.
* `XIAOHU_NATIVE_PC_RENDER_LOOK=<hash>+<hash>` with a `shot`: `<shot>-look.txt` says from where in the engine such a program was called (`called from`), and has
  the buffers it read, word by word; `<shot>-tex<n>.bin` is each
  of our textures it named, whole: `HTEX`, then width, height, depth, format, bytes of a row and rows as words, then the rows.
  Its buffers are there as they were right behind the call, in `<shot>-<program>-<entry>.buf`.
  The word `rays` among the hashes keeps all that rays can hit: each list of instances (`-top-<address>.bin`, 64 bytes an instance), every
  structure's line (`-structures.txt`), what became of each since the start (`-past.txt`), the corners (or normals) of every triangle (`-corners.bin`) and
  where each structure's are (`-places.bin`).
* `XIAOHU_NATIVE_D3D12_DRED=1` (by itself in the one start after a lost card, where a frame takes the card about a fifth longer, without the slow look at ray lists, not under Wine, where the record stays empty and each draw takes four times as long; `0`: never): when the card is lost, the host's failure line says which command of which of our lists it was at, by name (an indirect one with the size the card read for it), and what other list (the window's, Streamline's) it stopped in (`crash.rs`:
  a marker in front of every draw, dispatch and build), and the address it could not read, if it kept one, with what lies there and what went
  lately. (Windows' system log has the driver's own record beside it, source `nvlddmkm`: the same `ESR` address in two losses is the same
  instruction.) With it the lists of instances are also gone through on the processor, slowly, and the first bad instance of each kind is
  written down.
* The scene runner's `shot` also asks for a contact sheet (`sheet.rs`): `<shot>-targets1.bmp` and on, every texture we draw into in a tile of 320 x
  180 with its number, and `<shot>-targets.txt` with size, format, least, greatest and mean value and texels that are no numbers. The first
  tile that is wrong names the pass to look at.

* Scenes (`docs/scenes/test-spot.txt`): `camera X Y Z PITCH HEADING` takes the picture from a camera of the scene's own, so that two builds or
  this renderer and the old path can be compared texel by texel; `ready S` waits until every pipeline asked for is made. The title's idle camera is
  kept away while a scene runs (the player takes a step too small to see now and then), and time is not stopped while the title saves.
* **Pads, keys and mouse always reach the title, in a test too.** Whoever sits there can take over: from the first touch to ten seconds after the
  last the scene lets go of its camera, of time and of the player, and the title does not end before a minute without a touch. The log has `the
  player takes the controls` and `has left the controls`; what is measured or pictured in between is not compared.
  Ten seconds after the last touch the scene goes back to its place, its time of day and the title's camera (`scene: back to`), and goes on from there;
  a wait begins again.

## Switches

| switch | |
|---|---|
| `XIAOHU_NATIVE_GROUND_PLANTS=0`, `XIAOHU_NATIVE_BONED_THINGS=0`, `XIAOHU_NATIVE_LEAVES=0` | NVIDIA: the translation in the place of ours for the ground's plants, things on bones, trees and bushes |
| `XIAOHU_NATIVE_WIDE_LOADS=0`, `=all` | NVIDIA: no wide builds; also where the engine runs a translation |
| `XIAOHU_NATIVE_LIGHT_FORMS=1` | NVIDIA, off by itself: three compute programs written anew; on made-up data they leave the same bits as the translation |
| `XIAOHU_NATIVE_FOG_MARCH=1` | NVIDIA, off by itself: the march through fog, air and clouds (two programs) asks for the textures of a step together, where the title reads one after the other. The same picture but for the last digits of a value. It goes before the wide builds of those two. The pack has to be made by a version that has them: an older `render.pack` is not made anew by itself, and the log says that it lacks them |
| `XIAOHU_NATIVE_RAY_JOBS=1` | NVIDIA, off by itself: three compute programs that put rays into lists and sort the places to light with a whole group, where the translation has a thread or two at it. The pack has to be made by a version that has them: an older `render.pack` is not made anew by itself, and the log says that it lacks them |
| `XIAOHU_NATIVE_MESH_TRIM=1` | NVIDIA, off by itself: mesh programs hand on only what their pixel program reads, where the card holds more groups so (`render/meshtrim.rs`) |
| `XIAOHU_NATIVE_WIDE_LOADS=<hash>,<hash>` | NVIDIA: as by itself, and of the programs of `all` these besides, 16 digits each |
| `XIAOHU_NATIVE_WIDE_PAIRS=1` | NVIDIA, off by itself: the wide builds of ours for a pair too; not compared with the ordinary ones yet. For this and the light forms the pack has to be made by 4.0.3 or later: an older `render.pack` has neither, and is not made anew by itself |
| `XIAOHU_NATIVE_RECORD=<word>` | a file of its own beside the log, `record-<word>-<time>.txt` (`record-setup-<time>.txt` where pipelines are compiled), for one run on a card nobody here has: the card, refused pipelines, first uses, times by program, what the card was at when it was lost. Costs some speed, most of it in the first two minutes Words of this program and numbers alone, no text from outside (the lists: `render/record/words.rs`), 8 MiB at the most (`render/record.rs`, `render/crash.rs`; read by `tools/read_record.py`) |
| `XIAOHU_NATIVE_PAIR_PACK=1` | NVIDIA, off by itself: 16-bit values go from the mesh to the pixel program two in a number |
| `XIAOHU_NATIVE_PC_RENDER_PACK=<file>` | the finished programs, with the list of the engine's pipelines beside them (`.pipelines`); without it `render.pack` beside the program |
| `XIAOHU_NATIVE_PC_RENDER_COMPILE=<threads>` | compiles every pipeline that is not kept yet, and ends; the title does not run |
| `XIAOHU_NATIVE_PC_RENDER_BESIDE=1` | a draw that waits for a pipeline has those made too that earlier runs met beside it |
| `XIAOHU_NATIVE_PC_RENDER_START_MOST=1` | with 32 GB of memory or more, 10 of them free, a start makes 15 of 16 of the pipelines that may stay, not three quarters |
| `XIAOHU_NATIVE_PC_RENDER_MET_AHEAD=1` | a pipeline that no list has is compiled as the engine creates it, not when a draw wants it |
| `XIAOHU_NATIVE_PC_RENDER_RELATIVES=1` | a draw whose pipeline is not there yet takes the pipeline's other form if that is (what should fade is whole for a moment); pipelines no list has are made one by one |
| `XIAOHU_NATIVE_PC_RENDER_PREPARE=0` | the start does not look whether pipelines are missing, and compiles none before play |
| `XIAOHU_NATIVE_PC_RENDER_OWN_DRAWN=0` | what this PC drew with in earlier runs is not made ahead: a run as on a PC that never played |
| `XIAOHU_NATIVE_USUAL_LIST=0` | what other runs usually drew with is neither compiled first nor made ahead |
| `XIAOHU_NATIVE_PC_RENDER_MIRRORS_AHEAD=0` | what mirrors are drawn with is not made ahead: the first one of a run then stands for a second |
| `XIAOHU_NATIVE_PC_RENDER_KEEP=0` | compiled pipelines are neither kept nor used from disk |
| `XIAOHU_NATIVE_PC_PIPELINE_THREADS=<n>` or `auto` | so many threads make pipelines (8), or half as many as the game may use processors, three to eight |
| `XIAOHU_NATIVE_PC_RING_BLOCKS=<n>`, `XIAOHU_NATIVE_PC_TABLE_PIECES=<n>`, `XIAOHU_NATIVE_PC_SECONDS_NONE=<seconds>` | a test of what a long drive comes to: no more blocks of views or pieces of tables than these, and no new short addresses after so long (ten seconds at the least) |
| `XIAOHU_NATIVE_PC_SAME_VIEWS=1` | draws of a frame that are shown the same buffer share a slot (off until a run has shown the same pictures) |
| `XIAOHU_NATIVE_PC_RENDER_PIPELINES=<n>` | so many pipeline states stay at the most, whatever memory the PC has (few of them: a test of taking away and making again) |
| `XIAOHU_NATIVE_CARD_BUDGET_MB=<n>` | the game takes no more of the card's memory than this (4096, 6144, 8192, 10240, 12288) |
| `XIAOHU_NATIVE_CARD_GUARD=0`, `XIAOHU_NATIVE_KEPT_GIVE_WAY=0`, `XIAOHU_NATIVE_RESIDENCY_RANK=0`, `XIAOHU_NATIVE_TEXTURES_RANK=0`, `XIAOHU_NATIVE_NGX_PRIORITY=1`, `XIAOHU_NATIVE_LATE_TWINS=0` or `=1`, `XIAOHU_NATIVE_FREE_OLD_TARGETS=0` | "A full card" |
| `XIAOHU_NATIVE_MEMORY_WORKERS=0`, `XIAOHU_NATIVE_MEMORY_BLAME=0` | "Pipelines before play" |
| `XIAOHU_NATIVE_KEPT_TEXTURES_MB=auto` or `=<n>`, `XIAOHU_NATIVE_KEPT_TIGHT=1`, `XIAOHU_NATIVE_MEMORY_AGAIN=0`, `XIAOHU_NATIVE_SMALL_PC=0`, `XIAOHU_NATIVE_PRETEND_RAM_MB=<n>` | "A PC with little memory" |
| `XIAOHU_NATIVE_THREADS_OF_PROCESS=0` | who wants this program's threads takes a snapshot of all threads of the PC again (`stacks.rs`) |
| `XIAOHU_NATIVE_DRIVER_THREADS=1` or `=<n>` | the driver's own compiling threads keep to the slower cores, or to the last quarter of the processors; or to the last n. Without it Windows chooses (`driver.rs`) |
| `XIAOHU_NATIVE_PC_LOST_PIPELINES=0` | pipelines that Windows' shader cache lost again are not looked for (`finished.rs`) |
| `XIAOHU_NATIVE_PC_MORE_PROGRAMS=0` | a recorder keeps 16 programs at hand, not 64 (`recorder.rs`) |
| `XIAOHU_NATIVE_PC_SHORT_TEXTURE_LISTS=0` | up to 256 textures to a list in play too, not 64 (`files_card.rs`) |
| `XIAOHU_NATIVE_PC_SAMPLER_CLAMP=0` | unwritten sampler slots 128..2047 wrap at a texture's edges, as the first 128 do, instead of clamping (`render/views.rs`) |
| `XIAOHU_NATIVE_STRETCH_FINITE=0` | the picture that is only stretched when Ray Reconstruction lacks something keeps its `+Inf`/`NaN` texels (`render/stretch.rs`, `shaders/stretch.hlsl`) |
| `XIAOHU_NATIVE_FLARE_FLOOR=0` | lens flares are drawn as large as the title has them, also at 1440p and more, where nobody chose (`settings/flare_floor.rs`) |
| `XIAOHU_NATIVE_HDR_SHADOW_LIFT=1` | Shadow Lift works on HDR displays too (`render/laid.rs`, `render/screen.rs`; off by itself until a run has shown it) |
| `XIAOHU_NATIVE_WORK_SPLIT_BUFFERS=1` | GPU timestamp queries have one placed buffer per list, and their clock is made at the start (`render/work.rs`; off by itself until a run has shown it) |
| `XIAOHU_NATIVE_FG_KEEP_FULL=1` | generated pictures stay when the card's memory is full, up to a last limit (`render/guard.rs`; F1 has it as "Keep frame gen when memory is full", off by itself) |
| `XIAOHU_NATIVE_FG_ROOM=1` | holds unallocated frame-generation card memory free from the start and keeps file-heap compaction slack on, taking from textures nobody shows first without double-counting once live (`render/guard.rs`, `render/files.rs`; F1 and launcher have it as "Keep room for frame generation", off by itself) |
| `XIAOHU_NATIVE_STREAM_THREAD_NORMAL=0` | with four threads or fewer the engine's low threads, its loader of the world among them, stand behind the workers again (`system/threads.rs`; with more they always do) |
| `XIAOHU_NATIVE_READS_NO_STARVE=1`, `XIAOHU_NATIVE_FOUR_THREAD_WORKERS=1` | with four threads or fewer: reads that waited 50 ms are unpacked beside the game's threads; five threads record, not six (`system/reads.rs`, `engine/threads.rs`; off by themselves until a run has shown them) |
| `XIAOHU_NATIVE_AIM_RECOVER=0` | after a full card the engine's budgets only grow again where they are nearly used up, so textures can stay coarse (`system/aim.rs`, for cards of 10 GiB and more) |
| `XIAOHU_NATIVE_FSR_FG_SAFE=0` | FSR's frame generation gets the very textures our program wrote the distances into, not plain copies of them (`render/fsr_generated.rs`) |
| `XIAOHU_NATIVE_FSR_NO_EARLIER_DEPTH=1` | it gets a frame's own distances, not those as the camera of the frame before saw them (`render/fsr_generated.rs`; to find a fault with) |
| `XIAOHU_NATIVE_DLSS_CLEAN_INPUTS=1` | DLSS and FSR get no number that is none, DLSS no exposure beside its own, and both begin anew after a pause of a second (`render/dlss.rs`, `render/fsr.rs`; off by itself until a run has shown it) |
| `XIAOHU_NATIVE_RR_HOLD_SPARKS=1` or `=<2 to 64>` | with Ray Reconstruction lone bright rays among dark ones are held down four times (or so many times) as strongly as the engine does it; the rim of a mirrored lamp gets darker too (`render/rr/energy.rs`; off by itself until a run has shown it) |
| `XIAOHU_NATIVE_DLSS_MIN_PHASES=1` | DLSS has 16 places in a pixel at the least, at native size too (`render/dlss.rs`; off by itself until a run has shown it) |
| `XIAOHU_NATIVE_ESTIMATE_SHARED=1` | with rays off the light around is worked out once for four pixels at one depth, not for each (`render/estimate.rs`, `shaders/estimate.hlsl`; off by itself until a run has shown it; among the parts that take turns it is `estimate_shared`) |
| `XIAOHU_NATIVE_FREE_DEAD_TARGETS=1` or `=all`, `XIAOHU_NATIVE_FREE_DEAD_FRAMES=<n>` | "A full card" |
| `XIAOHU_NATIVE_STALE_RESCUE=0` | an old target touched while it is put behind gets its rank back only where its mark still stands (`render/textures.rs`) |
| `XIAOHU_NATIVE_SL_REFUSED_ONCE=0` | a number of generated pictures that is refused is asked for again with every present (`render/streamline.rs`) |
| `XIAOHU_NATIVE_CVV_OOM_RETRY=0` | memory of the card's that the processor sees is asked for once, also where it is refused for a moment (`render/cvv.rs`) |
| `XIAOHU_NATIVE_QUEUE_RETRY=0` | the start's queues and fences are asked for once (`render/submit.rs`) |
| `XIAOHU_NATIVE_POOL_PAGES=1` | the lines of the textures and of the buffers say how many pages the engine's pool of render targets has for what we give memory of its own (`system/memory.rs`) |
| `XIAOHU_NATIVE_EARLY_TEXTURE_RANK=1` | textures nobody shows get the lowest rank already before the card is short (`render/files_card.rs`; off by itself) |
| `XIAOHU_NATIVE_FETCH_BACK=1` or `=always` | textures Windows moved out of the card come back into it: seldom, or whenever there is room (`render/strayed.rs`; off by itself) |
| `XIAOHU_NATIVE_FENCE_RETRY=1` | a word's fence is asked for again where memory is refused for a moment (`render/submit.rs`; off by itself) |
| `XIAOHU_NATIVE_CALLHOOK_ALIGN=1` | a call taken in the middle of a function has its stack put in order first (`xiaohu-native-loader` `callhook.rs`; off by itself) |
| `XIAOHU_NATIVE_VRAM_HEADROOM=1` | more of the card is kept free, and where a card of 10 GiB and more overflows all the same, textures go lower (`render/guard.rs`, `system/aim.rs`; off by itself) |
| `XIAOHU_NATIVE_SMALL_CARD_FLOOR=1` | on a card under 10 GiB that overflows for some seconds, textures go lower than their usual floor (`system/aim.rs`; off by itself) |
| `XIAOHU_NATIVE_RAY_LIST_SHORT=1` | with ray tracing off the list of where a structure's triangles lie takes 64 KiB on the card and not 32 MiB (`render/rays.rs`; off by itself) |
| `XIAOHU_NATIVE_RAY_BLOCK_KB=512` | memory comes behind ray structures and what lies beside them by 512 KiB (or 256, 1024) and not by 2 MiB (`render/field.rs`; off by itself, not where memory stays) |
| `XIAOHU_NATIVE_RAY_NORMALS=1` | beside each structure for rays its triangles' normals are kept, 4 bytes each, and not their corners, 36 (`render/rays.rs`; off by itself, not on a Radeon) |
| `XIAOHU_NATIVE_RAY_BENCH_SMALL=0` | the buffers structures for rays are built in begin with 32 MiB for each recording thread, not with 8 that grow where a build needs more (`render/structures.rs`) |
| `XIAOHU_NATIVE_FIXED_ROOM_SMALL=1` | the rooms set aside for good are smaller: 24 MiB for tables (64), 8 for copies of constants (32), 40 for the constants of materials (64); and empty heaps for buffers go where others have room for 48 MiB. Some 125 MiB of the card where the processor writes there in place, some 40 elsewhere (`render/space.rs`). Off by itself until a run has shown it |
| `XIAOHU_NATIVE_PC_FILES_HEAP_MEND=1` | holes in the heaps count when textures give way, and the heaps are not held while a new one is made (`render/files.rs`, `render/files_card.rs`; off by itself) |
| `XIAOHU_NATIVE_REFLEX_OWN_LEAD=1` | without generated pictures or V-Sync, ticks wait by our depth rule (`render/lead_depth.rs`) instead of NVIDIA's sleep, keeping Reflex markers on (`render/reflex.rs`; off by itself) |
| `XIAOHU_NATIVE_TEXTURE_HOST_LONGER=1` | on PCs with 20 GiB of RAM or more, evicted textures in the RAM-VRAM cache stay 180 s instead of 30 s while the cache budget has room (`render/files.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_CAPTURE_ASYNC=1` | a picture of the window is waited for and written beside the frames (`render/screen.rs`, `render/pictures.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_LONG_FRAME_MORE=1` | the line of a long frame says more: sums, heaps made, waits for the window, the tick's sleep, the card's longest list (`render/slow.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_LONG_FRAME_ALL=1` | a frame that took a quarter (and 4 ms) longer than usual has a line too, not only one over 50 ms; 3,000 a run at the most (`render/slow.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_JOB_TAIL=1` | after 15 µs of quiet at most one worker of a pool looks on, up to 30 (`engine/jobs.rs`; off by itself) |
| `XIAOHU_NATIVE_SUBRENDER_BY_FAST=1` | as many threads record as there are fast cores for them (`engine/threads.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_RENDER_AHEAD_FULL=1` | all pipelines this PC drew with that may stay are made at the start, with 16 GB too (`render/programs.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_RENDER_AHEAD_COMPLETE=1` | fills the pipeline room for both this PC's list and the usual list while keeping 288 slots for mirrors, and fetches usual neighbours on a miss (`render/programs.rs`, `render/pipelines.rs`, `render/ahead.rs`; off by itself) |
| `XIAOHU_NATIVE_PC_RENDER_NEAR=1` | when the title runs on one queue (async compute off), targets and depth textures rest in `DIRECT_QUEUE_COMMON` instead of `COMMON`, opening into `COMMON` only for outside passes (`render/textures.rs`, `render/layouts.rs`; off by itself) |
| `XIAOHU_NATIVE_DLSS_MODEL_BY_CARD=1` | where no model is chosen, an RTX 40 has DLSS's model K at Quality and Balanced, not M (`render/dlss.rs`; off by itself). `=all`: the model goes by every card and step, and the launcher's choice for older cards does not count |
| `XIAOHU_NATIVE_PC_RENDER_TIMES=3` | the log says what the card's time goes to pass by pass: the engine's own name for the part of the frame, what is drawn into, and what kind of work it is; far fewer marks than `=2` (`render/clock.rs`; up to `XIAOHU_NATIVE_PC_RENDER_TIMES_NAMED=<n>` of them are named) |
| `XIAOHU_NATIVE_RRB=1` | textures of the files that the card has no room for lie in the PC's memory |
| `XIAOHU_NATIVE_PIPELINE_RELEASE=0` | no pipeline state is taken away while the game runs, however many there are |
| `XIAOHU_NATIVE_DRAWN_FLUSH=1` | writes recently drawn pipelines to `drawn.bin` at 60 s and on clean exit so the next start preloads the player's last location first (`render/programs.rs`, `render/pipelines.rs`, `system/ending.rs`; off by itself) |
| `XIAOHU_NATIVE_FOG_FILTER=1` | the pattern in fog and smoke is evened out (`smooth/fog.rs`) |
| `XIAOHU_NATIVE_WATER_FILTER=1` | what water mirrors is gathered from its rays (`smooth/water.rs`) |
| `XIAOHU_NATIVE_WHAT_LIMITS_FPS=1` | the panel that says what limits the frames (F2) is there from the start |
| `XIAOHU_NATIVE_SUN_SHADOW_LAYERS=1` | without ray tracing the sun's shadows reach 160 metres, not 40 (`engine/small.rs`) |
| `XIAOHU_NATIVE_PC_HITS_REST=1` | with rays off, what shades the hits of rays is not recorded (`render/light.rs`; off by itself until a run has shown the same pictures) |
| `XIAOHU_NATIVE_PC_RENDER_DRAIN=<programs>[:n]` | mesh draws of these programs (16 digits each, commas between them, or `all`) go one after another, or `n` at once: for a card that hangs in a long run of them (`drain.rs`) |
| `XIAOHU_NATIVE_PC_RENDER_LEARN=0` | tells the driver every second that what it learnt about the programs is of no use any more, so that it compiles none again beside the game (`driver.rs`) |
| `XIAOHU_NATIVE_PC_SCALE=<0.2 to 1>` | how much of the output's width and height the title draws itself under its own upscaler (`scale.rs`). Its own is two thirds: 1706x960 for 2560x1440. 1 draws every pixel |
| `XIAOHU_NATIVE_PC_NOREBAR_WINDOW=1` | without Resizable BAR, on NVIDIA's cards: the first 120 MiB of the frames' data lie in the card's memory, in the little of it that the driver shows |
| `XIAOHU_NATIVE_PC_RENDER_GPU_UPLOAD=0` | Windows is taken not to have heaps of the card's that the processor writes, to try those of NVIDIA's driver (`XIAOHU_NATIVE_CVV=1`), or copies in their place |
| `XIAOHU_NATIVE_VSYNC=1` | every present waits for the screen's refresh (as `sync_interval`) |
| `XIAOHU_NATIVE_NO_TEARING=1` | presents are left to the desktop, which shows them with the refresh; pictures of Streamline's frame generation wait for the refresh, where it says that they can |
| `XIAOHU_NATIVE_PERF_OVERLAY=simple`, `=full` | the figures (F3, F9) are there from the start |
| `XIAOHU_NATIVE_ANISO=<0 to 16>`, `XIAOHU_NATIVE_ANISO_ALL=0` | samples for surfaces seen at a slant (16); only where the engine's sampler asks for several itself |
| `XIAOHU_NATIVE_CARD_AWAKE=1` | NVIDIA: the card keeps its clocks behind menus and black screens, three minutes at the most (needs Reflex "on") |
| `XIAOHU_NATIVE_PC_RENDER_WAIT=0` | a draw whose pipeline is not made yet is left out instead of waiting up to 5 s |
| `XIAOHU_NATIVE_PC_RENDER_LET_GO=1` | a thread of its own gives back the memory of textures the engine is through with, not the one that ends a frame |
| `XIAOHU_NATIVE_PC_RENDER_RAYS=0` | no structures for rays are built: all are empty |
| `XIAOHU_NATIVE_PC_RENDER_TIMES=1`, `=2`, `=0` | the card's clock for all frames, or for none (else a few of every 3,600) |
| `XIAOHU_NATIVE_PC_RENDER_TIMES_NAMED=<n>` | how many kinds of work it names (36, and 14 kinds of draws) |
| `XIAOHU_NATIVE_OPTIMISED=2` | off by itself, in the place of `=1`: things from 70 % of the distance, small ones left out from size 2 on, one car at full detail, cars simpler from half the distance, rays' structures low; trees and fog stay, and so does what the player chose (`settings/optimised.rs`) |
| `XIAOHU_NATIVE_PC_RENDER_TOP_BUILD=1`, `=2` | a trial: structures of instances are built as the engine asks (fast to build), not to be traced fast; `2`: neither |
| `XIAOHU_NATIVE_STRUCTURE_WAITS=1`, `=2` | a trial: the parts of a build of structures for rays wait for each other alone, not everything for everything; `2`: and draws behind it do not wait for it (on an RX 6000 as `1`) (`render/rays.rs`, `Waits`) |
| `XIAOHU_NATIVE_PC_RENDER_TIMES_PARTS=1` | with `XIAOHU_NATIVE_PC_RENDER_TIMES` (1 to 3): copies are told apart by what goes where, structures for rays by what is done to them (off) |
| `XIAOHU_NATIVE_PC_RENDER_TOP_BUILD=1` | a trial: structures of instances are built as the engine asks (fast to build), not to be traced fast |
| `XIAOHU_NATIVE_CACHED_LASTING_DIFF=1` | the lasting data is sent to the card only where it changed, not whole every frame (to compare) |
| `XIAOHU_NATIVE_OPTIMISED=1` | off by itself: eight of the game's settings are held lower where the player chose none: things and plants from 75 % of the distance, trees and their pictures low, one car at full detail, fog low, rays' structures low (`settings/optimised.rs`) |
| `XIAOHU_NATIVE_FPS60=1` | off by itself: the choice "60 fps" (F1 > Picture, and the launcher's settings) for this start: DLSS model K, Balanced, `XIAOHU_NATIVE_OPTIMISED` and `XIAOHU_NATIVE_REFLEX_OWN_LEAD`, each where no variable from outside says otherwise. Only for an RTX 40 or 50; a smaller picture and model E stay, and our own lead rests beside generated pictures; nothing is written into the settings (`panels/f1/base/begin.rs`) |
| `XIAOHU_NATIVE_PC_RENDER_CACHED_CHECK=1` | looks for what the engine wrote into memory it shares with the card and never said it is done with (slow) |
| `XIAOHU_NATIVE_PC_RENDER_LOOK=<hash>+<hash>+rays` | with a `shot`: what these programs were given, word by word, what they wrote, and all that rays can hit |
| `XIAOHU_NATIVE_D3D12_DEBUG=1` | the debug layer of Direct3D (very slow) |
| `XIAOHU_NATIVE_D3D12_DRED=1` | when the card is lost: which command of which list it was at, by name, and of what size an indirect draw or dispatch was; every instance of a ray list is looked at (slow) |
| `XIAOHU_NATIVE_PC_RENDER_SWAP=<folder>` | `<hash>.<stage>.dxil` in it run in the place of the pack's |
| `XIAOHU_NATIVE_PC_RENDER_EVERY=<frames>` | how often the counts are logged |
| `XIAOHU_NATIVE_PC_RENDER_LATE_FILES=<ms>` | every texture of the files comes so much later (to find work that does not wait for one) |
| `XIAOHU_NATIVE_PC_RENDER_LATE_FRAMES=<ms>` | the data of every frame is copied so much later (to find work that does not wait for it) |
| `XIAOHU_NATIVE_PC_RENDER_LOOKS=1` | while a long frame goes on, the log gets the stacks of all threads ("Long frames") |
| `XIAOHU_NATIVE_SECOND_QUEUE=1` | the title's own compute runs on queues of the card's of its own, beside its draws (`engine/threads_async.rs`; off by itself until one run has shown both ways) |
| `XIAOHU_NATIVE_PC_EXACT_WAITS=1` | between the engine's commands it is waited for what the engine says, not for everything ("Barriers"); with what drivers are known to overlook (`render/waits.rs`) |
| `XIAOHU_NATIVE_PC_ONE_WAIT=0` | lists for the graphics queue wait for everything at their beginning too ("Barriers") |
| `XIAOHU_NATIVE_PC_CLEAR_VALUES=0` | targets and depth textures are made without the value the engine clears them to; it counts from the start on and does not turn |
| `XIAOHU_NATIVE_PC_ROWS_ASKED=1` | rows of textures go back to the title's memory only where it has the address ("What the processor reads") |
| `XIAOHU_NATIVE_PC_ROWS_NET=<frames>` | off by itself; 2 to 600, with `XIAOHU_NATIVE_PC_ROWS_ASKED=1`: what that leaves out comes once in so many frames |
| `XIAOHU_NATIVE_PC_RINGS=1` | the bounds of the particles' emitters lie in the card's memory and come back ("What the processor reads"); it counts from the start on |
| `XIAOHU_NATIVE_PC_DISCARDS=1` | off by itself: depth the engine says is not needed any more is not copied to where shaders write it, nor back from there ("Barriers"); depth with a stencil always is on its way there |
| `XIAOHU_NATIVE_PC_FEWER_CHANGES=0` | what changes a texture's layout several times before a command is given to the card step by step ("Barriers") |
| `XIAOHU_NATIVE_DEPTH_ENLARGED=0` | the depth is not made as large as the output (`CS_DepthUpscale`; `light.rs`): a test's, to see who reads it |
| `XIAOHU_NATIVE_PC_RENDER_WATCH=<width>x<height>x<format>` | logs every call, in every frame, that writes a texture of this size and format of the card's |

## Its neighbours

| | |
|---|---|
| `system/window.rs` | the window; it hears how large the pictures are |
| `system/memory.rs`, `streamed.rs` | the game's memory; the renderer hears of memory before it goes back (`memory_goes`), and lends the engine's own allocator for the device's few structures |
| `system/files.rs`, `reads.rs` | reads into textures (`landing`, `landed`) |
| `system/ending.rs` | the end when the card is lost, with what is known of it (`crash.rs`) |
| `engine/textures.rs` | the engine's streaming of textures, which names them by handles (`handles.rs`) |
| `streamline.rs` | the same pictures by NVIDIA's Streamline; its functions' shapes are Xiaohu Native's own file (`crates/xiaohu-native-gpu/src/slfg/abi.rs`) |
| `generate.rs`, `dlssg.rs`, `fsr_generated.rs`, `screen_generated.rs` | `frame_generation`: pictures between the engine's frames, by DLSS or FSR ("Generated pictures") |
| `frames.rs` | which frame it is, how long one takes at least, what the log says about them |
| `pictures.rs` | pictures of the window for whoever asks |
| `libraries.rs` | what the game asks of the console's graphics libraries: the device, sizes of structures, the few that have a meaning here |
| `driver_profile.rs` | NVIDIA's profile for the program, read and never written: how much room there is for its shaders; how busy the card is |
| `src/panels/` | what of ours lies over a picture |

## Upscalers

`upscaler.rs` has the player's choice and the engine's questions about it, `dlss.rs` the engine's calls to its upscaler, which are answered in a
list of ours where they stand.

| Setting | Environment | What it does |
|---|---|---|
| `upscaler` | `XIAOHU_NATIVE_UPSCALER` | `dlss`, `fsr`, or `off` for the engine's own (then `XIAOHU_NATIVE_PC_SCALE` says how large it draws). Not set: DLSS where the card has it, else FSR where its library is there, else the engine's own. `XIAOHU_NATIVE_UPSCALER=off` loads nothing of NVIDIA's or AMD's at all |
| `upscaler_mode` | `XIAOHU_NATIVE_UPSCALER_SCALE` | how much of the output's width and height is drawn: `quality` (two thirds) if not set |
| `ray_reconstruction` | `XIAOHU_NATIVE_RR` | DLSS takes the noise out of traced light too (`rr.rs`): `off` if not set |
| `rr_preset` | `XIAOHU_NATIVE_RR_PRESET` | the model for that, a letter: the library's own choice if not set |
| `rr_raw` | `XIAOHU_NATIVE_RR_RAW` | from the next start, with that: the five programs behind the reflections in their raw forms (`render.raw.pack`: random numbers of its own for every pixel and frame, no ray left out), and the picture cleaned for the library (`rr/light.rs`): `off` if not set |
| `dlss_preset` | `XIAOHU_NATIVE_DLSS_PRESET` | DLSS's model, a letter (`e`, `k`, `j`, `m`, `l`): M if not set, K at full size (E or K on older cards via the launcher; see `XIAOHU_NATIVE_DLSS_MODEL_BY_CARD`) |
| `fsr4_int8` | `XIAOHU_NATIVE_FSR4_INT8` | from the next start: FSR with the player's `amd_fidelityfx_upscaler_dx12.dll` in `fsr4-int8` in the Xiaohu Native folder (`XIAOHU_NATIVE_HOME`, else `%LOCALAPPDATA%\xiaohu-native`), in a copy of AMD's folder, whichever of those below that is |
| `upscaler_sharpening` | `XIAOHU_NATIVE_SHARPENING` | how much the picture is sharpened after it (`sharpen.rs`), 0 to 1: 0.2 if not set. Nothing with the engine's own |
| `upscaler_sharpener` | `XIAOHU_NATIVE_SHARPENER` | with what after DLSS: `rcas` or `cas` |

The first two count while the game runs: once a choice has stood for 1.2 s and the world is there, the engine is asked for its frame reset, which makes its
targets anew; the log says `upscaler: from now on ...` when it did. `XIAOHU_NATIVE_DLSS_PATH`, or the folder `dlss` beside the program, has `nvngx_dlss.dll`. AMD's `amd_fidelityfx_loader_dx12.dll` and
`amd_fidelityfx_upscaler_dx12.dll` are taken from the first folder with both (`fsr_files.rs`): the one `XIAOHU_NATIVE_FSR_PATH` names, `fsr` beside the program, and `fsr` beside
`xiaohu-native.exe` (one folder above `native`). The log names
the folders it passed by, or, where there is none, all it looked in. AMD's library records with the older kind of barriers, so what it reads leaves home for
`SHADER_RESOURCE` and what it writes for `UNORDERED_ACCESS`, and all of it is at home again behind it. (With `XIAOHU_NATIVE_FSR_PATH` and `XIAOHU_NATIVE_D3D_DEBUG=1` a test has AMD's library do that
under Direct3D's debug layer: no complaint on an NVIDIA card. FSR 4, which wants a card of AMD's, was not tested so.) FSR sharpens by itself, with the same strength.

Ray Reconstruction wants `nvngx_dlssd.dll` beside `nvngx_dlss.dll`. The driver may have models of its own instead. If the
library has none and no folder has the file, the log and F1 say that it is missing. It needs the surfaces' colours, normals and roughness, how far mirrored light
went, and the camera; all of those are the engine's, found by the formats of its targets and by a few of its programs. What is not found is said once
(`Ray Reconstruction: a picture without it`). Up to eight such pictures in a row are the engine's own, stretched (`stretch.rs`); from the ninth on DLSS
makes them alone. That takes memory of its own, up to half a gigabyte at 3840x2160, which goes back once Ray Reconstruction has made every
picture for five seconds (or 300 pictures, if those are over sooner). It can be switched while the game runs, but the engine's own two
filters of mirrored light can only be left off if it is on at the start. With them goes what else keeps
the model from seeing the rays themselves (`raw_reflections` in `xiaohu-native-game`): light of earlier frames, rays of screen space, and one ray for four points. The
engine's own budget still says how many of the points get a ray, but its passes for reflections work on four times as many, and up to four times the rays
are traced where the budget allows it. The last of the engine's four presets has that grid by itself. What it costs is not measured.
In a run without ray tracing it rests, whatever is chosen: DLSS alone makes the pictures, the engine keeps its filters, the raw reflection programs are neither built nor loaded, and F1 says that ray tracing is off.
Once Ray Reconstruction is off, given up, DLSS is not the upscaler, or it made no picture for 300 frames, the filters and all of that are back from the next
frame on (`rr/filters.rs`; the log: `the engine's own filters of reflections are back`), but for the finer grid, which stays until the game ends: F1 says so.
What it does now stands beside its row in F1, with the reason if it does nothing (`rr::state`), and short behind the upscaler's name in F3: `+ RR`,
`+ RR (RESTART)` (switched on during play, so the engine's filters run too), `NO RR`.

What the model gets besides, each found by a program of the engine's and each by itself: what one of them lacks is said once, and the picture is made without it.

* **As much mirrored light as there is** (`rr/energy.rs`, `rr_energy.hlsl`): the engine presses bright samples together before it takes their mean. Its resolve
  without its filters writes them as they are, and their plain mean is brighter than the engine's picture. So right behind it each traced point's own sample is
  scaled by its weight in that mean. Only with the engine's filters off. The log: `mirrored light is as bright as the engine makes it`, or `may be too bright`
  and why.
* **Each point's own ray in glass and water** (`rr/own.rs`, `rr_own.hlsl`): the engine's resolves of those take bits of the ray's word for which of four points
  it went from. With a ray for each point they are 0, and three of four points get a neighbour's sample, so that what a window mirrors is blurred before the
  model sees it. Right behind them each point with a ray gets its own sample. Only with the engine's filters off. The log: `glass and water mirror by each
  point's own ray`, or `stays blurred` and why.
* **Glass** (`rr/glass.rs`, `rr_glass.hlsl`): where the engine lays glass over the picture, the guides say how the glass mirrors, how it is turned, how rough it
  is and how far its mirrored light went, in place of what lies behind it. The log: `knows of glass`.
* **How far mirrored light went** (`guides.hlsl`): with a ray for each pixel, one that left the scene counts as far away, and a point the engine left out for its
  budget takes the distance of a neighbour on the same surface. Without that both would move as the mirror itself does, and be smeared as the camera turns.
* **How mirrored light moves** (`rr/motion.rs`, `rr_motion.hlsl`): where the mirrored thing was in the picture before, from how far the light went and both
  cameras. DLSS gets that in place of the distance. Only with a camera that fits the picture exactly, and a picture of Ray Reconstruction right before.
* **How mirrored things move by themselves** (`rr/objects.rs`, `rr_objects.hlsl`): the ray's hit names an instance of the scene it was traced in; where that
  instance stood in the scene before is added to the above. The last four scenes are kept for it, on the card.
* **Water** (`rr/water.rs`, `rr_water.hlsl`): the same guides as for glass, for its surface. Glass before water goes over it. The log: `knows of water`.
* **Light under skin** (`rr/skin.rs`, `rr_skin.hlsl`): the engine lays its scattering over the lit picture in draws of their own. How bright the picture is
  is measured before the first and behind the last of them, and the difference goes to DLSS. `XIAOHU_NATIVE_RR_SSS_GUIDE=0` leaves it out. The log: `knows of skin`.
  Nobody has yet seen the game run with it.
* **Raw reflections** (`rr_raw`, "Beer RR", off by default; from NOTICE#05 and NOTICE#04). Five programs run in another form while the engine's filters are off
  (`rr::raw`): the three that begin rays take their two random numbers from a hash of the pixel and the frame in place of a table of 128 by 128 that repeats
  (`xiaohu-native-shader`, `emit/lower/raw_rays.rs`), the one that leaves rays out for the budget keeps all of them, and the one that says which points get a ray takes
  those that are certain in place of a moving pattern (`xiaohu-native-pack`, `build.rs`). They bind what the usual ones bind. `xiaohu-native.exe` makes them into
  `render.raw.pack` at the first start with both rows on, within seconds; `render.pack` stays. With them go twenty-one programs of the light
  (`emit/lower/raw_light.rs`). The engine's filters average its random places over many frames; without them the darkest corners and small shadows move by themselves,
  because a pixel draws from the same few places again and again. In the raw form the light's probes look at the 64 places of their tile one after another, sixteen
  in a round, and the table of random numbers moves on by some texels every eight frames, once each of its eight layers was read: nineteen programs get the count of
  the frames for that (`Source::Frames`), beside what the usual ones bind. For the same reason a corner is shaded by four cones a quarter of a turn apart where the
  engine traces one, and glossy light comes from the four probes around the pixel by their weights where it draws one of them. Without that file, or until the
  card's driver has made them, the usual
  ones run. The picture goes to DLSS without values no light has, and with a mask of lone bright points, or the engine's own mask, whose earlier frames count for
  little (`rr/light.rs`, `rr_light.hlsl`). The log: `knows of a clean picture`. More rays cost time; how much, and how it looks, is not measured here.

Not here, though Classic has it: the smudges of glass, and how many rays a point gets by how far away or rough it is.
Classic changes the engine's own programs for those as it translates them with Ray Reconstruction on. The pack is made without that, once for every player. For
the smudges the same converter would do it here too: with `XIAOHU_NATIVE_RR=1` 151 pixel programs come out otherwise (all pass the validator), and three replacements
of ours do not fit any more. So it takes a second, small pack for Ray Reconstruction, or every player's pack made anew; and the renderer would have to give
those programs a place to write to, which is nought now, and hand it to DLSS.

## Generated pictures

`frame_generation` (`XIAOHU_NATIVE_FRAME_GENERATION`) says how many there are to each of the engine's frames, `frame_generator` (`XIAOHU_NATIVE_FRAME_GENERATOR`) who makes
them. Both count while the game runs.

| | `dlss` | `fsr` | `xess` |
|---|---|---|---|
| Made by | `nvngx_dlssg.dll`, looked for where DLSS's libraries are (`dlssg.rs`) | `amd_fidelityfx_framegeneration_dx12.dll` beside AMD's other two, in the folder those are taken from (`fsr_generated.rs`) | `libxess_fg.dll` with `libxell.dll`: `XIAOHU_NATIVE_XESS_PATH`, `xess` beside the program or `xiaohu-native.exe`, or what `xiaohu-native get-xess` fetches (`xess.rs`) |
| Cards | those the driver offers it for | those AMD's library has a version for: the log's line `FSR: ready` names them | any the library takes; on those that are not Intel's it makes one picture |
| To a frame | as many as the driver says, at most 5 | 1 | as many as its swap chain says, at most 3 |

Not set, it is DLSS where that is offered, else FSR where its library is there. If one fails eight times in a row it is given up until the next start, with
the reason in the log; the other goes on only if none was named. A size a library refuses to begin with is not tried again, and the menu says so.

* Depth, movements and camera are gathered where the engine calls DLSS or FSR to make its picture as large as the screen; it does not matter which of the two. With
  `upscaler = off` the engine calls neither, so there is nothing to make pictures of: none are made, and the menu says why.
* The interface is laid over each picture afterwards and does not go through a generator. At 3840x2160 with `XIAOHU_NATIVE_UI_PLANE_4K=0` the engine draws it into the picture: there it does.
* The window shows them at even steps by a thread of ours, for both alike, unless Streamline makes DLSS's (`streamline.rs`). AMD's own swap chain and its pacing are not used.
* With `frame_generator = fsr` at the start Streamline is not begun: the window would be its own. Changed to that while Streamline runs, it counts from the next start.
* On a screen in HDR FSR is told that the picture is in PQ, up to 10000 nits.
* Intel's is another kind: a swap chain of its own that stands in place of the window's and makes the pictures at the present, and shows them at their times itself. So the
  window's buffers are made anew when it is chosen or left, which it can be at any time. It needs Intel's library for low latency (XeLL), and NVIDIA's Reflex rests as long. That
  library is told of the frames in Reflex's place, and holds a tick of the game back before it reads the pads: the line "XeLL: N sleeps before a tick" says for how long. It is
  only taken by name. Frame Warp stands aside and `sync_interval` does not count. With black
  beside the picture in the window it is told where the picture lies, and leaves the rest as it is.
* What DLSS's can be told beyond what it needs (`dlssg.rs`), each `=1`, all off, **none of it seen in the game yet**: `XIAOHU_NATIVE_FG_LIGHTER` has the library put
  its picture together in a lighter way, for the card's time; `XIAOHU_NATIVE_FG_SPARE` says when it is made that it never gets the interface nor a second picture
  without it, for the card's memory; `XIAOHU_NATIVE_FG_ALL_TOLD` says which movement means none and how far apart in depth two things are, as NVIDIA's own helper
  does; `XIAOHU_NATIVE_FG_ONE_AT_RESET` has one picture made and not all where there is
  no frame before, as nobody sees them (3x and more);
  `XIAOHU_NATIVE_FG_TIMES` has the log say every ten seconds how long the card took to it (`DLSS's pictures took the card ... ms a frame`). A library that
  refuses the first two is asked again without them.
* What the card's time under generated pictures could be better used by, each a switch of its own, all off, **none of it seen in the game yet**:
  `XIAOHU_NATIVE_PC_PARTS=fg_pass,fg_show,fg_sleeps,fg_own_waits,nothing:40` says in one run what the
  library's work, the showing, and the next two cost or save (the picture is not right meanwhile).
  `XIAOHU_NATIVE_FG_OWN_WAITS=1` has the engine's queue wait only for the
  pictures that are written; `XIAOHU_NATIVE_FG_SLEEPS=1` has the thread
  that shows them sleep where it else keeps a processor busy;
  `XIAOHU_NATIVE_LEAD_PICTURES=1` tells the tick's wait
  (`lead.rs`) of the time our pictures take the card, `XIAOHU_NATIVE_LEAD_EARLY=<0 to 5>` (ms; 0.3) how much earlier than needed a frame may come,
  `XIAOHU_NATIVE_LEAD_GROWS=1` has that wait give way as fast as it comes back,
  `XIAOHU_NATIVE_LEAD=depth` is another rule for it (`lead_depth.rs`): so much work lies in front of the card that it always has some, up to
  `XIAOHU_NATIVE_LEAD_DEPTH=<0.6 to 2>` times a frame's time (1.15).
  `XIAOHU_NATIVE_FG_FIT_SCREEN=1` (untried) has no more pictures made to a frame than the screen has refreshes for it, one at the least. With
  `XIAOHU_NATIVE_FG_TIMES=1` the log also has the card's time for the copies, the pictures and each picture's way into the window, and how long the engine's thread
  hands a frame over. (Making the pictures on a queue for programs, beside the engine's next frame,
  was tried on 28 Dec 2026 and went again: the pass took 2.3 ms there in the place of 1.5, and a frame 0.7 ms longer. The window's queue without precedence, the
  same day, won nothing.)
* `XIAOHU_NATIVE_FG_RECT=<top>,<bottom>` (pixels, or `%` of the height) has FSR make only what is between those rows, for a picture with bars.
* FSR gets each frame's depth as the camera of the frame before saw it (`shaders/earlier_depth.hlsl`). It takes a place to have been as far away in the last frame as
  in this one. The road that comes out from under a car driving on is nearer than the car by then, so for FSR it had been before the car, and the car's back was drawn on
  it a second time. What stands still was where the two cameras say; what moved otherwise by its movement keeps its depth. Without a camera before it, it is the frame's own.
  A shadow under a car lies on the road, whose movement it has, but goes with the car: FSR drew it again behind the car, with the exhausts over it. So where the picture
  before does not fit a standing place by its movement, and does by the movement of what drives above it (up to a fifth of the picture), the place gets that one. For
  this the last picture is kept (8 MB at 1920x1080).
* Frame Warp stands aside while FSR makes them.

Tested for FSR: what the library is given, and, where `XIAOHU_NATIVE_FSR_PATH` names a folder with it, that AMD's library puts a square that moves in the middle of its way and draws no
second car on the road under one, and (`XIAOHU_NATIVE_DLSSG=fsr`) that a window nobody sees gets its pictures between ours. That was on an NVIDIA card, not in HDR.

Tested for XeSS, with Intel's files of SDK 3.0.2 (`XIAOHU_NATIVE_DLSSG=xess`, `XIAOHU_NATIVE_XESS_PATH`), on an NVIDIA card: that a window nobody sees gets a picture to each of ours but the
first after a pause, with black beside it too, that it can be chosen and left, and that Windows' debug layer has nothing to say. Not in HDR, and not on Intel's or AMD's cards.

## What Classic brought to it

Four things of Classic's (`crates/xiaohu-gpu`, `crates/xiaohu-hle` beside this folder), each behind a switch of its own. **None of them has been seen in the
game here yet.**

* **The frame limit by the screen** (`settings/by_screen.rs`, `outputrate.rs`; on, `XIAOHU_NATIVE_FRAME_RATE_BY_SCREEN=0` turns it off, `=old`
  restores the 4.1.0 cap of 30 below 75 Hz and at most 60 from 75 Hz on, `=120` lets it go up to 120). Where nobody chose a number, from 60 Hz on the limit is the screen's rate divided by
  the pictures to a frame, clamped to 30..60 (60 Hz: 60 without frame generation, 30 with 2x; 144 Hz: 60 without and with 2x, 48 with 3x). Above 60 people turn on foot too fast without
  `XIAOHU_NATIVE_OVER_60=1` (`PC_SYSTEM.md`), which lets the limit go up to 120 as well.
  A choice in the menu, the file or `XIAOHU_NATIVE_FRAME_RATE` is never touched, and a Steam Deck keeps 30. The log says at the start
  `frame rate limit at the start: ...` with the reason, and a line when it follows the screen or frame generation later.
* **Our own frame maker** (`mvfg.rs`; `frame_generator = mvfg`, or by itself on a card that gets none from its own maker: an RTX without DLSS's generation from 3x on, and
  without AMD's library at 2x too, and a Radeon that has FSR's upscaler and not its frame generation. (Without DLSS or FSR as the upscaler nobody makes any: the engine's own says nothing
  of movement.) If it fails for good, whoever else can goes on. Whoever is named by the player does it if he makes any here. The menu and the log say who and why. `XIAOHU_NATIVE_FG_BY_COUNT=0`: as before
  4.0.2): one to five pictures to a frame from the engine's movements and depth, on
  every card and without a library. It takes the way of DLSS and FSR through `screen_generated.rs`. The finer form of its passes makes them (`XIAOHU_NATIVE_MVFG_FINE=0`: the plain one),
  `XIAOHU_NATIVE_MVFG_FEWER_PASSES=1` makes a picture in 6 passes in the place of 16 (the same picture), `XIAOHU_NATIVE_MVFG_OFF=<names>` leaves rules out.
  `XIAOHU_NATIVE_MVFG_MENDS=1` (or some of `band`, `chance`, `smear`, `tried`, `dark`, `light`, with commas between; off) mends the strip across the road before the line where the
  newer frame ends, single unmoved pixels, dark dashes and bites at the outline of a running person, and a shadow that goes with the road by night.
  `light`: beside and behind a car at speed its shadow, the glow of lamps and a flash of the exhaust are not torn (best with `band` and `dark`).
  `arm`, by its name alone (`1,arm`): a limb that the next frame hides in part is not cut along that frame's outline (one pass a frame and 4 bytes a drawn pixel more).
  `XIAOHU_NATIVE_MVFG_SHOTS=<n>` writes what it makes into the folder of `XIAOHU_NATIVE_CAPTURE` (every n frames, four times): other pictures of a run never
  show a generated one. At
  3840x2160 the interface is in the picture and is carried along, as with the others.
* **Cuts and gaps**: behind a cut of the camera the game does not name, and behind a gap of 100 ms or three usual frames, our own maker makes nothing between
  the two frames (`generate.rs`, `Resets`; `XIAOHU_NATIVE_FG_RESETS=1`: the libraries neither, `0`: nobody). The log counts such frames every ten seconds.
* **Icons that hang on the world** (`world_icons.rs`, `screen_moved.rs`; off, `XIAOHU_NATIVE_FG_WORLD_ICONS=1`): the small pieces of the interface that moved
  since the frame before are drawn where they were on their way in generated pictures. For DLSS, FSR and ours, where the interface is a picture of its own.
  Streamline, where it is chosen, and Intel lay the interface over their pictures themselves: there it does nothing.
  `XIAOHU_NATIVE_FG_WORLD_ICONS_TEST=1` lays twelve round marks into the world, to look at. With a folder in the place of 1 the icons go with the world for
  150 frames and not for 150, by turns, and the folder gets `icons.csv` (where the marks were, what the card found) and some generated pictures
  (`world_icons_seen.rs`).
* **Quicker controls** (`hold.rs`, `hold/`; off, `quicker_controls`, `XIAOHU_NATIVE_QUICKER_CONTROLS=1`): while we make pictures, a tick waits until the card's queue has drained to a
  target, on every card; where the frame limit binds (2x, past the screen's refresh) it is kept in step with the flips (`XIAOHU_NATIVE_LIMIT_AT_TICK=0`: not). It
  stands in the place of `lead.rs`, never beside it. **Anti-Lag 2** (`antilag.rs`; off, `XIAOHU_NATIVE_ANTILAG2=1`) is AMD's own; while it is on, this holds no
  tick. The figures in the log have `tick hold: ...` and `limit at the tick: ...`, and why a tick was the game's own (`hold/guard.rs`: cutscenes, menus, loads,
  other cameras, fades, and half a second behind the long ones).
* **Neural forecast** (`hold/forecast.rs`, `net.rs`, `learns.rs`; off, `neural_forecast`, `XIAOHU_NATIVE_NEURAL_FORECAST=1`; only with Quicker controls): a network
  of 14,382 weights (`forecast.bin`, 17 KB, Classic's file) says from the last frames when the card will be done with the frame of the coming tick. The tick goes by
  it only while it was nearer over the last frames (128 to 256) than the rule's sum, and no more uneven. Its weights were taught before, outside the game, on
  traces of Classic on one PC, and do not change; only a last layer of five weights learns how far it is off here, in memory, and forgets it at every load,
  cutscene and menu. Nothing is saved or sent. How it is made and checked: `tools/neural/forecast.md`. What it adds in this program is not measured yet; the log
  has how far both were off and for how many ticks it was used.

Both can be turned on and off while the game runs, to be held against each other in one run.

The programs of the second and third are `shaders/mvfg*.hlsl`, `world_icons.hlsl` and `screen.hlsl` with `MOVED`; `native/tools/frame-shaders/build.ps1` makes the
`.dxil` files of them, and with `-Check` says whether those in the tree are what the sources make.

## Frame Warp

`warp.rs`, for `frame_warp = on` (`XIAOHU_NATIVE_FRAME_WARP=1`), on cards that have DLSS. Right before a picture is shown it is turned to where the camera looks by
then. The player's own `nvngx_latewarp.dll`, version 310, does it; it is looked for where DLSS's libraries are.

* Whether the player looks through the camera is known from the game's own look function, whoever turns it: `mouselook.rs` watches it, or TrueKeys tells. While
  nobody looks nothing is turned.
* What the mouse and the right stick said after the engine read its camera comes from `xiaohu-native-input`'s `aim.rs`; `warp/foretell.rs` makes an angle of it. By
  how much a count of the mouse turns the camera is checked against the camera itself, and until that is known nothing is turned. The stick is read once a
  frame, while a frame's camera is noted as its lists are written, so between two cameras there are none, one or two readings: the stick's mean is over the
  time that was read. (Taken over the time between cameras, the turn jumped between nothing and all of it from picture to picture: up to a degree.)
* `frame_warp_reach` (`XIAOHU_NATIVE_FRAME_WARP_MAX_DEG`) is the most a picture is turned, 1.9 degrees if not set: from 2 on NVIDIA's library works another way, which can
  leave holes.
* `warp_edges.hlsl` lays 96 mirrored pixels around the picture, so that the strip a turn brings into view shows something.
* The interface and the panels are laid over it afterwards and stay where they are. At 3840x2160 with `XIAOHU_NATIVE_UI_PLANE_4K=0` the engine draws its interface into the picture: there it turns too.
* With DLSS frame generation the engine's picture is turned before the others are made from it, only about the eye, and `warp_field.hlsl` writes for DLSS where
  everything went. If DLSS refuses that, pictures of that size are not turned any more. Streamline is told the same. With FSR's nothing is turned.
  On an RTX 20 or 30 an add-on makes DLSS's pictures: it is not told (with one of them the pictures were full of squares), and with Streamline nothing is turned there.

`XIAOHU_NATIVE_FRAME_WARP_...`, for trying: `WITH_FG=0` (not with generated pictures), `FG_FIELD=0` (DLSS is not told; `1`: on an RTX 20 or 30 too), `EDGE_PAD=<0 to 256>`, `ORBIT` and `PITCH` (the
camera behind a person moves as it turns), `INPUT_DELAY_MS`, `TRACE=1` (every turn in the log). The log says `Frame Warp: turns the pictures now` at the
first one, and with the figures how many there were and how it stands. Nobody has yet seen the game run with it.

## Not done yet

* XeSS as the upscaler. Its frame generation is there; in the game it has been tried on one NVIDIA card (2x, no HDR), and on none of AMD's or Intel's.
* Frame generation through Streamline has not been seen in the game yet.
* HDR and Reflex are there, but only their parts are tested: nobody has yet seen the game run with them.
* What Xiaohu Native tells Ray Reconstruction besides: smudges of glass, colours before what is seen through.
* HDR on a screen that has it: only the shader is tested, and the engine is told that there is none.
