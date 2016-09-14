<h1 class="settitle" align="center">Fibers</h1>





<a name="Top"></a>
<div class="header">
<p>
Next: <a href="#Introduction" accesskey="n" rel="next">Introduction</a>, Up: <a href="dir.html#Top" accesskey="u" rel="up">(dir)</a> &nbsp; </p>
</div>
<a name="Fibers"></a>
<h1 class="top">Fibers</h1>


<p>This manual is for Fibers (version 0.2.0, updated
11 September 2016)
</p>
<p>Copyright 2016 Andy Wingo
</p>
<blockquote>
<p>Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
</p></blockquote>

<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Introduction" accesskey="1">Introduction</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">What&rsquo;s this all about?
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Reference" accesskey="2">Reference</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">API reference.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Pitfalls" accesskey="3">Pitfalls</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Stay on the happy path.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Status" accesskey="4">Status</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Fibers is a work in progress.
</td></tr>
</table>



<hr>
<a name="Introduction"></a>
<div class="header">
<p>
Next: <a href="#Reference" accesskey="n" rel="next">Reference</a>, Previous: <a href="#Top" accesskey="p" rel="prev">Top</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Introduction-1"></a>
<h2 class="chapter">1 Introduction</h2>

<p>Fibers is a facility for lightweight concurrency in Guile.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Context" accesskey="1">Context</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">How do other systems handle concurrency?
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Design" accesskey="2">Design</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Fibers&rsquo; point in the design space.
</td></tr>
</table>

<hr>
<a name="Context"></a>
<div class="header">
<p>
Next: <a href="#Design" accesskey="n" rel="next">Design</a>, Up: <a href="#Introduction" accesskey="u" rel="up">Introduction</a> &nbsp; </p>
</div>
<a name="A-brief-history-of-language-facilities-for-concurrency"></a>
<h3 class="section">1.1 A brief history of language facilities for concurrency</h3>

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
system facilities like <code>poll</code> or <code>epoll</code>.  You add all of
the file descriptors that you are interested in to a &ldquo;poll set&rdquo; and
then ask the operating system which ones are readable or writable, as
appropriate.  Once the operating system says &ldquo;yes, file descriptor
7145 is readable&rdquo;, you can do something with that socket; but what?
With callbacks, the answer is &ldquo;call a user-supplied closure&rdquo;: a
callback, representing the continuation of the computation on that
socket.
</p>
<p>Building a network service with a callback-oriented concurrency system
means breaking the program into little chunks that can run without
blocking.  Whereever a program could block, instead of just continuing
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
computing landscape, where Moore&rsquo;s law seems to have ended and we are
getting more cores instead of more gigahertz.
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
tradeoff, but it makes sense when you realize that Erlang was designed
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
language takes, and is the one we use in Guile.
</p>
<p>Channels and message send/receive is a great start, but it&rsquo;s not
sufficient for all purposes.  At the minimum, a program should be able
to wait for a message send or receive over multiple channels at once.
Go supports receive over multiple channels via its <code>select</code>
primitive, but there is a more general solution invented by Concurrent
ML, which is an abstraction over messages.  In Concurrent ML, you can
get an event directly from a channel; actually synchronizing on the
reception of the event is a separate operation.  Together with a
primitive to synchronize on one of a number of events, Concurrent ML
allows programs to build <code>select</code> in user-space.  It looks like
the right direction for Guile to go too.
</p>
<hr>
<a name="Design"></a>
<div class="header">
<p>
Previous: <a href="#Context" accesskey="p" rel="prev">Context</a>, Up: <a href="#Introduction" accesskey="u" rel="up">Introduction</a> &nbsp; </p>
</div>
<a name="Fibers-design"></a>
<h3 class="section">1.2 Fibers design</h3>

