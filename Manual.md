<div class="top" id="Top">
<span id="Fibers"></span><h1 class="top">Fibers</h1>


<p>This manual is for Fibers (version 1.3.0, updated
29 May 2023)
</p>
<p>Copyright 2016 Andy Wingo<br/>
Copyright 2021 Maxime Devos<br/>
Copyright 2022,2023 Aleix Conchillo Flaqué
</p>
<blockquote>
<p>Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
</p></blockquote>



<ul class="section-toc">
<li><a href="#Introduction" accesskey="1">Introduction</a></li>
<li><a href="#Reference" accesskey="2">API reference</a></li>
<li><a href="#Pitfalls" accesskey="3">Pitfalls</a></li>
<li><a href="#Examples" accesskey="4">Examples</a></li>
<li><a href="#Status" accesskey="5">Project status</a></li>
</ul>
<hr>
<div class="chapter" id="Introduction">
<div class="header">
<p>
Next: <a href="#Reference" accesskey="n" rel="next">API reference</a>, Previous: <a href="#Top" accesskey="p" rel="prev">Fibers</a>, Up: <a href="#Top" accesskey="u" rel="up">Fibers</a> &nbsp; </p>
</div>
<span id="Introduction-1"></span><h2 class="chapter">1 Introduction</h2>

<p>Fibers is a facility for lightweight concurrency in Guile.
</p>

<ul class="section-toc">
<li><a href="#Context" accesskey="1">A brief history of language facilities for concurrency</a></li>
<li><a href="#Design" accesskey="2">Fibers design</a></li>
<li><a href="#Parallelism" accesskey="3">Parallelism</a></li>
</ul>
<hr>
<div class="section" id="Context">
<div class="header">
<p>
Next: <a href="#Design" accesskey="n" rel="next">Fibers design</a>, Up: <a href="#Introduction" accesskey="u" rel="up">Introduction</a> &nbsp; </p>
</div>
<span id="A-brief-history-of-language-facilities-for-concurrency"></span><h3 class="section">1.1 A brief history of language facilities for concurrency</h3>

<p>Modern machines have the raw capability to serve hundreds of thousands
of simultaneous long-lived connections, but it&rsquo;s often hard to manage
this at the software level.  Fibers tries to solve this problem in a
nice way.  Before discussing the approach taken in Fibers, it&rsquo;s worth
spending some time on history to see how we got here.
</p>
<p>One of the most dominant patterns for concurrency these days is
&ldquo;callbacks&rdquo;, notably in the Twisted library for Python and the
Node.js run-time for JavaScript.  The basic observation in the
callback approach to concurrency is that the efficient way to handle
tens of thousands of connections at once is with low-level operating
system facilities like <code>poll</code>, <code>epoll</code> or <code>kqueue</code>.  By
default, Fibers will try to use the native events system facility
implementation (e.g. <code>epoll</code> on Linux systems) but
<code>libevent</code> is also supported for portability reasons.  You add
all of the file descriptors that you are interested in to a &ldquo;poll
set&rdquo; and then ask the operating system which ones are readable or
writable, as appropriate.  Once the operating system says &ldquo;yes, file
descriptor 7145 is readable&rdquo;, you can do something with that socket;
but what?  With callbacks, the answer is &ldquo;call a user-supplied
closure&rdquo;: a callback, representing the continuation of the
computation on that socket.
</p>
<p>Building a network service with a callback-oriented concurrency system
means breaking the program into little chunks that can run without
blocking.  Wherever a program could block, instead of just continuing
the program, you register a callback.  Unfortunately this requirement
permeates the program, from top to bottom: you always pay the mental
cost of inverting your program&rsquo;s control flow by turning it into
callbacks, and you always incur run-time cost of closure creation,
even when the particular I/O could proceed without blocking.  It&rsquo;s a
somewhat galling requirement, given that this contortion is required
of the programmer, but could be done by the compiler.  We Schemers
demand better abstractions than manual, obligatory
continuation-passing-style conversion.
</p>
<p>Callback-based systems also encourage unstructured concurrency, as in
practice callbacks are not the only path for data and control flow in
a system: usually there is mutable global state as well.  Without
strong patterns and conventions, callback-based systems often exhibit
bugs caused by concurrent reads and writes to global state.
</p>
<p>Some of the problems of callbacks can be mitigated by using
&ldquo;promises&rdquo; or other library-level abstractions; if you&rsquo;re a Haskell
person, you can think of this as lifting all possibly-blocking
operations into a monad.  If you&rsquo;re not a Haskeller, that&rsquo;s cool,
neither am I!  But if your typey spidey senses are tingling, it&rsquo;s for
good reason: with promises, your whole program has to be transformed
to return promises-for-values instead of values anywhere it would
block.
</p>
<p>An obvious solution to the control-flow problem of callbacks is to use
threads.  In the most generic sense, a thread is a language feature
which denotes an independent computation.  Threads are created by
other threads, but fork off and run independently instead of returning
to their caller.  In a system with threads, there is implicitly a
scheduler somewhere that multiplexes the threads so that when one
suspends, another can run.
</p>
<p>In practice, the concept of threads is often conflated with a
particular implementation, <em>kernel threads</em>.  Kernel threads are
very low-level abstractions that are provided by the operating system.
The nice thing about kernel threads is that they can use any CPU that
is the kernel knows about.  That&rsquo;s an important factor in today&rsquo;s
computing landscape, where Moore&rsquo;s law seems to be giving us more
cores instead of more gigahertz.
</p>
<p>However, as a building block for a highly concurrent system, kernel
threads have a few important problems.
</p>
<p>One is that kernel threads simply aren&rsquo;t designed to be allocated in
huge numbers, and instead are more optimized to run in a
one-per-CPU-core fashion.  Their memory usage is relatively high for
what should be a lightweight abstraction: some 10 kilobytes at least
and often some megabytes, in the form of the thread&rsquo;s stack.  There
are ongoing efforts to reduce this for some systems but we cannot
expect wide deployment in the next 5 years, if ever.  Even in the best
case, a hundred thousand kernel threads will take at least a gigabyte
of memory, which seems a bit excessive for book-keeping overhead.
</p>
<p>Kernel threads can be a bit irritating to schedule, too: when one
thread suspends, it&rsquo;s for a reason, and it can be that user-space
knows a good next thread that should run.  However because kernel
threads are scheduled in the kernel, it&rsquo;s rarely possible for the
kernel to make informed decisions.  There are some &ldquo;user-mode
scheduling&rdquo; facilities that are in development for some systems, but
again only for some systems.
</p>
<p>The other significant problem is that building non-crashy systems on
top of kernel threads is hard to do, not to mention &ldquo;correct&rdquo;
systems.  It&rsquo;s an embarrassing situation.  For one thing, the
low-level synchronization primitives that are typically provided with
kernel threads, mutexes and condition variables, are not composable.
Also, as with callback-oriented concurrency, one thread can silently
corrupt another via unstructured mutation of shared state.  It&rsquo;s worse
with kernel threads, though: a kernel thread can be interrupted at any
point, not just at I/O.  And though callback-oriented systems can
theoretically operate on multiple CPUs at once, in practice they
don&rsquo;t.  This restriction is sometimes touted as a benefit by
proponents of callback-oriented systems, because in such a system, the
callback invocations have a single, sequential order.  With multiple
CPUs, this is not the case, as multiple threads can run at the same
time, in parallel.
</p>
<p>Kernel threads can work.  The Java virtual machine does at least
manage to prevent low-level memory corruption and to do so with high
performance, but still, even Java-based systems that aim for maximum
concurrency avoid using a thread per connection because threads use
too much memory.
</p>
<p>In this context it&rsquo;s no wonder that there&rsquo;s a third strain of
concurrency: shared-nothing message-passing systems like Erlang.
Erlang isolates each thread (called <em>processes</em> in the Erlang
world), giving each it its own heap and &ldquo;mailbox&rdquo;.  Processes can
spawn other processes, and the concurrency primitive is
message-passing.  A process that tries receive a message from an empty
mailbox will &ldquo;block&rdquo;, from its perspective.  In the meantime the
system will run other processes.  Message sends never block, oddly;
instead, sending to a process with many messages pending makes it more
likely that Erlang will pre-empt the sending process.  It&rsquo;s a strange
trade off, but it makes sense when you realize that Erlang was designed
for network transparency: the same message send/receive interface can
be used to send messages to processes on remote machines as well.
</p>
<p>No network is truly transparent, however.  At the most basic level,
the performance of network sends should be much slower than local
sends.  Whereas a message sent to a remote process has to be written
out byte-by-byte over the network, there is no need to copy immutable
data within the same address space.  The complexity of a remote
message send is O(n) in the size of the message, whereas a local
immutable send is O(1).  This suggests that hiding the different
complexities behind one operator is the wrong thing to do.  And
indeed, given byte read and write operators over sockets, it&rsquo;s
possible to implement remote message send and receive as a process
that serializes and parses messages between a channel and a byte sink
or source.  In this way we get cheap local channels, and network shims
are under the programmer&rsquo;s control.  This is the approach that the Go
language takes, and is the one we use in Fibers.
</p>
<p>Structuring a concurrent program as separate threads that communicate
over channels is an old idea that goes back to Tony Hoare&rsquo;s work on
&ldquo;Communicating Sequential Processes&rdquo; (CSP).  CSP is an elegant tower
of mathematical abstraction whose layers form a pattern language for
building concurrent systems that you can still reason about.
Interestingly, it does so without any concept of time at all, instead
representing a thread&rsquo;s behavior as a <em>trace</em> of instantaneous
events.  Threads themselves are like functions that unfold over the
possible events to produce the actual event trace seen at run-time.
</p>
<p>This view of events as instantaneous happenings extends to
communication as well.  In CSP, one communication between two threads
is modelled as an instantaneous event, partitioning the traces of the
two threads into &ldquo;before&rdquo; and &ldquo;after&rdquo; segments.
</p>
<p>Practically speaking, this has ramifications in the Go language, which
was heavily inspired by CSP.  You might think that a channel is just a
an asynchronous queue that blocks when writing to a full queue, or
when reading from an empty queue.  That&rsquo;s a bit closer to the Erlang
conception of how things should work, though as we mentioned, Erlang
simply slows down writes to full mailboxes rather than blocking them
entirely.  However, that&rsquo;s not what Go and other systems in the CSP
family do; sending a message on a channel will block until there is a
receiver available, and vice versa.  The threads are said to
&ldquo;rendezvous&rdquo; at the event.
</p>
<p>Unbuffered channels have the interesting property that you can
<code>select</code> between sending a message on channel <var>a</var> or channel
<var>b</var>, and in the end only one message will be sent; nothing happens
until there is a receiver ready to take the message.  In this way
messages are really owned by threads and never by the channels
themselves.  You can of course add buffering if you like, simply by
making a thread that waits on either sends or receives on a channel,
and which buffers sends and makes them available to receives.  It&rsquo;s
also possible to add explicit support for buffered channels, as Go
does, which can reduce the number of context switches as there is no
explicit buffer thread.
</p>
<p>Whether to buffer or not to buffer is a tricky choice.  It&rsquo;s possible
to implement singly-buffered channels in a system like Erlang via an
explicit send/acknowledge protocol, though it seems difficult to
implement completely unbuffered channels.  As we mentioned, it&rsquo;s
possible to add buffering to an unbuffered system by the introduction
of explicit buffer threads.  In the end though in Fibers we follow
CSP&rsquo;s lead so that we can implement the nice <code>select</code> behavior
that we mentioned above.
</p>
<p>As a final point, <code>select</code> is OK but is not a great language
abstraction.  Say you call a function and it returns some kind of
asynchronous result which you then have to <code>select</code> on.  It could
return this result as a channel, and that would be fine: you can add
that channel to the other channels in your <code>select</code> set and you
are good.  However, what if what the function does is receive a
message on a channel, then do something with the message?  In that
case the function should return a channel, plus a continuation (as a
closure or something).  If <code>select</code> results in a message being
received over that channel, then we call the continuation on the
message.  Fine.  But, what if the function itself wanted to
<code>select</code> over some channels?  It could return multiple channels
and continuations, but that becomes unwieldy.
</p>
<p>What we need is an abstraction over asynchronous operations, and that
is the main idea of a CSP-derived system called &ldquo;Concurrent ML&rdquo;
(CML).  Originally implemented as a library on top of Standard ML of
New Jersey by John Reppy, CML provides this abstraction, which in
Fibers is called an <em>operation</em><a id="DOCF1" href="#FOOT1"><sup>1</sup></a>.  Calling
<code>send-operation</code> on a channel returns an operation, which is just
a value.  Operations are like closures in a way; a closure wraps up
code in its environment, which can be later called many times or not
at all.  Operations likewise can be <em>performed</em><a id="DOCF2" href="#FOOT2"><sup>2</sup></a> many times or not at all; performing an operation
is like calling a function.  The interesting part is that you can
compose operations via the <code>wrap-operation</code> and
<code>choice-operation</code> combinators.  The former lets you bundle up an
operation and a continuation.  The latter lets you construct an
operation that chooses over a number of operations.  Calling
<code>perform-operation</code> on a choice operation will perform one and
only one of the choices.  Performing an operation will call its
<code>wrap-operation</code> continuation on the resulting values.
</p>
<p>While it&rsquo;s possible to implement Concurrent ML in terms of Go&rsquo;s
channels and baked-in <code>select</code> statement, it&rsquo;s more expressive to
do it the other way around, as that also lets us implement other
operations types besides channel send and receive, for example
timeouts and condition variables.
</p>
<hr>
</div>
<div class="section" id="Design">
<div class="header">
<p>
Next: <a href="#Parallelism" accesskey="n" rel="next">Parallelism</a>, Previous: <a href="#Context" accesskey="p" rel="prev">A brief history of language facilities for concurrency</a>, Up: <a href="#Introduction" accesskey="u" rel="up">Introduction</a> &nbsp; </p>
</div>
<span id="Fibers-design"></span><h3 class="section">1.2 Fibers design</h3>

