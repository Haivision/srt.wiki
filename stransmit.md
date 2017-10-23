(NOTE: This is a draft version, the document may contain errors.)

General purpose
---------------

The *stransmit* tool is a universal data transport tool, which's
intention is to transport data between SRT and other medium.

It can be both used as a universal SRT-to-something-else flipper, as
well as a testing tool for SRT.

The general usage is the following:

    stransmit <input-uri> <output-uri> [options]

The following medium types are handled by stransmit:

- SRT - use SRT for reading or writing, in listener or caller mode, with possibly additional parameters
- UDP - read or write the given UDP address
- Local file - read or store the stream into the file
- Process's pipeline - use the process's *stdin* and *stdout* standard streams

Any medium can be used with any direction, although some of them may
have special direction-dependent cases.

Mind that the URI has a standard syntax:

    scheme://HOST:PORT/PATH?PARAM1=VALUE&PARAM2=VALUE

If you specify only the path (no **://** specified), then the scheme
defaults to **file**. The path can be also specified as relative this
way. Note also that empty host defaults to 0.0.0.0, and if **://** is
followed by a numeric value, then it's interpreted as PORT.

Special options for particular medium may be specified in **PARAM\...**
items. All options are medium-specific, although some options may be the
same for multiple media.

Medium: FILE
------------

The general syntax is: **file:///global/path/to/the/file**. No
parameters in the URL are extracted. There's one (non-standard!)
special case, though:

    file://con

That is, **con** is used as a *HOST* part of the URI. If you use this
URI for \<input-uri\>, then the data will be read from the standard
input. If \<output-uri\>, the data will be send to the standard output.
Be careful with options being specified together with having standard
output as output URI - some of them are not allowed as the extra output
controlled by options might interfere with the data output.

Medium: UDP
-----------

UDP can only be used in listening mode for reading, and in calling mode
for writing. Therefore, when UDP is your \<input-uri\>, you usually
specify the local port, e.g.:

    udp://5555

You can also specify the host in order to specify the network device for
listening. The host has otherwise no other purpose. If you skip 'host'
for \<output-uri\>, it will default to 0.0.0.0.

UDP handles two parameters: **iptos** and **ipttl**. See IP protocol
documentation for details.

For UDP, there's also multicast supported. For output, simply specify
the multicast address. For input you need extra @ character before the
HOST part of the URI to specify that it's the address of a multicast
group and the application needs to subscribe to it first.

You might want to specify also the adapter for the multicast group,
should your device have more than one. For that you can use
the **adapter** parameter in the URI.

Medium: SRT
-----------

Most important about SRT is that it can be either input or output and in
both these cases it can work in both listener and caller mode. SRT also
handles several parameters special way, in addition to standard SRT
options that can be set through the parameters:

    srt://HOST:PORT?PARAM1=VALUE&PARAM2=VALUE\...

SRT can be connected using one of three connection modes:

- **caller**: the "agent" (this application) sends the connection request to the peer, which must be **listener**, and this way it initiates the connection.
- **listener**: the "agent" waits for being contacted by any **caller** and potentially multiple callers can be handled.
- **rendezvous: **A one-to-one only connection where both parties are equivalent and both connect to one another simultaneously. Whoever happened to start first (or have been allowed through the firewall) is meant to have initiated the connection.

This mode can be specified explicitly using the **mode** parameter. When it's not specified, then it is "deduced" the following way:

- **srt://:1234** - the *port* is specified (1234), but *host* is empty. This assumes **listener** mode. Adapter defaults to 0.0.0.0, can be overridden by **adapter** parameter.
- **srt://remote.host.com:1234** - both *host* ***and*** *port* are specified. This assumes **caller** mode.

The **rendezvous** mode is not deduced and it has to be specified
explicitly. Note also special cases of the **host** and **port** parts
specified in the URI:

- **CALLER**: the *host* and *port *parts are mandatory and specify the remote host and port to be contacted.
    -   The **port** parameter can be used to enforce the local outgoing port (**not to be confused **with remote port!).
    -   The **adapter** parameter is not used.
- **LISTENER**: the *port* part is mandatory and it specifies the local listening port.
    -   The **adapter** parameter can be used to specify the adapter.
    -   The *host* part, if specified, can be also used to set the adapter - although in this case **mode=listener** must be set explicitly.
    -   The **port** parameter is not used.
- **RENDEZVOUS**: the *host* and *port* parts are mandatory.
    -   The *host *part specifies the remote host to contact.
    -   The *port* part specifies **both local and remote port**. Note that the local port is this way both listening port and outgoing port.
    -   The **adapter** parameter can be used to specify the adapter.
    -   The **port** parameter is not used.

Some parameters handled for SRT medium are specific, all others are socket options. The following parameters are available:

- **mode**: enforce caller, listener or rendezvous mode
- **port**: encorce the **outgoing** port (the port number that will be set in the UDP packet as a source port when sent from this host). This can be used only in **caller mode**.
- **blocking**: sets the `SRTO_RCVSYN` for input medium or `SRTO_SNDSYN` for output medium
- **timeout**: sets `SRTO_RCVTIMEO` for input medium or `SRTO_SNDTIMEO` for output medium
- **adapter**: sets the adapter for listening in *listener* or *rendezvous *mode
- **latency**: Sets the maximum accepted transmission latency and should by >= 2.5 times the RTT (default: 120ms).
- **passphrase**: Sets the password for the encrypted transmission.
- **pbkeylen**:  Crypto key len in bytes {16,24,32} Default: 16 (128-bit)
- **tlpktdrop**: Whether to drop packets that are not delivered on time. Default is on.
- **conntimeo**: Connection timeout (in ms). Caller default: 3000, rendezvous (x 10)

Note that not all possible socket options are mentioned here. For
parameters that are socket options, their names are usually simple -
this is the lowercase name of the SRT option without the `SRTO_` prefix.
For example, `SRTO_PASSPHRASE` can be set using
a **passphrase** parameter. For supported options please take a look
into the source code and find the `srt_options` global variable
(located in `common/socketoptions.hpp` file).

Important thing about the options (which holds true also for options for
TCP and UDP, even though it's not described anywhere explicitly) is
that there are two categories of options:

- PRE options: these options must be set to the socket prior to connecting and they cannot be altered after the connection is made. A PRE option set to a listening socket will be also set to the socket returned by *srt\_accept().*
- POST options: these options can be set to a socket at any time. The option set to a listening socket will not be set to an accepted socket.

You don't have to worry about that actually - the application is aware
of this and it sets these options at appropriate time.

Note also that **blocking **option is here only for testing. Normally
the blocking mode is used only when you have an event-driven application
and your application needs to wait for multiple sockets to get a signal,
of which SRT socket is only one of them. The *stransmit* application
obviously isn't defined this way, so in practice the result of using
the blocking mode is that it uses polling on exactly one socket with
infinite timeout - so it's theoretically using non-blocking mode for
reading and writing, but still does blocking on *srt\_epoll\_wait*()
call.

Command-line Options
--------------------

The following options are available. Note that some may affect
specifically only selected type of medium.

Options usually have values and they are set using **colon**: for
example, **-t:60**. Alternatively you can also separate them by a space,
but this space must be part of the parameter and not extracted by a
shell (using quotes or backslash).

- **-timeout, -t, -to** - Sets the timeout for any activity from any medium (in seconds). Default is 30. Use -1 for infinite (that is, turn this mechanism off). The mechanism is such that the SIGALRM is set up to be called after the given time and it's reset after every reading succeeded. The alarm will break the application. **Notes:**
    - The alarm is set up after the reading loop has started. This means that it starts immediately upon connection succeeded in caller or rendezvous mode, but for listener it won't be effective until the connection is made. 
    - **The timeout mechanism doesn't work on Windows at all.** It behaves as if the timeout was set to **-1** and it's not modifiable.
- **-chunk, -c** - use given size of the buffer. When 0, it uses default 1316, which is the maximum size for a single SRT sending call
- **-bandwidth, -bitrate, -b **- slow down sending to not send more data than given bandwidth (in bits per second)
- **-verbose, -v** - display additional information on the standard output. Note that it's not allowed to be combined with output specified as **file://con**
- **-bandwidth-report, -bitrate-report, -report, -r** - Throw periodic bandwidth reports on the standard output. The value is the number of sending events between reports.
- **-crash, -k** - Force the program to "crash" (terminate abnormally with core dump) when a problem occurred (even such as connection got broken). This is useful only for developers.
- **-loglevel** - lowest logging level for SRT, one of: *fatal, error, warning, note, debug*** **(default: *error*)
- **-logfa **- selected FAs in SRT to be logged (default: all is enabled, that is, you can filter out only wanted FA using this option)
- **-ttl, -max-loss-delay** - use `SRTO_LOSSMAXTTL` option for all SRT medium (applies delayed sending of loss report, if UDP packet reordering is detected)
- **-stats-report-frequency, -stats, -s** - how often the statistics for SRT should be displayed (frequency specified like with -r option)