<p>In Fibers, the unit of computation is the <em>fiber</em>, a lightweight
thread managed by Guile.  A fiber communicates with the world via
normal Guile ports: <code>get-bytevector</code>, <code>put-string</code>, and all
that.  Between themselves, fibers send and receive Scheme values over
<em>channels</em>, lightweight queues.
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
to an <code>epoll</code> set.  In either case, the scheduler remembers which
fibers are waiting and for what, so that the user can inspect the
state of their system.
</p>
<p>If no scheduler has been installed in the current thread, the fiber
will... well, we don&rsquo;t know yet!  Either it blocks its thread, or it
aborts.  We don&rsquo;t know.
</p>
<p>On the Scheme level, a fiber is a delimited continuation.  When a
scheduler runs a fiber, it does so within a prompt; when the fiber
suspends, it suspends to the prompt.  The scheduler saves the
resulting continuation as part of the fiber&rsquo;s state.  In this way the
per-fiber computational state overhead is just the size of the pending
stack frames of the fiber, which can be just a handful of words.
</p>
<p>Currently fibers are pinned to the kernel thread in which they are
created.  We should probably implement some kind of work-stealing
behavior so that if you choose to devote multiple CPU cores to
servicing fibers, that they can share the workload.
</p>
<p>Ports are how fibers communicate with the world; channels are how
fibers communicate with each other.  When a channel is created, it is
created with a maximum number of enqueued messages (by default one).
Sending to a channel with space in the queue will not suspend the
calling thread.  A fiber that tries to write to a full queue or read
from a channel with an empty queue will add itself to a list of
&ldquo;waiters&rdquo; for the channel and suspend itself to the scheduler.  A
read from a full queue or a write to an empty queue will unblock
waiters on a channel.
</p>
<p>Unlike Erlang channels, channels in Fiber are purely local and do not
attempt to provide the illusion of network transparency.  This does
have the positive advantage that we are able to provide better
backpressure support than Erlang, blocking when a channels&rsquo;s queue is
full instead of letting the sender keep sending many messages.
</p>
<p>On the other hand, currently fibers are not preemptively scheduled.  A
fiber will only suspend when it would block on channel receive or
send, or on read or write on a port.  This would be an OK point in the
design space if only one kernel thread could be running fibers at
once, as in Node.js.  However given that this is not the case, Fibers
does not have many of the concurrency invariants that such systems
enjoy, so perhaps we should support preemption in the future.
</p>
<p>To avoid starvation, a fiber can only run once within a &ldquo;turn&rdquo;.
Each turn starts with a poll on file descriptors of interest and marks
the associated fibers as runnable.  If no fiber is runnable at the
start of the poll, the poll call will ask the kernel to wait for a
runnable descriptor.  Otherwise the poll call will ask the kernel to
return immediately.  There is an additional FD added to the poll set
that is used to interrupt a blocking poll, for example if a fiber
becomes runnable due to I/O on a channel from a separate kernel thread
while the first scheduler was still polling.
</p>
<p>To enable expressive cross-kernel-thread communications, channel sends
and receives are atomic and thread-safe.
</p>
<p>To start scheduling fibers, user code will typically create a
scheduler, instate it on the thread, add some fibers, then run the
scheduler.  That call to run the scheduler will only return when there
there are no more fibers waiting to be scheduled.
</p>
<hr>
<a name="Reference"></a>
<div class="header">
<p>
Next: <a href="#Pitfalls" accesskey="n" rel="next">Pitfalls</a>, Previous: <a href="#Introduction" accesskey="p" rel="prev">Introduction</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="API-reference"></a>
<h2 class="chapter">2 API reference</h2>

<p>Fibers is a library built on Guile, consisting of a public interface,
a channels library, and an internals interface.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Using-Fibers" accesskey="1">Using Fibers</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">User-facing interface to fibers
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Channels" accesskey="2">Channels</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Share memory by communicating.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Internals" accesskey="3">Internals</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Scheduler and fiber objects and operations.
</td></tr>
</table>