<p>In Fibers, the unit of computation is the <em>fiber</em>, a lightweight
thread managed by Guile.  A fiber communicates with the outside world
via normal Guile ports: <code>get-bytevector</code>, <code>put-string</code>, and
all that.  Within a single Guile process fibers communicate by sending
and receiving Scheme values over <em>channels</em>.
</p>
<p>Whenever a fiber tries to read but no data is available, or tries to
write but no data can be written, Guile will suspend the fiber and
arrange for it to be resumed when the port or channel operation can
proceed.  In the meantime, Guile will run other fibers.  When no fiber
is runnable, Guile will use efficient system facilities to sleep until
input or output can proceed.
</p>
<p>When a fiber would block, it suspends to the scheduler from the
current thread.  The scheduler will arrange to re-start the fiber when
the port or channel becomes readable or writable, as appropriate.  For
ports, the scheduler adds the file descriptor associated with the port
as a pending event.  In either case, the scheduler remembers which
fibers are waiting and for what, so that the user can inspect the
state of their system.
</p>
<p>Currently in Fibers there is no ambient scheduler running; an error is
signalled if a user calls <code>spawn-fiber</code> while not inside a
<code>run-fibers</code> invocation.  However it is possible to communicate
with fibers via channels or other Concurrent ML-like operations, even
outside of a <code>run-fibers</code> invocation.  If an operation would
block, it suspends the entire kernel thread until the operation can
proceed.
</p>
<p>On the Scheme level, a fiber is a delimited continuation.  When a
scheduler runs a fiber, it does so within a prompt; when the fiber
suspends, it suspends to the prompt.  The scheduler saves the
resulting continuation as part of the fiber&rsquo;s state.  In this way the
per-fiber computational state overhead is just the size of the pending
stack frames of the fiber, which can be just a handful of words.
</p>
<p>By default, Fibers takes advantage of all available cores on your
system.  See <a href="#Parallelism">Parallelism</a>, for full details.
</p>
<p>Ports are how fibers communicate with the world; channels are how
fibers communicate with each other.  Channels are meeting places
between fibers, or between threads.  A fiber or thread that goes to
send a message over a channel will block until there is a fiber or
thread ready to receive the message, and vice versa.  Once both
parties are ready, the message is exchanged and both parties resume.
There can be multiple fibers and threads waiting to read and write on
a channel, allowing channels to express not only pipelines but also
common concurrency patterns such as fan-in and fan-out.
</p>
<p>Unlike Erlang channels, channels in Fibers are purely local and do not
attempt to provide the illusion of network transparency.  This does
have the positive advantage that we are able to provide better
backpressure support than Erlang, blocking when no receiver is
available to handle a message instead of letting the sender keep
sending many messages.
</p>
<p>To avoid starvation, a fiber can only run once within a &ldquo;turn&rdquo;.
Each turn starts with a poll on file descriptors of interest and marks
the associated fibers as runnable.  If no fiber is runnable at the
start of the poll, the poll call will ask the kernel to wait for a
runnable descriptor.  Otherwise the poll call will still check for
runnable file descriptors, but also ask the kernel to return
immediately.  There is an additional FD added to the poll set that is
used to interrupt a blocking poll, for example if a fiber becomes
runnable due to I/O on a channel from a separate kernel thread while
the first scheduler was still polling.
</p>
<p>If a fiber runs for too long (by default, 10 milliseconds), it will be
<em>preempted</em>: interrupted and rescheduled for the next turn.  The
preemption frequency can be tuned by the user or turned off for a
fully cooperative scheduling model.
</p>
<p>To enable expressive cross-kernel-thread communications, channel sends
and receives are atomic and thread-safe.
</p>
<hr>
</div>
<div class="section" id="Parallelism">
<div class="header">
<p>
Previous: <a href="#Design" accesskey="p" rel="prev">Fibers design</a>, Up: <a href="#Introduction" accesskey="u" rel="up">Introduction</a> &nbsp; </p>
</div>
<span id="Parallelism-1"></span><h3 class="section">1.3 Parallelism</h3>

