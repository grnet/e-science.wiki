<h2>Intoduction - about this page</h2>
<p align="justify">
The purpose of this page is to present a set of different aspects that refer to the the testing processes of the Orka system (v.0.1.1). The testing processes focus on the following categories:<br/>
&nbsp;&nbsp;1. Performance and load testing<br/>
&nbsp;&nbsp;2. User extensive testing<br/>
In the next sections there is the overview of the testing activities that have been performed, by aiming to extract basic conclusions with respect to the performance of the system, as well as its operational capabilities.
</p>
<h2>Performance and load testing</h2>
<p align="justify">
In terms of 'Performance and load testing', the technical team used the siege tool (v3.0.9), that constitutes an open source stress / regression test and benchmark utility. The tool is available, for free, online at http://www.joedog.org/siege-home/. <br/>
</p>
` siege --help
SIEGE 3.0.9
Usage: siege [options]
       siege [options] URL
       siege -g URL
Options:
  -V, --version             VERSION, prints the version number.
  -h, --help                HELP, prints this section.
  -C, --config              CONFIGURATION, show the current config.
  -v, --verbose             VERBOSE, prints notification to screen.
  -q, --quiet               QUIET turns verbose off and suppresses output.
  -g, --get                 GET, pull down HTTP headers and display the
                            transaction. Great for application debugging.
  -c, --concurrent=NUM      CONCURRENT users, default is 10
  -i, --internet            INTERNET user simulation, hits URLs randomly.
  -b, --benchmark           BENCHMARK: no delays between requests.
  -t, --time=NUMm           TIMED testing where "m" is modifier S, M, or H
                            ex: --time=1H, one hour test.
  -r, --reps=NUM            REPS, number of times to run the test.
  -f, --file=FILE           FILE, select a specific URLS FILE.
  -R, --rc=FILE             RC, specify an siegerc file
  -l, --log[=FILE]          LOG to FILE. If FILE is not specified, the
                            default is used: PREFIX/var/siege.log
  -m, --mark="text"         MARK, mark the log file with a string.
  -d, --delay=NUM           Time DELAY, random delay before each requst
                            between 1 and NUM. (NOT COUNTED IN STATS)
  -H, --header="text"       Add a header to request (can be many)
  -A, --user-agent="text"   Sets User-Agent in request
  -T, --content-type="text" Sets Content-Type in request
`
<p align="justify">
Regarding the analysis of the results, there is the corresponding wikipage @https://github.com/grnet/e-science/wiki/SIEGE-RESULTS-INTERPRETATION, which presents in detail the meaning of each result, by helping the user to interpret the results.
</p>