<hr>
<a name="Using-Fibers"></a>
<div class="header">
<p>
Next: <a href="#Channels" accesskey="n" rel="next">Channels</a>, Up: <a href="#Reference" accesskey="u" rel="up">Reference</a> &nbsp; </p>
</div>
<a name="Using-Fibers-1"></a>
<h3 class="section">2.1 Using Fibers</h3>

<p>The public interface of fibers right now is quite minimal.  To use it,
import the <code>(fibers)</code> module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers))
</pre></div>

<p>To create a new fibers scheduler and run it in the current Guile
thread, use <code>run-fibers</code>.
</p>
<dl>
<dt><a name="index-run_002dfibers"></a>Function: <strong>run-fibers</strong> <em>[init-thunk=<code>#f</code>] [#:install-suspendable-ports?=<code>#t</code>] [#:scheduler=<code>(make-scheduler)</code>] [#:keep-scheduler?]</em></dt>
<dd><p>Run <var>init-thunk</var> within a fiber in a fresh scheduler, blocking
until the scheduler has no more runnable fibers.  Return the value(s)
returned by the call to <var>init-thunk</var>.
</p>
<p>For example:
</p><div class="example">
<pre class="example">(run-fibers (lambda () 1)) &rArr; 1
(run-fibers
 (lambda ()
   (spawn-fiber (lambda () (display &quot;hey!\n&quot;)))))
  -| hey!
  &rArr; #&lt;&lt;fiber&gt; ...&gt;
</pre></div>

<p>Calling <code>run-fibers</code> will ensure that Guile&rsquo;s port implementation
allows fibers to suspend if a read or a write on a port would block.
See <a href="http://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking I/O</a> in <cite>Guile Reference Manual</cite>, for more
details on suspendable ports.  If for some reason you want port reads
or writes to prevent other fibers from running, pass <code>#f</code> as the
<code>#:install-suspendable-ports?</code> keyword argument.
</p>
<p>By default, <code>run-fibers</code> will create a fresh scheduler.  If you
happen to have a pre-existing scheduler (because you are used the
internals interface to create one), you can pass it to
<code>run-fibers</code> using the <code>#:scheduler</code> keyword argument.
</p>
<p>The scheduler will be destroyed when <code>run-fibers</code> finishes,
unless the scheduler was already &ldquo;current&rdquo; (see <a href="#Internals">Internals</a>).  If
you need to keep the scheduler, either make sure it is current or
explicitly pass <code>#t</code> as the <code>#:keep-scheduler?</code> keyword
argument.
</p></dd></dl>

<dl>
<dt><a name="index-spawn_002dfiber"></a>Function: <strong>spawn-fiber</strong> <em>thunk [#:scheduler=<code>(require-current-scheduler)</code>]</em></dt>
<dd><p>Spawn a new fiber that will run <var>thunk</var>.  Return the new fiber.
The new fiber will run concurrently with other fibers.
</p>
<p>The fiber will be added to the current scheduler, which is usually
what you want.  It&rsquo;s also possible to spawn the fiber on a specific
scheduler, which is useful to ensure that the fiber runs on a
different kernel thread.  In that case, pass the <code>#:scheduler</code>
keyword argument.
</p>
<p>Currently, fibers will only ever be run within the scheduler to which
they are first added, which effectively pins them to a single kernel
thread.  This limitation may be relaxed in the future.
</p></dd></dl>

<dl>
<dt><a name="index-current_002dfiber"></a>Function: <strong>current-fiber</strong></dt>
<dd><p>Return the current fiber, or <code>#f</code> if not called within the
dynamic extent of a thunk passed to <code>spawn-fiber</code>.
</p></dd></dl>

<dl>
<dt><a name="index-sleep"></a>Function: <strong>sleep</strong> <em>seconds</em></dt>
<dd><p>Wake up the current fiber after <var>seconds</var> of wall-clock time have
elapsed.  This definition will replace the binding for <code>sleep</code> in
the importing module, effectively overriding Guile&rsquo;s &ldquo;core&rdquo;
definition.
</p></dd></dl>

<hr>
<a name="Channels"></a>
<div class="header">
<p>
Next: <a href="#Internals" accesskey="n" rel="next">Internals</a>, Previous: <a href="#Using-Fibers" accesskey="p" rel="prev">Using Fibers</a>, Up: <a href="#Reference" accesskey="u" rel="up">Reference</a> &nbsp; </p>
</div>
<a name="Channels-1"></a>
<h3 class="section">2.2 Channels</h3>

<p>Channels are the way to communicate between fibers.  To use them, load
the channels module:
</p>
<div class="example">
<pre class="example">(use-modules (fibers channels))
</pre></div>

<dl>
<dt><a name="index-make_002dchannel"></a>Function: <strong>make-channel</strong> <em>[#:queue-size=<code>1</code>]</em></dt>
<dd><p>Create and return a fresh channel.  By default the channel will have
space for one buffered message; pass a larger value as
<code>#:queue-size</code> to increase the buffer size.
</p></dd></dl>

<dl>
<dt><a name="index-channel_003f"></a>Function: <strong>channel?</strong> <em>obj</em></dt>
<dd><p>Return <code>#t</code> if <var>obj</var> is a channel, and <code>#f</code> otherwise.
</p></dd></dl>

<dl>
<dt><a name="index-put_002dmessage"></a>Function: <strong>put-message</strong> <em>channel message</em></dt>
<dd><p>Send <var>message</var> on <var>channel</var>, and return zero values.  If
<var>channel</var> is full (i.e., it already <var>queue-size</var> messages
queued), block until some other fiber calls <code>get-message</code> on the
channel.
</p></dd></dl>

<dl>
<dt><a name="index-get_002dmessage"></a>Function: <strong>get-message</strong> <em>channel</em></dt>
<dd><p>Receive a message from <var>channel</var>, and return zero values.  If
<var>channel</var> is empty (i.e., there are no messages in its queue),
block until some other fiber calls <code>put-message</code> on the channel.
</p></dd></dl>

<p>Channels are thread-safe; you can use them to send and receive values
between fibers on different kernel threads.
</p>
<hr>
<a name="Internals"></a>
<div class="header">
<p>
Previous: <a href="#Channels" accesskey="p" rel="prev">Channels</a>, Up: <a href="#Reference" accesskey="u" rel="up">Reference</a> &nbsp; </p>
</div>
<a name="Internals-1"></a>
<h3 class="section">2.3 Internals</h3>

<p>These internal interfaces are a bit dangerous, in the sense that if
they are used wrongly, they can corrupt the state of your program.
For example, the scheduler has some specific mechanisms to ensure
thread-safety, and not all of the procedures in this module can be
invoked on a scheduler from any thread.  We will document them at some
point, but for now this section is a stub.
</p>
<div class="example">
<pre class="example">(use-modules (fibers internal))
</pre></div>

<dl>
<dt><a name="index-make_002dscheduler"></a>Function: <strong>make-scheduler</strong></dt>
</dl>

<dl>
<dt><a name="index-current_002dscheduler"></a>Variable: <strong>current-scheduler</strong></dt>
</dl>

<dl>
<dt><a name="index-run_002dscheduler"></a>Function: <strong>run-scheduler</strong> <em>sched [#:join-fiber]</em></dt>
</dl>

<dl>
<dt><a name="index-destroy_002dscheduler"></a>Function: <strong>destroy-scheduler</strong> <em>sched</em></dt>
</dl>

<dl>
<dt><a name="index-add_002dfd_002devents_0021"></a>Function: <strong>add-fd-events!</strong> <em>sched fd events fiber</em></dt>
</dl>

<dl>
<dt><a name="index-add_002dsleeper_0021"></a>Function: <strong>add-sleeper!</strong> <em>sched fiber seconds</em></dt>
</dl>

<dl>
<dt><a name="index-create_002dfiber"></a>Function: <strong>create-fiber</strong> <em>sched thunk</em></dt>
</dl>

<dl>
<dt><a name="index-current_002dfiber-1"></a>Variable: <strong>current-fiber</strong></dt>
</dl>

<dl>
<dt><a name="index-kill_002dfiber"></a>Function: <strong>kill-fiber</strong> <em>fiber</em></dt>
</dl>

<dl>
<dt><a name="index-fiber_002dscheduler"></a>Special Form: <strong>fiber-scheduler</strong></dt>
</dl>

<dl>
<dt><a name="index-fiber_002dstate"></a>Special Form: <strong>fiber-state</strong></dt>
</dl>

<dl>
<dt><a name="index-suspend_002dcurrent_002dfiber"></a>Function: <strong>suspend-current-fiber</strong> <em>[after-suspend]</em></dt>
</dl>

<dl>
<dt><a name="index-resume_002dfiber"></a>Function: <strong>resume-fiber</strong> <em>fiber thunk</em></dt>
</dl>


<hr>
<a name="Pitfalls"></a>
<div class="header">
<p>
Next: <a href="#Status" accesskey="n" rel="next">Status</a>, Previous: <a href="#Reference" accesskey="p" rel="prev">Reference</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Pitfalls-1"></a>
<h2 class="chapter">3 Pitfalls</h2>

<p>Running Guile code within a fiber mostly &ldquo;just works&rdquo;.  There are a
couple of pitfalls to be aware of though.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Blocking" accesskey="1">Blocking</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Avoid calling blocking operations.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Mutation" accesskey="2">Mutation</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Avoid unstructured mutation of shared data.
</td></tr>
</table>

<hr>
<a name="Blocking"></a>
<div class="header">
<p>
Next: <a href="#Mutation" accesskey="n" rel="next">Mutation</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<a name="Blocking-1"></a>
<h3 class="section">3.1 Blocking</h3>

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
nonblocking mode.  See <a href="http://www.gnu.org/software/guile/manual/guile.html#Non_002dBlocking-I_002fO">Non-Blocking I/O</a> in <cite>Guile Reference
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
<a name="Mutation"></a>
<div class="header">
<p>
Previous: <a href="#Blocking" accesskey="p" rel="prev">Blocking</a>, Up: <a href="#Pitfalls" accesskey="u" rel="up">Pitfalls</a> &nbsp; </p>
</div>
<a name="Mutation-1"></a>
<h3 class="section">3.2 Mutation</h3>

<p>Although code run within fibers looks like normal straight-up Scheme,
it runs concurrently with other fibers.  This means that if you mutate
shared state and other fibers mutate the same shared state using
normal Scheme procedures like <code>set!</code>, <code>vector-set!</code>, or the
like, then probably you&rsquo;re going to have a bad time.  Although
currently fibers aren&rsquo;t scheduled pre-emptively, multi-step
transactions may be suspended if your code reaches a yield point in
the middle of performing the transaction.
</p>
<p>Likewise if you have multiple kernel threads running fiber schedulers,
then it could indeed be that you have multiple fibers running in
parallel.
</p>
<p>The best way around this problem is to avoid unstructured mutation,
and to instead share data by communicating over channels.  Using
channels to communicate data produces much more robust, safe systems.
</p>
<p>If you need to mutate global data, do so within a mutex.
</p>
<hr>
<a name="Status"></a>
<div class="header">
<p>
Previous: <a href="#Pitfalls" accesskey="p" rel="prev">Pitfalls</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Project-status"></a>
<h2 class="chapter">4 Project status</h2>

<p>It&rsquo;s early days.  At the time of this writing, no one uses fibers in
production that we are aware of.  Should you be the first?  Well
maybe, if you feel like you understand the implementation, are
prepared to debug, and have some time on your hands.  Otherwise
probably it&rsquo;s better to wait.
</p>
<p>See the <code>TODO.md</code> file in the repository for a current list of
to-do items.
</p>

<hr>