<p>By default, Fibers will take advantage of all CPU cores available to
it.  The degree of parallelism is controlled by the
<code>#:parallelism</code> keyword argument to <code>run-fibers</code>, which
defaults to <code>(current-processor-count)</code>.
See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Threads">Threads</a> in <cite>Guile Reference Manual</cite>, for more
information on <code>current-processor-count</code>.  Pass a different
argument to <code>#:parallelism</code> to choose a different degree of
parallelism, for example <code>1</code> for single-threaded operation.  To
allocate specific cores to a Guile process, use the <code>taskset</code>
command-line utility.
</p>
<p>A newly spawned fiber will be scheduled on the kernel thread in which
it was created, unless <code>#:parallel? #t</code> was passed to the
<code>spawn-fiber</code> invocation, in which case its initial kernel thread
will be selected at random.  In this way the default is to preserve
locality of memory access and minimize cross-thread coordination.
</p>
<p>Additionally, after a scheduler has exhausted its run queue for the
current turn, if it has nothing scheduled for the next turn it will
try to steal work from other schedulers.  This <em>work stealing</em>
allows a set of parallel schedulers to automatically rebalance and
burn through the current global run queue as fast as possible.
</p>
<p>After processing its current run queue, possibly including stolen work
if its next run queue was empty, a scheduler will then ask the
operating system for any file descriptors that have pending activity.
The scheduler puts a time limit on this sleep phase if there are
pending timeouts, but otherwise the sleep will only wake up when a
file descriptor becomes readable or writable, or if another thread
wakes up the scheduler.  Schedulers that are sleeping do not
participate in work stealing.  For this reason there is another source
of work rebalancing in Fibers, <em>work sharing</em>.  As mentioned
above, to schedule a fiber on a random remote scheduler, use
<code>spawn-fiber</code> with the <code>#:parallel? #t</code> keyword argument.
</p>
<p>The specifics of the scheduling algorithm may change, and it may be
that there is no global &ldquo;best scheduler&rdquo;.  We look forward to
experimenting and finding not only a good default algorithm, but also
a library that you can use to find your own local maximum in the
scheduling space.
</p>
<p>As far as performance goes, we have found that computationally
intensive tasks parallelize rather well.  Expect near-linear speedup
as you make more cores available to fibers.
</p>
<p>On the other hand, although allocation rate improves with additional
cores, it currently does not scale linearly, and works best when all
cores are on the same NUMA node.  This is due to details about how
Guile manages its memory.
</p>
<p>In general there may be many bottlenecks that originate in Guile,
Fibers, and in your application, and these bottlenecks constrain the
ability of an application to scale linearly.
</p>
<p>Probably the best way to know if Fibers scales appropriately for your
use case is to make some experiments.  To restrict the set of cores
available to Guile, run Guile from within <code>taskset -c</code>.  See
<code>taskset</code>&rsquo;s manual page.  For machines with multiple sockets you
will probably want to use <code>numactl --membind</code> as well.  Then to
test scalability on your machine, run <code>./env guile
tests/speedup.scm</code> from within your Fibers build directory, or
benchmark your application directly.  In time we should be able to
develop some diagnostic facilities to help the Fibers user determine
where a scaling bottleneck is in their application.
</p>
<hr>
</div>
</div>
<div class="chapter" id="Reference">
<div class="header">
<p>
Next: <a href="#Pitfalls" accesskey="n" rel="next">Pitfalls</a>, Previous: <a href="#Introduction" accesskey="p" rel="prev">Introduction</a>, Up: <a href="#Top" accesskey="u" rel="up">Fibers</a> &nbsp; </p>
</div>
<span id="API-reference"></span><h2 class="chapter">2 API reference</h2>

<p>Fibers is a library built on Guile.  It consists of a public
interface, base support for asynchronous operations, implementations
of operations for channels and timers, and an internals interface.
</p>

<ul class="section-toc">
<li><a href="#Using-Fibers" accesskey="1">Using Fibers</a></li>
<li><a href="#Operations" accesskey="2">Operations</a></li>
<li><a href="#Channels" accesskey="3">Channels</a></li>
<li><a href="#Timers" accesskey="4">Timers</a></li>
<li><a href="#Conditions" accesskey="5">Conditions</a></li>
<li><a href="#Port-Readiness" accesskey="6">Port Readiness</a></li>
<li><a href="#REPL-Commands" accesskey="7">REPL Commands</a></li>
<li><a href="#Schedulers-and-Tasks" accesskey="8">Schedulers and Tasks</a></li>
</ul>
<hr>
<div class="section" id="Using-Fibers">
<div class="header">
<p>
Next: <a href="#Operations" accesskey="n" rel="next">Operations</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Using-Fibers-1"></span><h3 class="section">2.1 Using Fibers</h3>

<p>The public interface of fibers right now is quite minimal.  To use it,
import the <code>(fibers)</code> module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers))
</pre></div>

<p>To create a new fibers scheduler and run it in the current Guile
thread, use <code>run-fibers</code>.
</p>
<dl class="def">
<dt id="index-run_002dfibers"><span class="category">Function: </span><span><strong>run-fibers</strong> <em>[init-thunk=<code>#f</code>]        [#:install-suspendable-ports?=<code>#t</code>]        [#:scheduler=<code>#f</code>]        [#:parallelism=<code>(current-processor-count)</code>]        [#:cpus=<code>(getaffinity 0)</code>]        [#:hz=<code>100</code>] [#:drain?=<code>#f</code>]</em><a href='#index-run_002dfibers' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Run <var>init-thunk</var> within a fiber in a fresh scheduler, blocking
until <var>init-thunk</var> returns.  Return the value(s) returned by the
call to <var>init-thunk</var>.
</p>
<p>For example:
</p><div class="example">
<pre class="example">(run-fibers (lambda () 1))
&rArr; 1

(run-fibers
 (lambda ()
   (spawn-fiber (lambda () (display &quot;hey!\n&quot;))))
 #:drain? #t)
-| hey!
</pre></div>

<p>Calling <code>run-fibers</code> will ensure that Guile&rsquo;s port implementation
allows fibers to suspend if a read or a write on a port would block.
See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking I/O</a> in <cite>Guile Reference Manual</cite>, for more
details on suspendable ports.  If for some reason you want port reads
or writes to prevent other fibers from running, pass <code>#f</code> as the
<code>#:install-suspendable-ports?</code> keyword argument.
</p>
<p>By default, <code>run-fibers</code> will create a fresh scheduler, and
destroy it after <code>run-fibers</code> finishes.  If you happen to have a
pre-existing scheduler (because you used the low-level scheduler
interface to create one), you can pass it to <code>run-fibers</code> using
the <code>#:scheduler</code> keyword argument.  In that case the scheduler
will not be destroyed when <code>run-fibers</code> finishes.
</p>
<p><code>run-fibers</code> will return when the <var>init-thunk</var> call returns.
To make it additionally wait until there are no more runnable fibers
or pending timeouts, specify the <code>#:drain? #t</code> keyword argument.
</p>
<p>If <code>run-fibers</code> creates a scheduler on your behalf, it will
arrange for a number of &ldquo;peer&rdquo; schedulers to also be created, up to
a total scheduler count controlled by the <var>parallelism</var> keyword
argument.  These peer schedulers will be run in separate threads and
will participate in work rebalancing.  The fibers will be run on the
CPUs specified by <var>cpus</var>.  See <a href="#Parallelism">Parallelism</a>.
</p>
<p>By default <var>hz</var> is 100, indicating that running fibers should be
preempted 100 times per every second of CPU time (not wall-clock
time).  Note that preemption will only occur if the fiber can actually
be suspended; See <a href="#Barriers">Barriers</a>, for more information.  Pass <code>0</code>
for <var>hz</var> to disable preemption, effectively making scheduling
fully cooperative.
</p></dd></dl>

<dl class="def">
<dt id="index-spawn_002dfiber"><span class="category">Function: </span><span><strong>spawn-fiber</strong> <em>thunk [scheduler=<code>(require-current-scheduler)</code>]        [#:parallel?=<code>#f</code>]</em><a href='#index-spawn_002dfiber' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Spawn a new fiber that will run <var>thunk</var>.  Return the new fiber.
The new fiber will run concurrently with other fibers.
</p>
<p>The fiber will be added to the current scheduler, which is usually
what you want.  It&rsquo;s also possible to spawn the fiber on a specific
scheduler, which is useful to ensure that the fiber runs on a
different kernel thread.  In that case, pass the optional
<code>scheduler</code> argument.
</p>
<p>If <var>parallel?</var> is true, the fiber will be started not
(necessarily) on <var>scheduler</var>, but on a random member of the peer
set of <var>scheduler</var>.  See <a href="#Parallelism">Parallelism</a>.  Note that every
scheduler is a member of its own peer set.
</p>
<p>The fiber will inherit the fluid&ndash;value associations (the dynamic
state) in place when <code>spawn-fiber</code> is called.  Any
<code>fluid-set!</code> or parameter set within the fiber will not affect
fluid or parameter bindings outside the fiber.
</p></dd></dl>

<dl class="def">
<dt id="index-sleep"><span class="category">Function: </span><span><strong>sleep</strong> <em>seconds</em><a href='#index-sleep' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Wake up the current fiber after <var>seconds</var> of wall-clock time have
elapsed.  This definition will replace the binding for <code>sleep</code> in
the importing module, effectively overriding Guile&rsquo;s &ldquo;core&rdquo;
definition.
</p></dd></dl>

<hr>
</div>
<div class="section" id="Operations">
<div class="header">
<p>
Next: <a href="#Channels" accesskey="n" rel="next">Channels</a>, Previous: <a href="#Using-Fibers" accesskey="p" rel="prev">Using Fibers</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Operations-1"></span><h3 class="section">2.2 Operations</h3>

<p>Operations are first-class abstractions for asynchronous events.
There are primitive operation types, such as waiting for a timer
(see <a href="#Timers">Timers</a>) or waiting for a message on a channel
(see <a href="#Channels">Channels</a>).  Operations can also be combined and transformed
using the <code>choice-operation</code> and <code>wrap-operation</code> from this module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers operations))
</pre></div>

<dl class="def">
<dt id="index-wrap_002doperation"><span class="category">Function: </span><span><strong>wrap-operation</strong> <em>op f</em><a href='#index-wrap_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Given the operation <var>op</var>, return a new operation that, if and when
it succeeds, will apply <var>f</var> to the values yielded by performing
<var>op</var>, and yield the result as the values of the wrapped operation.
</p></dd></dl>

<dl class="def">
<dt id="index-choice_002doperation"><span class="category">Function: </span><span><strong>choice-operation</strong> <em>. ops</em><a href='#index-choice_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Given the operations <var>ops</var>, return a new operation that if it
succeeds, will succeed with one and only one of the sub-operations
<var>ops</var>.
</p></dd></dl>

<p>Finally, once you have an operation, you can perform it using
<code>perform-operation</code>.
</p>
<dl class="def">
<dt id="index-perform_002doperation"><span class="category">Function: </span><span><strong>perform-operation</strong> <em>op</em><a href='#index-perform_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Perform the operation <var>op</var> and return the resulting values.  If the
operation cannot complete directly, block until it can complete.
</p></dd></dl>

<p>See <a href="#Introduction">Introduction</a>, for more on the &ldquo;Concurrent ML&rdquo; system that
introduced the concept of the operation abstraction.  In the context
of Fibers, &ldquo;blocking&rdquo; means to suspend the current fiber, or to
suspend the current kernel thread if the operation is performed
outside of a fiber.
</p>
<p>There is also a low-level constructor for other modules that implement
primitive operation types:
</p>
<dl class="def">
<dt id="index-make_002dbase_002doperation"><span class="category">Function: </span><span><strong>make-base-operation</strong> <em>wrap-fn try-fn block-fn</em><a href='#index-make_002dbase_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make a fresh base operation.
</p></dd></dl>

<p>This is a low-level constructor, though; if you ever feel the need to
call <code>make-base-operation</code>, make sure you&rsquo;re familiar with the
Concurrent ML literature.  Godspeed!
</p>
<hr>
</div>
<div class="section" id="Channels">
<div class="header">
<p>
Next: <a href="#Timers" accesskey="n" rel="next">Timers</a>, Previous: <a href="#Operations" accesskey="p" rel="prev">Operations</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Channels-1"></span><h3 class="section">2.3 Channels</h3>

<p>Channels are the way to communicate between fibers.  To use them, load
the channels module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers channels))
</pre></div>

