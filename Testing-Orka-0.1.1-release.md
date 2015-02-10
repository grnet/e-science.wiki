<h2>Intoduction - about this page</h2>
<p align="justify">
The purpose of this page is to present a set of different aspects that refer to the the testing processes of the Orka system (v.0.1.1). The testing processes focus on the following categories:<br/>
&nbsp;&nbsp;1. Performance and load testing<br/>
&nbsp;&nbsp;2. User extensive testing<br/>
In the next sections there is the overview of the testing activities that have been performed, by aiming to extract basic conclusions with respect to the performance of the system, as well as its operational capabilities.
</p>
<h2>Performance and load testing</h2>
<h3>About the tool</h3>
<p align="justify">
In terms of 'Performance and load testing', the technical team used the siege tool (v3.0.9), that constitutes an open source stress / regression test and benchmark utility. The tool is available, for free, online at http://www.joedog.org/siege-home/. <br/>
</p>

<table>
<thead>
<th>Siege commands</th>
</thead>
<tbody>
<tr> 
<td style="font-family: Consolas; font-style: normal">
`Help: The online help is pretty straight forward ( siege --help ):`<br/>
`Usage: siege [options]`<br/>
&nbsp;&nbsp;&nbsp;`Options:`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-V, --version        VERSION, prints version number to screen.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-h, --help           HELP, prints this section.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-v, --verbose        VERBOSE, prints notification to screen.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-c, --concurrent=NUM CONCURRENT users, default is 10`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-u, --url="URL"      URL, a single user defined URL for stress testing.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-i, --internet       INTERNET user simulation, hits the URLs randomly.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-b, --benchmark      BENCHMARK, signifies no delay for time testing.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-t, --times=NUM      TIMES, number of times to run the test, default is 25`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-t, --time=NUMm      TIME based testing where "m" is the modifier S, M, or H`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;` no space between NUM and "m", ex: --time=1H, 1 hour test.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-f, --file=FILE      FILE, change the configuration file to file.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-l, --log            LOG, logs the transaction to PREFIX/var/siege.log`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-m, --mark="text"    MARK, mark the log file with a string separator.`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`-d, --delay=NUM      Time DELAY, random delay between 1 and num designed`<br/>
</tda>
</tr>
</tbody>
</table>
<p align="justify">
Regarding the analysis of the results, there is the corresponding wikipage @https://github.com/grnet/e-science/wiki/SIEGE-RESULTS-INTERPRETATION, which presents in detail the meaning of each result, by helping the user to interpret the results.
</p>
<h3>List of tests</h3>
<p align="justify">
The test can be performed since the siege tool has been setup successfully on a Unix environment. In our case the tool has been installed on Debian OS. We performed a set of performance and load tests on the following endpoints:<br/>
<br/>- Nginx server @ http://83.212.119.180
<br/>- uWSGI
<br/>- RabbitMQ(?)
<br/>- Celery(?)
<br/> 
The tests elaborate the following aspects:<br/> 
<b><u>Nginx server<u></b>
<br/> - Performance in term of 'Elapsed time' depending on the 'Total Number of concurrent users' [Elapsed time / #Concurrent Users].
<br/> - Performance in term of 'Response time' depending on the 'Total Number of concurrent users' [Response time / #Concurrent Users].
<br/> - Performance in term of 'Successful transactions' depending on the 'Total Number of concurrent users' [Successful transactions / #Concurrent Users].
<br/> - Performance in term of 'Failed transactions' depending on the 'Total Number of concurrent users' [Failed transactions / #Concurrent Users].
<p>