<dl class="def">
<dt id="index-make_002dchannel"><span class="category">Function: </span><span><strong>make-channel</strong><a href='#index-make_002dchannel' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make a fresh channel.
</p></dd></dl>

<dl class="def">
<dt id="index-channel_003f"><span class="category">Function: </span><span><strong>channel?</strong> <em>obj</em><a href='#index-channel_003f' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return <code>#t</code> if <var>obj</var> is a channel, or <code>#f</code> otherwise.
</p></dd></dl>

<dl class="def">
<dt id="index-put_002doperation"><span class="category">Function: </span><span><strong>put-operation</strong> <em>channel message</em><a href='#index-put_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that if and when it completes will rendezvous with a
receiving operation to send <var>message</var> over <var>channel</var>.
</p></dd></dl>

<dl class="def">
<dt id="index-get_002doperation"><span class="category">Function: </span><span><strong>get-operation</strong> <em>channel</em><a href='#index-get_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that if and when it completes will rendezvous with a
sending operation to receive one value from <var>channel</var>.
</p></dd></dl>

<dl class="def">
<dt id="index-put_002dmessage"><span class="category">Function: </span><span><strong>put-message</strong> <em>channel message</em><a href='#index-put_002dmessage' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Send <var>message</var> on <var>channel</var>, and return zero values.  If there
is already a receiver waiting to receive a message on this channel,
give it our message and continue.  Otherwise, block until a receiver
becomes available.
</p>
<p>Equivalent to:
</p><div class="example">
<pre class="example">(perform-operation (put-operation channel message))
</pre></div>
</dd></dl>

<dl class="def">
<dt id="index-get_002dmessage"><span class="category">Function: </span><span><strong>get-message</strong> <em>channel</em><a href='#index-get_002dmessage' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Receive a message from <var>channel</var> and return it.  If there is
already a sender waiting to send a message on this channel, take its
message directly.  Otherwise, block until a sender becomes available.
</p>
<p>Equivalent to:
</p><div class="example">
<pre class="example">(perform-operation (get-operation channel))
</pre></div>
</dd></dl>

<p>Channels are thread-safe; you can use them to send and receive values
between fibers on different kernel threads.
</p>
<hr>
</div>
<div class="section" id="Timers">
<div class="header">
<p>
Next: <a href="#Conditions" accesskey="n" rel="next">Conditions</a>, Previous: <a href="#Channels" accesskey="p" rel="prev">Channels</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Timers-1"></span><h3 class="section">2.4 Timers</h3>

<p>Timers are a kind of operation that, you guessed it, let you sleep
until a certain time.
</p>
<div class="example">
<pre class="example">(use-modules (fibers timers))
</pre></div>

<dl class="def">
<dt id="index-sleep_002doperation"><span class="category">Function: </span><span><strong>sleep-operation</strong> <em>seconds</em><a href='#index-sleep_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that will succeed with no values when <var>seconds</var>
have elapsed.
</p></dd></dl>

<dl class="def">
<dt id="index-timer_002doperation"><span class="category">Function: </span><span><strong>timer-operation</strong> <em>expiry</em><a href='#index-timer_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that will succeed when the current time is greater
than or equal to <var>expiry</var>, expressed in internal time units.  The
operation will succeed with no values.
</p></dd></dl>

<dl class="def">
<dt id="index-sleep-1"><span class="category">Function: </span><span><strong>sleep</strong> <em>seconds</em><a href='#index-sleep-1' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Block the calling fiber or kernel thread until <var>seconds</var> have
elapsed.
</p></dd></dl>

<hr>
</div>
<div class="section" id="Conditions">
<div class="header">
<p>
Next: <a href="#Port-Readiness" accesskey="n" rel="next">Port Readiness</a>, Previous: <a href="#Timers" accesskey="p" rel="prev">Timers</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Conditions-1"></span><h3 class="section">2.5 Conditions</h3>

<p>Condition variables are a simple one-bit form of concurrent
communication.  A condition variable has two states: it starts in the
<em>unsignalled</em> state and later may transition to the
<em>signalled</em> state.  When a condition becomes signalled, any
associated waiting operations complete.
</p>
<div class="example">
<pre class="example">(use-modules (fibers conditions))
</pre></div>

<dl class="def">
<dt id="index-make_002dcondition"><span class="category">Function: </span><span><strong>make-condition</strong><a href='#index-make_002dcondition' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make a new condition variable.
</p></dd></dl>

<dl class="def">
<dt id="index-condition_003f"><span class="category">Function: </span><span><strong>condition?</strong> <em>obj</em><a href='#index-condition_003f' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return <code>#t</code> if <var>obj</var> is a condition variable, or <code>#f</code>
otherwise.
</p></dd></dl>

<dl class="def">
<dt id="index-signal_002dcondition_0021"><span class="category">Function: </span><span><strong>signal-condition!</strong> <em>cvar</em><a href='#index-signal_002dcondition_0021' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Signal <var>cvar</var>, notifying all waiting fibers and preventing
blocking of future fibers waiting on this condition.
</p></dd></dl>

<dl class="def">
<dt id="index-wait_002doperation"><span class="category">Function: </span><span><strong>wait-operation</strong> <em>cvar</em><a href='#index-wait_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that will succeed with no values when <var>cvar</var>
becomes signalled.
</p></dd></dl>

<dl class="def">
<dt id="index-wait"><span class="category">Function: </span><span><strong>wait</strong> <em>cvar</em><a href='#index-wait' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Block the calling fiber or kernel thread until <var>cvar</var> becomes
signalled.  Equivalent to <code>(perform-operation (wait-operation
cvar))</code>.
</p></dd></dl>

<hr>
</div>
<div class="section" id="Port-Readiness">
<div class="header">
<p>
Next: <a href="#REPL-Commands" accesskey="n" rel="next">REPL Commands</a>, Previous: <a href="#Conditions" accesskey="p" rel="prev">Conditions</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Port-Readiness-1"></span><h3 class="section">2.6 Port Readiness</h3>

<p>These two operations can be used on file ports to wait until
they are readable or writable.  Spurious wake-ups are possible.
This is complementary to Guile&rsquo;s suspendable ports.
</p>
<div class="example">
<pre class="example">(use-modules (fibers io-wakeup))
</pre></div>

<dl class="def">
<dt id="index-wait_002duntil_002dport_002dreadable_002doperation"><span class="category">Function: </span><span><strong>wait-until-port-readable-operation</strong> <em>port</em><a href='#index-wait_002duntil_002dport_002dreadable_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that will succeed with no values when the input
port <var>port</var> becomes readable.  For passive sockets, this operation
succeeds when a connection becomes available.
</p></dd></dl>

<dl class="def">
<dt id="index-wait_002duntil_002dport_002dwritable_002doperation"><span class="category">Function: </span><span><strong>wait-until-port-writable-operation</strong> <em>port</em><a href='#index-wait_002duntil_002dport_002dwritable_002doperation' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make an operation that will succeed with no values when the output
port <var>port</var> becomes writable.
</p></dd></dl>

<hr>
</div>
<div class="section" id="REPL-Commands">
<div class="header">
<p>
Next: <a href="#Schedulers-and-Tasks" accesskey="n" rel="next">Schedulers and Tasks</a>, Previous: <a href="#Port-Readiness" accesskey="p" rel="prev">Port Readiness</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="REPL-Commands-1"></span><h3 class="section">2.7 REPL Commands</h3>

<p>Fibers implements some basic extensions to the Guile command-line
interface (its Read-Eval-Print Loop, or the REPL).  Prefix these
commands with a comma (<code>,</code>) to run them at the REPL; see
<code>,help fibers</code> for full details, once you have loaded the
<code>(fibers)</code> module of course.
</p>
<dl class="def">
<dt id="index-scheds"><span class="category">REPL Command: </span><span><strong>scheds</strong><a href='#index-scheds' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Show a list of all schedulers.
</p></dd></dl>

<dl class="def">
<dt id="index-spawn_002dsched"><span class="category">REPL Command: </span><span><strong>spawn-sched</strong><a href='#index-spawn_002dsched' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Create a new scheduler for fibers, and run it on a new kernel thread.
</p></dd></dl>

<dl class="def">
<dt id="index-kill_002dsched"><span class="category">REPL Command: </span><span><strong>kill-sched</strong> <em>name</em><a href='#index-kill_002dsched' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Shut down the scheduler named <var>name</var>.  Use <code>,scheds</code> to list
scheduler names.
</p></dd></dl>

<dl class="def">
<dt id="index-spawn_002dfiber-1"><span class="category">REPL Command: </span><span><strong>spawn-fiber</strong> <em>exp [sched]</em><a href='#index-spawn_002dfiber-1' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Spawn a new fiber that runs <var>exp</var>.  If <var>sched</var> is given, the
fiber will be spawned on the given scheduler.
</p></dd></dl>

<hr>
</div>
<div class="section" id="Schedulers-and-Tasks">
<div class="header">
<p>
Previous: <a href="#REPL-Commands" accesskey="p" rel="prev">REPL Commands</a>, Up: <a href="#Reference" accesskey="u" rel="up">API reference</a> &nbsp; </p>
</div>
<span id="Schedulers-and-Tasks-1"></span><h3 class="section">2.8 Schedulers and Tasks</h3>

<p>Internally, fibers are built on top of schedulers and tasks.
</p>
<p>A scheduler runs tasks.  A task is just a thunk (a function of no
arguments) whose return value is ignored.  A scheduler runs tasks in
batches, once per turn.  Each turn, a scheduler takes all tasks from
its &ldquo;next&rdquo; run-queue and adds them to its &ldquo;current&rdquo; run-queue, and
then runs the tasks on the current run-queue in order.  The scheduler
then goes to the next turn, unless its &ldquo;finished?&rdquo; function returns
true.
</p>
<p>Both the &ldquo;next&rdquo; and the &ldquo;current&rdquo; run-queues are public atomic
data structures.  Scheduling a task adds it to the &ldquo;next&rdquo; run-queue.
Scheduling a task is a thread-safe operation; it can be done by any
thread.  Scheduling a task on a scheduler running on a remote thread
will ensure that the thread wakes up from any sleeping operation it
might be currently engaged in.
</p>
<p>There is normally just one scheduler for each kernel thread that runs
fibers.  Several schedulers can be made aware of each other so that
they can one can spread out the load when spawning tasks that should
run in parallel.  Also, before moving to the next turn, a scheduler
will try to steal work from other schedulers that it knows about,
popping off an item from the remote scheduler&rsquo;s &ldquo;current&rdquo; run-queue.
</p>
<p>There are two additional sources of tasks for a scheduler: file
descriptor events and timers.  When gathering tasks to schedule for
the next turn, a scheduler will call the native events system faciliy
implementation to be notified of activity on file descriptors of
interest.  If there are no pending tasks on the next run-queue, the
call to the events system facility will sleep until the scheduler is
woken up, or until a timer expires.
</p>
<p>The capability that allows fibers to be built on schedulers is that
tasks can suspend.  Suspending a task calls a user-supplied
after-suspend handler that is passed the continuation of the task.
The user can then schedule that continuation at some later time.  In
this way a fiber starts as a single task run by a scheduler, but each
time it suspends and is resumed, a fresh task consisting of the
fiber&rsquo;s is scheduled.  The fibers layer also uses other Guile
mechanisms to isolate fibers from each other, such as dynamic states.
</p>
<p>All interfaces in this module are thread-safe except where marked
otherwise.
</p>
<div class="example">
<pre class="example">(use-modules (fibers scheduler))
</pre></div>

<dl class="def">
<dt id="index-make_002dscheduler"><span class="category">Function: </span><span><strong>make-scheduler</strong> <em>[#:parallelism=<code>#f</code>]        [#:prompt-tag=<code>(make-prompt-tag &quot;fibers&quot;)</code>]</em><a href='#index-make_002dscheduler' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Make a new scheduler in which to run fibers.  If <var>parallelism</var> is
true, it should be an integer indicating the number of schedulers to
make.  The resulting schedulers will all share the same prompt tag and
will steal and share out work from among themselves.
</p></dd></dl>

<dl class="def">
<dt id="index-run_002dscheduler"><span class="category">Function: </span><span><strong>run-scheduler</strong> <em>sched finished?</em><a href='#index-run_002dscheduler' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Run <var>sched</var> until calling the supplied <var>finished?</var> thunk
returns true.  Return zero values.  Signal an error if <var>scheduler</var>
is already running in some other kernel thread.
</p></dd></dl>

<dl class="def">
<dt id="index-current_002dscheduler"><span class="category">Function: </span><span><strong>current-scheduler</strong><a href='#index-current_002dscheduler' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return the current scheduler, or <code>#f</code> if no scheduler is current.
</p></dd></dl>

<dl class="def">
<dt id="index-scheduler_002dkernel_002dthread"><span class="category">Function: </span><span><strong>scheduler-kernel-thread</strong> <em>sched</em><a href='#index-scheduler_002dkernel_002dthread' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return the kernel thread that <var>sched</var> is running on, or <code>#f</code>
if it is not currently running.
</p></dd></dl>

<dl class="def">
<dt id="index-scheduler_002druncount"><span class="category">Function: </span><span><strong>scheduler-runcount</strong> <em>sched</em><a href='#index-scheduler_002druncount' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return the number of tasks that have been run on <var>sched</var>, modulo
<em class='math'>2^{32}</em>.  This interface is useful as a lightweight check to see if
a remote scheduler is making progress.
</p></dd></dl>

<dl class="def">
<dt id="index-scheduler_002dremote_002dpeers"><span class="category">Function: </span><span><strong>scheduler-remote-peers</strong> <em>sched</em><a href='#index-scheduler_002dremote_002dpeers' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return a list of peer schedulers of <var>sched</var>, not including
<var>sched</var> itself.
</p></dd></dl>

<dl class="def">
<dt id="index-scheduler_002dwork_002dpending_003f"><span class="category">Function: </span><span><strong>scheduler-work-pending?</strong> <em>sched</em><a href='#index-scheduler_002dwork_002dpending_003f' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return <code>#t</code> if <var>sched</var> has any work pending: any runnable
tasks or any pending timeouts.
</p></dd></dl>

<dl class="def">
<dt id="index-choose_002dparallel_002dscheduler"><span class="category">Function: </span><span><strong>choose-parallel-scheduler</strong> <em>sched</em><a href='#index-choose_002dparallel_002dscheduler' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Return a random scheduler from <var>sched</var>&rsquo;s peer set.  Note that
<var>sched</var>&rsquo;s peer set includes <var>sched</var> itself.
</p></dd></dl>

<dl class="def">
<dt id="index-destroy_002dscheduler"><span class="category">Function: </span><span><strong>destroy-scheduler</strong> <em>sched</em><a href='#index-destroy_002dscheduler' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Release any resources associated with <var>sched</var>.
</p></dd></dl>

<dl class="def">
<dt id="index-schedule_002dtask"><span class="category">Function: </span><span><strong>schedule-task</strong> <em>sched task</em><a href='#index-schedule_002dtask' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Arrange to run <var>task</var>, a procedure of no arguments, on the next
turn of <var>sched</var>.  If <var>sched</var> is remote and sleeping, it will
be woken up.
</p></dd></dl>

<dl class="def">
<dt id="index-schedule_002dtask_002dwhen_002dfd_002dreadable"><span class="category">Function: </span><span><strong>schedule-task-when-fd-readable</strong> <em>sched fd task</em><a href='#index-schedule_002dtask_002dwhen_002dfd_002dreadable' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Arrange to schedule <var>task</var> when the file descriptor <var>fd</var>
becomes readable.  <em>Not thread-safe.</em>
</p></dd></dl>

<dl class="def">
<dt id="index-schedule_002dtask_002dwhen_002dfd_002dwritable"><span class="category">Function: </span><span><strong>schedule-task-when-fd-writable</strong> <em>sched fd task</em><a href='#index-schedule_002dtask_002dwhen_002dfd_002dwritable' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Arrange to schedule <var>task</var> on <var>sched</var> when the file descriptor
<var>fd</var> becomes writable.  <em>Not thread-safe.</em>
</p></dd></dl>

<dl class="def">
<dt id="index-schedule_002dtask_002dat_002dtime"><span class="category">Function: </span><span><strong>schedule-task-at-time</strong> <em>sched expiry task</em><a href='#index-schedule_002dtask_002dat_002dtime' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Arrange to schedule <var>task</var> on <var>sched</var> when the absolute real
time is greater than or equal to <var>expiry</var>, expressed in internal
time units.  <em>Not thread-safe.</em>
</p></dd></dl>

<dl class="def">
<dt id="index-suspend_002dcurrent_002dtask"><span class="category">Function: </span><span><strong>suspend-current-task</strong> <em>after-suspend</em><a href='#index-suspend_002dcurrent_002dtask' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Suspend the current task to the current scheduler.  After suspending,
call the <var>after-suspend</var> callback with two arguments: the current
scheduler, and the continuation of the current task.  The continuation
passed to the <var>after-suspend</var> handler is the continuation of the
<code>suspend-current-task</code> call.
</p></dd></dl>

<dl class="def">
<dt id="index-yield_002dcurrent_002dtask"><span class="category">Function: </span><span><strong>yield-current-task</strong><a href='#index-yield_002dcurrent_002dtask' class='copiable-anchor'> &para;</a></span></dt>
<dd><p>Yield control to the current scheduler.  Like calling
<code>(suspend-current-task schedule-task)</code> except that it avoids
suspending if the current continuation isn&rsquo;t suspendable.  Returns
<code>#t</code> if the yield succeeded, or <code>#f</code> otherwise.
</p></dd></dl>

<hr>
</div>
</div>
<div class="chapter" id="Pitfalls">
<div class="header">
<p>
Next: <a href="#Examples" accesskey="n" rel="next">Examples</a>, Previous: <a href="#Reference" accesskey="p" rel="prev">API reference</a>, Up: <a href="#Top" accesskey="u" rel="up">Fibers</a> &nbsp; </p>
</div>
<span id="Pitfalls-1"></span><h2 class="chapter">3 Pitfalls</h2>

<p>Running Guile code within a fiber mostly &ldquo;just works&rdquo;.  There are a
few pitfalls to be aware of though.
</p>

<ul class="section-toc">
<li><a href="#Blocking" accesskey="1">Blocking</a></li>
<li><a href="#Barriers" accesskey="2">Barriers</a></li>
<li><a href="#Mutation" accesskey="3">Mutation</a></li>
<li><a href="#Mutexes" accesskey="4">Mutexes</a></li>
</ul>
<hr>
<div class="section" id="Blocking">
<div class="header">
<p>
Next: <a href="#Barriers" accesskey="n" rel="next">Barriers</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<span id="Blocking-1"></span><h3 class="section">3.1 Blocking</h3>

<p>When you run a program under fibers, the fibers library arranges to
make it so that port operations can suspend the fiber instead of
block.  This generally works, with some caveats.
</p>
<ol>
<li> The port type has to either never block, or support non-blocking I/O.
Currently the only kind of port in Guile are file ports (including
sockets), and for them this condition is fulfilled.  However notably
non-blocking I/O is not supported for custom binary I/O ports, not yet
anyway.  If you need this, get it fixed in Guile :)
</li><li> You have to make sure that any file port you operate on is opened in
nonblocking mode.  See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking I/O</a> in <cite>Guile Reference
Manual</cite>, for the obscure <code>fcntl</code> incantation to use on your
ports.
</li><li> You have to avoid any operation on ports that is not supported yet in
Guile for non-blocking I/O.  Since non-blocking I/O is new in Guile,
only some I/O operations are expressed in terms of the primitive
operations.  Notably, Scheme <code>read</code>, <code>display</code>, and
<code>write</code> are still implemented in C, which prevents any fiber that
uses them from suspending and resuming correctly.  What will happen
instead is that the call blocks instead of suspending.  If you find a
situation like this, talk to Guile developers to get it fixed :)
</li><li> You can enable non-blocking I/O for local files, but Linux at least
will always say that the local file is ready for I/O even if it has to
page in data from a spinning-metal device.  This is a well-known
limitation for which the solution is apparently to do local I/O via a
thread pool.  We could implement this in Fibers, or in Guile... not
sure what the right thing is!
</li></ol>

<p>You also have to avoid any other library or system calls that would
block.  One common source of blocking is <code>getaddrinfo</code> and
related network address resolution library calls.  Again, apparently
the solution is thread pools?  Probably in Fibers we should implement
a thread-pooled address resolver.
</p>
<p>The <code>(fibers)</code> module exports a <code>sleep</code> replacement.  Code
that sleeps should import the <code>(fibers)</code> module to be sure that
they aren&rsquo;t using Guile&rsquo;s <code>sleep</code> function.
</p>
<p>Finally, a fiber itself has to avoid blocking other fibers; it must
reach a &ldquo;yield point&rdquo; some time.  A yield point includes a read or
write on a port or a channel that would block, or a <code>sleep</code>.
Other than that, nothing will pre-empt a fiber, at least not
currently.  If you need to yield to the scheduler, then at least do a
<code>(sleep 0)</code> or something.
</p>
<hr>
</div>
<div class="section" id="Barriers">
<div class="header">
<p>
Next: <a href="#Mutation" accesskey="n" rel="next">Mutation</a>, Previous: <a href="#Blocking" accesskey="p" rel="prev">Blocking</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<span id="Barriers-1"></span><h3 class="section">3.2 Barriers</h3>

<p>When a fiber suspends, Fibers uses <code>abort-to-prompt</code> to save the
fiber&rsquo;s continuation, saving each pending computation in that fiber to
the heap.  When the fiber resumes, Fibers invokes the saved
continuation, effectively replaying these saved stack frames back onto
the current stack.  For this operation to succeed, the saved
continuation needs to be <em>suspendable</em>.  A suspendable
continuation should be able to be resumed after the call to
<code>abort-to-prompt</code>.
</p>
<p>Most continuations in Guile are suspendable.  However, not all of them
are.  It&rsquo;s possible to explicitly instate a continuation barrier
(see <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Continuation-Barriers">Continuation Barriers</a> in <cite>Guile Reference Manual</cite>)
that will allow the continuation to be aborted but not reinstated:
</p>
<div class="example">
<pre class="example">;; If put-message suspends, we will never resume!
(run-fibers
 (lambda ()
   (with-continuation-barrier
     (lambda () (put-message channel 42)))))
</pre></div>

<p>If the <code>put-message</code> call can&rsquo;t succeed directly, then the fiber
will suspend.  However when the fiber becomes runnable again, it can&rsquo;t
be rewound because of the barrier.  Because this is the case, when
Fibers goes to suspend a computation but realizes that the suspended
fiber could never be resumed, it throws an error instead.
</p>
<p><code>with-continuation-barrier</code> is the only function in Guile that
establishes a continuation barrier on purpose.  However there are
number of other functions that accidentally establish a continuation
barrier by recursing into C code and then back to Scheme.  (Guile can
only rewind the state of a saved computation if Guile created the
corresponding stack frame, and that&rsquo;s not the case for the
intermediate stack frame created by the C compiler.)
</p>
<p>Accidental continuation barriers are bugs, and the Guile developers
have been working on removing them over the years.  By now, most of
the high-priority accidental barriers are gone.  Those that are left
include:
</p>
<ul>
<li> The body thunk of <code>call-with-blocked-asyncs</code>
</li><li> GOOPS methods attached to a primitive-generic like <code>+</code> or
<code>equal?</code>
</li><li> Dynwind entry/exit handlers, but only when called due to nonlocal
entry or exit
</li><li> R6RS custom binary port callbacks
</li><li> Legacy &ldquo;soft port&rdquo; callbacks
</li><li> R5RS &ldquo;delay&rdquo; callbacks
</li><li> Many module system callbacks (module transformers, etc)
</li><li> SRFI-13 string and character-set callbacks
</li><li> Callbacks from some SRFI-1 functions
</li><li> Callbacks from <code>sort</code>
</li><li> Custom hash table assoc functions
</li><li> Calls to <code>load-from-path</code> (though, oddly, not <code>load</code>)
</li><li> Object printers, e.g. custom record printers
</li><li> <code>call-with-vm</code>
</li><li> <code>array-map</code> and related array functions
</li></ul>

<p>This set will be reduced over time as more of <code>libguile</code> is
rewritten in Scheme.
</p>
<p>Finally, for port operations, See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking
I/O</a> in <cite>Guile Reference Manual</cite>.  When Guile tries to read
from a file descriptor and nothing is available, normally it would
call the current read waiter, which Fibers customizes to suspend the
fiber and run another one in the meantime.  However for procedures
that have not been rewritten in terms of the &ldquo;suspendable port
operations&rdquo;, notably including <code>read</code>, <code>write</code>, and
<code>display</code>, the nothing-to-read condition is handled in C, not
Scheme, so Guile cannot create a resumable continuation.  In this
case, instead of erroring, Guile will wait until the file descriptor
is readable or writable (as appropriate) and then continue.  However
in the meantime, which may be forever, this blocks other fibers from
running.  Therefore Fibers users sometimes have to be aware of the
state of Guile&rsquo;s rewrite of port operations in terms of
suspendable-port primitives, and to help out if things aren&rsquo;t moving
fast enough :)
</p>
<hr>
</div>
<div class="section" id="Mutation">
<div class="header">
<p>
Next: <a href="#Mutexes" accesskey="n" rel="next">Mutexes</a>, Previous: <a href="#Barriers" accesskey="p" rel="prev">Barriers</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<span id="Mutation-1"></span><h3 class="section">3.3 Mutation</h3>

<p>Although code run within fibers looks like normal straight-up Scheme,
it runs concurrently with other fibers.  This means that if you mutate
shared state and other fibers mutate the same shared state using
normal Scheme procedures like <code>set!</code>, <code>vector-set!</code>, or the
like, then probably you&rsquo;re going to have a bad time.  This is
especially the case considering that the default is to run as many
schedulers in parallel as your machine has cores, and also to preempt
fibers at any time.
</p>
<p>Even if you explicitly choose a cooperative scheduling mode by
disabling interrupts and parallelism, multi-step transactions may be
suspended if your code reaches a yield point in the middle of
performing the transaction.
</p>
<p>The best way around this problem is to avoid unstructured mutation,
and to instead share data by communicating over channels.  Using
channels to communicate data produces much more robust, safe systems.
</p>
<p>If you need to mutate global data, the best way is to use an atomic
variable.  If that is not possible, then consider spawning a fiber to
manage the mutable data, and communicating with that fiber over
channels.  Mutexes are also an option but are difficult to use
correctly; see the considerations from the following section.
</p>
<hr>
</div>
<div class="section" id="Mutexes">
<div class="header">
<p>
Previous: <a href="#Mutation" accesskey="p" rel="prev">Mutation</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<span id="Mutexes-1"></span><h3 class="section">3.4 Mutexes</h3>

<p>Mutexes are low-level synchronization primitives provided by Guile.
Used properly, they can be used to build concurrent systems that
concurrently access data without corrupting it.
</p>
<p>See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Mutexes-and-Condition-Variables">Mutexes and Condition Variables</a> in <cite>Guile Reference
Manual</cite>, for some reasons why mutexes aren&rsquo;t so great for Guile in
general.
</p>
<p>Guile&rsquo;s mutexes are an even worse solution with a Fibers system.  It
is a bad idea for a fiber to grab a Guile mutex, because if the mutex
is not available, Guile will suspend not just the fiber that is
running but the entire kernel thread.  If the mutex is available, the
fiber obtains it, cool; but if it the fiber suspends while holding a
mutex, that&rsquo;s bad news.  Any fiber trying to acquire a mutex while a
suspended fiber from the same thread already has the mutex will result
in an error: as Guile thinks that the mutex has already been acquired
by the current thread, it detects recursion and bails out.
</p>
<p>With condition variables, similar problems arise: waiting on a
condition variable will block indefinitely, if the condition can only
be signalled by another fiber in the current kernel thread.
</p>
<p>The root of this problem is that Guile associates mutexes with kernel
threads, not fibers.  It would be possible however to make a
Fibers-appropriate implementation of mutexes, but we suggest that
users try atomic boxes or channels instead.  If you do use mutexes,
make sure you disable preemption (possibly by a local call to
<code>call-with-blocked-asyncs</code>), and take care to never suspend a
fiber while it owns any mutex.
</p>
<hr>
</div>
</div>
<div class="chapter" id="Examples">
<div class="header">
<p>
Next: <a href="#Status" accesskey="n" rel="next">Project status</a>, Previous: <a href="#Pitfalls" accesskey="p" rel="prev">Pitfalls</a>, Up: <a href="#Top" accesskey="u" rel="up">Fibers</a> &nbsp; </p>
</div>
<span id="Examples-1"></span><h2 class="chapter">4 Examples</h2>

<p>Here are some small examples to get you started.
</p>

<p>More examples would be great, especially demonstrating interesting
things that can be done with channels.
</p>
<ul class="section-toc">
<li><a href="#Ping" accesskey="1">Ping</a></li>
<li><a href="#Memcached" accesskey="2">Memcached</a></li>
<li><a href="#Web-Server-Backend" accesskey="3">Web Server Backend</a></li>
<li><a href="#Concurrent-Web-Server" accesskey="4">Concurrent Web Server</a></li>
</ul>
<hr>
<div class="section" id="Ping">
<div class="header">
<p>
Next: <a href="#Memcached" accesskey="n" rel="next">Memcached</a>, Up: <a href="#Examples" accesskey="u" rel="up">Examples</a> &nbsp; </p>
</div>
<span id="Ping-1"></span><h3 class="section">4.1 Ping</h3>

<ul class="section-toc">
<li><a href="#Server" accesskey="1">Server</a></li>
<li><a href="#Client" accesskey="2">Client</a></li>
</ul>
<div class="subsection" id="Server">
<h4 class="subsection">4.1.1 Server</h4>

<p>This simple server listens on a TCP port, echoing lines back to any
user that connects.  This file can be found in
<code>examples/ping-server.scm</code>, and can be run from the build dir as
<code>./env guile examples/ping-server.scm</code>.
</p>
<p>First, we use some standard Guile modules, and the fibers module.
</p>
<div class="example">
<pre class="example">(use-modules (rnrs bytevectors)
             (fibers)
             (ice-9 textual-ports)
             (ice-9 rdelim)
             (ice-9 match))
</pre></div>

<p>We run the server within a <code>run-fibers</code> call.
</p>
<div class="example">
<pre class="example">(define* (run-ping-server #:key
                          (host #f)
                          (family AF_INET)
                          (addr (if host
                                    (inet-pton family host)
                                    INADDR_LOOPBACK))
                          (port 11211)
                          (socket (make-default-socket family addr port)))
  (listen socket 1024)
  (sigaction SIGPIPE SIG_IGN)
  (socket-loop socket (make-hash-table)))

(run-fibers run-ping-server)
</pre></div>

<p>Up to here, all good.  Perhaps we should look at how to open a socket;
here&rsquo;s a couple helper that appears often in applications that use
suspendable ports.  See <a data-manual="guile.info" href="https://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking I/O</a> in <cite>Guile
Reference Manual</cite>, for full details.
</p>
<div class="example">
<pre class="example">(define (make-default-socket family addr port)
  (let ((sock (socket PF_INET SOCK_STREAM 0)))
    (setsockopt sock SOL_SOCKET SO_REUSEADDR 1)
    (fcntl sock F_SETFD FD_CLOEXEC)
    (fcntl sock F_SETFL (logior O_NONBLOCK (fcntl sock F_GETFL)))
    (bind sock family addr port)
    sock))
</pre></div>

<p>We hope to make this easier in the future; it&rsquo;s a bit too much
ceremony.  Now, the main dish is the server loop, that simply accepts
new connections, forking off a fiber for each connection:
</p>
<div class="example">
<pre class="example">(define (socket-loop socket store)
  (let loop ()
    (match (accept socket SOCK_NONBLOCK)
      ((client . addr)
       (spawn-fiber (lambda () (client-loop client addr store)))
       (loop)))))
</pre></div>

<p>Finally, the loop to handle a single client:
</p>
<div class="example">
<pre class="example">(define (client-loop port addr store)
  (setvbuf port 'block 1024)
  ;; Disable Nagle's algorithm.  We buffer ourselves.
  (setsockopt port IPPROTO_TCP TCP_NODELAY 1)
  (let loop ()
    ;; TODO: Restrict read-line to 512 chars.
    (let ((line (read-line port)))
      (cond
       ((eof-object? line)
        (close-port port))
       (else
        (put-string port line)
        (put-char port #\newline)
        (force-output port)
        (loop))))))
</pre></div>

<p>This ping server is fairly straightforward, and is only flawed in a
couple of ways: it doesn&rsquo;t limit the line size, and so is vulnerable
to memory exhaustion if the client gives it a very, very big line, and
additionally, it does not time out clients after inactivity, so the
poll set could get quite large.
</p>
<p>In practice the limit for the number of connections is imposed by the
system in the form of a file descriptor limit.  Use <code>ulimit -n</code>
to increase this limit on the console, or <code>setrlimit</code> to increase
it from Guile, within the hard limits imposed by the system.
</p>
</div>
<div class="subsection" id="Client">
<h4 class="subsection">4.1.2 Client</h4>

<p>The client is similar to the server; see
<code>examples/ping-client.scm</code> for full details.  It can be run as
<code>./env guile examples/ping-client.scm N M</code>, to make N concurrent
connections to the server and make a series of M requests on each
connection.  It spawns a fiber per connection, and then uses a normal
Guile loop to make the serial requests.
</p>
<div class="example">
<pre class="example">(define (run-ping-test num-clients num-connections)
  ;; The getaddrinfo call blocks, unfortunately.  Call it once before
  ;; spawning clients.
  (let ((addrinfo (car (getaddrinfo &quot;localhost&quot; &quot;11211&quot;))))
    (let lp ((n 0))
      (when (&lt; n num-clients)
        (spawn-fiber
         (lambda ()
           (client-loop addrinfo n num-connections)))
        (lp (1+ n))))))
</pre></div>

<p>Running this on a laptop from 2015 yields results more or less like
this:
</p>
<div class="example">
<pre class="example">$ time ./env guile examples/ping-client.scm 1000 100

real	0m1.647s
user	0m2.176s
sys	0m0.816s
</pre></div>

<p>That&rsquo;s a throughput of somewhere around 60000 fiber switches per
second on each side, which is none too shabby.
</p>
<hr>
</div>
</div>
<div class="section" id="Memcached">
<div class="header">
<p>
Next: <a href="#Web-Server-Backend" accesskey="n" rel="next">Web Server Backend</a>, Previous: <a href="#Ping" accesskey="p" rel="prev">Ping</a>, Up: <a href="#Examples" accesskey="u" rel="up">Examples</a> &nbsp; </p>
</div>
<span id="Memcached-1"></span><h3 class="section">4.2 Memcached</h3>

<p>Similarly to the echo server, Fibers includes an example memcached
server and client.  Run the server like this:
</p>
<div class="example">
<pre class="example">$ ./env guile examples/memcached-server.scm
</pre></div>

<p>Run the client as with the ping client:
</p>
<div class="example">
<pre class="example">$ time ./env guile examples/memcached-client.scm 1000 100

real	0m6.343s
user	0m9.868s
sys	0m1.808s
</pre></div>

<p>Here we see a throughput of around 16000 puts plus 16000 gets per
second on this 2-core, 2-thread-per-core machine; pretty OK for a
basic implementation.
</p>
<hr>
</div>
<div class="section" id="Web-Server-Backend">
<div class="header">
<p>
Next: <a href="#Concurrent-Web-Server" accesskey="n" rel="next">Concurrent Web Server</a>, Previous: <a href="#Memcached" accesskey="p" rel="prev">Memcached</a>, Up: <a href="#Examples" accesskey="u" rel="up">Examples</a> &nbsp; </p>
</div>
<span id="Web-Server-Backend-1"></span><h3 class="section">4.3 Web Server Backend</h3>

<p>Fibers includes a &ldquo;backend&rdquo; for Guile&rsquo;s built-in web server that
uses non-blocking fibers to read requests and write responses.  Fibers
also includes a standalone web server that uses Guile&rsquo;s HTTP
facilities, but not its web server framework.  See <a href="#Concurrent-Web-Server">Concurrent Web Server</a>, for more on the standalone web server.
</p>
<p>To run a web server that serves each client from
fibers, specify the <code>fibers</code> backend when running your web
server:
</p>
<div class="example">
<pre class="example">(use-modules (web server))

(define (handler request body)
  (values '((content-type . (text/plain)))
          &quot;Hello, World!&quot;))

(run-server handler 'fibers)
</pre></div>

<p>Performance seems to be about 60% of the standard web server backend
implementation shipped with Guile, though it is not as
battle-hardened.
</p>
<p>The fibers web server backend is an interesting case because it uses
channels to invert the inversion-of-control imposed on the backend by
the web server framework.  The web server wants the backend to provide
&ldquo;read-request&rdquo; and &ldquo;write-response&rdquo; callbacks, whereas in fibers
we usually want to run dedicated REPL-like fibers over the client
sockets.  The fibers backend enables this by passing a callback to the
per-client loops:
</p>
<div class="example">
<pre class="example">(define (have-request response-channel request body)
  (put-message request-channel
               (vector response-channel request body))
  (match (get-message response-channel)
    (#(response body)
     (values response body))))
(let loop ()
  (match (accept socket SOCK_NONBLOCK)
    ((client . sockaddr)
     ;; ...
     (spawn-fiber (lambda () (client-loop client have-request))
                  #:parallel? #t)
     (loop))))
</pre></div>

<p>From the perspective of the <code>client-loop</code> fiber,
<code>have-request</code> is a normal function that takes a request and
returns a response, and the <code>client-loop</code> fiber is in control.
But from the perspective of the web server, the <code>server-read</code> and
<code>server-write</code> callbacks are straightforward and idiomatic too:
</p>
<div class="example">
<pre class="example">(define (server-read server)
  (match (get-message (server-request-channel server))
    (#(response-channel request body)
     (let ((client response-channel))
       (values client request body)))))

(define (server-write server client response body)
  (let ((response-channel client))
    (put-message response-channel (vector response body)))
  (values))
</pre></div>

<p>This takes advantage of the fact that we can use <code>get-message</code>,
<code>put-message</code>, and other CML operations both inside and outside
of fibers, and it mostly just does the right thing.
</p>
<p>Note also the <code>#:parallel? #t</code> on the <code>spawn-fiber</code>
invocation.  The natural unit of parallelism in a web server is the
request (or the client), so it&rsquo;s at this point that we introduce work
sharing to our system, allowing us to naturally take advantage of
multiple cores on our server.
</p>
<hr>
</div>
<div class="section" id="Concurrent-Web-Server">
<div class="header">
<p>
Previous: <a href="#Web-Server-Backend" accesskey="p" rel="prev">Web Server Backend</a>, Up: <a href="#Examples" accesskey="u" rel="up">Examples</a> &nbsp; </p>
</div>
<span id="Concurrent-Web-Server-1"></span><h3 class="section">4.4 Concurrent Web Server</h3>

<p>Guile&rsquo;s web server framework single-threads all web request handling.
The handler procedure can be passed a number of additional &ldquo;state&rdquo;
arguments, and is expected to return a corresponding number of
additional values to use as the next state.  This is sometimes what
you want, but it does limit concurrency; instead it would be nice to
be able to not only the input and output running concurrently, but
also handlers too.
</p>
<p>For this reason, Fibers includes a simple standalone web server that
uses Guile&rsquo;s HTTP facilities, but not its web server framework.  To
run a standalone web server, use the <code>(fibers web server)</code>
module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers web server))

(define (handler request body)
  (values '((content-type . (text/plain)))
          &quot;Hello, World!&quot;))

(run-server handler)
</pre></div>

<p>Compared to the Fibers web server backend (see <a href="#Web-Server-Backend">Web Server Backend</a>), using the standalone fibers web server enables more
parallelism, as the handlers can run in parallel when you have
multiple cores.  Single-core performance of the standalone server is
slightly better than the web server backend, and unlike the backend it
scales with the number of cores available.
</p>
<hr>
</div>
</div>
<div class="chapter" id="Status">
<div class="header">
<p>
Previous: <a href="#Examples" accesskey="p" rel="prev">Examples</a>, Up: <a href="#Top" accesskey="u" rel="up">Fibers</a> &nbsp; </p>
</div>
<span id="Project-status"></span><h2 class="chapter">5 Project status</h2>

<p>Fibers is feature-complete and ready to go!  It&rsquo;s early days but
things are solid enough to say without embarrassment or misgiving that
Guile now has a solid concurrency story.  Use fibers, incorporate it
directly into your project, fork it, improve it: what happens now is
up to you.  Happy hacking and godspeed!
</p>

</div>
</div>
<div class="footnote">
<hr>
<h4 class="footnotes-heading">Footnotes</h4>

<h5><a id="FOOT1" href="#DOCF1">(1)</a></h5>
<p>CML uses the term
<em>event</em>, but we find this to be a confusing name.</p>
<h5><a id="FOOT2" href="#DOCF2">(2)</a></h5>
<p>In CML,
<em>synchronized</em>.</p>
</div>
